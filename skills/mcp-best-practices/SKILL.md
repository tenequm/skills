---
name: mcp-best-practices
description: Design, build, review and debug MCP servers in any language, with SDK specifics for Go, Rust and TypeScript. Use for any MCP server work - tools, result size, paging, errors, transports, OAuth, SDK upgrades, MCP Apps, Registry.
metadata:
  version: "1.5.0"
  categories: "development, integrations"
  topics: "mcp, tool-design, go, rust, typescript"
  upstream: "@modelcontextprotocol/sdk@1.32.3, @modelcontextprotocol/server@2.6.0, @modelcontextprotocol/ext-apps@2.2.0, modelcontextprotocol-spec@2026-07-28, modelcontextprotocol/go-sdk@1.9.1, rmcp@3.17.1"
  openclaw:
    homepage: https://github.com/tenequm/skills/tree/main/skills/mcp-best-practices
    emoji: "🔌"
    envVars:
      - name: MAX_MCP_OUTPUT_TOKENS
        required: false
        description: Claude Code client-side cap on MCP tool result size, referenced in the result-size budget guidance
---

# MCP Best Practices

Rules for MCP servers that agents use well, in any language. Everything in this file is about the protocol, the clients and tool design, so it holds whatever SDK you use. SDK details live in one reference per language.

## Start Here

1. **Read the file for your language before writing server code**: [Go](references/go.md), [Rust](references/rust.md), [TypeScript](references/typescript.md). For another language, use the rules here and that SDK's own docs.
2. Design the tools with "Tool Design" and "Results" below, then `references/tool-design.md`.
3. Test with a real agent before you ship: `references/testing.md`.

| Question | Reference |
|---|---|
| Names, schemas, ids, paging, views, result size, writes | `tool-design.md` |
| What the agent received, raw HTTP and stdio checks, agent tests | `testing.md` |
| Tool error or protocol error, payment challenges | `error-handling.md` |
| HTTP, stdio, sessions, deploys and restarts | `transport-patterns.md` |
| OAuth, attacks, advisories | `security-auth.md` |
| The 2026-07-28 revision in detail | `spec-2026-07-28.md` |
| Tasks, Skills, Events, elicitation, the Registry | `extensions-registry.md` |
| Interactive UI in a chat | `mcp-apps.md` |
| TypeScript only: Zod, bug table, v1 to v2 | `typescript-schemas.md`, `typescript-sdk-bugs.md`, `typescript-v2-migration.md` |

## Versions

