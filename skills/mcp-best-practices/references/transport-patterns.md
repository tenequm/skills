# Transport Patterns

Deep dive on Streamable HTTP transport, session management, stateless deployment, and known issues.

## Table of Contents
- [Streamable HTTP Protocol](#streamable-http-protocol)
- [Stateless Deployment](#stateless-deployment)
- [Stateful Deployment](#stateful-deployment-2025-era-only)
- [HTTP/2 Gotchas](#http2-gotchas)
- [CORS Configuration](#cors-configuration)
- [Framework Examples](#framework-examples)
- [stdio](#stdio)

## Streamable HTTP Protocol

Introduced in spec 2025-03-26, replacing the HTTP+SSE transport from 2024-11-05 (now formally Deprecated). The server exposes a **single HTTP endpoint**.

> **Two eras.** Everything in this section describes the **2025-era wire** (`2024-10-07` through `2025-11-25`) - still the TS client's default and what Codex CLI opens HTTP servers with; Claude Code already uses 2026-07-28. Spec **2026-07-28** removes sessions, the GET stream, DELETE termination, and SSE resumability outright; POST-only remains. Era differences are called out inline below, and the modern shape is documented in `references/spec-2026-07-28.md`.

### Request Flow (2025-era)

```
Client                              Server
  |                                    |
  |-- POST /mcp (initialize) -------->|
  |<-- 200 + MCP-Session-Id ----------|  (optional, stateful only)
  |                                    |
  |-- POST /mcp (tools/call) -------->|  (include Accept: application/json, text/event-stream)
  |<-- 200 application/json -----------|  (or text/event-stream for streaming)
  |                                    |
  |-- GET /mcp ---------------------->|  (optional: open SSE stream for server notifications)
  |<-- 200 text/event-stream ---------|
  |                                    |
  |-- DELETE /mcp ------------------->|  (terminate session)
  |<-- 200 ---------------------------|
```

### Required Headers

**Client MUST send on every request after initialization (2025-era):**
- `Accept: application/json, text/event-stream`
- `MCP-Protocol-Version: 2025-11-25` (added in spec 2025-06-18)
- `MCP-Session-Id: <id>` (if server assigned one)

**Server returns:**
- `Content-Type: application/json` (single response) OR `Content-Type: text/event-stream` (streaming)
- `MCP-Session-Id: <id>` on the InitializeResult response (stateful only)

**On 2026-07-28** there is no initialization and no session: client identity rides `_meta` per request, and POSTs additionally require `Mcp-Method` and `Mcp-Name` routing headers. A modern-only server receiving 2025-era traffic **SHOULD** respond: `405 Method Not Allowed` to GET or DELETE; ignore an `Mcp-Session-Id` header without minting or echoing one; ignore `Last-Event-ID` (streams are not resumable).

**The `MCP-Protocol-Version` header did not go away with `initialize`.** It is required on every modern POST *in addition to* the `_meta` field, and the two must agree:

> Every POST request to the MCP endpoint **MUST** include an `MCP-Protocol-Version` header. [...] The header value **MUST** match the `io.modelcontextprotocol/protocolVersion` field carried in the request body's `_meta`. If the values do not match, the server **MUST** reject the request with `400 Bad Request` and a `HeaderMismatch` JSON-RPC error.

The duplication is deliberate, and the spec generalizes it into a server duty for *every* mirrored header:

> Servers that process the request body **MUST** reject requests where the values specified in the headers do not match the corresponding values in the request body. This prevents potential security vulnerabilities when different components in the network rely on different sources of truth (e.g., a load balancer routing on the header value while the MCP server executes based on the body value).

So `Mcp-Method` and `Mcp-Name` need the same cross-check, after base64-sentinel decoding (see `spec-2026-07-28.md`). A header-less request is not automatically fatal: a server that supports pre-`2025-06-18` clients **MAY** treat it as `2025-03-26`; one that does not **MUST** reject it. The TS SDK closed the permissive gap in `server@2.1.0` - before that, a modern POST with a valid `_meta` envelope but no header was classified modern, dispatched, and answered `200` with tool handlers running.

Validate `Origin` only when it is **present** - the spec's MUST-403 is scoped to *"present and invalid"*, and clients exist that omit it entirely.

### Response Modes

For client notifications/responses: `202 Accepted` with no body.

For client requests, server chooses:
- **JSON response** (`enableJsonResponse: true`): Returns `application/json` with a single JSON-RPC response. Best for stateless, request/response patterns. On v2, `createMcpHandler`'s default (`responseMode: 'auto'`) also answers a 2026-07-28 request with one JSON body, and upgrades to SSE only if the handler sends a notification first; `'json'` drops mid-call notifications, `'sse'` always streams.
- **SSE stream**: Returns `text/event-stream` with JSON-RPC messages as SSE events. Required for long-running operations, progress notifications, or multi-part responses. A hand-rolled SSE response SHOULD carry `X-Accel-Buffering: no`, or a proxy such as nginx may hold events back; the SDK sends it.

**On 2026-07-28 a disconnect is a cancellation**: *"Closing the SSE response stream **MUST** be treated by the server as cancellation of that request."* Handlers see it as `ctx.mcpReq.signal`.

## Stateless Deployment

The recommended pattern for K8s, Cloudflare Workers, and any horizontally-scaled environment. Create the server and the transport on every request ([#330](https://github.com/modelcontextprotocol/typescript-sdk/issues/330)).

### What You Give Up

With the v1 raw transport in JSON mode (v2's `createMcpHandler` keeps progress, and change notifications through `subscriptions/listen`):

- Server-initiated notifications (GET SSE stream)
- SSE resumability (`Last-Event-ID`)
- Progress updates during a call

### What You Keep

- Full tool invocation (POST -> JSON response)
- Capability negotiation (initialization per request)
- Horizontal scaling without sticky sessions

### Configuration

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

### Operational Gotchas

- **Answer GET with an explicit 405 when you don't offer a stream.** Spec (2025-11-25): "The server MUST either return `Content-Type: text/event-stream` in response to this HTTP GET, or else return HTTP 405 Method Not Allowed." The official TS client special-cases 405 as the expected no-stream signal (`streamableHttp.ts`: `if (response.status === 405) { return; }` - silent, no retry); any other non-OK response, **including 406, throws**. A hand-rolled stateless server that answers GET with an empty `200` (or closes it instantly) sends official-SDK clients into a reconnect storm (hundreds of requests within minutes). The SDK transport won't do this for you: `WebStandardStreamableHTTPServerTransport` never returns 405 for GET - with a conforming `Accept` header it opens a (hanging) SSE stream even in stateless mode, and returns 406 only when the `Accept` header lacks `text/event-stream`. If your route hands only POST to a raw transport, return 405 for GET yourself. `createMcpHandler` answers GET and DELETE with 405 on its own.
- **A stateless transport instance is single-use.** Reusing it across requests throws `Stateless transport cannot be reused across requests` - create server + transport per request (the canonical pattern).
- **Only parse the body on POST.** Route GET and DELETE straight to the transport - calling `JSON.parse` (or a body-parsing middleware) on a bodyless GET/DELETE throws and 500s the request before the transport sees it.
- **Reject an unknown method loudly; never absorb it.** A modern-era client may open with a `server/discover` POST, and an intermediary that swallows the unrecognized method into an empty `2xx` bricks `connect()` outright: *"a server or intermediary (reverse proxy, API gateway, middlebox) that swallows the unrecognized `server/discover` POST into an empty 2xx bricks the connection, while one that rejects it with a 4xx degrades gracefully"* ([#2619](https://github.com/modelcontextprotocol/typescript-sdk/issues/2619)). The spec's own rule points the same way: an unimplemented RPC method **MUST** get `404 Not Found` plus a JSON-RPC `-32601`. Audit your gateway's catch-all route - a friendly `200 OK` is the failure mode here.
- **Transport-level rejections bypass your application logging.** A 406/405/415 emitted by the SDK transport never reaches app middleware, so "no errors in the logs" is not evidence the server is healthy. When a client reports a broken connection you cannot see, capture at the edge (access logs, proxy logs) rather than trusting app-level instrumentation.
- **Exclude GET from request-rate metrics.** SSE keep-alive traffic outnumbers real work by roughly two orders of magnitude - a keep-alive `GET /mcp` runs on the order of ~5 req/s per connection against ~0.01 req/s for actual tool calls. Any rate limit, autoscaling signal, or usage-billing filter on `/mcp` that counts GET is measuring noise.
- **SSE keep-alive is now built in.** Both lines write `: keepalive` comment frames to open SSE streams so idle connections survive intermediaries and idle timeouts, configurable via `keepAliveMs` (default `15000`; `0` disables). Shipped in v1.30.0 ([PR #2538](https://github.com/modelcontextprotocol/typescript-sdk/pull/2538), with per-stream timer lifecycle fixed in [PR #2547](https://github.com/modelcontextprotocol/typescript-sdk/pull/2547)) and in v2 via `createMcpHandler` ([PR #2541](https://github.com/modelcontextprotocol/typescript-sdk/pull/2541)). Don't hand-roll keep-alive on a current SDK.
- **Non-JSON POSTs are rejected with 415.** Since v1.30.0 / v2, the Content-Type is parsed as a media type rather than substring-matched, so a sloppy `Content-Type` that used to pass now fails ([PR #2444](https://github.com/modelcontextprotocol/typescript-sdk/pull/2444)). Custom transports composing `classifyInboundRequest`/`PerRequestHTTPServerTransport` must apply `isJsonContentType()` themselves.
- **Reusing a stateless transport surfaces as an opaque empty 500.** The assertion that guards single-use never reaches your error handling through the Node wrapper: *"The Node wrapper (`StreamableHTTPServerTransport` via `@hono/node-server`) converts that assertion into a bare `500` with an empty body - no `onerror`, no rejection"* ([#1994](https://github.com/modelcontextprotocol/typescript-sdk/issues/1994), [#2704](https://github.com/modelcontextprotocol/typescript-sdk/issues/2704)). A bodyless 500 with silent logs is the signature of a transport being reused, not of a handler throwing. Since `server@2.3.0` the web-standard transport throws on reuse too, so this now hits v2 Node users as well.
- **Built-in request limits** (`server@2.1.0`, backported to `sdk@1.30.1`): every SDK-owned body read stops at a `maxRequestBodySize` of **4 MiB** and answers `413 Payload Too Large` before parsing, and JSON-RPC batch arrays are capped at **100 messages**. Lower `maxRequestBodySize` to what your tools need (part of the GHSA-46jr fix in `security-auth.md`). **Behind `createMcpExpressApp` the effective limit is Express's 100 kB**, not 4 MiB: raise it with `jsonLimit`. Its JSON parser also answers `415` to compressed bodies since express 2.0.3. For a finer bound on argument shape, see `maxToolInputElements` in `SKILL.md`.
- **Claude Code's HTTP first-byte timer** is 60 s by default and covers each request up to its first response byte. With `enableJsonResponse: true`, and with `createMcpHandler`'s default on a 2026-07-28 connection, nothing is sent until the tool finishes or reports progress - so a silent slow tool can time out. `keepAliveMs` does not help: it starts only once the response is an SSE stream.

### K8s Specifics

- No sticky sessions needed (`sessionIdGenerator: undefined`)
- Standard load balancer (round-robin) works
- Each pod handles any request independently
- On 2025-era wires initialization is still required, stateless or not ([#360](https://github.com/modelcontextprotocol/typescript-sdk/issues/360))

## Stateful Deployment (2025-era only)

For servers that need SSE notifications, long-running tasks, or multi-request workflows.

> **Removed in 2026-07-28.** Protocol-level sessions and `Mcp-Session-Id` are gone; list endpoints no longer vary per connection. Cross-call state moves to server-minted handles passed as ordinary tool arguments (see "Stateful Tools" in `SKILL.md`). Everything in this section applies only while you target a 2025-era wire - which is still the SDK default, so it is not dead code, but do not build *new* session infrastructure on it. To keep an existing sessionful deployment next to v2, route with `isLegacyRequest(request)` (from `@modelcontextprotocol/server`): `true` goes to the old wiring, `false` to `createMcpHandler(factory, { legacy: 'reject' })`.

### Session ID Requirements (spec 2025-11-25)

- Globally unique
- Cryptographically secure random
- Visible ASCII only (0x21-0x7E)
- Transmitted via `MCP-Session-Id` header

### Multi-Node Stateful

Requires routing by `MCP-Session-Id` header to the same node:
- Sticky sessions via load balancer header routing
- Distributed session store (but note: transport objects cannot be serialized to Redis - @ihrpr [#330](https://github.com/modelcontextprotocol/typescript-sdk/issues/330))
- Session registry mapping IDs to node addresses

### SSE Resumability (spec 2025-11-25)

Servers MAY support SSE resumability:
1. Attach globally unique event IDs to SSE events
2. Send an initial SSE event with event ID + empty data to prime reconnection
3. Client reconnects via `GET /mcp` with `Last-Event-ID` header
4. Server replays events from that ID forward

The official `everything` server uses `InMemoryEventStore` for this. Production deployments need persistent event stores. The store contract changed in sdk 1.32.3 / server 2.6.0: stream IDs are unique per session (the GET stream is no longer `_GET_stream`), and a store must replay only the requested stream and return its ID unchanged. If stored events survive a deploy, have clients start a new session after the upgrade.

> **Removed in 2026-07-28**: SSE resumability is gone - `Last-Event-ID` and SSE event IDs left Streamable HTTP (SEP-2575), and clients MUST re-issue an interrupted request as a new request with a new ID. Don't invest in new persistent event stores for replay.

### Session Termination

- **Server terminates**: Responds with HTTP 404 to any request with the session ID. Client must re-initialize.
- **Client terminates**: Sends `DELETE /mcp` with `MCP-Session-Id`. Server cleans up resources.

## HTTP/2 Gotchas

### Content-Length on SSE Responses ([#1619](https://github.com/modelcontextprotocol/typescript-sdk/issues/1619))

Some HTTP adapters (e.g., `@hono/node-server`) buffer small SSE responses and add `Content-Length`. HTTP/2 forbids `Content-Length` on streaming responses, causing `PROTOCOL_ERROR` on stream close.

**Workaround**: Use `enableJsonResponse: true` for stateless servers (avoids SSE entirely). For stateful servers needing SSE, ensure your HTTP adapter doesn't add Content-Length to streaming responses, or add `Transfer-Encoding: chunked` manually.

### Transport Closure Stack Overflow ([#1699](https://github.com/modelcontextprotocol/typescript-sdk/issues/1699))

When 15-25+ transports close simultaneously (e.g., server restart, network partition), recursive promise rejection cascade causes `RangeError: Maximum call stack size exceeded`. Process stays alive but unresponsive.

**Fixed on v2** ([PR #1788](https://github.com/modelcontextprotocol/typescript-sdk/pull/1788)) **and on v1 since 1.30.0** (the same `_closed` re-entrancy guard, [PR #2547](https://github.com/modelcontextprotocol/typescript-sdk/pull/2547)). On older v1, upgrade rather than catching the `RangeError`.

## CORS Configuration

For remote MCP servers accessed from browser-based clients, expose these headers:

```typescript
// Required CORS headers for MCP
const corsHeaders = {
  "Access-Control-Expose-Headers": "mcp-session-id, last-event-id, mcp-protocol-version",
  "Access-Control-Allow-Headers": "content-type, accept, mcp-session-id, last-event-id, mcp-protocol-version",
};
```

**Origin validation** (spec 2025-11-25): servers MUST validate the `Origin` header; a **present and invalid** Origin MUST receive HTTP 403 Forbidden (a missing one is not grounds for rejection). The `@modelcontextprotocol/express` v2 factory includes DNS rebinding protection by default for loopback binds only. Browser-extension clients send their extension ID as `Origin` - since 2.3.0, `allowedOrigins` accepts `<scheme>://*` entries such as `moz-extension://*` (`http://*` and `https://*` are not honoured).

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

The per-request instance is gone when something changes, so publish through the handler: `handler.notify.toolsChanged()`, `promptsChanged()`, `resourcesChanged()`, `resourceUpdated(uri)` (the last needs `capabilities: { resources: { subscribe: true } }`). They reach clients holding a `subscriptions/listen` stream; more than one process needs a shared `ServerEventBus` passed as `bus`. On serverless, set `capabilities: { tools: { listChanged: false } }` instead, so listen requests complete at once. At shutdown, `await handler.close()`.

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

## stdio

Two spec rules a local server must not break:

- *"The server **MUST NOT** write anything to its `stdout` that is not a valid MCP message."* Logs go to stderr - a stray `console.log` corrupts the stream.
- *"Servers **SHOULD** exit promptly when their standard input is closed or reads return end-of-file."* Since `server@2.1.0`, `StdioServerTransport` closes on stdin EOF and aborts in-flight requests (handlers observe `signal.aborted`).

```typescript
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";

serveStdio(() => {
  const server = new McpServer({ name: "local", version: "1.0.0" });
  registerTools(server);
  return server;
});
```

`serveStdio` serves both eras; a hand-wired `server.connect(new StdioServerTransport())` serves the 2025 era only. **Answer first, initialize later**: open stores and connections lazily. Claude Code can miss 2026-07-28 support on a server that takes over 3 seconds to start, and may then not ask it again for 7 days.

The pre-initialization probe rules (answer an unknown method, never exit; don't latch an era) live in `spec-2026-07-28.md`.
