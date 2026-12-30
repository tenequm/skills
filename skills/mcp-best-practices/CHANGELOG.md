# Changelog

All notable changes to this skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/),
and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] - 2026-12-30

### Security
- Version floors for Go (server 1.4.1, client 1.9.0) and Rust (server 3.6.0, client 3.9.0), with all 13 published advisories of the two SDKs.
- Inspector floor 2.21.0 (1.0.10 on v1), after 29 published advisories. `mcp-publisher` floor 1.8.58: older versions could send the token elsewhere on a redirect or leave credentials on disk.
- Go and Rust SDK gaps: no `Origin` check, no token audience check, `public` cache scope by default, and in Go a handler panic that ends the process.

### Added
- `references/go.md` (go-sdk 1.9.1) and `references/rust.md` (rmcp 3.17.1): tested server examples, published schemas, errors, security and open bugs.
- "What differs by SDK", and a version table for all ten official SDKs.
- `references/testing.md`: tests with fresh agents, what Claude Code and Codex really received, raw HTTP for both eras, stdio probes, token cost per tool.
- Result rules: one id per record, the complete next call at the end, keyset paging with totals, links never cut, "incomplete" on the first line, no bare zero, marked third-party text, named views for common jobs.
- Input rules: limits and enums in the schema, unknown arguments rejected with the valid names, unpublished aliases, loose matching for reads and exact for writes, 64-bit ids as strings.
- Writes with three outcomes (done, not done, unknown) and harmless repeats.
- Restart and shutdown order; tool lists built from the caller's permissions.
- Client facts: Codex's 512-character rule for instructions, 60 s tool timeout and 5,000-byte schema limit; Claude Code's single retry for marked tools and `anthropic/requiresUserInteraction`; Claude directory rules.
- SEP-3676, the proposal to merge both result fields and require `outputSchema`.

### Changed
- The skill is language-neutral. `SKILL.md` keeps only rules that hold for every SDK. TypeScript material moved to `typescript.md`, `typescript-schemas.md`, `typescript-sdk-bugs.md` (was `sdk-bugs.md`) and `typescript-v2-migration.md` (was `v2-migration.md`); `tool-schema-guide.md` became `tool-design.md`.
- Description and topics name Go, Rust and TypeScript, and cover designing a new server too.
- Codex in code mode lets the model read both `content` and `structuredContent` (0.180.0); a direct call still shows only the latter.
- Spec wording on HTTP+SSE removal, lost responses and retries, scope step-up, Tasks handles, and `outputSchema` on error results.

### Fixed
- "Vary the tool set per connection" contradicted the 2026-07-28 spec, which allows it only by authorization.
- Plain `z.object()` was called safe, but it silently drops unknown arguments.
- rmcp servers exit on a request before `initialize` only below 3.5.1.
- "A fresh server per request", "a throw becomes `isError`" and "nothing checks `Host`" were stated for every SDK, but hold only for TypeScript.

Verified against: @modelcontextprotocol/sdk@1.32.3, @modelcontextprotocol/server@2.6.0, @modelcontextprotocol/ext-apps@2.2.0, modelcontextprotocol-spec@2026-07-28, modelcontextprotocol/go-sdk@1.9.1, rmcp@3.17.1

## [1.4.0] - 2026-12-24

### Security
- Four TypeScript SDK advisories the skill lacked: GHSA-46jr-4wx8-v453 (memory exhaustion; `maxToolInputElements` is its opt-in fix), GHSA-jm63-cq47-j5jp (shared instances on server 2.0.0-2.2.0), GHSA-f897-62hf-6gxq (no body or batch limit), GHSA-w48q-cv73-mx4w (DNS rebinding). Exact affected ranges for all ten, with CVE IDs where assigned; CVE-2026-0621 is High, not Medium.
- `requireScopes` lets unauthenticated calls through, so a scoped tool on an optional-auth endpoint runs for anonymous callers.
- Inspector floor 2.20.0 (1.0.9 on v1), after 27 published advisories.
- Auth outages answer `5xx`, not `401`; `expiresAt` is required by `requireBearerAuth`; access tokens only; consent pages show the redirect hostname; never branch auth on `clientInfo`; app-only MCP Apps tools need server-side checks.

### Added
- SDK server extensions: Tasks, Skills and Events (runnable examples for Tasks and Skills); extension lifecycle stages (SEP-3392); the Events extension (SEP-3415).
- `handler.notify`, `cacheHints`, `isLegacyRequest`, `handler.close()`, `logger`, `openTelemetry`, `ToolCallback` output typing and an in-process test recipe.
- A "2.0.0 -> 2.6.0" migration section, and the `x-mcp-header` rules that make a tool disappear.
- Claude Code: input-schema rules, tasks support, `anthropic/alwaysLoad`, the 16 MiB response cap, and resumed sessions keeping old tool definitions (measured on 2.1.357). Claude.ai result and time limits.
- MCP Apps 2.1-2.2: WebMCP bridge, and view state, entrypoints and display modes (draft spec).
- Refresh-token reuse window, answering before slow stdio startup, and when not to repeat a payment challenge.

