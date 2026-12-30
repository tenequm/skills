# TypeScript SDK

Setup, transports, errors, security defaults and known bugs of the TypeScript SDK. The rules in `SKILL.md` apply to every language; this file holds what is specific to TypeScript. Zod and output schemas: `typescript-schemas.md`. Bug table: `typescript-sdk-bugs.md`. v1 to v2: `typescript-v2-migration.md`.

## Table of Contents
- [Versions and Imports](#versions-and-imports)
- [Client Era Is Opt-In](#client-era-is-opt-in)
- [Server Example](#server-example)
- [Registration](#registration)
- [Errors: What a Throw Does](#errors-what-a-throw-does)
- [Transports and Deployment](#transports-and-deployment)
- [TypeScript HTTP/2 Gotchas](#typescript-http2-gotchas)
- [Framework Examples](#framework-examples)
- [Security](#security)
- [Known Bugs](#known-bugs)
- [V2 Migration](#v2-migration)

## Versions and Imports

| Line | Current | Notes |
|---|---|---|
| v2 | **2.6.0** (2026-12-17): `/server`, `/client`, `/core`; `/node` 2.1.3, `/express` 2.0.3, `/hono` 2.0.2, `/fastify` 2.0.1 | `createMcpHandler` serves both eras. [Docs](https://ts.sdk.modelcontextprotocol.io/v2/) |
| v1 (legacy) | **1.32.3** (`@modelcontextprotocol/sdk`) | Bug and security fixes until at least 2027-01-27, never a revision past 2025-11-25. [Docs](https://ts.sdk.modelcontextprotocol.io) |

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

## Client Era Is Opt-In

Upgrading the SDK does not move your *client* to 2026-07-28 (Go and Rust do not share this default):

| `versionNegotiation.mode` | Behavior |
|---|---|
| absent / `'legacy'` | The 2025 `initialize` handshake, byte for byte. No probe. **This is the default.** |
| `'auto'` | Probe with `server/discover`; fall back to `initialize` against a 2025-only server |
| `{ pin: '2026-07-28' }` | That revision or nothing - a pin never falls back |

## Server Example

Runs on any web-standard host (Workers, Deno, Bun, Hono). Tested on server 2.6.0 in both eras:

```typescript
import { createMcpHandler, hostHeaderValidationResponse, McpServer, originValidationResponse } from "@modelcontextprotocol/server";
import { z } from "zod";

// Module level: only the server object must be new for each request.
const searchFields = {
  query: z.string().min(3).describe("Words to look for in the documents"),
  sort: z.enum(["relevance", "newest"]).default("relevance").describe("Result order"),
  limit: z.number().int().min(1).max(50).default(10).describe("Maximum results"),
};
const searchInput = z.strictObject(searchFields, {
  error: (issue) => issue.code === "unrecognized_keys"
    ? `Unknown argument: ${issue.keys.join(", ")}. Valid arguments: ${Object.keys(searchFields).join(", ")}`
    : undefined, // keep the default message
});
const searchOutput = z.object({
  results: z.array(z.object({ id: z.string(), title: z.string() })),
  has_more: z.boolean(),
});
const docs = [{ id: "docs://rust", title: "Rust guide" }, { id: "docs://go", title: "Go guide" }];

const handler = createMcpHandler(() => {
  const server = new McpServer({ name: "docs", version: "1.0.0" }, {
    instructions: "Read-only document search. Start with search_docs.", // second argument, or it is dropped
  });
  server.registerTool("search_docs", {
    title: "Search documents",
    description: "Search documents by keyword. Returns ids and titles.",
    inputSchema: searchInput,
    outputSchema: searchOutput,
    annotations: { readOnlyHint: true, openWorldHint: false },
  }, async ({ query, limit }) => {
    const hits = docs.filter((d) => d.title.toLowerCase().includes(query.toLowerCase()));
    const result = { results: hits.slice(0, limit), has_more: hits.length > limit };
    return { structuredContent: result, content: [{ type: "text", text: JSON.stringify(result) }] };
  });
  return server;
});

export default {
  async fetch(request: Request): Promise<Response> {
    // createMcpHandler checks neither header: guard them in front of it.
    const rejected =
      hostHeaderValidationResponse(request, ["mcp.example.com"]) ??
      originValidationResponse(request, ["app.example.com"]);
    return rejected ?? handler.fetch(request);
  },
};
```

**A fresh server per request is required.** `createMcpHandler` takes a **factory** and calls it once per request; since `server@2.3.0` reuse fails, and before that shared instances leaked one client's messages to another. Keep only the server per request: schemas, annotation objects, descriptions, configs and API clients belong at module level. For stdio use `serveStdio(factory)`, which serves both eras; a hand-wired `server.connect(new StdioServerTransport())` serves the 2025 era only.

On v1 the same shape is a new `McpServer` + `WebStandardStreamableHTTPServerTransport({ sessionIdGenerator: undefined, enableJsonResponse: true })` per request, `connect()`, `handleRequest()`, then `close()` both in a `finally` (see "Framework Examples").

| Scenario | Use |
|---|---|
| Remote, v2 | `createMcpHandler(factory)`: both eras, stateless per request |
| Remote, v1 | `WebStandardStreamableHTTPServerTransport` with `sessionIdGenerator: undefined`, `enableJsonResponse: true` |
| Remote with sessions (2025-era only) | the same transport with `sessionIdGenerator: () => randomUUID()` |
| Local | v2 `serveStdio(factory)`; v1 `StdioServerTransport` |
| Old SSE clients | the SSE server transport is gone in v2: move them to Streamable HTTP |

## Registration

Use `registerTool(name, config, handler)` on both lines. v1's positional `server.tool(...)`, `server.resource()` and `server.prompt()` are deprecated, ambiguous, and removed in v2.

- **`instructions` goes in the constructor's second argument.** In the first it is dropped without an error.
- **Registering after `connect()`** needs the capability declared in the constructor (`capabilities: { tools: {} }`), or it throws.
- **A text block beside `structuredContent`**: since server 2.5.0 you may omit `content` and the SDK writes the JSON block. `content: []` opts out.
- **Progress**: `ctx.mcpReq.notify({ method: "notifications/progress", params: { progressToken, progress, total } })`, only if `ctx.mcpReq._meta?.progressToken` is set.
- **Cancellation**: `ctx.mcpReq.signal` (v1: `extra.signal`). On 2026-07-28 a client disconnect fires it.
- **Elicitation**: return `inputRequired({ inputRequests: { k: inputRequired.elicit(...) } })`; `ctx.mcpReq.elicitInput()` and `requestSampling()` throw on 2026-07-28. Over stdio or sessions a legacy shim turns it into a real `elicitation/create`; behind `createMcpHandler`'s stateless serving, 2025-era clients get an `isError` result. Example: `extensions-registry.md`.

A resource, for guides and reference data the agent can open:

```typescript
server.registerResource("search-operators", "docs://search-operators", {
  title: "Search Operators Guide",
  description: "Supported search operators and syntax",
  mimeType: "text/markdown",
}, async () => ({
  contents: [{ uri: "docs://search-operators", text: operatorsMarkdown }],
}));
```

## Errors: What a Throw Does

**What a throw actually does**: inside a tool handler the SDK converts every exception - including a thrown `ProtocolError`/`McpError` - into an `isError: true` result (exceptions, both JSON-RPC errors: `UrlElicitationRequiredError`, and since server 2.6.0 `MissingRequiredClientCapabilityError` on 2026-07-28). The message survives; the error **code and `error.data` are dropped**, so structured data embedded there never reaches the client. Return the `isError` result yourself. The x402/MPP ecosystem standardized on `isError: true` results with `structuredContent` for this reason.

## Transports and Deployment

### Raw transport options (v1, or v2 without `createMcpHandler`)

```typescript
const transport = new WebStandardStreamableHTTPServerTransport({
  sessionIdGenerator: undefined,    // no session tracking
  enableJsonResponse: true,         // always return JSON, never SSE
  enableDnsRebindingProtection: true,          // defaults to FALSE; @deprecated
  allowedOrigins: ["https://app.example.com"], // unset by default; @deprecated
  allowedHosts: ["mcp.example.com"],           // unset by default; @deprecated
});
```

**The last three lines are not boilerplate - but they are on their way out.** `enableDnsRebindingProtection` defaults to `false`, and `allowedOrigins`/`allowedHosts` default to unset - so the two-option constructor everyone copies validates neither `Origin` nor `Host`, no matter what the spec says a server MUST do. The check is also all-or-nothing: with protection off the validator returns early, and with it on but a list empty, that list is skipped. All three options are marked `@deprecated` (*"Use external middleware for DNS rebinding protection instead."*) on both lines; they still work, but new v2 code guards in front of the handler instead:

```typescript
import { hostHeaderValidationResponse, originValidationResponse } from "@modelcontextprotocol/server";

const rejected =
  hostHeaderValidationResponse(request, ["mcp.example.com"]) ??
  originValidationResponse(request, ["app.example.com"]);
if (rejected) return rejected;   // 403 before the MCP handler runs
```

Both helpers take hostnames (port-agnostic); a request without an `Origin` header always passes. `localhostAllowedHostnames()` / `localhostAllowedOrigins()` replace the lists for a localhost-only process.

**Framework factories are not a blanket guarantee.** `createMcpExpressApp`/`createMcpHonoApp` validate Host *and* Origin by default only for loopback binds (`127.0.0.1`, `localhost`, `::1`). Bound to `0.0.0.0` they warn; bound to any other specific host (`192.168.1.10`, `mcp.internal`) they silently skip both checks ([#2843](https://github.com/modelcontextprotocol/typescript-sdk/issues/2843), closed without a code change; still true in express 2.0.3) - pass `allowedHosts` explicitly. `createMcpHandler` itself never validates. On plain `node:http`, put `localhostHostValidation()` and `localhostOriginValidation()` from `@modelcontextprotocol/node` in front. Pass these helpers arrays: since 2.6.0 a comma-joined string is read as one hostname, so every Host check fails with `403`.

### Behavior to know

- **A stateless transport instance is single-use.** Reusing it across requests throws `Stateless transport cannot be reused across requests` - create server + transport per request (the canonical pattern).
- **Only parse the body on POST.** Route GET and DELETE straight to the transport - calling `JSON.parse` (or a body-parsing middleware) on a bodyless GET/DELETE throws and 500s the request before the transport sees it.
- **SSE keep-alive is now built in.** Both lines write `: keepalive` comment frames to open SSE streams so idle connections survive intermediaries and idle timeouts, configurable via `keepAliveMs` (default `15000`; `0` disables). Shipped in v1.30.0 ([PR #2538](https://github.com/modelcontextprotocol/typescript-sdk/pull/2538), with per-stream timer lifecycle fixed in [PR #2547](https://github.com/modelcontextprotocol/typescript-sdk/pull/2547)) and in v2 via `createMcpHandler` ([PR #2541](https://github.com/modelcontextprotocol/typescript-sdk/pull/2541)). Don't hand-roll keep-alive on a current SDK.
- **Non-JSON POSTs are rejected with 415.** Since v1.30.0 / v2, the Content-Type is parsed as a media type rather than substring-matched, so a sloppy `Content-Type` that used to pass now fails ([PR #2444](https://github.com/modelcontextprotocol/typescript-sdk/pull/2444)). Custom transports composing `classifyInboundRequest`/`PerRequestHTTPServerTransport` must apply `isJsonContentType()` themselves.
- **Reusing a stateless transport surfaces as an opaque empty 500.** The assertion that guards single-use never reaches your error handling through the Node wrapper: *"The Node wrapper (`StreamableHTTPServerTransport` via `@hono/node-server`) converts that assertion into a bare `500` with an empty body - no `onerror`, no rejection"* ([#1994](https://github.com/modelcontextprotocol/typescript-sdk/issues/1994), [#2704](https://github.com/modelcontextprotocol/typescript-sdk/issues/2704)). A bodyless 500 with silent logs is the signature of a transport being reused, not of a handler throwing. Since `server@2.3.0` the web-standard transport throws on reuse too, so this now hits v2 Node users as well.
- **Built-in request limits** (`server@2.1.0`, backported to `sdk@1.30.1`): every SDK-owned body read stops at a `maxRequestBodySize` of **4 MiB** and answers `413 Payload Too Large` before parsing, and JSON-RPC batch arrays are capped at **100 messages**. Lower `maxRequestBodySize` to what your tools need (part of the GHSA-46jr fix in `security-auth.md`). **Behind `createMcpExpressApp` the effective limit is Express's 100 kB**, not 4 MiB: raise it with `jsonLimit`. Its JSON parser also answers `415` to compressed bodies since express 2.0.3. For a finer bound on argument shape, see `maxToolInputElements` under "Security".
- **First byte on 2026-07-28**: `createMcpHandler` (and v1 with `enableJsonResponse: true`) sends nothing until the tool finishes or reports progress, so a silent slow tool can hit a client's first-byte timer. Send progress early or set `responseMode: 'sse'`. Avoid `responseMode: 'json'`: it drops progress. `keepAliveMs` does not help: it starts only once the response is a stream.
- **GET on a raw transport is your job**: answer `405` yourself. `createMcpHandler` does it for GET and DELETE.

## TypeScript HTTP/2 Gotchas

### Content-Length on SSE Responses ([#1619](https://github.com/modelcontextprotocol/typescript-sdk/issues/1619))

Some HTTP adapters (e.g., `@hono/node-server`) buffer small SSE responses and add `Content-Length`. HTTP/2 forbids `Content-Length` on streaming responses, causing `PROTOCOL_ERROR` on stream close.

**Workaround**: Use `enableJsonResponse: true` for stateless servers (avoids SSE entirely). For stateful servers needing SSE, ensure your HTTP adapter doesn't add Content-Length to streaming responses, or add `Transfer-Encoding: chunked` manually.

### Transport Closure Stack Overflow ([#1699](https://github.com/modelcontextprotocol/typescript-sdk/issues/1699))

When 15-25+ transports close simultaneously (e.g., server restart, network partition), recursive promise rejection cascade causes `RangeError: Maximum call stack size exceeded`. Process stays alive but unresponsive.

**Fixed on v2** ([PR #1788](https://github.com/modelcontextprotocol/typescript-sdk/pull/1788)) **and on v1 since 1.30.0** (the same `_closed` re-entrancy guard, [PR #2547](https://github.com/modelcontextprotocol/typescript-sdk/pull/2547)). On older v1, upgrade rather than catching the `RangeError`.

## Framework Examples

### Hono (v1, web-standard transport)

```typescript
import { Hono } from "hono";
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { WebStandardStreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/webStandardStreamableHttp.js";

const app = new Hono();

app.post("/mcp", async (c) => {
  const server = new McpServer({ name: "api", version: "1.0.0" });
  registerTools(server);

  const transport = new WebStandardStreamableHTTPServerTransport({
    sessionIdGenerator: undefined,
    enableJsonResponse: true,
  });

  try {
    await server.connect(transport);
    return await transport.handleRequest(c.req.raw); // without await, finally closes the transport first and every call gets 404
  } finally {
    await transport.close();
    await server.close();
  }
});
app.get("/mcp", (c) => c.body(null, 405)); // "no SSE stream here"; a 404 makes the client report an error
```

### Cloudflare Workers (v1)

Same pattern as Hono - `WebStandardStreamableHTTPServerTransport` works natively:

```typescript
export default {
  async fetch(request: Request): Promise<Response> {
    if (new URL(request.url).pathname !== "/mcp") return new Response("Not Found", { status: 404 });
    if (request.method === "POST") {
      const server = new McpServer({ name: "worker-api", version: "1.0.0" });
      registerTools(server);

      const transport = new WebStandardStreamableHTTPServerTransport({
        sessionIdGenerator: undefined,
        enableJsonResponse: true,
      });

      await server.connect(transport);
      const response = await transport.handleRequest(request);
      await transport.close();
      await server.close();
      return response;
    }
    return new Response(null, { status: 405, headers: { Allow: "POST" } });
  },
};
```

### v2: `createMcpHandler` (web-standard and Express)

`createMcpHandler` takes a factory and calls it once per request, replacing the per-request transport + `connect()` wiring above. `handler.fetch` is a web-standard `(Request) => Promise<Response>`, so Workers, Deno, Bun and Hono serve it directly; Express goes through `toNodeHandler` once:

```typescript
import express from "express";
import { createMcpExpressApp } from "@modelcontextprotocol/express";
import { toNodeHandler } from "@modelcontextprotocol/node";
import { createMcpHandler, McpServer } from "@modelcontextprotocol/server";

const handler = createMcpHandler(() => {
  const server = new McpServer({ name: "api", version: "1.0.0" });
  registerTools(server);
  return server;
});

// express() + express.json() + Host/Origin checks (loopback binds only by default)
const app = createMcpExpressApp({ host: "0.0.0.0", allowedHosts: ["api.example.com"] });
const node = toNodeHandler(handler);
app.all("/mcp", (req, res) => void node(req, res, req.body));
app.listen(3000);
```

`createMcpExpressApp(options)` and `createMcpHonoApp(options)` take options and return an app - they do not take a registration callback. With Hono, forward the pre-parsed body: `app.all("/mcp", (c: Context) => handler.fetch(c.req.raw, { parsedBody: c.get("parsedBody") }))`.

Pass verified auth as `handler.fetch(request, { authInfo })`; handlers read it as `ctx.http.authInfo`, and the factory receives `{ era, authInfo, requestInfo }` so it can build a different tool set per caller. By default the handler also serves 2025-era traffic per request (`legacy: 'stateless'`); pass `legacy: 'reject'` to refuse it.

### Change notifications, caching, shutdown (v2)

The per-request instance is gone when something changes, so publish through the handler: `handler.notify.toolsChanged()`, `promptsChanged()`, `resourcesChanged()`, `resourceUpdated(uri)` (the last needs `capabilities: { resources: { subscribe: true } }`). They reach clients holding a `subscriptions/listen` stream; more than one process needs a shared `ServerEventBus` passed as `bus`. On serverless, set `capabilities: { tools: { listChanged: false } }` instead, so listen requests complete at once. At shutdown, let running calls finish first, then `await handler.close()`: it aborts in-flight 2026-07-28 requests.

List and read results go out with `ttlMs: 0, cacheScope: 'private'`, which means no client caching. Set `cacheHints` in the server options:

```typescript
new McpServer({ name: "api", version: "1.0.0" }, {
  cacheHints: { "tools/list": { ttlMs: 300_000, cacheScope: "public" } },
});
```

SDK diagnostics go to the console by default; pass `logger` (2.5.0) to route them. `openTelemetry: true` (2.5.0, off by default) emits MCP spans and metrics and propagates trace context in `_meta`, including W3C baggage if your propagator adds it.

### In-process tests

Drive `handler.fetch` with a real client instead of a listening port, once per era:

```typescript
import { Client, StreamableHTTPClientTransport } from "@modelcontextprotocol/client";

for (const mode of ["legacy", "auto"] as const) {
  const client = new Client({ name: "test", version: "1.0.0" }, { versionNegotiation: { mode } });
  await client.connect(new StreamableHTTPClientTransport(new URL("http://test.local/mcp"), {
    fetch: (url, init) => handler.fetch(new Request(url, init)),
  }));
  console.log(client.getNegotiatedProtocolVersion(), (await client.listTools()).tools.length);
  await client.close();
}
```

This bypasses your Host/Origin and auth layers, so test those with a real unauthenticated HTTP request. An `InMemoryTransport` pair covers the 2025 era only.

## Security

**Version floor: `@modelcontextprotocol/sdk` >= 1.32.0, `@modelcontextprotocol/server` >= 2.3.0** (plus `/client` >= 2.3.0, `/express` >= 2.0.2, `/node` >= 2.1.0, `/hono` >= 2.0.1 where used). All ten advisories: `security-auth.md`. Three fixes do nothing until you turn them on:

- **Argument size** (GHSA-46jr-4wx8-v453): `new McpServer(info, { maxToolInputElements: 10_000 })` is off by default; lower `maxRequestBodySize` too.
- **Token audience** (GHSA-rvq5-wwqv-78pq): `requireBearerAuth` needs `expectedResource: new URL("https://mcp.example.com/mcp")` **and** a verifier that fills `AuthInfo.resource` from the token's `aud`. Set only the first and every request gets 401; set neither and audience is never checked.
- **Host and Origin**: `createMcpHandler` checks neither. The raw transport's `enableDnsRebindingProtection` defaults to `false`. `createMcpExpressApp`/`createMcpHonoApp` check both only on loopback binds ([#2843](https://github.com/modelcontextprotocol/typescript-sdk/issues/2843), closed without a fix), so pass `allowedHosts` explicitly.

`scopeChallenge: requireScopes(...)` (server >= 2.1.0) elevates scopes per tool but **lets unauthenticated calls through**: on an optional-auth endpoint check `ctx.http?.authInfo` in the handler too.

## Known Bugs

As of `sdk@1.32.3` / `server@2.6.0`:

- **A top-level `z.union()`/`z.discriminatedUnion()` silently publishes an empty schema on every released v1** ([#1643](https://github.com/modelcontextprotocol/typescript-sdk/issues/1643); the backport, [PR #2017](https://github.com/modelcontextprotocol/typescript-sdk/pull/2017), was closed unmerged) - use flat `z.object()` + `z.enum()`.
- **Registering after `connect()` needs the capability declared** in the constructor (`capabilities: { tools: {} }`), or it throws. Works on v2 and on v1 >= 1.32.2 ([#893](https://github.com/modelcontextprotocol/typescript-sdk/issues/893)); on older v1, register first.
- **Client AJV strict rejects unstripped `structuredContent` extras** - `.parse()` upstream data first, or `.passthrough()` for intentional extras.
- **v1 stamps every tool schema `"$schema": "http://json-schema.org/draft-07/schema#"`** (still true on 1.32.3), and a strict 2020-12 client rejects the whole tool, or the whole `tools/list`. v2 emits 2020-12. The v1 fix is merged but unreleased ([#2084](https://github.com/modelcontextprotocol/typescript-sdk/issues/2084)).
- **Reusing a server or stateless transport is a hard error since `server@2.3.0`**. `createMcpHandler(() => sharedServer)` answers overlapping requests with `500` / `-32603`; a reused stateless transport throws on the second request. Through the Node wrapper it is a bare, empty `500` with nothing in your logs ([#1994](https://github.com/modelcontextprotocol/typescript-sdk/issues/1994)). Pass a factory that builds the server.
- **A result `JSON.stringify` cannot serialize (BigInt, circular) is never answered** - the client waits for its timeout ([#3300](https://github.com/modelcontextprotocol/typescript-sdk/issues/3300)). Convert BigInt columns first.

> Full table with statuses and workarounds: `typescript-sdk-bugs.md`

## V2 Migration

> For comprehensive migration guide with all breaking changes and before/after code: `typescript-v2-migration.md`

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