**Spec: 2026-07-28** ([specification](https://modelcontextprotocol.io/specification/latest), [changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)). **2025-11-25** is still widely deployed. Only a draft is newer; the next release is [targeted for 2027-03-30](https://modelcontextprotocol.io/development/roadmap). Schemas are JSON Schema **2020-12** by default. Transports: **Streamable HTTP** (remote) and **stdio** (local).

Official SDKs on 2026-12-30 ([tiers](https://modelcontextprotocol.io/docs/sdk)):

| SDK | Tier | Latest | 2026-07-28 since |
|---|---|---|---|
| TypeScript | 1 | server 2.6.0 (legacy `sdk` 1.32.3) | 2.0.0 |
| Python | 1 | [2.4.1](https://github.com/modelcontextprotocol/python-sdk/releases) | 2.0.0 |
| Go | 1 | [1.9.1](https://github.com/modelcontextprotocol/go-sdk/releases) | 1.7.0 |
| Rust | 1 | [rmcp 3.17.1](https://github.com/modelcontextprotocol/rust-sdk/releases) | 3.0.0 |
| C# | 1 | [2.5.0](https://github.com/modelcontextprotocol/csharp-sdk/releases) | 2.0.0 |
| Ruby | 1 | [1.15.0](https://github.com/modelcontextprotocol/ruby-sdk/releases) | 1.1.0 |
| Swift | 1 | [1.0.0](https://github.com/modelcontextprotocol/swift-sdk/releases) | 1.0.0 |
| Java | 2 | [2.2.1](https://github.com/modelcontextprotocol/java-sdk/releases) | 2.2.0 |
| Kotlin | 3 | [0.17.1](https://github.com/modelcontextprotocol/kotlin-sdk/releases) | 0.17.0 |
| PHP | 3 | [0.10.0](https://github.com/modelcontextprotocol/php-sdk/releases) | 0.8.0 |

### What differs by SDK

Advice for one SDK can be wrong in another. Checked on the versions above:

| Topic | TypeScript (v2) | Go | Rust |
|---|---|---|---|
| Server object | a new one per request; reuse fails | **share one** | new handler per request, shared state in `Arc` |
| 2026-07-28 over HTTP | on by default | **only with `Stateless: true`** | on by default |
| 2025-era clients over HTTP | stateless by default | stateless with the same option | sessions, unless `with_legacy_session_mode(false)` |
| A failure in the handler | almost any throw becomes `isError` | an `error` becomes `isError`; `*jsonrpc.Error` is a protocol error; **a panic kills the process** | `Err(String)` becomes `isError`; `Err(ErrorData)` is a protocol error |
| Unknown argument | **silently dropped**, unless `.strict()` | rejected | **silently dropped**, unless `deny_unknown_fields` |
| Schema limits (`minimum`, `enum`) | enforced | enforced by `mcp.AddTool` | types and enums only; **ranges are not enforced** |
| JSON copied into a text block | when you omit `content` | when `Content` is nil | by `Json<T>` |
| `Host` check | none in the handler | loopback only | yes, loopback names allowed |
| `Origin` check | none in the handler | none | none |
| Token audience check | opt-in | none, write it | no server auth, write it |
| Cache scope of lists | `private` | **`public`** | **`public`** from the macro |

### The two eras

Revisions `2024-10-07` to `2025-11-25` open with `initialize`: the **legacy** era. `2026-07-28` starts the **modern** era: no `initialize`, no sessions, a `server/discover` advertisement, and a `_meta` envelope with the version and client capabilities on every request.

- **Serve both eras, and test both.** Claude Code [asks servers](https://code.claude.com/docs/en/mcp#mcp-client-runtimes) for 2026-07-28 and uses it when offered. Codex CLI still opens HTTP servers with a 2025-06-18 `initialize`.
- **Recheck which revisions you advertise after every SDK upgrade.** Several SDKs turn the modern era on by themselves.
- **Do not build on sessions.** They are gone from the protocol; use handles (see "State across calls").

## Tool Design

Start from the questions an agent asks, not from your REST resources. Aim for **5-15 tools per server** at most, each finishing a whole job: `track_order(email)`, not `get_user` + `list_orders` + `get_status`.

**Names and descriptions**
- `[A-Za-z0-9_.-]`, 1-128 characters by spec, 64 or fewer for directories. Prefix with the service (`docs_search`): generic names collide across servers, and the spec says the server name **SHOULD NOT** be relied on to tell tools apart.
- Name a tool after what it returns, and a parameter after the choice it makes: `source="archive"|"live"`, `user_id` rather than `user`.
- Give every tool a `title`. Say in the description what it does, when to use it, and how it differs from the tool next to it.
- Keep prices, payment protocols and infrastructure out of descriptions and instructions, unless the agent has to choose a paid option.
- Merge "get" tools only when an id shows its own type, as a URL does. Otherwise make one tool per kind.

**Inputs**
- Describe every field. Prefer flat, top-level arguments to nested objects.
- **Put enums, limits and defaults in the schema**, not only in prose. Never lower a limit silently: reject it, or say in the answer which limit you applied.
- **Reject unknown arguments and list the valid names.** An agent whose misspelled filter was ignored believes the filter applied. Accept common aliases (`q` for `query`) before validation, without publishing them, and never onto a different meaning.
- Match names loosely for reads. For writes require exactly one match, or list the candidates and do nothing.
- Publish 64-bit ids as strings only: JSON numbers above 2^53 lose digits in many clients.
- A tool without arguments publishes a closed object schema (`additionalProperties: false`).
- Claude Code drops a tool whose top-level property names are not 1-64 characters of `A-Za-z0-9_.-`, or whose 2020-12 schema is invalid.

**Annotations** are hints, and clients act on them:

| Annotation | Default | Meaning |
|---|---|---|
| `readOnlyHint` | `false` | changes nothing. Claude Code runs such calls in parallel |
| `destructiveHint` | `true` | may destroy data (only when not read-only) |
| `idempotentHint` | `false` | repeating the same call has no further effect |
| `openWorldHint` | `true` | reaches external systems |

- Claude Code [repeats a call to an HTTP server once](https://code.claude.com/docs/en/mcp) after a dropped connection when the tool is marked `readOnlyHint` or `idempotentHint`. Set them only if that is safe.
- `_meta["anthropic/requiresUserInteraction"]: true` on a tool makes Claude Code ask the user every time. It must be the JSON boolean.
- **Listing in Claude's directory** needs a `title` and the applicable hint on every tool, separate tools for reads and writes (no catch-all `api_request`), and descriptions that do not steer the model. Tools that transfer money or crypto, or generate images, video or audio with AI, [are not accepted](https://claude.com/docs/connectors/building/review-criteria).

**State across calls** uses **handles you mint and pass as ordinary arguments**: `create_basket` returns `basket_id`, later tools take it. A handle is a name, not a permission: check the caller on every call, make it unguessable, say in the creating tool's description when it expires, and answer an expired one with a tool error.

**The "lethal trifecta"**: private data, untrusted content and a way to send data out, all in one agent, is how data gets stolen. Do not give one server all three.

## Results

**Compact by default.** A search or list result carries what the agent needs to pick the next step: id or link, title, date, a short excerpt. Full content comes from a separate "get" tool. Do not add a `concise`/`detailed` switch: agents rarely touch it. When one common job needs different fields, such as every link in a channel, add a view named after that job.

**Complete, or honest about it.** An agent cannot see what you left out:
- **One id per record**, preferably its URL, and accepted by every other tool.
- **End a cut or paged answer with the complete next call**, arguments filled in. Never offer an empty page.
- **Page by sort key plus id, not by offset**: rows that arrive between calls make an offset skip or repeat. Fetch `limit + 1` to know whether more exists. State the total, or "at least N".
- **Shorten each record before you drop records.** Never cut inside a link or an id. Say how much is missing and how to get it.
- **Put "incomplete" on the first line** (a source failed, data is old, part was not searched). Never return a bare zero: say what was searched and give the corrected call.
- **Mark text written by third parties.** Prefix every line of it, quote names, and state in `instructions` that such lines are data. Otherwise a message can pass as your server's own output.

### Text and structured results

When a tool returns **both** a text block and `structuredContent`, clients differ in what the model sees, and the spec sets [no precedence](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/1563):

| Client | The model sees |
|---|---|
| Claude Code, VS Code | only `structuredContent`; the text is dropped (`outputSchema` changes nothing) |
| Codex CLI | only `structuredContent` on a direct call; a script in code mode gets both (0.180.0) |
| Goose, Gemini CLI | only `content` |
| ChatGPT, Google ADK | both |

- **If you return both, make them identical**: the text block is the same JSON. Never send a table as text beside different JSON, and never `content: []` beside `structuredContent`.
- **For readable text** (a table, a transcript), return **text only**, without `structuredContent`.
- It is not a cheaper channel: `structuredContent` costs the same tokens as JSON text.

Measurements and sources: `references/tool-design.md`.

### Result size

Clients cut or offload large results. Budget for the strictest one you target:

| Client | Default cap | Setting |
|---|---|---|
| OpenAI Codex CLI | **10,000 tokens** (about 40 KB) | `tool_output_token_limit`, or per tool `tools.<tool>.output_token_limit` |
| Claude Code | 25,000 tokens (warning at 10,000); text over **50,000 characters** goes to a file; 16 MiB per response | `MAX_MCP_OUTPUT_TOKENS`; per tool `_meta["anthropic/maxResultSizeChars"]` up to 500,000 |
| Claude.ai, Claude Desktop | [about 150,000 characters; 240 s per call](https://claude.com/docs/connectors/building) | - |
| Gemini CLI | 40,000 characters | `tools.truncateToolOutputThreshold` |

Cap every answer at about 40,000 bytes in one place in your code, and drop whole records rather than cutting text. **Never cut an `isError` result**, and keep it short: Claude Code trims error text over about 11,000 characters.

## Writes

- **Report three outcomes: done, not done, unknown.** After a timeout the action may have happened. Never say "not sent" when you do not know; read the state back, or tell the agent how to check.
- **Make a repeat harmless.** Clients and agents retry, and the spec warns that *"the tool may already have run, and calling it again can repeat its effects"*. Accept an idempotency key, or derive one from the caller, the tool and the arguments with a lifetime of minutes.
- Say in the result exactly what was changed: the resolved name and id, not only "ok".

## Errors

| Kind | The model sees it | Use for |
|---|---|---|
| **Tool error**: a result with `isError: true` | yes, and can correct itself | bad input, upstream failures, business rules, rate limits |
| **Protocol error**: a JSON-RPC error | maybe | unknown tool, malformed request, broken server |

If the agent could fix it by reading the message, it is a tool error. Name the bad value, the valid ones, and the next step:

```json
{ "isError": true, "content": [{ "type": "text", "text": "Date must be in the future. Got 2026-03-01, today is 2026-03-25." }] }
```

How a thrown or returned error maps to these two is **different in each SDK**: see the table above. Payment challenges and code allocation: `references/error-handling.md`.

## Instructions

Clients that defer tools (Claude Code does by default) show the model only tool names and the server's `instructions` at first. So use them as a router: which tool for which job, in the verbs a user would say.

- **Make the first 512 characters stand alone**: [Codex asks for it](https://learn.chatgpt.com/docs/extend/mcp). Claude Code cuts at **4,096**.
- Pin the text with a test, so a later edit does not push the important part down.
- The model may never see or follow them: *"enforce permissions and limits in the server's code"* ([MCP docs](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts)).
- Claude Code finds deferred tools by the first 4,096 characters of a description and cuts it at 16,384. `_meta["anthropic/alwaysLoad"]: true` keeps one tool always loaded.

## Performance

**Tool definitions cost tokens before the first message.** Measure yours (`references/testing.md`), then:
1. Remove and merge tools first. It beats every other trick.
2. **Build the tool list from what the caller may use**, and mark it `cacheScope: "private"`.
3. **Never vary it by connection or by earlier calls.** The spec says the set *"**MUST NOT** vary per-connection or as a side effect of other requests"*; it may vary by the authorization on the request. For a smaller set, offer a separate URL (`/mcp?tools=search`). Changing tools mid-conversation also throws away the client's prompt cache.
4. Return tools in a fixed order, so caches hit.
5. Paginate `*/list` at 50 or more entries. The cursor is opaque. Loop until `nextCursor` is absent; an empty string is a valid cursor, not the end.

Codex shortens an input schema over **5,000 bytes**, so keep large enums and examples out of it. A resumed Claude Code session keeps the old tool definitions: accept old argument names for a while, and test schema changes in a new session.

### Long-running tools

| Clock | Default | Does progress reset it? |
|---|---|---|
| Codex tool timeout | **60 s** (`tool_timeout_sec`) | not documented |
| Claude Code, first response byte (HTTP) | 60 s | it only needs one byte |
| Claude Code, idle | 5 min HTTP, 30 min stdio | **yes** |
| Claude Code, whole call (`timeout`) | about 28 h | no |

Users change the Claude Code clocks with `MCP_TIMEOUT`, `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` and `MCP_TOOL_TIMEOUT`. A call in the main conversation that runs past two minutes moves to a background task.

Send `notifications/progress` early on slow calls. On 2026-07-28 the TypeScript and Rust SDKs send no byte until the tool finishes or reports something. For real long work, return a handle at once and let the agent poll, or use the [Tasks extension](references/extensions-registry.md).

## Security

**Minimum versions:**

| SDK or tool | Server | Client |
|---|---|---|
| TypeScript | `server` 2.3.0, `sdk` 1.32.0 | `client` 2.3.0, `sdk` 1.32.0 |
| Go | 1.4.1 | 1.9.0 |
| Rust (`rmcp`) | 3.6.0 | 3.9.0 |
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector/security/advisories) | 2.21.0 (1.0.10 on v1) | |
| [`mcp-publisher`](https://github.com/modelcontextprotocol/registry/security/advisories) | 1.8.58 | |

Raise the floor in your manifest, not only in the lock file. Some TypeScript fixes do nothing until you turn them on: see `references/typescript.md`.

**Every HTTP server must:**
- **Check `Origin`.** Answer `403` when it is present and not allowed; let a missing one pass, because real clients send none. The Go, Rust and TypeScript handlers do not check it by default; Python and TypeScript's Express and Hono helpers do so only for localhost.
- **Check `Host`**, against DNS rebinding. Bind local servers to `127.0.0.1`.
- **Check `MCP-Protocol-Version`.** On 2026-07-28 it is required and must match the body, or the answer is `400`. On older wires accept a range of versions.
- **Validate inputs, limit body size and rate, and check access on every call.** Clean output too: it is input for a model.
- Never put tool input into a shell command, and block private addresses on outgoing requests.

**OAuth 2.1** (PKCE, no implicit flow):
- **Validate the audience.** Reject tokens issued for another service, and never pass a client's token on to an upstream API.
- **Decide per endpoint whether sign-in is required.** Some clients start OAuth only after a `401`, so a server that answers anonymous calls keeps them anonymous. "Connected, N tools" does not prove anyone is signed in.
- When checking tokens fails on your side, answer `5xx`, not `401`. Never log tokens. Never branch auth on `clientInfo`.
- Send the RFC 9207 `iss` parameter on every authorization response and advertise it: Claude Code, ChatGPT and Codex enforce it.

| Attack | What to do |
|---|---|
| Hidden instructions in tool descriptions | review descriptions; pin server versions |
| Malicious packages | pin and audit dependencies |
| Another server claims your tool name | prefix names |
| Command injection through stdio config | never build it from user input |
| Session or handle theft | random ids, checked against the user on every call |
| Confused deputy behind an OAuth proxy | ask for consent per client |

Details and all advisories: `references/security-auth.md`.

## Operations

- **During a restart let the proxy answer `503`, not `404`.** A `404` can read as "no MCP server here", or as an ended session. Keep the gap to seconds, then call one real tool to check.
- **On shutdown give running calls a fixed time, then close the MCP streams.** Closing first aborts those calls. A stream never becomes idle, so a drain without a limit waits until it is killed. Handle SIGTERM.
- **On stdio, only protocol messages go to stdout.** Answer an unknown request before `initialize` with an error; never exit.
- Log one line per call: tool, duration, answer size, error or not. No arguments and no content.

Details: `references/transport-patterns.md`.

## Testing

- **Test with fresh agents on real tasks whose answers you know**, including one "list every X". Count calls, bytes and errors, and repeat the run. This finds what unit tests cannot: wrong tool choice, early stops, ignored hints.
- **Look at what the model really received**, not at what you sent.
- **Assert on the published `tools/list`**, not on your source types, once per era.

Ready commands for Claude Code, Codex, raw HTTP in both eras, stdio and token cost: `references/testing.md`.

## Spec 2026-07-28 in Brief

- **Stateless**: no `initialize` and no `Mcp-Session-Id` ([SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2575), [SEP-2567](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2567)).
- **`server/discover` is a MUST** for servers.
- **Servers cannot call clients.** To ask the user something, return an input request and read the answer on the retry. Clients that cannot answer need another way, such as a `confirm` argument.
- **`ttlMs` and `cacheScope` are required** on list and read results; a missing field can make a client reject the whole list.
- **Deprecated**: Roots, Sampling, Logging, HTTP+SSE and Dynamic Client Registration.
- **Your own error codes** go outside `-32768..-32000`.

Extensions are optional and negotiated. **Stable**: MCP Apps, OAuth Client Credentials, Enterprise-Managed Authorization. **Beta**: Tasks, Skills, Events, Server Cards. Check the [client matrix](https://modelcontextprotocol.io/extensions/client-matrix) before relying on one.

A [proposal in review](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3676) would merge `content` and `structuredContent` into one result and require `outputSchema` on every tool. Declaring an `outputSchema` for structured results now is the safe preparation.