### Changed
- Claude Code negotiates 2026-07-28 with stdio servers and claude.ai connectors too; its description cap is 4,096 characters (16,384 for tools loaded through tool search), not 2,048. The result-delivery matrix was re-measured on 2.1.357 over HTTP and stdio.
- Advertise RFC 9207 `iss` support and always send `iss`. The "advertise `false`" shim now applies only to Codex 0.143.0-0.146.1.
- SDK bugs re-verified: #893 fixed on v1 in 1.32.2, #1699 fixed on v1 since 1.30.0, #2916 fixed on v2 in 2.6.0, #2605 and the v1 draft-07 fix merged but unreleased, the v1 union backport closed unmerged. New rows: #3300, #3126, #3331.
- Extension stages, client matrix, SDK tiers (Swift Tier 1), working groups, roadmap, registry status and ownership proof per package type, and the conformance suite's fixture requirement.

### Fixed
- `ProtocolError` and `SdkError` come from `@modelcontextprotocol/server`, not `/core`; `StdioServerTransport` from `/server/stdio`; members are `SdkErrorCode.NotConnected` and `RequestTimeout`.
- `instructions` belongs in the constructor's second argument; in the first it was silently dropped.
- The v1 Hono example lacked an `await` and failed every call. The no-parameter schema threw. `ctx.mcpReq.sendProgress()` never existed. The MCP Apps server example shared one server across requests.
- The elicitation example re-prompted a user who declined, and the claim that it serves every 2025-era client was wrong behind `createMcpHandler`.
- Goose and Gemini CLI forward only `content`; they do not drop the text block.
- On v2, a schema the SDK cannot convert (a Zod 3 `z.object()`, a top-level `z.string()`) fails the whole `tools/list` rather than registration. The v1 HTTP examples answer `GET` with `405`.
- `refine` rules do run when the whole schema is passed (#2705); unions and transforms inside a field work on v1.
- v2 examples no longer use `server.tool()` / `server.resource()`; zod is a dependency of v2, not a peer; v1 needs Node 18.

### Removed
- The SEP-2140 proposal section (its spec PR was closed unmerged).

Verified against: @modelcontextprotocol/sdk@1.32.3, @modelcontextprotocol/server@2.6.0, @modelcontextprotocol/ext-apps@2.2.0, modelcontextprotocol-spec@2026-07-28

## [1.3.1] - 2026-11-05

### Removed

- Per-skill `LICENSE.txt`: ClawHub licenses every published skill MIT-0.

## [1.3.0] - 2026-10-06

### Security
- Four TypeScript SDK advisories published 2026-09-30..10-05: GHSA-rvq5-wwqv-78pq (bearer auth accepted tokens for another service; the `expectedResource` fix is off by default and needs `AuthInfo.resource` too), GHSA-22jm-h49p-29qw (v1 tasks not bound to their session), GHSA-6qxp-vccf-f47h (client sent credentials to a server-chosen authorization server), GHSA-6prh-2h8m-c8cw (client followed cross-origin redirects). Version floor raised to sdk >= 1.32.0 / server >= 2.3.0.
- `maxToolInputElements` argument-size bound; the `requestState` integrity MUST (HMAC/AEAD) and `createRequestStateCodec`; server-side elicitation MUSTs; no network `$ref` dereferencing; the spec's tool-server MUSTs including output sanitization; path traversal through resource templates; Host/Origin gaps in `createMcpHandler` and in non-loopback framework-factory binds (#2843, #2844); state-handle hijacking on 2026-07-28.

### Added
- Claude Code client limits: the idle timeout that progress notifications reset (5 min HTTP / 30 min stdio), the 60 s HTTP first-byte timer, auto-backgrounding at 2 min, the 50,000-char persist-to-disk threshold, ~11k-char error-text truncation, the 2,048-char description/instructions cap, and tool search on by default.
- `createMcpHandler(factory)` as the v2 HTTP entry point, serving both eras by default (`legacy: 'stateless'`), with correct Express/Hono mounting and a stdio section.
- `scopeChallenge`/`requireScopes`, DPoP shipped in client 2.1.0, `<scheme>://*` allowed origins, and a "2.0.0 -> 2.3.1" migration section.
- Skills extension (SEP-2640 Final); MCP Apps `visibility` and the UI-resource CSP/permissions fields; registry remote-only publishing.
- Field-observed: a missing `ttlMs`/`cacheScope` makes strict clients reject whole list/read results; a dual-era stdio server must not latch the modern era after answering `server/discover`; DCR must return `201`; stale DCR client scopes; optional-auth endpoints split clients ("connected" is not "authenticated"); a bare `resource_link` to a bulk export is a dead end for agents.

### Changed
- **Breaking:** "build on the 2025-era wire unless you control both ends" is replaced by "serve both eras" - Claude Code now negotiates 2026-07-28 with HTTP servers, and `rmcp` >= 3.0 advertises it by default.
- `ctx.mcpReq.elicitInput` throws on 2026-07-28 connections; examples use the `inputRequired` return pattern.
- The canonical stateless example moves to `createMcpHandler` plus `hostHeaderValidationResponse`/`originValidationResponse`; the raw-transport DNS-rebinding options are `@deprecated`. `server@2.3.0` enforces one server per connection and one request per stateless transport.
- Known-bugs table re-verified: #2607 and #2650 fixed in 2.2.0, #893 closed (v2 since 2.0.0; v1 fix unreleased), #2619 closed without a fallback, #2622 v1-only, the "fixed on main" items released in 2.1.0 / 1.30.1, GHSA-345p severity High; new open issues #2873, #2916, #2949.
- Roadmap and process status: HTTP+SSE removal window opened (SEP-2596 Final 2026-06-03), SEP-2127 in review with `ai-catalog.json` discovery, SEP-2356 superseded by SEP-2631, Core Primitives and Agent Identity still forming, Ruby SDK Tier 1, Inspector `--protocol-era`, SEPs require prior discussion, OAuth Client Credentials has its first client.

### Fixed
- A thrown tool-handler error does reach the model as an `isError` result; only the code and `data` are lost.
- The v2 Express/Hono examples used a `createMcpExpressApp(callback, info)` signature that never existed.
- MCP Apps CSP and permissions live on the UI resource's `_meta.ui`, not the tool; `@modelcontextprotocol/core` is a required ext-apps peer.
- The Tasks docs link (404); the Server Card repo and discovery path; the claim that SEP-2200 is in flight; the Origin rule in the CORS section now scopes 403 to a present-and-invalid header.

Verified against: @modelcontextprotocol/sdk@1.32.1, @modelcontextprotocol/server@2.3.1, @modelcontextprotocol/ext-apps@2.0.3, modelcontextprotocol-spec@2026-07-28

## [1.2.1] - 2026-09-09

### Fixed

- `references/security-auth.md`: the malicious-command example now uses the RFC 2606 reserved
  `attacker.example` domain instead of `evil.com`, which Snyk scored as a live exfiltration
  endpoint (E005 CRITICAL) rather than as the attack illustration it is.

## [1.2.0] - 2026-09-09

### Added
- Modern-era HTTP status duties: `404` + `-32601` for an unimplemented RPC method, `400` + `-32020` for a header/body mismatch, and `-32021` carrying `data.requiredCapabilities`.
- The full `x-mcp-header` contract - clients MUST support it and MUST drop violating tools from `tools/list` entirely - plus the spec's "do not mark secrets or PII" warning.
- "Long-Running Tools" in `SKILL.md`: Claude Code's per-call MCP timeout is a hard wall-clock limit that progress notifications do not extend, so long work returns a handle or a task instead.
- Prompt-cache invalidation as a real cost of dynamic tool loading, and `list_changed` invalidating a cached list ahead of its `ttlMs`.
- DPoP (RFC 9449 / SEP-1932) sender-constrained tokens, shipped in the v2 client on `main`.
- The 2026-08-22 roadmap as a "what not to over-invest in" table: tool-result-shape redesign, protocol-level progressive discovery, HTTP over stdio, ETag caching, and `audience`/`priority` annotations as deprecation candidates. New working and interest groups listed.
- Registry package types (Cargo, NuGet, MCPB) and `mcp-name:` namespace verification, including the crates.io HTML-comment gotcha.
- Four new open SDK defects promoted to the bugs table: v1 draft-07 schema emission, zod 3-to-4 dropping `additionalProperties: false`, `registerTool` skipping `refine`/`superRefine`, and the v2 `createMcpHandler` `onclose` leak; plus four lower-severity open issues and a "fixed on `main`, not yet released" section.
- MRTR retries require a fresh JSON-RPC id, and `inputRequests` is a keyed map with lifetime-unique keys.
- Tasks: per-request `-32021` opt-in contract, per-request auth-binding MUST, task-ID entropy, and the durability rule for `CreateTaskResult`.

### Changed
- **Breaking:** `@modelcontextprotocol/ext-apps` 1.7.5 -> 2.0.0 (2026-09-08). New "Upgrading to ext-apps 2.0" table covers the SDK 2.0 split packages, the `zod@^4.2.0` floor, `extra.signal` -> `extra.mcpReq.signal`, and the deprecated registration overload. The wire protocol is unchanged and 1.x/2.x interoperate both ways.
- `MCP-Protocol-Version` is a MUST on every modern POST and must match the `_meta` value or the server MUST answer `400` + `HeaderMismatch`. The former "handle it leniently" guidance is now scoped to which version you accept, on 2025-era wires.
- The stdio pre-init probe hazard is written generically instead of naming the Rust SDK, which implemented `server/discover` in 3.0.0. What actually fails is a probe missing the two required `_meta` keys; rmcp >= 3.1.4 answers `-32602` and still closes.
- Codex CLI's result cap is 10,000 **tokens** on every current model, not 10,000 bytes; the bytes policy survives only on legacy `gpt-5.2` and as the unknown-model fallback.
- `_meta["anthropic/maxResultSizeChars"]` replaces `MAX_MCP_OUTPUT_TOKENS` for text rather than being bounded by it, so it can lower the cap as well as raise it.
- Rust SDK is Tier 1 (2026-08-21), and a SEP no longer needs an SDK implementation to reach Final.
- Sampling-with-tools is in the released schema, not a proposal; added the `sampling.{context,tools}` and `elicitation.{form,url}` sub-capabilities.
- The 12-month deprecation window is a default, not a guarantee: a 90-day security floor exists, and HTTP+SSE is scheduled three months after SEP-2596 reaches Final.
- The v1.x sunset now cites the SDK's own `ROADMAP.md`, including the harder deadline that v1 will never implement a revision past 2025-11-25.

### Fixed
- The canonical stateless example called `Origin` validation a server requirement while shipping it inert: `enableDnsRebindingProtection` defaults to `false` and `allowedOrigins`/`allowedHosts` are unset on the raw transport. Both `SKILL.md` and `transport-patterns.md` examples now pass them.
- Added the gateway failure mode where an unrecognized `server/discover` POST absorbed into an empty `2xx` bricks `connect()`, while a `4xx` degrades gracefully.

Verified against: @modelcontextprotocol/sdk@1.30.0, @modelcontextprotocol/server@2.0.0, @modelcontextprotocol/ext-apps@2.0.0, modelcontextprotocol-spec@2026-07-28

## [1.1.2] - 2026-09-09

### Changed
- Description condensed to fit the repo's 250-character limit.

## [1.1.1] - 2026-08-21

### Changed

- Declared ClawHub browse categories (`development, integrations`) and topics in `metadata`, so the release pipeline publishes them instead of leaving the skill in the `other` category.

### Removed

- `skill-card.md`. The ClawHub CLI strips a root `skill-card.md` from every publish and the registry generates its own card, so the authored file never reached ClawHub.

## [1.1.0] - 2026-08-07

### Added
- New `references/sdk-bugs.md` holding the full Known SDK Bugs table (severity, status, workaround), including the `z.transform()` row that was previously only in the schema guide.
- `references/spec-2026-07-28.md`: "Stateful Tools: Handles Instead of Sessions" (the four handle design rules) and "Other Removals and Loosenings" (`ping`/`logging/setLevel`/`notifications/roots/list_changed` removal, SSE resumability removal, elicitation-completion removal, `execution.taskSupport` removal, JSON Schema loosening, OTel trace context, the auth changes, and the conformance-suite SEP gate).
- `references/tool-schema-guide.md`: "Other Tool-Definition Fields" (`icons`, `listChanged`, `execution.taskSupport`) and "Other Server Primitives" (prompts, resources with the `docs://` example, resource templates, pagination, completions, cancellation).

### Changed
- SKILL.md condensed from ~43.9k to ~29.4k characters with no loss of substance - duplicated matrices, doc restatement, and reference-grade detail were compressed or relocated. Untouched: the empirically-tested Claude Code result-delivery matrix and cross-client table, Quick Reference, The Two Eras, Transport Decision, the stateless pattern, `registerTool()`, annotations, token bloat, result-size budgets, the threat table core, and the v2 migration summary.
- "Spec 2026-07-28" reduced from ten bullets to the four that change a decision today (stateless/sessionless, `server/discover` as a server MUST, the Roots/Sampling/Logging/HTTP+SSE deprecations, and application error codes outside `-32768..-32000`); the rest is delegated to the reference.
- "Known SDK Bugs" is now a four-item must-know list (v1 union defect, the `>= 1.26.0` floor for CVE-2026-25536, register-before-connect, AJV strict extras) pointing at `references/sdk-bugs.md`.
- Framework Integration replaced its per-framework snippets with prose naming the `hono`/`express` packages and the Workers `preloadSchemas()` note, pointing at `transport-patterns.md`.
- Extensions collapsed to identifier format, per-request negotiation on 2026-07-28, the four-capability table, and pointers.

### Removed
- **"Module-Level Caching" section.** Its example used the v1 positional `server.tool()` API that the same document describes as removed in v2 - a self-contradiction - and its hoist list already lives in "Stateless Pattern", where it is now a single sentence.
- Standalone "Other Server Primitives", "Other Tool-Definition Fields", "Resource Registration", and "Beyond Text: Content Types" sections (relocated to references; the pagination rule, `docs://` convention, and content-type pointer stay inline).
- Generic security bullets duplicated from ordinary web-service hygiene, the command-injection and SSRF threat rows (kept as a one-line hygiene note), and the VS Code maintainer quote (the cross-client matrix already carries the behavior).

### Added
- New `references/spec-2026-07-28.md` covering the released revision in full: per-request `_meta` identity keys (`protocolVersion`, `clientCapabilities`, `clientInfo`, `serverInfo`), per-request `io.modelcontextprotocol/logLevel`, the `subscriptions/listen` notification filter (`toolsListChanged`/`promptsListChanged`/`resourcesListChanged`/`resourceSubscriptions`) plus `subscriptionId` tagging, `requestState`, `Mcp-Method`/`Mcp-Name` with the Base64 sentinel encoding format, `DiscoverResult`, the cacheable-result set, the error-code allocation policy, and the deprecation table.
- "The Two Eras" section in SKILL.md: SDK v2 speaks the 2025-era wire by default and 2026-07-28 is opt-in via `versionNegotiation` (`legacy` / `auto` / `{pin}`) - upgrading the SDK does not change your protocol revision.
- Spec "Stateful Tools" design rules (authorization, opacity, lifetime in the creation tool's description, expiry errors), replacing a single-sentence mention.
- SSE keep-alive frames and the `keepAliveMs` option (default 15000, `0` disables), shipped in v1.30.0 and v2.
- v2-migration: "Beta.3 -> 2.0.0" section - the beta.5 wire realignment (`serverInfo` moves to result `_meta`, `clientInfo` optional, `SERVER_INFO_META_KEY`), schema consolidation into `core`, string-valued response cache (breaking for custom `ResponseCacheStore`), `preloadSchemas()`, lazy Ajv/wire schemas, auth-probe fix, draft-07/2019-09 dialect acceptance, `ConnectOptions.prior`, restored `Protocol` export.
- tool-schema-guide: v2 Zod guardrails (hard error on Zod 3, warning below 4.2.0, `fromJsonSchema()`); proxy/aggregator rule to strip `outputSchema` when re-listing upstream tools; middleware must spread the whole result rather than reconstruct it; per-tool cap mechanics (wire-level field, 500k clamp, text-only, bytes not code points); paging-over-truncation guidance; response-shape economy; duplicate-SDK-install diagnosis.
- security-auth: "Client Reality" section - path-specific `resource_metadata`, wildcard `.well-known` handlers, clients that omit the RFC 8707 `resource` parameter, silent degradation on audience misconfiguration, stale-refresh-token dead-ends.
- transport-patterns: transport-level rejections bypass application logging; exclude GET from request-rate metrics (SSE keep-alive dominates by ~2 orders of magnitude); 415 on non-JSON POSTs.
- Conformance suite as a runnable CLI (`npx @modelcontextprotocol/conformance server --url ...`), the SDK tier roster, and the `ext-tasks` repo as the canonical Tasks home.
- "Testing Against Each Era": the MCP Inspector is now three clients behind one binary (web / `--cli` / `--tui`) and **connects as `legacy` by default**, so a 2026-07-28 server tested without setting `protocolEra` shows an `initialize` handshake and looks broken when it isn't. Covers the `legacy`/`auto`/`modern` setting, why the default is deliberate, and the repo's composable test servers.
- "Direction: Active Working Groups": charter-level (no wire contract) summary of File Uploads (SEP-2356), Interceptors, Triggers/Events, Agents, Skills Over MCP (SEP-2640), and Server Card, each with why it matters to a server author.
- Pointer to the official `mcp-server-dev` plugin (`build-mcp-server` / `build-mcp-app` / `build-mcpb`) for scaffolding a server, as the complement to this decision reference.

### Changed
- **Breaking:** spec `2026-07-28` is released, not a locked Release Candidate; the SKILL.md section is re-tensed and re-scoped, with detail delegated to the new reference.
- **Breaking:** TypeScript SDK v2 is stable (`2.0.0`, nine packages cut in lockstep 2026-07-27); v1 is the legacy line at `1.30.0`, developed on the `v1.x` branch with bug and security fixes for at least 6 months.
- Extension negotiation moved from `initialize` to per-request `_meta["io.modelcontextprotocol/clientCapabilities"]`; the initialize-based JSON example is now labeled 2025-era.
- `transport-patterns.md` re-framed around the two eras - sessions, the GET stream, DELETE termination, and SSE resumability are scoped to the 2025-era wire.
- `server/discover` is MUST-implement for servers, MAY-call for clients.
- `-32000..-32019` is **legacy** (new implementations SHOULD NOT use it), not merely implementation-defined.
- Keep-alive is "encouraged", not SHOULD; Server Card path corrected to `GET <streamable-http-url>/server-card` with the catalog at `.well-known/mcp/catalog.json` (SEP-2127 still Draft).
- Elicitation/sampling reframed: on 2026-07-28 servers cannot send requests to clients, so both go through MRTR.

### Removed
- **Breaking:** `execution.taskSupport` - absent from the 2026-07-28 schema; the field is now scoped to 2025-11-25 only.
- The SEP-2260 bullet ("server-initiated requests only while processing a client request") - it never landed in the released spec, and MRTR made it moot.
- SEP-2350 and SEP-2351 citations - no such SEPs exist. SEP-2207 dropped from the 2026-07-28 additions list (Final, but not part of that revision).

### Fixed
- **`-32042` payment-code collision.** The released spec allocates `-32042` ("URL elicitation required", 2025-11-25 only) inside the spec-reserved `-32020..-32099` sub-range, where implementations MUST NOT emit undefined codes. Payment guidance no longer recommends `-32042`/`-32043`; it leads with the `isError` pattern and directs new codes outside `-32768..-32000`.
- Origin validation scoped to a **present and invalid** header - a blanket 403 on a missing `Origin` locks out shipping clients.
- `MCP-Protocol-Version` guidance corrected: there is no initialization on 2026-07-28 and the version rides `_meta`; accept a range of declared versions.
- Known SDK Bugs table: #1699 was fixed on the v2 line only (no v1 backport), #893 is open on both `main` and `v1.x` (with the dummy-registration workaround), #1596 gains the v2 `fromJsonSchema()` answer, and #702 is reframed as a permanent JSON Schema limitation rather than an open bug.
- Union-schema breakage confirmed still present on v1.30.0 (backport PR #2017 remains open).
- Stale "v2 pre-alpha" / "v2 alpha" / "2.0.0-beta.3" headings and the "npm `latest` resolves to a prerelease" note across references.
- Rewrote the frontmatter `description` to the capabilities/triggers/boundary structure: replaced the trailing subject-area keyword dump with natural prose (semantic matching makes the list redundant), dropped the version pins (no trigger value, and `metadata.upstream` already carries them), and added a boundary distinguishing this decision reference from server-scaffolding skills.

Verified against: @modelcontextprotocol/sdk@1.30.0, @modelcontextprotocol/server@2.0.0, @modelcontextprotocol/ext-apps@1.7.5, modelcontextprotocol-spec@2026-07-28

## [0.8.2] - 2026-07-24

### Added
- RFC 9207 `iss` client-interop footgun (SKILL.md Auth bullet + `references/security-auth.md` subsection): advertising `authorization_response_iss_parameter_supported: true` (Better-Auth's `@better-auth/oauth-provider` does by default, [PR #7669](https://github.com/better-auth/better-auth/pull/7669)) makes rmcp >= 1.8.0 ([rust-sdk PR #896](https://github.com/modelcontextprotocol/rust-sdk/pull/896)) set `require_issuer = true`; Codex 0.143-0.145 drops the callback `iss` ([openai/codex#33354](https://github.com/openai/codex/issues/33354)) and hard-fails login on a spec-correct server. Server-side mitigation: advertise the flag as `false` while still sending `iss`; plus the general "absorb client bugs server-side" principle.

## [0.8.1] - 2026-07-22

### Added

- skill-card.md release record following NVIDIA's skill-card format
- metadata.openclaw block (emoji, homepage, envVars) for ClawHub display

## [0.8.0] - 2026-07-10

### Added
- Spec-normative 405 rule for Streamable HTTP GET: a server not offering an SSE stream MUST return 405 Method Not Allowed. Hand-rolled stateless servers answering GET with an empty 200 send official-SDK clients into reconnect storms; the official TS client special-cases 405 as the benign no-stream signal, while any other non-OK status (including 406) throws. Also: stateless transport instances are single-use.
- "Result-size budgets": per-client caps table (Claude Code 25k tokens default via `MAX_MCP_OUTPUT_TOKENS`, per-tool `_meta["anthropic/maxResultSizeChars"]` up to 500k chars; Codex 10,000-byte default truncation, configurable via `tool_output_token_limit`; Gemini CLI 40,000-char default head/tail truncation), output-cap enforcement pattern (single backstop wrapper at the registration chokepoint, item-boundary trimming with cursor hint, JSON overflow envelope, never truncate `isError` results), and connection-level configuration via URL query params (`?tools=`, `?max_chars=`).
- 2025-11-25 tool-surface fields previously unmentioned: `icons` metadata (SEP-973), `execution.taskSupport` (`"forbidden"`/`"optional"`/`"required"`), and the `listChanged` capability + `notifications/tools/list_changed` paired with the dynamic tool loading advice.
- Non-text tool-result content types (`image`, `audio`, `resource_link`, embedded `resource`) with content annotations (`audience`, `priority`, `lastModified`), plus the image-returning tool pattern: downscaled `ImageContent` preview + text metadata + URL to the untouched original; never inline full-res base64.
- Forgiving input recovery principle in error handling: recover unambiguous inputs (URL vs bare handle, common param aliases) instead of erroring; reserve `isError` for genuine ambiguity with an actionable hint.
- OAuth ops gotcha: a server-side 500 on the token endpoint surfaces to MCP clients as a misleading "requires re-authorization" and stays latent until token refresh - monitor the token endpoint distinctly, gate deploys on pending migrations.
- RC deltas missing from the draft-direction list: SSE resumability/`Last-Event-ID` removed (SEP-2575); server-initiated requests only while processing a client request, now required (SEP-2260); `notifications/elicitation/complete` and `elicitationId` removed; sampling `includeContext` values deprecated (SEP-2596); auth hardening SEPs 837 (`application_type` at DCR), 2207 (refresh-token guidance), 2350 (scope accumulation during step-up), 2351 (`.well-known` suffix).
- v2-migration: "Beta.1 -> Beta.3 Changes" section - CJS builds restored (PR #2405), 415 for non-JSON POSTs + `isJsonContentType()` (PR #2441), HTTP 400 for post-dispatch -32021 (PR #2399), cross-bundle `instanceof` brands + `X.isInstance()` (PR #2384), session-ID hygiene on initialize (PR #2469), `inputRequired.elicit()` accepts Standard Schema/Zod (PR #2369), runtime-neutral `requireBearerAuth` + `oauthMetadataResponse` for web-standard hosts (PRs #2420/#2422), server-legacy deprecated and frozen at beta.2.
- Pointers: canonical SDK docs site (ts.sdk.modelcontextprotocol.io, /v2/), MCP Inspector/debugging guides, client-best-practices doc (progressive tool discovery, code mode/PTC), conformance suite + SDK tiers, Server Card WG (`.well-known/mcp.json`).

### Changed
- v2 pin beta.1 -> beta.3 (beta.2 2026-07-02, beta.3 2026-07-09); noted the npm `latest` dist-tag resolves to the beta, so a plain `npm install` gets the prerelease.
- v2 is no longer ESM-only: beta.2 ships CommonJS builds alongside ESM; runtime support documented as Node.js 20+/Bun/Deno.
- Softened the beta.1 "`CallToolResult.content` required at the wire boundary" claim: beta.3 normalizes legacy content-less results to `content: []` (2026-era wire schemas stay strict).
- Next spec reframed from unstamped draft to locked Release Candidate (locked 2026-05-21; final publishes 2026-07-28); section renamed "Spec 2026-07-28 RC Direction".
- MCP Apps client matrix expanded: Microsoft 365 Copilot, Cursor, Archestra.AI, PostHog Code; Archestra.AI is the first client with Enterprise-Managed Authorization.
- Tool naming rules attributed as spec SHOULD, not hard requirements.

### Fixed
- Corrected the stateless-transport GET gotcha (refuted against SDK source): `WebStandardStreamableHTTPServerTransport` returns 406 only when the Accept header lacks `text/event-stream`; a conforming GET opens a hanging 200 SSE stream (it never returns 405 for GET).
- Dead link `spec.modelcontextprotocol.io` (SSL failure) replaced with `modelcontextprotocol.io/specification/latest`.
- Dead IETF datatracker link for `draft-payment-transport-mcp` replaced with the self-published draft at paymentauth.org; added companion `-32043` "payment verification failed" code.
- SEP-2140 citation updated: issue closed 2026-01-23 in favor of spec PR #2145.

Verified against: @modelcontextprotocol/server@2.0.0-beta.3

## [0.7.1] - 2026-07-10

### Changed
- CHANGELOG preamble pinned to Keep a Changelog 2.0.0 (format unchanged; KaC 2.0.0 keeps existing changelogs valid).

## [0.7.0] - 2026-07-01

### Added
- New SKILL.md section "Other Server Primitives" covering core primitives the skill previously omitted (all grep-verified absent): **Prompts** (`prompts/list`/`get`, `registerPrompt`), **Resource Templates** (`resources/templates/list`, RFC 6570), protocol-level **Pagination** (opaque `cursor`/`nextCursor` on every `*/list`, distinct from in-tool `offset`/`limit`), **Completions** (`completion/complete` for prompt args + template vars), and **Cancellation** (`notifications/cancelled`).
- v2 migration ref: two new packages - `@modelcontextprotocol/server-legacy` (frozen v1 SSE transport + OAuth AS helpers, PR #2206) and `@modelcontextprotocol/codemod` (`npx @modelcontextprotocol/codemod@beta v1-to-v2 .`).
- New "Alpha -> Beta Changes (2.0.0-beta.1)" subsection in v2-migration.md: web-standards-only `createMcpHandler` + `toNodeHandler`, `serveStdio()`, `eraSupport` removed, `Ajv2020` default validator (true 2020-12), `CallToolResult.content` now required (missing -> -32602), `structuredContent` widened to `unknown`, error-code renumbering (-32020/-32021/-32022), TS>=6.0 needs `"types": ["node"]` (PR #2286, #2394).
- error-handling.md: note that a payment/auth challenge returned as `isError` rides HTTP 200 (not 401/402) - parse the JSON-RPC body, don't gate on status code.
- tool-schema-guide.md: client-side typing note that `CallToolResult`'s `[x: string]: unknown` index signature defeats narrowing on `result.content`.

### Changed
- v2 status corrected from "alpha only / 2.0.0-alpha.2" to **beta** (`2.0.0-beta.1`, npm `latest`, published 2026-06-30); stable v2 targeted to ship alongside the finalized spec on 2026-07-28. Updated Quick Reference, frontmatter description, v2 imports header, and v2-migration.md header + timeline.
- Spec Draft Direction: v2 beta.1 now fully implements the `2026-07-28` target wire contract (was "begun landing wire-contract types on main"); spec revision itself remains an undated draft. Added post-2026-06-10 draft deltas: `subscriptions/listen` replacing `resources/subscribe`/`unsubscribe` + the GET stream and removing `ping`/`logging/setLevel`/`notifications/roots/list_changed` (SEP-2575), required `resultType` + `InputRequiredResult` under MRTR (SEP-2322), error-code allocation/renumbering (PR #2907), OTel trace-context in `_meta` (SEP-414).
- Tasks: now the `io.modelcontextprotocol/tasks` extension; draft redesign replaces blocking `tasks/result` with polling `tasks/get` + `tasks/update`, drops `tasks/list`, allows unsolicited task handles (SKILL.md + extensions-registry.md).
- Enterprise-Managed Authorization extension marked **Stable** (was Draft; launched 2026-06-18).

Verified against: @modelcontextprotocol/server@2.0.0-beta.1

## [0.6.0] - 2026-06-10

### Added
- New section "Spec Draft Direction (post-2025-11-25, unreleased)" - the draft spec's stateless/sessionless overhaul: removal of the `initialize` handshake and `Mcp-Session-Id` (SEP-2575/2567, state via server-minted handles passed as tool args), `server/discover` RPC, Multi Round-Trip Requests replacing server-initiated `roots/list`/`sampling`/`elicitation` (SEP-2322), `subscriptions/listen` (SEP-2575), `CacheableResult`/`ttlMs`/`cacheScope` (SEP-2549), required `Mcp-Method`/`Mcp-Name` headers + `x-mcp-header` (SEP-2243), schema loosening to full JSON Schema 2020-12 / any-JSON structuredContent (SEP-2106). Formal feature-lifecycle deprecation of Roots/Sampling/Logging (SEP-2577) and the HTTP+SSE transport (SEP-2596); DCR deprecated in favor of Client ID Metadata Documents (PR #2858); `iss` validation / issuer-keyed credentials (SEP-2468/2352). Flagged as unreleased draft; the TS SDK has begun landing 2026-07-28 wire-contract types on `main` (#2252).
- `transport-patterns.md`: operational gotchas for stateless servers - the client's SSE-opening `GET /mcp` is rejected with 406 (can tear down some clients); only `JSON.parse` the POST body and route GET/DELETE straight to the transport.

### Changed
- Quick Reference "Next" column for Spec now points to the draft direction instead of "-".
- ext-apps pin 1.7.2 -> 1.7.4 (1.7.3 lazy-auth-server example; 1.7.4 npm-audit/transitive security bumps - "No SDK API changes in this release"). SDK v1.29.0 and server 2.0.0-alpha.2 re-confirmed as the latest published versions.

Verified against: @modelcontextprotocol/ext-apps@1.7.4

## [0.5.0] - 2026-06-05

### Added
- New section "Tool Result Delivery: `content` vs `structuredContent`" - the dual-channel shadowing footgun, prominent in SKILL.md. Empirically tested Claude Code 2.1.165 delivery matrix (via `claude -p --output-format=stream-json`): when both a text block and `structuredContent` are returned, the text block is silently dropped and `structuredContent` wins; `outputSchema` makes zero difference; `content: []` + `structuredContent` works (stringified into the content slot). Includes the maintainer confirmation (anthropics/claude-code#9962, intentional since Claude Code v2.0.21), the spec's no-precedence-rule gap (Discussion #1563, SEP-1624 -> SEP-2200), and a cross-client table (Claude Code/Codex CLI/VS Code Copilot/Goose shadow; Cursor/Claude.ai web/ChatGPT prefer content or both; Google ADK forwards both).
- Server-author DO/DON'T rule: never return divergent `content`/`structuredContent`; if emitting `structuredContent`, mirror identical bytes into a text block (the spec's backwards-compat SHOULD); prefer one channel per tool/mode; `outputSchema` does not change delivery.

### Changed
- `structuredContent` is not a separate typed channel to the model on Claude Code - it is stringified into the `tool_result` content slot at the same token cost as JSON-as-text. Corrected the Token Bloat Mitigation bullet and the reference's "Token Benefits" -> "Token Reality" to stop implying a free out-of-band channel.
- v2 `registerTool` example and the `tool-schema-guide.md` weather example now carry inline comments that both channels MUST hold identical bytes.

## [0.4.0] - 2026-05-21

### Added
- Advisory-deprecation note for Roots, Sampling, and Logging (SEP-2577, final 2026-05-15) - no wire changes, features stay functional for 1+ year.
- Schema rule: `outputSchema` / nested response objects that forward upstream API data should default to `.passthrough()`; keep `inputSchema` strict.

### Changed
- ext-apps pin 1.7.1 -> 1.7.2 (example/dependency maintenance; no App-class API changes).
- #1643 (`z.union()`/`z.discriminatedUnion()` empty schema): clarified the fix landed in the v2 line (PR #1796); the v1.x backport (PR #2017) is still open, so the bug is present on every released v1 version.
- Resource-not-found error code: spec standardized on `-32602` (SEP-2164, final 2026-05-18); `-32002` is the legacy code clients should still accept. Corrects the earlier "new -32002" wording.
- v2 stable timeline: removed the unreliable "Q3 2026" / contradictory "Q1 2026" dates; only `2.0.0-alpha.2` is published.
- Tasks: SEP-1686 superseded by SEP-2663 (final, 2026-05-15) - Tasks moved out of the core `2025-11-25` spec into an official extension (`tasks/get` / `tasks/update` / `tasks/cancel`).

Verified against: @modelcontextprotocol/sdk@1.29.0, @modelcontextprotocol/server@2.0.0-alpha.2, @modelcontextprotocol/ext-apps@1.7.2

## [0.3.1] - 2026-04-30

### Changed
- Display-name alignment (Wave 2 repo-wide pass); no content changes.

## [0.3.0] - 2026-04-29

### Added
- AJV strict-validation gotcha for `outputSchema` / `structuredContent` (server Zod strips, client AJV rejects unstripped extras), with operational note about cached schemas.
- Path-aware `WWW-Authenticate.resource_metadata` discovery requirement (RFC 9728 / RFC 8414 path-insertion).
- v2 alpha breaking changes: unknown-tool returns JSON-RPC `-32602`; resource-not-found uses new `-32002`; `WebSocketClientTransport` removed; `discoverOAuthServerInfo()` and `AuthProvider` interface in v2 client.
- `@modelcontextprotocol/fastify` middleware adapter to v2 package list.
- ext-apps v1.7.0 surface: `App.registerTool()` / `sendToolListChanged()` (WebMCP-style), `createSamplingMessage`, `allowUnsafeEval` for strict CSP.
- ext-apps SEP-1865 stable status (2026-01-26).
- IETF `-32042` "Payment Required" code (`draft-payment-transport-mcp-00`) as canonical payment-error pattern alongside the ecosystem `isError` convention.
- CVE-2026-0621 (UriTemplate ReDoS) and CVE-2026-25536 (cross-client response leak); minimum SDK `≥ v1.26.0` requirement.
- Stdio-config command-injection warning (OX Security 2026-04-15 disclosure).
- Token-audience pitfalls (collapsed audience, opaque-vs-JWT) commonly hit when wiring Better-Auth / Auth0 to MCP.

### Changed
- TS SDK v1 stable pin: 1.28.0 → 1.29.0.
- v2 status: "pre-alpha on `main`" → "alpha published as `2.0.0-alpha.2`".
- v2 schema rules: any Standard Schema library works (Zod v4, Valibot, ArkType); `zod` dropped from `peerDependencies`; `fromJsonSchema` adapter for raw JSON Schema.
- ext-apps `App` class API names corrected: `app.log` → `sendLog`, `openUrl` → `openLink`, `updateContext` → `updateModelContext`; expanded method list.
- ext-apps `registerAppResource` signature corrected to `(server, name, uri, config, readCallback)`.
- MCP Registry status: "preview, breaking changes possible" → "preview, API freeze v0.1 since 2025-10-24".

### Fixed
- Known SDK Bugs table: #1643 (`z.discriminatedUnion()` empty schema) marked **Fixed on `main`** (closed 2026-03-30); flat-object workaround still useful for v1.x.
- Known SDK Bugs table: #1699 (transport closure stack overflow) marked **Fixed in PR #1788** (closed 2026-04-02).
- Known SDK Bugs table: #1619 (HTTP/2 + SSE Content-Length) marked **Closed** - reclassified as upstream `@hono/node-server#266`.
- Removed incorrect PR #1075 citation for `error.data` loss (that PR is a TS-Go check script); reframed as ecosystem-observed SDK behavior.

### Removed
- Stale "SDK v1 = Zod v3" rule and "Zod v4 Incompatibility (#925)" section - issue closed 2025-11-21; v1.23+ accepts Zod v3 or v4.

Verified against: @modelcontextprotocol/sdk@1.29.0, @modelcontextprotocol/server@2.0.0-alpha.2, @modelcontextprotocol/ext-apps@1.7.1

## [0.2.1] - 2026-04-09
- Initial CHANGELOG; tracking established.
