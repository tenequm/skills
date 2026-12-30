# Transport Patterns

Streamable HTTP, sessions, stateless deployment, restarts and stdio, for any SDK. How each SDK is configured: `go.md`, `rust.md`, `typescript.md`.

## Table of Contents
- [Streamable HTTP Protocol](#streamable-http-protocol)
- [Stateless Deployment](#stateless-deployment)
- [Stateful Deployment](#stateful-deployment-2025-era-only)
- [Restarts and Shutdown](#restarts-and-shutdown)
- [CORS Configuration](#cors-configuration)
- [stdio](#stdio)

## Streamable HTTP Protocol

Introduced in spec 2025-03-26, replacing the HTTP+SSE transport from 2024-11-05 (now formally Deprecated). The server exposes a **single HTTP endpoint**.

> **Two eras.** Everything in this section describes the **2025-era wire** (`2024-10-07` through `2025-11-25`) - still the TypeScript client's default and what Codex CLI opens HTTP servers with; Claude Code already uses 2026-07-28. Spec **2026-07-28** removes sessions, the GET stream, DELETE termination, and SSE resumability outright; POST-only remains. Era differences are called out inline below, and the modern shape is documented in `references/spec-2026-07-28.md`.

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
- **JSON response**: Returns `application/json` with a single JSON-RPC response. Best for stateless, request/response patterns. In this mode progress is lost in Go, while TypeScript's default and Rust switch to SSE when the handler sends progress first.
- **SSE stream**: Returns `text/event-stream` with JSON-RPC messages as SSE events. Required for long-running operations, progress notifications, or multi-part responses. A hand-rolled SSE response SHOULD carry `X-Accel-Buffering: no`, or a proxy such as nginx may hold events back; the SDK sends it.

**On 2026-07-28 a disconnect is a cancellation**: *"Closing the SSE response stream **MUST** be treated by the server as cancellation of that request."* Go does this only with `PropagateRequestCancellation: true`.

## Stateless Deployment

The recommended pattern for K8s, Cloudflare Workers, and any horizontally-scaled environment. No request depends on an earlier one. Whether the server *object* is new for each request (TypeScript) or shared (Go) is a matter of the SDK.

### What You Give Up

On 2025-era wires (on 2026-07-28 change notifications come through `subscriptions/listen`):

- Server-initiated notifications (GET SSE stream)
- SSE resumability (`Last-Event-ID`)
- Progress updates during a call, if you answer with plain JSON

### What You Keep

- Full tool invocation (POST -> JSON response)
- Capability negotiation (initialization per request)
- Horizontal scaling without sticky sessions

### Operational Gotchas

- **Answer GET with an explicit 405 when you don't offer a stream.** Spec (2025-11-25): "The server MUST either return `Content-Type: text/event-stream` in response to this HTTP GET, or else return HTTP 405 Method Not Allowed." The official TS client special-cases 405 as the expected no-stream signal (`streamableHttp.ts`: `if (response.status === 405) { return; }` - silent, no retry); any other non-OK response, **including 406, throws**. A hand-rolled stateless server that answers GET with an empty `200` (or closes it instantly) sends official-SDK clients into a reconnect storm (hundreds of requests within minutes). Go, Rust and TypeScript's `createMcpHandler` answer 405 on their own in stateless mode. TypeScript's raw `WebStandardStreamableHTTPServerTransport` never does: it opens a hanging SSE stream, so return 405 for GET yourself.
- **Reject an unknown method loudly; never absorb it.** A modern-era client may open with a `server/discover` POST, and an intermediary that swallows the unrecognized method into an empty `2xx` bricks `connect()` outright: *"a server or intermediary (reverse proxy, API gateway, middlebox) that swallows the unrecognized `server/discover` POST into an empty 2xx bricks the connection, while one that rejects it with a 4xx degrades gracefully"* ([#2619](https://github.com/modelcontextprotocol/typescript-sdk/issues/2619)). The spec's own rule points the same way: an unimplemented RPC method **MUST** get `404 Not Found` plus a JSON-RPC `-32601`. Audit your gateway's catch-all route - a friendly `200 OK` is the failure mode here.
- **Transport-level rejections bypass your application logging.** A 406/405/415 emitted by the SDK transport never reaches app middleware, so "no errors in the logs" is not evidence the server is healthy. When a client reports a broken connection you cannot see, capture at the edge (access logs, proxy logs) rather than trusting app-level instrumentation.
- **Exclude GET from request-rate metrics.** SSE keep-alive traffic outnumbers real work by roughly two orders of magnitude - a keep-alive `GET /mcp` runs on the order of ~5 req/s per connection against ~0.01 req/s for actual tool calls. Any rate limit, autoscaling signal, or usage-billing filter on `/mcp` that counts GET is measuring noise.
- **Claude Code's HTTP first-byte timer** is 60 s by default and covers each request up to its first response byte. On a 2026-07-28 connection the TypeScript and Rust SDKs send nothing until the tool finishes or reports progress, and any SDK in JSON-response mode does the same - so a silent slow tool can time out. Go's default SSE response writes a keep-alive comment every 30 s.

### K8s Specifics

- No sticky sessions needed
- Standard load balancer (round-robin) works
- Each pod handles any request independently
- On 2025-era wires initialization is still required, stateless or not ([#360](https://github.com/modelcontextprotocol/typescript-sdk/issues/360))

## Stateful Deployment (2025-era only)

For servers that need SSE notifications, long-running tasks, or multi-request workflows.

> **Removed in 2026-07-28.** Protocol-level sessions and `Mcp-Session-Id` are gone; list endpoints no longer vary per connection. Cross-call state moves to server-minted handles passed as ordinary tool arguments (see "State across calls" in `SKILL.md`). Everything in this section applies only while you target a 2025-era wire - so it is not dead code, but do not build *new* session infrastructure on it. In TypeScript, to keep an existing sessionful deployment next to v2, route with `isLegacyRequest(request)` (from `@modelcontextprotocol/server`): `true` goes to the old wiring, `false` to `createMcpHandler(factory, { legacy: 'reject' })`.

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

> **Removed in 2026-07-28**: SSE resumability is gone - `Last-Event-ID` and SSE event IDs left Streamable HTTP (SEP-2575), and a lost stream means a lost response: *"to retry, clients send a new request with a new request ID"*. Retrying is a decision, not a reflex: *"the tool may already have run, and calling it again can repeat its effects."* Don't invest in new persistent event stores for replay.

### Session Termination

- **Server terminates**: Responds with HTTP 404 to any request with the session ID. Client must re-initialize.
- **Client terminates**: Sends `DELETE /mcp` with `MCP-Session-Id`. Server cleans up resources.

## Restarts and Shutdown

**While the server restarts, the proxy in front must answer `503`, not `404`.** Claude Code keeps retrying a server that answers `5xx`, but not one that answers `4xx`. A `404` means "this session ended" on a 2025-era wire, or "no MCP endpoint here". Many proxies answer `404` when a backend has no healthy instance, so test it: stop the server and look at the status.

**Shut down in this order:**
1. Fail the readiness check and wait until the proxy stops sending traffic. Then stop accepting connections.
2. Let running tool calls finish, with a limit shorter than the platform's grace period.
3. **Then close the MCP streams** (`subscriptions/listen`, GET streams). They never become idle, so a drain without a limit waits until the process is killed.
4. Close the rest.

The SDK's own close call belongs in step 3, not earlier: cancelling the service's token in Rust and `await handler.close()` in TypeScript **also abort running calls** (tested on both). In Go, call `Shutdown` with a deadline, then `Close`.

Handle `SIGTERM`, which is what containers receive; many examples handle only Ctrl-C.

**After a deploy call one real tool**, not only a health endpoint: a server can be healthy and serve an empty tool list.

## CORS Configuration

For remote MCP servers accessed from browser-based clients, expose these headers:

```http
Access-Control-Expose-Headers: mcp-session-id, last-event-id, mcp-protocol-version
Access-Control-Allow-Headers: content-type, accept, authorization, mcp-session-id, last-event-id, mcp-protocol-version, mcp-method, mcp-name
```

The Go and Rust SDKs answer `OPTIONS` with `405`, so put a CORS layer in front of them.

**Origin validation** (spec 2025-11-25): servers MUST validate the `Origin` header; a **present and invalid** Origin MUST receive HTTP 403 Forbidden (a missing one is not grounds for rejection). Browser-extension clients send their extension ID as `Origin` (TypeScript since 2.3.0 accepts `moz-extension://*` entries in `allowedOrigins`; `http://*` and `https://*` are not honoured).

## stdio

Two spec rules a local server must not break:

- *"The server **MUST NOT** write anything to its `stdout` that is not a valid MCP message."* Logs go to stderr - one stray print corrupts the stream. Some log libraries write to stdout by default.
- *"Servers **SHOULD** exit promptly when their standard input is closed or reads return end-of-file."*

**Answer first, initialize later**: open stores and connections lazily. Claude Code can miss 2026-07-28 support on a server that takes over 3 seconds to start, and may then not ask it again for 7 days.

The pre-initialization probe rules (answer an unknown method, never exit; don't latch an era) live in `spec-2026-07-28.md`.
