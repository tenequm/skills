# Rust SDK (rmcp)

Setup, schemas, errors, security defaults and open bugs of the official [rust-sdk](https://github.com/modelcontextprotocol/rust-sdk), checked on **rmcp 3.17.1** (2026-12-28, Rust >= 1.88). The rules in `SKILL.md` apply unchanged; this file holds what is specific to Rust.

## Table of Contents
- [What Surprises People](#what-surprises-people)
- [Server Example](#server-example)
- [HTTP Service](#http-service)
- [Schemas](#schemas)
- [Results and Errors](#results-and-errors)
- [Security](#security)
- [Other Features](#other-features)
- [Testing](#testing)
- [Breaking Changes and Open Bugs](#breaking-changes-and-open-bugs)

## What Surprises People

- **A public hostname gets `403` until you call `with_allowed_hosts`.** Only loopback names are allowed by default (since 1.4.0).
- **2025-era clients get sessions by default**, which breaks deployments with several replicas (`404 Session not found` when a request reaches another replica). Use `with_legacy_session_mode(false)`; it also avoids every open session bug below. 2026-07-28 is always stateless.
- **A tagged enum as the root `Parameters<T>` compiles, then breaks the whole server**: every `tools/list` and `tools/call` answers `-32603`. Use a flat struct. One test that calls `tools/list` catches it.
- **The published schema is not enforced.** Only serde checks arguments: `range(max = 50)` tells the model the limit, and the handler still receives 500. Check it yourself.
- **Unknown arguments are silently ignored** without `#[serde(deny_unknown_fields)]`.
- **All five protocol revisions are advertised by default**, so an upgrade can put you on 2026-07-28. To restrict them, override `supported_protocol_versions()`; `protocol_version` in `get_info()` restricts nothing.

## Server Example

HTTP and stdio, both eras; compiled and tested on 3.17.1.

```toml
[dependencies]
rmcp = { version = "3.17.1", features = ["transport-io", "transport-streamable-http-server"] }
schemars = "1"
serde = { version = "1", features = ["derive"] }
anyhow = "1"
axum = "0.8"
tokio = { version = "1", features = ["macros", "rt-multi-thread", "net", "signal", "time"] }
tokio-util = "0.7"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
```

```rust
use rmcp::{
    ServerHandler, ServiceExt,
    handler::server::wrapper::{Json, Parameters},
    schemars, tool, tool_handler, tool_router,
    transport::{
        stdio,
        streamable_http_server::{
            StreamableHttpServerConfig, StreamableHttpService, session::never::NeverSessionManager,
        },
    },
};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use tokio::signal::unix::{SignalKind, signal};

#[derive(Clone, Copy, Default, Deserialize, schemars::JsonSchema)]
#[serde(rename_all = "snake_case")]
#[schemars(inline)] // no $ref/$defs in the published schema
enum Sort {
    #[default]
    Relevance,
    Newest,
}

fn default_limit() -> i64 {
    10
}

#[derive(Deserialize, schemars::JsonSchema)]
#[serde(deny_unknown_fields)] // publishes additionalProperties: false AND rejects typos
struct SearchArgs {
    /// Words to look for in the documents.
    query: String,
    /// Result order.
    #[serde(default)]
    sort: Sort,
    /// Maximum results, 1-50.
    #[serde(default = "default_limit")]
    #[schemars(range(min = 1, max = 50))] // published only: check it in the handler too
    limit: i64,
}

#[derive(Serialize, schemars::JsonSchema)]
struct SearchResult {
    titles: Vec<String>,
    has_more: bool,
}

struct State {
    docs: Vec<String>,
}

#[derive(Clone)]
struct Docs {
    state: Arc<State>, // shared: the handler struct is rebuilt for every stateless request
}

#[tool_router]
impl Docs {
    /// Search the documents by keyword. Returns matching titles.
    #[tool(title = "Search documents", annotations(read_only_hint = true, open_world_hint = false))]
    async fn docs_search(
        &self,
        Parameters(args): Parameters<SearchArgs>,
    ) -> Result<Json<SearchResult>, String> {
        // Err(String) becomes an isError result; Err(ErrorData) is a protocol error, which clients may hide.
        if !(1..=50).contains(&args.limit) {
            return Err(format!(
                "limit must be between 1 and 50, got {}. Retry with limit=50.",
                args.limit
            ));
        }
        let query = args.query.to_lowercase();
        let mut hits: Vec<String> =
            self.state.docs.iter().filter(|d| d.to_lowercase().contains(&query)).cloned().collect();
        if matches!(args.sort, Sort::Newest) {
            hits.reverse();
        }
        let has_more = hits.len() > args.limit as usize;
        hits.truncate(args.limit as usize);
        Ok(Json(SearchResult { titles: hits, has_more }))
    }
}

#[tool_handler(name = "docs-mcp", instructions = "Read-only document search. Start with docs_search.")]
impl ServerHandler for Docs {}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    tracing_subscriber::fmt()
        .with_env_filter(tracing_subscriber::EnvFilter::from_default_env())
        .with_writer(std::io::stderr) // stdout is the protocol channel on stdio
        .init();
    let state = Arc::new(State {
        docs: ["Rust guide", "Rust async book", "Go tour"].map(String::from).to_vec(),
    });

    if std::env::args().any(|a| a == "--stdio") {
        Docs { state }.serve(stdio()).await?.waiting().await?;
        return Ok(());
    }

    let ct = tokio_util::sync::CancellationToken::new();
    let service = StreamableHttpService::new(
        move || Ok(Docs { state: state.clone() }),
        Arc::new(NeverSessionManager::default()),
        StreamableHttpServerConfig::default()
            .with_legacy_session_mode(false) // 2025-era clients are stateless too
            .with_json_response(true)
            .with_allowed_hosts(["localhost", "127.0.0.1", "mcp.example.com"])
            .with_allowed_origins(["https://app.example.com:443"]) // empty list = no Origin check
            .with_cancellation_token(ct.child_token()),
    );
    let app = axum::Router::new().route_service("/mcp", service);
    let addr = std::env::var("ADDR").unwrap_or_else(|_| "127.0.0.1:8000".into());
    let listener = tokio::net::TcpListener::bind(addr).await?;
    axum::serve(listener, app)
        .with_graceful_shutdown(async move {
            let mut term = signal(SignalKind::terminate()).expect("SIGTERM handler"); // what Kubernetes sends
            tokio::select! { _ = term.recv() => {}, _ = tokio::signal::ctrl_c() => {} }
            // Cancelling also aborts running calls, so give them time first. It ends open SSE streams,
            // which would otherwise hold up the shutdown.
            tokio::spawn(async move {
                tokio::time::sleep(std::time::Duration::from_secs(10)).await;
                ct.cancel();
            });
        })
        .await?;
    Ok(())
}
```

## HTTP Service

- **State**: stateless mode builds the handler struct for every request, so shared state lives in an `Arc` outside it.
- **The router is rebuilt on every list and call** by default. For many tools, keep it in a static: `static ROUTER: LazyLock<ToolRouter<Docs>> = LazyLock::new(Docs::tool_router);` with `#[tool_handler(router = ROUTER)]`.
- **Stateless GET and DELETE** answer `405` on their own. OPTIONS does too: browser clients need a CORS layer.
- **`Accept`** must name both `application/json` and `text/event-stream`; `*/*` gets `406`. Bodies over 4 MiB get `413`.
- **`with_json_response(true)`** still switches to SSE when the handler sends progress first.
- **On 2026-07-28 a slow tool sends no byte until its first message**, in SSE mode too. Send progress early (see "Long-running tools" in `SKILL.md`).
- **Shutdown**: give the service `ct.child_token()`. Cancelling `ct` ends open streams **and aborts running calls** (the client gets a `500`), so cancel it only after a drain period, as in the example. The process still exits as soon as nothing is open. Handle SIGTERM: `ctrl_c()` alone misses it.
- **stdio**: `tracing_subscriber` writes to stdout by default, which corrupts the protocol. Since **3.5.1** the server survives a malformed request before `initialize`; older versions exit. Put `rmcp = "3.5.1"` or later in `Cargo.toml`, not only in the lock file.

## Schemas

| Rust | Published |
|---|---|
| `///` on a field | `description` (blank lines and indentation are lost, [#1806](https://github.com/modelcontextprotocol/rust-sdk/issues/1806); use `description = "..."` for formatted text) |
| `Option<T>` input | optional, `["string","null"]` |
| `Option<T>` output | **required** and nullable, unless `skip_serializing_if` |
| `u32`, `usize`, `i64` | `format: uint32`, `uint`, `int64`; unsigned adds `minimum: 0` |
| enum | `$ref` into `$defs`; `#[schemars(inline)]` inlines it |
| enum with a doc comment per variant | `oneOf` of `const` |
| `serde_json::Value` | `true` |
| `range`, `length` | the limits, **published only** |
| tool without arguments | an open object; for a closed one take `Parameters<Empty>` with `deny_unknown_fields` |

Claude Code 2.1.358 loaded tools with every form above.

**Aliases**: `#[serde(alias = "max_results")]` accepts another name without publishing it, also with `deny_unknown_fields`. The error for an unknown argument already lists the accepted names, aliases included. A wrong type gives an error without the field name (`invalid type: string "5", expected u32`).

## Results and Errors

| You return | The client gets |
|---|---|
| `Json<T>` | `structuredContent`, the same JSON as text, and an `outputSchema` |
| `String` | text only |
| `Err(String)`, `Err(Json<T>)`, `CallToolResult::error(..)` | `isError: true` |
| `Err(ErrorData)` | a **protocol error** with code and `data`. Claude Code 2.1.358 shows the message; other clients may not |
| arguments that fail to deserialize | `isError: true` (since 1.8.0) |
| a panic | `-32603 request handler panicked` (since 3.17.1; before, no answer at all) |

Default to `Result<Json<T>, String>`. Wrap lists in a struct: with `Json<Vec<_>>` 2025-era clients lose the schema and the structured result. rmcp does not check results against `outputSchema`.

## Security

**Version floor: 3.6.0 for a server, 3.9.0 if you also use the client.**

| Advisory | Side | Affected | Fixed |
|---|---|---|---|
| GHSA-89vp-x53w-74fx / CVE-2026-42559: DNS rebinding | server | < 1.4.0 | 1.4.0 |
| GHSA-9pj6-vhgr-3mwh / CVE-2026-63128: session leak, denial of service | server | <= 1.7.0 | 2.0.0 |
| GHSA-4432-vg92-fqh6: schema cache, denial of service | server | >= 3.0.0, < 3.6.0 | 3.6.0 |
| GHSA-c9xm-49cp-xcr9: metadata SSRF | client | <= 1.8.0 | 2.0.0 |
| GHSA-33f5-2c5q-wgwj / CVE-2026-63127: resource not validated | client | <= 1.8.0 | 2.0.0 |
| GHSA-9g45-5xwm-f3wc / CVE-2026-64684: headers leak on redirect | client | <= 1.7.0 | 2.1.0 |
| GHSA-5p52-q7pq-9fq2: SSRF filter bypass | client | 2.0.0-3.6.0 | 3.7.0 |
| GHSA-c9f9-cp8h-jcj5: unbounded response body | client | 0.2.0 to < 3.9.0 | 3.9.0 |

Details: [published advisories](https://github.com/modelcontextprotocol/rust-sdk/security/advisories).

- **Origin is not checked by default.** Set `with_allowed_origins(["https://app.example.com:443"])` with the port, or `enforce_origin_validation()` to reject every present Origin. A missing Origin passes.
- **The `auth` feature is for clients.** There is no server-side token check, audience check or resource metadata: write axum or tower middleware and send `WWW-Authenticate` yourself. Do not copy the OAuth server examples ([#1739](https://github.com/modelcontextprotocol/rust-sdk/issues/1739)).
- **Identity in a tool**: middleware calls `req.extensions_mut().insert(User(..))`, and the tool takes `Extension(parts): Extension<http::request::Parts>` and reads `parts.extensions.get::<User>()`. On stdio that extractor fails, so use `RequestContext` and an `Option` when you serve both.

## Other Features

- **Progress**: `ctx.meta.get_progress_token()`, then `ctx.peer.notify_progress(ProgressNotificationParam::new(token, n))`.
- **Cancellation**: `ctx.ct`, or a `CancellationToken` parameter. A disconnect fires it on 2026-07-28, and for 2025-era clients only with `with_legacy_session_mode(false)`.
- **Elicitation**: return `InputRequiredResult` and read the retry through the `InputResponses` and `RequestState` extractors. **There is no shim for 2025-era clients**: they get a protocol error, so branch on `ctx.protocol_version()`. Check `ctx.client_capabilities()` yourself ([#1772](https://github.com/modelcontextprotocol/rust-sdk/issues/1772)).
- **Paging of lists**: the macro puts everything on one page, sorted by name. For pages or cache hints, write `list_tools` by hand; the macro keeps yours.
- **Cache hints**: the macro sends `ttlMs: 0` and `cacheScope: "public"` on 2026-07-28. For a list that depends on the caller, use a hand-written `list_tools` with `.with_cache_scope(..)` set to `Private`. A hand-written list without hints is sent as `private` since 3.5.1.
- **Tasks**: `enable_tasks()` plus `task_manager::TaskManager`, in-process only. Call `enable_extensions_with` before it, or it erases tasks ([#1738](https://github.com/modelcontextprotocol/rust-sdk/issues/1738)).
- **Per-tool `_meta`**: `meta = MetaObject(object(json!({"anthropic/maxResultSizeChars": 200000})))` in `#[tool(...)]`.

## Testing

An in-memory pipe covers both eras. Add rmcp's `client` feature and `serde_json` as dev-dependencies, and call this once with `ClientLifecycleMode::Initialize` and once with `ClientLifecycleMode::Discover { preferred_versions: vec![ProtocolVersion::V_2026_07_28] }`:

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use rmcp::{ClientLifecycleMode, ClientServiceExt, model::*, object};

    async fn check(mode: ClientLifecycleMode) {
        let (server_io, client_io) = tokio::io::duplex(64 * 1024);
        let state = Arc::new(State { docs: vec!["Rust guide".into(), "Rust async".into()] });
        tokio::spawn(async move { Docs { state }.serve(server_io).await.unwrap().waiting().await });
        let client = ClientConfig::default().serve_with_lifecycle(client_io, mode).await.unwrap();
        let tools = client.list_all_tools().await.unwrap();
        assert_eq!(tools[0].input_schema["additionalProperties"], serde_json::json!(false));
        let bad = client
            .call_tool(CallToolRequestParams::new("docs_search").with_arguments(object!({"query": "rust", "limit": 500})))
            .await
            .unwrap();
        assert_eq!(bad.is_error, Some(true));
    }

    #[tokio::test]
    async fn both_eras() {
        check(ClientLifecycleMode::Initialize).await;
        check(ClientLifecycleMode::Discover { preferred_versions: vec![ProtocolVersion::V_2026_07_28] }).await;
    }
}
```

## Breaking Changes and Open Bugs

| Version | Change |
|---|---|
| 1.4.0 | Host check on by default: public servers start answering `403` |
| 1.8.0 | bad arguments become `isError` instead of a protocol error |
| 2.0 ([guide](https://github.com/modelcontextprotocol/rust-sdk/discussions/926)) | `Content` became `ContentBlock`; wire structs are built with `::new().with_*()` |
| 3.0 ([guide](https://github.com/modelcontextprotocol/rust-sdk/discussions/969)) | advertises 2026-07-28; `stateful_mode` became `legacy_session_mode`; tasks API replaced |
| 3.9.0 | `Option` fields in output schemas became required |

**Open session bugs, all avoided without sessions**: ended sessions are never freed ([#1798](https://github.com/modelcontextprotocol/rust-sdk/issues/1798)), one unread stream blocks a session ([#1682](https://github.com/modelcontextprotocol/rust-sdk/issues/1682)), sessions slow down as they age ([#1764](https://github.com/modelcontextprotocol/rust-sdk/issues/1764)), requests can hang when the worker exits ([#1733](https://github.com/modelcontextprotocol/rust-sdk/issues/1733)).

**Open elsewhere**: on stdio a message with a lone surrogate escape gets no answer ([#1776](https://github.com/modelcontextprotocol/rust-sdk/issues/1776)); adding or removing routes does not notify clients, only `enable_route`/`disable_route` do ([#1788](https://github.com/modelcontextprotocol/rust-sdk/issues/1788)).
