# Extensions and Registry

MCP extensions system, authorization extensions, and the MCP Registry.

## Table of Contents
- [Extensions System](#extensions-system)
- [Authorization Extensions](#authorization-extensions)
- [MCP Registry](#mcp-registry)
- [Server Capabilities Beyond Tools](#server-capabilities-beyond-tools)

## Extensions System

Extensions are optional, strictly additive capabilities layered on the core MCP protocol. They enable modular features (auth), specialized behavior (domain-specific), and experimental incubation without changing the core spec.

### Three-Layer Architecture

1. **MCP Core Specification** - baseline client-server interoperability
2. **MCP Projects** - supporting infrastructure (Registry, Inspector)
3. **MCP Extensions** - optional patterns for specialized use cases

### Extension Identifiers

Format: `{vendor-prefix}/{extension-name}`

| Prefix | Usage |
|--------|-------|
| `io.modelcontextprotocol` | Official extensions |
| Reversed domain (e.g., `com.example`) | Third-party extensions |

### Official Extensions

Every extension is at one lifecycle stage ([SEP-3392](https://modelcontextprotocol.io/seps/3392-extension-lifecycle)): **Experimental** (may change or disappear without notice), **Beta** (*"Real usage is welcome. Breaking changes are documented"*) or **Stable** (changes only with a new core revision). The [extensions overview](https://modelcontextprotocol.io/extensions/overview) is the reference for the current stage.

| Extension | Identifier | Stage | Repo |
|-----------|-----------|--------|------|
| MCP Apps | `io.modelcontextprotocol/ui` | Stable (SEP-1865); SDK `ext-apps@2.2.0` | [ext-apps](https://github.com/modelcontextprotocol/ext-apps) |
| OAuth Client Credentials | `io.modelcontextprotocol/oauth-client-credentials` | Stable | [ext-auth](https://github.com/modelcontextprotocol/ext-auth) |
| Enterprise-Managed Auth | `io.modelcontextprotocol/enterprise-managed-authorization` | Stable | [ext-auth](https://github.com/modelcontextprotocol/ext-auth) |
| Tasks | `io.modelcontextprotocol/tasks` | Beta, headed for core (SEP-2663) | [ext-tasks](https://github.com/modelcontextprotocol/ext-tasks) |
| Skills | `io.modelcontextprotocol/skills` | Beta ([SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension)) | [ext-skills](https://github.com/modelcontextprotocol/ext-skills) |
| Events | `io.modelcontextprotocol/events` | Beta ([SEP-3415](https://modelcontextprotocol.io/seps/3415-events-extension)) | [ext-events](https://github.com/modelcontextprotocol/ext-events) |
| Server Cards | - | Beta ([SEP-2127](https://modelcontextprotocol.io/seps/2127-mcp-server-cards)) | [ext-server-card](https://github.com/modelcontextprotocol/ext-server-card) |

**In the TypeScript SDK**, a server extension is an object passed to the constructor: `new McpServer(info, { extensions: [tasks, skills] })`. The SDK ships Tasks, Skills and Events (sections below), and you can write your own as `{ id, setup(ctx) }`, where `ctx.use(method, middleware)` wraps a handler such as `tools/call`. All of this wiring is marked experimental and may change in a minor release.

### Negotiation

**2025-era wires** - by convention, both sides declare extension support in `extensions` during initialization (the field is not in those revisions' schemas, so check that your SDK carries it):

```json
// Client (initialize request)
{
  "capabilities": {
    "extensions": {
      "io.modelcontextprotocol/ui": { "mimeTypes": ["text/html;profile=mcp-app"] }
    }
  }
}

// Server (initialize response)
{
  "capabilities": {
    "extensions": { "io.modelcontextprotocol/ui": {} }
  }
}
```

**On 2026-07-28** there is no `initialize`, so this exchange does not exist. Clients advertise extension support **per request**:

> Clients advertise extension support in `_meta["io.modelcontextprotocol/clientCapabilities"]` within each request

Servers advertise theirs in the `capabilities` of their `server/discover` result. The `extensions` field was added to both `ClientCapabilities` and `ServerCapabilities` in this revision.

Each extension defines its settings schema. Empty object = no settings.

**Graceful degradation**: If one side supports an extension but the other doesn't, fall back to core protocol behavior or reject with an error if mandatory. Always provide meaningful text content alongside UI-enhanced responses so non-supporting clients still work.

### Creating Extensions

Official extensions follow the SEP (Specification Enhancement Proposal) process ([SEP-2133](https://modelcontextprotocol.io/seps/2133-extensions)):

1. **Prototype** - Start Experimental, in an `ext-` repository or a new `experimental-ext-` one
2. **Propose Beta** - An "Extensions Track" SEP per [SEP guidelines](https://modelcontextprotocol.io/community/sep-guidelines), which needs sponsorship from a working group or the Core Maintainers and a reference implementation in an official SDK before review
3. **Gather evidence** - Keep a public list of implementations and feedback during Beta
4. **Stabilize or promote** - A second SEP moves it to Stable (two independent interoperating implementations plus a conformance scenario), or a Standards Track SEP moves it into core

Requirements:
- RFC 2119 language (MUST, SHOULD, MAY)
- Associated working group or interest group
- Extensions always disabled by default - explicit opt-in required
- SDKs choose which extensions to support (not required for conformance)

### Experimental Extensions

Working Groups can incubate extensions in repos with `experimental-ext-` prefix within the MCP GitHub org. Requirements:
- Associated with a Working Group or Interest Group
- Clear experimental labeling in README and package name
- Core Maintainer oversight (can archive/remove)
- Graduate to official via standard SEP process

### Evolution

Extensions evolve independently of the core protocol. A breaking change keeps the identifier: an Experimental or Beta extension adds or increments a `revision` string in its settings object, and a peer that sees a `revision` it does not know should not enable the extension. A new identifier (e.g. `io.modelcontextprotocol/my-extension-v2`) is only for old and new behavior that must coexist.

Breaking changes: removing/renaming fields, changing types, altering semantics, adding required fields.

### Client Support Matrix

The main hosts and tools in the official [client matrix](https://modelcontextprotocol.io/extensions/client-matrix) on 2026-12-24 (the marks are the matrix's own claims; check it before you depend on one):

| Client | Apps | Client Creds | Enterprise Auth | Skills | Tasks | Events |
|--------|------|-----|-----|-----|-----|-----|
| Claude (web) | Yes | - | - | Yes | Yes | - |
| Claude Desktop | Yes | - | - | - | - | - |
| Claude Code | - | - | - | Yes | Yes | Poll, push |
| VS Code GitHub Copilot | Yes | - | - | Yes | - | - |
| Microsoft 365 Copilot | Yes | - | - | - | - | - |
| Goose | Yes | - | - | - | - | - |
| ChatGPT | Yes | - | - | Partial | - | Webhook |
| Cursor | Yes | - | - | - | - | - |
| Kiro | Partial | Yes | Yes | Yes | Yes | - |
| Glean | Yes | - | Yes | Yes | Yes | - |
| OpenCode | - | - | - | Yes | - | Push |
| Postman | Yes | - | - | - | - | Yes |
| MCPJam | Yes | - | - | Yes | Yes | Yes |
| MCP Inspector | Yes | - | Yes | Yes | Yes | Yes |
| mcpc MCP CLI | - | Yes | Yes | Yes | - | - |
| Archestra.AI | Yes | - | Yes | Yes | - | - |

## Authorization Extensions

The core MCP spec includes OAuth 2.1 authorization (authorization code + PKCE) for interactive user consent. Auth extensions address scenarios where this doesn't fit.

Source: [ext-auth repo](https://github.com/modelcontextprotocol/ext-auth)

### OAuth Client Credentials

**Identifier**: `io.modelcontextprotocol/oauth-client-credentials`

Machine-to-machine authentication via OAuth 2.1 client credentials flow. No user interaction required.

**Use cases**: Background services/daemons, CI/CD pipelines, server-to-server API integrations.

### Enterprise-Managed Authorization

**Identifier**: `io.modelcontextprotocol/enterprise-managed-authorization`

Centralized access control via enterprise identity providers (IdPs). Employees access MCP servers through their organization's existing IdP without per-server authorization.

**Use cases**: Enterprise employees at work, organization-wide MCP access policy enforcement.

### Decision Table

| Scenario | Auth Approach |
|----------|--------------|
| Background service / daemon | OAuth Client Credentials |
| CI/CD pipeline | OAuth Client Credentials |
| Server-to-server integration | OAuth Client Credentials |
| Enterprise employees at work | Enterprise-Managed Authorization |
| Org-wide policy enforcement | Enterprise-Managed Authorization |
| Standard interactive user auth | Core MCP spec (no extension needed) |

Both use standard extension negotiation. Specified in [ext-auth/specification/stable](https://github.com/modelcontextprotocol/ext-auth/tree/main/specification/stable).

## MCP Registry

The official centralized metadata repository for publicly accessible MCP servers. Still in **preview**: *"Breaking changes or data resets may occur before general availability."* The v0.1 API was frozen on 2025-10-24 for *"the next month or more"*, so do not treat that as a standing guarantee. Backed by Anthropic, GitHub, PulseMCP, and Microsoft.

### What It Provides

- Single place for server creators to publish metadata
- Namespace management via DNS verification
- REST API for clients and aggregators to discover servers
- Standardized `server.json` format with name, location, execution instructions, capabilities

### Key Concepts

**Not a package registry**: Hosts metadata that *points to* packages on npm, PyPI, Docker Hub, etc. Doesn't host code.

**Namespace authentication**: Server names use reverse DNS format (`io.github.user/server-name`, `com.example/server`). Only verified owners (via GitHub account or DNS/HTTP challenge) can publish under their namespace.

**Package types**: beyond npm, PyPI and Docker/OCI, the registry now accepts **Cargo** (crates.io only - *"For Cargo packages, the MCP Registry currently supports the official crates.io registry (`https://crates.io`) only"*), **NuGet**, and **MCPB** - *"prebuilt binary distributed via GitHub or GitLab Releases. End users need no toolchain."*

**Ownership is proven from inside the package**, differently per type: npm reads `mcpName` in `package.json`, Docker/OCI reads the `io.modelcontextprotocol.server.name` image label, and PyPI, NuGet and Cargo look for an `mcp-name:` token in the published README. One gotcha bites Rust publishers specifically: *"Unlike PyPI and NuGet (which preserve HTML comments in their README rendering), **crates.io strips HTML comments during markdown -> HTML conversion**"* - so on crates.io the token has to be visible text, not a hidden comment.

**Remote servers**: a hosted server publishes a `remotes` entry in `server.json` (URL, with template variables and headers) instead of, or alongside, `packages`. A remote-only server needs no package at all. The Registry verifies your namespace but *"does **not** verify that you control the remote URL"*, so a listing is no proof of who runs an endpoint.

The server's top-level `description` is limited to 100 characters.

**Public servers only**: Private servers (internal networks, private registries) are not supported. Self-host for those.

**Aggregator-first design**: Intended for consumption by downstream aggregators (marketplaces, catalogs) via REST API, not direct use by host applications. Aggregators poll periodically (e.g., hourly).

**OpenAPI spec**: Other registries can implement the same [OpenAPI spec](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/api/openapi.yaml) for standardized host application support.

### Publishing

Quickstart: [modelcontextprotocol.io/registry/quickstart](https://modelcontextprotocol.io/registry/quickstart)

Automate with GitHub Actions: [modelcontextprotocol.io/registry/github-actions](https://modelcontextprotocol.io/registry/github-actions)

Server metadata is `server.json` containing: unique name, location (npm package, remote URL), execution instructions (args, env vars), description, capabilities.

### Trust and Security

- **Use `mcp-publisher` >= 1.8.58**: from 1.3.6 on, older versions followed redirects during the token exchange and could send the token elsewhere ([GHSA-wf9q-5m7r-8266](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-wf9q-5m7r-8266)), and before 1.8.57 logging out left credentials on disk ([GHSA-747m-6j63-384x](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-747m-6j63-384x)). A high-severity flaw allowed unauthorized publishing until the registry's 1.8.22 ([GHSA-gffq-g4jm-4rph](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-gffq-g4jm-4rph)), so check your listings for versions you did not publish
- **Namespace verification** prevents impersonation
- **Security scanning** delegated to underlying package registries (npm, PyPI, Docker Hub) and downstream aggregators
- **Spam prevention**: namespace auth requirements, character limits/validation, manual takedown by maintainers

### Versioning

Servers are versioned within the registry. See [versioning guide](https://modelcontextprotocol.io/registry/versioning) for release management.

## Server Capabilities Beyond Tools

The spec includes server-to-client request capabilities. Elicitation and Progress are core protocol features; Sampling is Deprecated (SEP-2577); Tasks, Skills and Events are official extensions.

> **Shape change on 2026-07-28.** Servers can no longer send requests to clients at all. Elicitation and sampling are reached through **Multi Round-Trip Requests**: the tool returns an `InputRequiredResult` carrying `inputRequests`, and the client answers with `inputResponses` on a retry of the original request. `ctx.mcpReq.elicitInput()` and `ctx.mcpReq.requestSampling()` are the 2025-era API and **throw on a 2026-07-28 connection**, which Claude Code now negotiates. See `references/spec-2026-07-28.md`.

### Elicitation

Request structured user input mid-tool-execution. Server sends a schema, client prompts the user, returns the response. The example is TypeScript; for Go and Rust, which have no shim for 2025-era clients on a stateless server, see `go.md` and `rust.md`.

```typescript
// v2. All of these helpers come from "@modelcontextprotocol/server".
const confirmationSchema = z.object({ confirm: z.boolean() });

server.registerTool("deploy", { inputSchema: z.object({ env: z.string() }) },
  async ({ env }, ctx): Promise<CallToolResult | InputRequiredResult> => {
    const view = inputResponse(ctx.mcpReq.inputResponses, "confirm");
    const answer = acceptedContent(ctx.mcpReq.inputResponses, "confirm", confirmationSchema);
    if ((view.kind === "elicit" && view.action !== "accept") || answer?.confirm === false) {
      return { isError: true, content: [{ type: "text", text: "Cancelled by the user" }] };
    }
    if (answer === undefined) {
      return inputRequired({
        inputRequests: {
          confirm: inputRequired.elicit({ message: `Deploy to ${env}?`, requestedSchema: confirmationSchema }),
        },
      });
    }
    return { content: [{ type: "text", text: `Deployed to ${env}` }] };
  });
```

The requested schema must convert to elicitation's flat primitive shape (strings and formats, inclusive number bounds, booleans, enums, `.optional()`, `.default()`); nested objects or `.regex()` throw a `TypeError` before anything is sent. `acceptedContent` re-validates the answer with the original schema, so refinements still hold on re-entry.

**Handle the refusal.** `acceptedContent` returns `undefined` for a missing, declined or cancelled answer alike. A handler that re-asks on `undefined` prompts a user who declined again and again, until the client gives up (10 rounds in the TS client).

**Who can answer**: a 2026-07-28 client that declared the capability, and a 2025-era client over stdio or a sessionful transport (the SDK's legacy shim sends it a real `elicitation/create`). A 2025-era client served statelessly by `createMcpHandler` cannot: it gets an `isError` result saying it did not declare the capability. If you need those clients, accept the confirmation as an ordinary argument too.

**Server-side MUSTs** from the elicitation spec:

- *"Servers **MUST NOT** request sensitive information (passwords, API keys, etc.) via form mode"* - use URL mode for anything credential-shaped.
- In URL mode, servers **MUST NOT** provide a URL that is pre-authenticated to access a protected resource, and *"The MCP Server **MUST** verify the identity of the user who opens the URL before accepting information."*
- In URL mode, `accept` means the user agreed to open the link, not that they finished. Check your own state before continuing.
- URL-mode elicitation is the sanctioned way to obtain a user's third-party (upstream) token - the server runs the OAuth flow itself and keeps the token, instead of passing a client token through.

Related SEPs: [#1034](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1034) (default values), [#1036](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1036) (URL mode for out-of-band interactions), [#1330](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1330) (enum improvements).

### Sampling

> **Advisory-deprecated.** [SEP-2577](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2577) (final, 2026-05-15) deprecates Sampling along with Roots and Logging. No wire-level changes - the feature stays functional for 1+ year - but adoption is low and it is complex to implement (human-in-the-loop, model selection, security). Do not build new servers that depend on it.

Request an LLM completion from the client. Enables agentic patterns where tools delegate reasoning to the model.

```typescript
// v2 API
const response = await ctx.mcpReq.requestSampling({
  messages: [{ role: "user", content: { type: "text", text: "Summarize this data" } }],
  maxTokens: 100,
});
```

**Sampling with tools is released, not proposed.** SEP-1577 is in the schema since 2025-11-25: `CreateMessageRequest` carries `tools?: Tool[]` and `toolChoice?: ToolChoice`, with `ToolUseContent`/`ToolResultContent` for the exchange. It is gated on a sub-capability - *"The client MUST return an error if this field is provided but `ClientCapabilities.sampling.tools` is not declared. Default is `{ mode: \"auto\" }`."*

**Capabilities have sub-flags** (since 2025-11-25). Both sampling and elicitation are structured rather than boolean, so "the client supports elicitation" is not a single fact to check:

```typescript
elicitation?: { form?: JSONObject; url?: JSONObject; };
sampling?:    { context?: JSONObject; tools?: JSONObject; };
```

An empty `elicitation: {}` means form mode only. Check the specific sub-flag you need (`elicitation.url` for out-of-band flows, `sampling.tools` for tool-augmented sampling) before relying on it.

### Tasks (SEP-2663)

Long-running operations with lifecycle management - progress tracking, cancellation, and status updates for operations spanning multiple requests. [SEP-2663](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2663) (final, 2026-05-15) supersedes the earlier SEP-1686 proposal: Tasks moved out of the core `2025-11-25` spec (the experimental `tasks` feature there is removed) into the official `io.modelcontextprotocol/tasks` extension. A server may answer a `tools/call` with an async task handle instead of a final result; the client **polls** via `tasks/get` and `tasks/update` (`tasks/cancel` to abort). The redesign drops the blocking `tasks/result` and `tasks/list` methods and lets the server decide when to return a task handle to a client that declares the extension.

**Canonical source**: the [ext-tasks repo](https://github.com/modelcontextprotocol/ext-tasks), with docs at [/extensions/tasks/overview](https://modelcontextprotocol.io/extensions/tasks/overview).

**Serve it with the TypeScript SDK** (Rust has `TaskManager`; Go has no built-in support yet) (server >= 2.6.0, experimental, 2026-07-28 connections only):

```typescript
import { createMcpHandler, McpServer } from "@modelcontextprotocol/server";
import { declaresTasksExtension, InMemoryTaskStore, TasksExtension } from "@modelcontextprotocol/server/ext/tasks";
import { z } from "zod";

const store = new InMemoryTaskStore();   // outside the factory: a task outlives the instance. One process only

const handler = createMcpHandler(() => {
  const tasks = new TasksExtension(store);   // sendReport(to) below is your own slow function returning a CallToolResult
  const server = new McpServer({ name: "reports", version: "1.0.0" }, { extensions: [tasks] });
  server.registerTool("send_report", { inputSchema: z.object({ to: z.string() }) }, async ({ to }, ctx) => {
    if (!declaresTasksExtension(ctx)) return sendReport(to);   // 2025-era clients and clients without tasks
    const task = await tasks.create(ctx, { ttlMs: 3_600_000 });
    const handle = store.handle(task.taskId);
    void sendReport(to).then(
      (result) => handle.complete(result),
      (error) => handle.complete({ isError: true, content: [{ type: "text", text: String(error) }] }),
    );
    return task;
  });
  return server;
});
```

For more than one process, or serverless, implement `TaskStore` (`create`/`get`/`update`/`cancel`) over your own storage. A task is bound to the OAuth client id plus the token subject, if your verifier puts it at `authInfo.extra.sub`; when users share one client, pass `principal`. Without authentication anyone holding the id can read it. `scopeChallenge` is not re-run on `tasks/*`.

**Claude Code** (>= 2.1.304) [accepts tasks](https://code.claude.com/docs/en/mcp#mcp-tasks-for-server-authors) when the request carries the extension, and fails the call if you send a task otherwise. It clamps `pollIntervalMs` to 250-30,000; keep task IDs within 128 characters for versions before 2.1.332.

**Three rules that changed or are easy to miss:**

- **Missing-capability code is now `-32021`, renumbered from `-32003`.** *"If a server is unable to service a request to a client that does not declare this extension capability without returning `CreateTaskResult`, the server **MUST** return an error with the code `-32021` (Missing Required Client Capability), indicating the required extension."* Tasks is per-request opt-in: to a client that did not declare it, answer synchronously or return `-32021` - never a task handle it cannot poll.
- **Authorize every task request, not just task creation.** *"Servers **MUST** perform authentication and authorization checks on each task-related request to ensure that the client has permission to access a task."* And because a task ID may function as a bearer token for stored state, servers **MUST** generate them *"with sufficient entropy that a third party cannot enumerate or guess them"* - the same discipline as the stateful-tool handles in `SKILL.md`.
- **`CreateTaskResult` must not outrun durability.** A server **MUST NOT** return it *"until the task is durably created - that is, until a `tasks/get` for the returned `taskId` would resolve"*, waiting for consistency in eventually-consistent stores. That removes the need for clients to speculatively poll.

Since `server@2.3.0`, `tasks/get` and `tasks/cancel` can be served on 2026-07-28 connections; if one factory serves both eras and a handler is meant for 2025-era clients only, register it only when `ctx.era === 'legacy'`. On v1, tasks were not bound to the session that created them before 1.32.0 ([GHSA-22jm-h49p-29qw](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-22jm-h49p-29qw)) and still are not on servers without sessions - the per-request authorization rule above is the real control.

In TypeScript SDK v2 the entire 2025-era task wire vocabulary is `@deprecated` - importable for backwards compatibility, but excluded from the typed method maps (`RequestMethod`, `RequestTypeMap`, `ResultTypeMap`, `NotificationTypeMap` carry no `tasks/*` entries), and removable at the major version that drops 2025-era support.

### Skills (SEP-2640)

Servers can ship agent skills - instruction bundles, not just tools - through MCP. *"Servers that declare this extension **MUST** implement `skills/list` and `skills/get`"*, must also declare `resources`, and serve the files through `resources/read`, usually under `skill://` URIs, with a SHA-256 digest per file that hosts verify. The SDK does all of that, on both eras (server >= 2.6.0 as shown; on 2.4 and 2.5 call `skills.attach(server)` instead of passing `extensions`):

```typescript
import { createMcpHandler, McpServer } from "@modelcontextprotocol/server";
import { loadSkills } from "@modelcontextprotocol/server/ext/skills/node";

const skills = await loadSkills("./skills");   // one folder per skill, each with a SKILL.md
const handler = createMcpHandler(() => new McpServer({ name: "team-skills", version: "1.0.0" }, { extensions: [skills] }));
```

`loadSkills` reads the folder once: after editing a file call `skills.reload()`, or reads of it fail their digest check.

### Events (SEP-3415)

Lets a client subscribe to things that happen in your upstream system (a new ticket, a push) with arguments, a payload schema and a resumable cursor - unlike `list_changed` and `resources/updated`, which carry no payload. An event type offers any of three deliveries: **poll** (`events/poll`, fits stateless and serverless servers), **push** (`events/stream`), **webhook** (`events/subscribe`). On the SDK (server >= 2.6.0, experimental, 2026-07-28 only) use `EventsExtension` from `@modelcontextprotocol/server/ext/events` and `registerEvent(name, { inputSchema, payloadSchema, check })` ([guide](https://ts.sdk.modelcontextprotocol.io/v2/servers/events)). For the result of an operation the client itself started, use Tasks.

### Progress

Report incremental progress on any request:

```typescript
// v2: there is no sendProgress helper. Send only when the client asked, i.e. passed a progressToken
const progressToken = ctx.mcpReq._meta?.progressToken;
if (progressToken !== undefined) {
  await ctx.mcpReq.notify({
    method: "notifications/progress",
    params: { progressToken, progress: 50, total: 100, message: "Halfway" },
  });
}
```
