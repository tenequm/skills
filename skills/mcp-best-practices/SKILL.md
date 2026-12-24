---
name: mcp-best-practices
description: Build, harden, and debug production MCP servers with the TypeScript SDK. Use when writing or reviewing an MCP server - transports, tool schemas, errors, OAuth, token bloat, SDK migrations, MCP Apps, Registry. Assumes a server already exists.
metadata:
  version: "1.4.0"
  categories: "development, integrations"
  topics: "mcp, typescript-sdk, tool-design, transports, server-hardening"
  upstream: "@modelcontextprotocol/sdk@1.32.3, @modelcontextprotocol/server@2.6.0, @modelcontextprotocol/ext-apps@2.2.0, modelcontextprotocol-spec@2026-07-28"
  openclaw:
    homepage: https://github.com/tenequm/skills/tree/main/skills/mcp-best-practices
    emoji: "🔌"
    envVars:
      - name: MAX_MCP_OUTPUT_TOKENS
        required: false
        description: Claude Code client-side cap on MCP tool result size, referenced in the result-size budget guidance
---

# MCP Best Practices

Decision reference for building production MCP servers with the TypeScript SDK. Assumes you already have a working server and need to make it correct, fast, and secure.

## Quick Reference

| Component | Current | Notes |
|-----------|---------|-------|
| Spec (released) | **2026-07-28** ([specification](https://modelcontextprotocol.io/specification/latest)) | Stateless/sessionless overhaul - see `references/spec-2026-07-28.md`. Only a draft is newer; the next release is [targeted for 2027-03-30](https://modelcontextprotocol.io/development/roadmap) |
| Spec (still deployed) | **2025-11-25** | Still the TS client default - but Claude Code negotiates 2026-07-28 with most servers that offer it |
| TS SDK (current) | **v2.6.0** (2026-12-17): `/server`, `/client`, `/core` 2.6.0; `/node` 2.1.3, `/express` 2.0.3, `/hono` 2.0.2, `/fastify` 2.0.1 | `createMcpHandler` serves both eras by default; the client speaks 2025-era unless told otherwise |
| TS SDK (legacy) | **v1.32.3** (`@modelcontextprotocol/sdk`) | Bug + security fixes for >=6 months after v2 GA, never a revision past 2025-11-25 |
| JSON Schema | **2020-12** default (2019-09 / draft-07 accepted since v2.0.0) | - |
| Transport | **Streamable HTTP** (remote), **stdio** (local) | SSE + WebSocket removed in v2 |
| Extensions | **MCP Apps**, **Auth Extensions** (Stable); **Tasks**, **Skills**, **Events** (Beta) | See "Extensions" |
| Registry | **Preview** ([registry](https://modelcontextprotocol.io/registry/about)) | Breaking changes or data resets possible before GA |

**v2 imports** (current):
```typescript
import { createMcpHandler, McpServer, ProtocolError, ProtocolErrorCode } from "@modelcontextprotocol/server";
import { serveStdio, StdioServerTransport } from "@modelcontextprotocol/server/stdio"; // not on the root
// @modelcontextprotocol/core exports Zod schemas only - no error classes
```

**v1 imports** (legacy line, still widely deployed):
```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { WebStandardStreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/webStandardStreamableHttp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
```

### The Two Eras

The most decision-relevant fact after the 2026-07-28 release: **upgrading the TS SDK does not move your *client* to the new spec**, but other SDKs and clients do not share that default. `rmcp` (Rust) >= 3.0 advertises 2026-07-28 out of the box, so a dependency bump can silently put a server on the modern wire - re-check which revisions you advertise after every SDK upgrade.

Every revision from `2024-10-07` through `2025-11-25` opens with `initialize` and shares one wire behavior - the SDK calls that family **legacy**. `2026-07-28` starts the **modern** era: no `initialize`, a `server/discover` advertisement instead, a `_meta` envelope on every request. Selection is explicit:

| `versionNegotiation.mode` | Behavior |
|---|---|
| absent / `'legacy'` | The 2025 `initialize` handshake, byte for byte. No probe. **This is the default.** |
| `'auto'` | Probe with `server/discover`; fall back to `initialize` against a 2025-only server |
| `{ pin: '2026-07-28' }` | That revision or nothing - a pin never falls back |

**Servers: serve both eras.** Claude Code [asks HTTP, stdio and claude.ai connector servers](https://code.claude.com/docs/en/mcp#mcp-client-runtimes) whether they support 2026-07-28 and uses it when they do, while Codex CLI still opens HTTP servers with a 2025-06-18 `initialize` by default. v2's `createMcpHandler` serves both by default (`legacy: 'stateless'`); test both eras.

Tooling: [SDK docs](https://ts.sdk.modelcontextprotocol.io) ([v2](https://ts.sdk.modelcontextprotocol.io/v2/)); [MCP Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector), which **connects as `legacy` by default** - pass `--protocol-era modern` - and needs **>= 2.20.0** (older versions have [advisories](https://github.com/modelcontextprotocol/inspector/security/advisories), some letting a malicious server run code on your machine); the [conformance suite](https://github.com/modelcontextprotocol/conformance); and the [`mcp-server-dev` plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/mcp-server-dev) for scaffolding.

## Server Setup

### Transport Decision

| Scenario | Transport | Key Config |
|----------|-----------|------------|
| Remote, v2 (K8s, CF Workers, Node) | `createMcpHandler(factory)` | Serves both eras; stateless per request |
| Remote, v1 / stateless | `WebStandardStreamableHTTPServerTransport` | `sessionIdGenerator: undefined`, `enableJsonResponse: true` |
| Remote, stateful (2025-era only) | `WebStandardStreamableHTTPServerTransport` | `sessionIdGenerator: () => randomUUID()` |
| Local CLI / Claude Desktop | `StdioServerTransport` / v2 `serveStdio(factory)` | Default |
| Legacy SSE clients | SSE removed in v2 - migrate to Streamable HTTP | - |

### Stateless Pattern (recommended for remote deployment)

A fresh server per request is the canonical pattern - and since `server@2.3.0` it is enforced: reuse fails (see "Known SDK Bugs"). Sharing instances also leaked one client's messages to another (sdk < 1.26.0, server < 2.3.0). On v2, `createMcpHandler` takes a **factory** and calls it once per request:

```typescript
import { createMcpHandler, hostHeaderValidationResponse, McpServer, originValidationResponse } from "@modelcontextprotocol/server";

const handler = createMcpHandler(() => {
  const server = new McpServer({ name: "my-server", version: "1.0.0" });
  registerTools(server);   // register tools, resources, prompts inside the factory
  return server;
});

export default {
  async fetch(request: Request): Promise<Response> {
    // createMcpHandler is deliberately validation-free: guard Host/Origin in front of it.
    const rejected =
      hostHeaderValidationResponse(request, ["mcp.example.com"]) ??
      originValidationResponse(request, ["app.example.com"]);
    return rejected ?? handler.fetch(request);
  },
};
```

On v1 the same shape is a new `McpServer` + `WebStandardStreamableHTTPServerTransport({ sessionIdGenerator: undefined, enableJsonResponse: true })` per request, `connect()`, `handleRequest()`, then `close()` both in a `finally` - see `references/transport-patterns.md`.

The `McpServer` must be per-request, but its constant inputs must not be. **Hoist to module level**: Zod schemas, annotation objects (`{ readOnlyHint: true, ... }`), tool description strings, payment configs, upstream API clients.

**If you route POST to a raw transport yourself**, answer `GET /mcp` with an explicit **405** - the spec requires it when no SSE stream is offered, and the TS client reads 405 as the benign no-stream signal, while an empty `200` sends it into a reconnect storm. `createMcpHandler` does this for you.

> For transports, sessions, HTTP/2 gotchas, and K8s deployment: see `references/transport-patterns.md`

### Framework Integration

`handler.fetch` is web-standard, so Workers, Deno, Bun and Hono need no adapter. For Express, `createMcpExpressApp(options)` returns an `express()` app with DNS-rebinding protection and JSON parsing **capped at Express's 100 kB** (raise with `jsonLimit`); mount the handler with `toNodeHandler(handler)` from `@modelcontextprotocol/node`. `createMcpHonoApp(options)` is the Hono equivalent. On Cloudflare Workers the SDK's `workerd` build preloads its schemas for you. Examples: `references/transport-patterns.md`.

## Tool Design

### Registration API

**v1 (legacy line)** also has `registerTool()`; its positional `server.tool(name, description, zodShape, annotations, handler)` is deprecated, ambiguous, and removed in v2 (as are `server.resource()` and `server.prompt()`).

**v2 (current)** - `registerTool()` with config object:
```typescript
server.registerTool("search_docs", {
  title: "Document Search",
  description: "Search documents by keyword or phrase",
  inputSchema: z.object({
    query: z.string().describe("Search query"),
    max_results: z.number().optional().describe("Max results (default 20)"),
  }),
  outputSchema: z.object({
    results: z.array(z.object({ id: z.string(), text: z.string() })),
    has_more: z.boolean(),
  }),
  annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: true },
}, async ({ query, max_results }) => {
  const result = await fetchDocs(query, max_results);
  return {
    // Both channels carry IDENTICAL data: clients forward one or the other (see "Tool Result
    // Delivery"). Since server 2.5.0 you may omit `content` and the SDK writes this block.
    structuredContent: result,
    content: [{ type: "text", text: JSON.stringify(result) }],
  };
});
```

### Naming

Spec 2025-11-25 (SHOULD, not MUST): 1-128 chars, case-sensitive, `A-Za-z0-9_-.` only. **DO**: `search_docs`, `get_user_profile`, `admin.tools.list`. **DON'T**: `search` (generic names collide across servers), `Search Docs` (spaces disallowed). Service-prefix (`github_*`, `jira_*`) when multiple servers are active - LLMs confuse generic names. Bake the prefix into the tool name itself: the spec is explicit that *"The server `name` (from `serverInfo`) is not guaranteed to be unique across servers and **SHOULD NOT** be relied upon for disambiguation"*, so an aggregator cannot derive a safe prefix for you.

### Schema Rules

`.describe()` on every field - this is what LLMs use for argument generation. On v1 a *top-level* `z.union()`, `z.discriminatedUnion()` or `.transform()` silently publishes an empty schema (inside a field they are fine). Claude Code drops a tool whose top-level property names are not 1-64 characters of `A-Za-z0-9_.-`, or whose 2020-12 schema is invalid.

**Pagination** is the primitive most servers hit first: a `tools/list` or `resources/list` with 50+ entries should paginate. The protocol `cursor` is **opaque** - never parse or synthesize it; loop until `nextCursor` is absent.

> Zod-to-JSON-Schema conversion rules, outputSchema/structuredContent patterns, non-text content types, the other tool-definition fields (`icons`, `listChanged`, `execution.taskSupport`), and the remaining primitives (prompts, resources, resource templates, completions, cancellation): see `references/tool-schema-guide.md`

### Annotations

All are optional hints (untrusted from untrusted servers per spec):

| Annotation | Default | Meaning |
|------------|---------|---------|
| `readOnlyHint` | `false` | Tool doesn't modify its environment |
| `destructiveHint` | `true` | May perform destructive updates (only when readOnly=false) |
| `idempotentHint` | `false` | Repeated calls with same args have no additional effect |
| `openWorldHint` | `true` | Interacts with external entities (APIs, web) |

Set them accurately - clients use them for consent prompts and auto-approval decisions.

**The "Lethal Trifecta"**: private-data access + exposure to untrusted content + external communication in one agent creates data-theft conditions (demonstrated with a malicious calendar event, an MCP calendar server, and a code-execution tool). Design tool sets so no single agent holds all three.

### Stateful Tools

With no protocol-level session on 2026-07-28, cross-call state uses **server-minted handles passed as ordinary tool arguments**: a creation tool returns `{ basket_id: "bsk_a1b2c3" }`, later tools take `basket_id` as an argument, and the model carries it forward. A handle is a name, not a capability - validate the caller against it on *every* call, keep it opaque with real entropy, and state its retention policy in the *creation tool's description*. Expired or unknown handles return a tool execution error so the model can recover by creating new state. Full rules: `references/spec-2026-07-28.md`.

## Tool Result Delivery: `content` vs `structuredContent`

**The footgun:** when a tool returns BOTH a text `content` block and `structuredContent`, some clients (Claude Code, Codex CLI) drop the text block and forward only `structuredContent` to the model; others (Goose, Gemini CLI) forward only `content`. If the two payloads differ, one of them vanishes. This is **client behavior the spec does not constrain** - not an SDK transform.

### Empirically tested - Claude Code 2.1.357 (MCP 2026-07-28, HTTP and stdio)

Measured with `claude -p --output-format=stream-json`: the exact `tool_result` the model received (same as on 2.1.165):

| Tool returns | What the model receives |
|--------------|-------------------------|
| One text block, no `structuredContent` | text verbatim |
| `content: []` + `structuredContent` | `JSON.stringify(structuredContent)` as a string in the content slot - works here, **empty on content-only clients** |
| text block + `structuredContent` | **text block silently dropped**; `structuredContent` wins |
| text + `structuredContent` + `outputSchema` | same - **`outputSchema` makes zero difference** |
| two text blocks, no `structuredContent` | both preserved verbatim |

`structuredContent` is **not a separate typed channel to the model** here - it is stringified into the `tool_result` content slot, at the **same token cost** as JSON-as-text.

Intentional: *"Claude receives the JSON plus the image and resource blocks in `content`, and the text blocks in `content` don't reach Claude"* ([Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/custom-tools#return-structured-data); history in [claude-code#9962](https://github.com/anthropics/claude-code/issues/9962)).

### What the spec actually says

**There is no precedence rule** ([Discussion #1563](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/1563)), on 2025-11-25 or 2026-07-28. The only relevant normative line is a backwards-compat SHOULD: *"a tool that returns structured content SHOULD also return the serialized JSON in a TextContent block."*

### Cross-client behavior

| Client | When both `content` + `structuredContent` present |
|--------|---------------------------------------------------|
| Claude Code, Codex CLI, VS Code (workbench MCP path, 1.151.1) | **shadow** - text dropped. Image blocks survive on Claude Code, not on Codex |
| Goose, Gemini CLI | **content only** - `structuredContent` never reaches the model |
| ChatGPT, Google ADK | both reach the model |

(Claude Code measured, ChatGPT from its docs, the rest from client source on 2026-12-24. Cursor documents nothing here; Claude.ai only for tools an MCP App registers, where it reads `structuredContent` only if `content` has no text or images. Delivery changes between client versions.)

### The rule for server authors

- **DON'T** return divergent `content` and `structuredContent` (e.g. a rendered ASCII table as text + different JSON as structured), nor `content: []` beside `structuredContent` - most clients show the model only one of them.
- **DO**, if you emit `structuredContent`, mirror the **same bytes** into a text block: `content: [{ type: "text", text: JSON.stringify(payload) }]`. This is the spec's backwards-compat SHOULD and the only shape that works on every client above. It does not double tokens on clients that forward one channel.
- **For a human-readable rendering** (table, summary) to reach the model, return it as **text only, no `structuredContent`** - or expose a `format: "table" | "json"` arg (`table` -> text-only; `json` -> JSON mirrored into both channels).
- `outputSchema` gates validation only; it does **not** make the text block survive on shadowing clients.

`content` blocks are not text-only - `image`, `audio`, `resource_link`, and embedded `resource` blocks all exist, with annotations (`audience`, `priority`, `lastModified`); for those and the image preview + URL pattern see `references/tool-schema-guide.md`.

## Error Handling

Two distinct mechanisms with different LLM visibility:

| Type | LLM Sees It? | Use For |
|------|--------------|---------|
| **Tool error** (`isError: true` in CallToolResult) | Yes - enables self-correction | Input validation, API failures, business logic errors |
| **Protocol error** (JSON-RPC error response) | Maybe - clients MAY expose | Unknown tool, malformed request, server crash |

Input validation errors belong in tool execution errors, not protocol errors (SEP-1303, in the spec since 2025-11-25). The LLM needs to see "date must be in the future" to self-correct.

```typescript
// DO: Tool execution error - LLM can self-correct
return {
  isError: true,
  content: [{ type: "text", text: "Date must be in the future. Current date: 2026-03-25" }],
};

// DON'T: throw for validation - you lose control of what the LLM sees
throw new ProtocolError(ProtocolErrorCode.InvalidParams, "Invalid date");
```

**What a throw actually does**: inside a tool handler the SDK converts every exception - including a thrown `ProtocolError`/`McpError` - into an `isError: true` result (exceptions, both JSON-RPC errors: `UrlElicitationRequiredError`, and since server 2.6.0 `MissingRequiredClientCapabilityError` on 2026-07-28). The message survives; the error **code and `error.data` are dropped**, so structured data embedded there never reaches the client. Return the `isError` result yourself. The x402/MPP ecosystem standardized on `isError: true` results with `structuredContent` for this reason.

> For full error taxonomy, code examples, payment error patterns, and why `-32042` is not available as a "Payment Required" code: see `references/error-handling.md`

## Resources and Instructions

Set `instructions` in the constructor's **second** argument - in the first it is dropped without an error:

```typescript
const server = new McpServer({ name: "docs-api", version: "1.0.0" }, {
  instructions: "Knowledge base API. Use search_docs for full-text search, get_doc for retrieval by ID. All tools are read-only.",
});
```

With Claude Code's tool search on by default, only tool names and server `instructions` load at session start - `instructions` is the main thing the model reads before it decides to load your tools. Claude Code cuts instructions at **4,096 characters** and a description loaded through tool search at 16,384, but the search itself matches only on the first 4,096: put the critical part first. `_meta["anthropic/alwaysLoad"]: true` keeps one tool out of tool search.

Ship guides and structured data as resources under a `docs://` URI scheme (`registerResource(...)`) - see "Other Server Primitives" in `references/tool-schema-guide.md`.

## Performance

### Token Bloat Mitigation

Tool definitions consume context window before any conversation starts. GitHub MCP: 20,444 tokens for 80 tools (SEP-1576).

**Strategies**:
1. **At most 5-15 tools per server** - a ceiling, not a target: start from the questions the agent asks, not from your REST resources.
2. **Outcome-oriented tools** - bundle multi-step operations into single tools (e.g., `track_order(email)` not `get_user` + `list_orders` + `get_status`).
3. **Response granularity** - return curated results, not raw API dumps. 800-token user object vs 20-token summary.
4. **`outputSchema` + `structuredContent`** - typed output for programmatic/PTC clients. Not a free out-of-band channel - see "Tool Result Delivery".
5. **Dynamic tool loading** - register only relevant tool subsets per request context (e.g. a `?tools=search,fetch` query param). If the set changes mid-session, publish it: `handler.notify.toolsChanged()` behind `createMcpHandler`, whose per-request instance cannot. **Vary the set per connection, not mid-conversation**: tool definitions sit in the prompt prefix, and *"Adding or removing tool definitions mid-conversation invalidates that cache, and the resulting miss can cost more tokens than the definitions you removed."* A client must also treat a cached list as stale the moment `list_changed` arrives, even before the `ttlMs` you advertised.
6. **Progressive tool discovery / code mode** - large-catalog clients increasingly use a `search_tools` meta-tool and programmatic tool calling, where `structuredContent` is consumed outside the model context ([client best practices](https://modelcontextprotocol.io/docs/develop/clients/client-best-practices)). Curated, well-described tools make these flows work.

**Schema changes do not reach resumed Claude Code sessions**: a session resumed after a server update still showed the model the old definition and sent the old argument name (measured on 2.1.357). Accept old argument names for a while, and test a changed schema in a new session.

### Result-Size Budgets (per-client caps)

Clients silently truncate large tool results. Budget for the strictest client you target:

| Client | Default cap | Configurable |
|--------|------------|--------------|
| Claude Code | 25,000 tokens (warning at 10k), 16 MiB per HTTP response; text results over **50,000 chars** are saved to a file and replaced by its path, whatever the token count | `MAX_MCP_OUTPUT_TOKENS` env; per-tool `_meta["anthropic/maxResultSizeChars"]` raises the 50k persist threshold up to 500,000 chars and **replaces** the token cap for text rather than being bounded by it |
| Claude.ai / Desktop | [~150,000 characters; 240 s per call](https://claude.com/docs/connectors/building) | - |
| OpenAI Codex CLI | **10,000 tokens** on every catalog model (~40KB); 10,000 bytes for unknown models | `tool_output_token_limit` config |
| Gemini CLI | 40,000 chars (head 20% / tail 80% trim; full output saved to a file) | `tools.truncateToolOutputThreshold`; 0 or negative disables |

Enforce your own cap server-side - see "Result-Size Budgets and Truncation" in `references/tool-schema-guide.md`. Two rules worth stating here: **never truncate `isError` results** (payment/auth challenges must survive intact) - and keep them small, because Claude Code itself cuts error text longer than ~11,000 chars to its first and last 5,000 - and treat client budgets as **per-connection properties** - accept them as URL query params (`?max_chars=`, alongside `?tools=`) rather than growing every tool schema with override args.

### Long-Running Tools

Claude Code runs three separate clocks, and only one of them responds to progress:

| Clock | Default | Progress resets it? |
|---|---|---|
| Per-server `timeout` | *"caps the whole call, even while the server reports progress"* (~28h if unset) | **No** |
| Idle timeout | 5 min HTTP, 30 min stdio (`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`) | **Yes** - a call with no response *and* no progress for the window aborts |
| First-byte timer (HTTP only) | 60 s; raised by a longer `timeout`, `MCP_TOOL_TIMEOUT` or `MCP_TIMEOUT` | n/a - covers each request up to its first response byte |

So emit `notifications/progress` on slow calls (it keeps the idle timer alive), but don't expect it to buy time past the wall clock. The first-byte timer bites `enableJsonResponse: true` **and `createMcpHandler`'s default on 2026-07-28**: neither sends a byte until the tool finishes, unless the handler emits progress first. Send progress early or set `responseMode: 'sse'`. An interactive main-conversation call still running after two minutes moves to a background task.

Design past the cap: return quickly with a server-minted handle and let the caller poll (see "Stateful Tools"), or adopt the `io.modelcontextprotocol/tasks` extension, which is built for exactly this and returns a `CreateTaskResult` the client polls via `tasks/get` (Claude Code supports it since 2.1.304; server side: `TasksExtension`, see `references/extensions-registry.md`). Tasks is per-request opt-in - a server that cannot service a call synchronously for a client that did **not** declare the tasks capability **MUST** return `-32021` (Missing Required Client Capability) naming the extension, not silently block.

### No-Parameter Tools

For tools with no inputs, publish an explicit closed schema. A raw JSON Schema object throws in `registerTool`:
```typescript
inputSchema: z.object({}).strict()   // publishes { type: "object", properties: {}, additionalProperties: false }
```

## Security

### Top Threats (real-world incidents, 2025-2026)

| Attack | Example | Mitigation |
|--------|---------|------------|
| **Tool poisoning** | Hidden instructions in descriptions (WhatsApp MCP, Apr 2025) | Review tool descriptions; clients should display them |
| **Supply chain** | Malicious npm packages (Smithery breach, Oct 2025) | Pin versions, audit dependencies |
| **Stdio config injection** | User-controlled input reaches `StdioServerParameters` unsanitized (OX Security, 2026-04-15) | Sanitize stdio config in client code; prefer first-party servers. Treated as "by design" - not patched in the SDK |
| **Cross-server shadowing** | Malicious server overrides legitimate tool names | Service-prefix tool names; validate tool sources |
| **Token theft** | Over-privileged PATs with broad scopes | Minimal scopes; OAuth 2.1 Resource Indicators (RFC 8707) |
| **Token passthrough** | Server accepts/forwards tokens not issued for it | Validate audience claim; never transit client tokens to upstream APIs |
| **Confused deputy** | Proxy server consent cookies exploited via DCR | Per-client consent before forwarding to third-party auth |
| **Session hijacking** | Stolen/guessed session IDs for impersonation | Cryptographically random IDs, bind to user identity, never use for auth |
| **Cross-client response leak** | Shared `McpServer`/transport reused across clients ([CVE-2026-25536](https://nvd.nist.gov/vuln/detail/cve-2026-25536), sdk 1.10.0-1.25.3; [GHSA-jm63-cq47-j5jp](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-jm63-cq47-j5jp), server 2.0.0-2.2.0) | Upgrade **and** build server+transport per request |
| **Memory exhaustion** | One request under 4 MiB can exhaust the heap ([GHSA-46jr-4wx8-v453](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-46jr-4wx8-v453), sdk 1.3.0-1.31.0, server 2.0.0-2.2.0) | *"Upgrading alone changes nothing"*: set `maxToolInputElements` **and** lower `maxRequestBodySize` |
| **Wrong-audience tokens** | SDK bearer auth accepted tokens issued for another service ([GHSA-rvq5-wwqv-78pq](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-rvq5-wwqv-78pq), sdk <= 1.31.0, server <= 2.2.0) | Upgrade **and** set `expectedResource` - it is off by default |
| **Cross-session task access** | v1 experimental tasks not bound to their session ([GHSA-22jm-h49p-29qw](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-22jm-h49p-29qw), sdk 1.24.0-1.31.0 with a `taskStore`) | sdk >= 1.32.0; tasks stay shared on stateless servers - authorize every task request |
| **UriTemplate ReDoS** | Exploded template patterns such as `{/id*}` ([CVE-2026-0621](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-cqwc-fm46-7fff)) | sdk >= 1.25.2 |

**Version floor: `@modelcontextprotocol/sdk` >= 1.32.0, `@modelcontextprotocol/server` >= 2.3.0** (plus `/express` >= 2.0.2, `/node` >= 2.1.0, `/hono` >= 2.0.1 where used). All ten published advisories, two of them client-side: `references/security-auth.md`.

Generic hygiene still applies: validate inputs at tool boundaries, enforce per-user access control, rate limit, sanitize tool outputs, never interpolate tool input into shell commands, block private IPs on outbound fetches, bind local servers to `127.0.0.1`. `new McpServer(info, { maxToolInputElements: 10_000 })` is **off by default**; an oversized call gets an `isError` result before schema validation runs.

### Server-Side Requirements (spec normative)

- **Validate the `Origin` header** - but only reject when it is **present and invalid**: *"If the `Origin` header is present and invalid, servers MUST respond"* with 403. Shipping clients exist that send no `Origin` at all; a blanket 403-on-missing locks them out.
- **Turn the checks on.** Nothing validates `Host`/`Origin` unless you put it there:
  - `createMcpHandler` is validation-free by design. A bare `export default handler` on Workers/Deno/Bun is unguarded. Front it with `hostHeaderValidationResponse` / `originValidationResponse`.
  - The raw transport's `enableDnsRebindingProtection` defaults to `false`, and the option, along with `allowedOrigins`/`allowedHosts`, is `@deprecated` in favor of external middleware.
  - `createMcpExpressApp`/`createMcpHonoApp` validate Host **and** Origin by default only for loopback binds. Bound to any other specific host (`192.168.1.10`, `mcp.internal`), they silently skip both checks ([#2843](https://github.com/modelcontextprotocol/typescript-sdk/issues/2843), closed without a fix). Pass `allowedHosts` explicitly.
  - `allowedOrigins` accepts `<scheme>://*` (e.g. `moz-extension://*`) for browser-extension clients since 2.3.0.
- **`MCP-Protocol-Version` is not optional on a modern wire.** The header survived the sessionless overhaul: *"Every POST request to the MCP endpoint **MUST** include an `MCP-Protocol-Version` header"*, and its value **MUST** match `io.modelcontextprotocol/protocolVersion` in the body's `_meta` or the server **MUST** answer `400 Bad Request` with a `HeaderMismatch` error.
- **Be lenient about *which* version, not about whether it is declared.** On 2025-era wires accept a range of declared versions rather than enforcing one - clients advertising `2024-11-05` are still in the wild, and a server supporting pre-`2025-06-18` clients **MAY** treat a header-less request as `2025-03-26`. A server that does not support those clients **MUST** reject a header-less request.

### Auth (OAuth 2.1)

MCP normatively requires **OAuth 2.1** ([draft-ietf-oauth-v2-1-13](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13)), not 2.0 - PKCE mandatory, implicit flow removed. Servers are Resource Servers; clients MUST send Resource Indicators (RFC 8707) binding tokens to your server.

- **Validate audience** - reject tokens not issued for your server (passthrough is forbidden). With the SDK's `requireBearerAuth` this means `expectedResource: new URL("https://mcp.example.com/mcp")` **and** a verifier that fills `AuthInfo.resource` from the token's `aud` - set only the first and every request gets 401; set neither and audience is never checked. **PKCE `S256`**, **short-lived tokens**, **minimal scopes** (elevate per tool with `scopeChallenge: requireScopes(...)`, server >= 2.1.0 - it **lets unauthenticated calls through**, so on an optional-auth endpoint check `ctx.http?.authInfo` in the handler too).
- **Optional auth splits clients.** If one endpoint serves both anonymous and signed-in users, some clients only start OAuth after a `401`, so a server that answers credential-less `tools/list` with `200` leaves them connected anonymously - "connected, N tools" is not evidence of authentication. A blanket 401 gate in turn breaks payment clients that expect a `200` + `isError` challenge. Pick deliberately, per endpoint.
- Use a tested validation library (Keycloak, Auth0, ...) - don't roll your own; never log Authorization headers/tokens/secrets. When token checking itself fails (JWKS or introspection down), answer `5xx`, not `401`.
- **Send RFC 9207 `iss` on every authorization response and advertise it.** Claude Code, ChatGPT and Codex reject a sign-in whose metadata promises `iss` when none arrives.

> For full security attack/mitigation patterns and auth implementation details: see `references/security-auth.md`

## Known SDK Bugs

Must-know as of `sdk@1.32.3` / `server@2.6.0`:

- **A top-level `z.union()`/`z.discriminatedUnion()` silently publishes an empty schema on every released v1** ([#1643](https://github.com/modelcontextprotocol/typescript-sdk/issues/1643); the backport, [PR #2017](https://github.com/modelcontextprotocol/typescript-sdk/pull/2017), was closed unmerged) - use flat `z.object()` + `z.enum()`.
- **Registering after `connect()` needs the capability declared** in the constructor (`capabilities: { tools: {} }`), or it throws. Works on v2 and on v1 >= 1.32.2 ([#893](https://github.com/modelcontextprotocol/typescript-sdk/issues/893)); on older v1, register first.
- **Client AJV strict rejects unstripped `structuredContent` extras** - `.parse()` upstream data first, or `.passthrough()` for intentional extras.
- **v1 stamps every tool schema `"$schema": "http://json-schema.org/draft-07/schema#"`** (still true on 1.32.3), and a strict 2020-12 client rejects the whole tool, or the whole `tools/list`. v2 emits 2020-12. The v1 fix is merged but unreleased ([#2084](https://github.com/modelcontextprotocol/typescript-sdk/issues/2084)).
- **Reusing a server or stateless transport is a hard error since `server@2.3.0`**. `createMcpHandler(() => sharedServer)` answers overlapping requests with `500` / `-32603`; a reused stateless transport throws on the second request. Through the Node wrapper it is a bare, empty `500` with nothing in your logs ([#1994](https://github.com/modelcontextprotocol/typescript-sdk/issues/1994)). Pass a factory that builds the server.
- **A result `JSON.stringify` cannot serialize (BigInt, circular) is never answered** - the client waits for its timeout ([#3300](https://github.com/modelcontextprotocol/typescript-sdk/issues/3300)). Convert BigInt columns first.

> Full table with statuses and workarounds: see `references/sdk-bugs.md`

## V2 Migration

> For comprehensive migration guide with all breaking changes and before/after code: see `references/v2-migration.md`

**Key breaking changes**:
1. Package split: `@modelcontextprotocol/sdk` -> `@modelcontextprotocol/server` + `/client` + `/core`
2. ESM-first with CJS builds, Node.js 20+ (Bun/Deno supported)
3. Zod >= 4.2 (or any Standard Schema library); Zod 3 throws
4. `McpError` -> `ProtocolError` (from `@modelcontextprotocol/server`)
5. `extra` parameter -> structured `ctx` with `ctx.mcpReq`
6. `server.tool()` -> `registerTool()` (config object, not positional args)
7. SSE server transport removed
8. `createMcpHandler(factory)` replaces per-request transport + `connect()` wiring; `@modelcontextprotocol/hono`/`express`/`node` adapt it

v1.x gets fixes until at least 2027-01-27 but will never implement 2026-07-28 - write new code on v2.

## Spec 2026-07-28 (released)

The latest revision ([release announcement](https://blog.modelcontextprotocol.io/posts/2026-07-28/), [changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)), **opt-in on the SDK's client** (see "The Two Eras").

Four shifts that change a decision you make today:

- **MCP is stateless and sessionless.** The `initialize` handshake and `Mcp-Session-Id` are gone ([SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2575), [SEP-2567](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2567)); every request carries its protocol version, client identity, and capabilities in `_meta`, and cross-call state uses handles (see "Stateful Tools"). Do not build new servers on session affinity.
- **`server/discover` is a server MUST** - it advertises versions/capabilities/identity; clients MAY skip it and handle `UnsupportedProtocolVersionError` inline.
- **Roots, Sampling, Logging, and the HTTP+SSE transport are Deprecated** under a formal feature lifecycle (SEP-2577/SEP-2596). They still work; design new servers without them. The first three can be removed from the first revision on or after 2027-07-28; HTTP+SSE has been eligible since around 2026-09-03.
- **Allocate application-defined error codes outside `-32768..-32000`** - `-32020..-32099` is reserved for the spec and `-32000..-32019` is legacy that new implementations SHOULD NOT use at all ([PR #2907](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2907)).

> Everything else - MRTR, `subscriptions/listen`, `_meta` identity keys, `requestState`, `Mcp-Method`/`Mcp-Name`, cacheable results, per-request log level, auth changes, the removals (SSE resumability, `ping`, `execution.taskSupport`), era testing, working groups: see `references/spec-2026-07-28.md`

## Extensions

Optional, strictly additive capabilities named `{vendor-prefix}/{extension-name}` (official: `io.modelcontextprotocol/*`; third-party: reversed domain). Negotiated in `initialize` capabilities on 2025-era wires; on 2026-07-28 clients advertise support **per request** in `_meta["io.modelcontextprotocol/clientCapabilities"]`. Official ones by [lifecycle stage](https://modelcontextprotocol.io/extensions/overview): **Stable** - MCP Apps (`/ui`, interactive HTML UIs, `ext-apps` 2.2.0), OAuth Client Credentials, Enterprise-Managed Authorization. **Beta** (breaking changes possible but rare) - Tasks, Skills (skills served as resources), Events (subscribe to upstream events by poll, push or webhook), Server Cards. The TS SDK serves Tasks, Skills and Events through `new McpServer(info, { extensions: [...] })`, still experimental there. Support varies: [client matrix](https://modelcontextprotocol.io/extensions/client-matrix).

Server capabilities beyond tools (2025-era call style unless noted):

| Capability | Purpose | v2 API |
|-----------|---------|--------|
| **Elicitation** | Request structured user input mid-tool | Return `inputRequired({ inputRequests: { k: inputRequired.elicit(...) } })`. `ctx.mcpReq.elicitInput()` **throws on a 2026-07-28 connection** |
| **Sampling** | Request LLM completion from client | `ctx.mcpReq.requestSampling()` |
| **Tasks** | Long-running ops with lifecycle management | Official extension (SEP-2663) |
| **Progress** | Incremental progress on requests | `ctx.mcpReq.notify({ method: "notifications/progress", params: { progressToken, progress, total } })`, only if `ctx.mcpReq._meta?.progressToken` is set |

On 2026-07-28 servers cannot send requests to clients at all: elicitation and sampling go through MRTR (return an `InputRequiredResult`, read `inputResponses` on the retry). Write handlers in the `inputRequired` style: over stdio or a sessionful transport, the SDK's legacy shim turns the returned request into a real `elicitation/create` for 2025-era clients. **Behind `createMcpHandler`'s stateless legacy serving it cannot** - those clients get an `isError` result, so give the tool another way to confirm (e.g. a `confirm` argument).

> For MCP Apps architecture, ext-apps SDK, and build patterns: see `references/mcp-apps.md`
> For the extensions system, auth extensions, elicitation/sampling/tasks detail, and the MCP Registry: see `references/extensions-registry.md`
