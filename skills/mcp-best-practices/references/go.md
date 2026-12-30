# Go SDK

Setup, schemas, errors, security defaults and open bugs of the official [go-sdk](https://github.com/modelcontextprotocol/go-sdk), checked on **v1.9.1** (2026-12-07, Go >= 1.25). The rules in `SKILL.md` apply unchanged; this file holds what is specific to Go. [`mark3labs/mcp-go`](https://github.com/mark3labs/mcp-go) is a different library with a different API.

## Table of Contents
- [What Surprises People](#what-surprises-people)
- [Server Example](#server-example)
- [HTTP Handler](#http-handler)
- [Schemas](#schemas)
- [Results and Errors](#results-and-errors)
- [Security](#security)
- [Other Features](#other-features)
- [Testing](#testing)
- [Open Bugs](#open-bugs)

## What Surprises People

- **HTTP serves 2026-07-28 only with `Stateless: true`.** With the default handler a modern client silently falls back to 2025-11-25. stdio serves both eras with no option.
- **Share one `*mcp.Server`.** The TypeScript rule "fresh server per request" does not apply: *"It is OK for getServer to return the same server multiple times"*. Build one per request only to vary the tools per caller, and then share a `mcp.NewSchemaCache()` through `ServerOptions.SchemaCache`.
- **A panic in a tool handler kills the whole process**, over HTTP too. Recover in middleware (in the example below). Goroutines you start need their own recover.
- **Lists are cached as `public` by default.** Set `private` through `ServerOptions.SetCacheable` when a list or resource depends on the caller. That hook must not call back into the server, or it deadlocks.
- **The client tries 2026-07-28 first**, then falls back to `initialize`. Pin with `ClientSessionOptions{ProtocolVersion: "2025-11-25"}`.

## Server Example

HTTP and stdio, both eras; vetted and tested with `-race`. Setup: `go get github.com/modelcontextprotocol/go-sdk@v1.9.1 && go mod tidy`.

```go
package main

import (
	"context"
	"errors"
	"flag"
	"fmt"
	"log"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"runtime/debug"
	"syscall"
	"time"

	"github.com/google/jsonschema-go/jsonschema"
	"github.com/modelcontextprotocol/go-sdk/mcp"
)

type SearchInput struct {
	Query string `json:"query" jsonschema:"Words to look for in the documents"`
	Kind  string `json:"kind,omitempty" jsonschema:"Document type to search (default guide)"`
	Limit int    `json:"limit,omitempty" jsonschema:"Max results, 1-50 (default 10)"`
}

type Hit struct {
	ID    string `json:"id"`
	Title string `json:"title"`
}

type SearchOutput struct {
	Results []Hit `json:"results"`
	HasMore bool  `json:"has_more"`
}

func searchDocs(ctx context.Context, _ *mcp.CallToolRequest, in SearchInput) (*mcp.CallToolResult, SearchOutput, error) {
	if len(in.Query) < 3 {
		// A plain error becomes an isError result, so the model reads this text.
		return nil, SearchOutput{}, fmt.Errorf("query %q is too short: use at least 3 characters, for example \"oauth\"", in.Query)
	}
	out := SearchOutput{Results: []Hit{}} // not nil, or it is published as null
	for i := range in.Limit {
		out.Results = append(out.Results, Hit{ID: fmt.Sprintf("%s-%d", in.Kind, i+1), Title: in.Query})
	}
	return nil, out, ctx.Err() // nil result: the SDK fills content and structuredContent
}

func newServer(logger *slog.Logger) *mcp.Server {
	schema, err := jsonschema.For[SearchInput](nil)
	if err != nil {
		log.Fatal(err)
	}
	// The jsonschema tag holds only a description: set enums, limits and defaults here.
	schema.Properties["kind"].Enum = []any{"guide", "reference"}
	schema.Properties["kind"].Default = []byte(`"guide"`)
	limit := schema.Properties["limit"]
	limit.Minimum, limit.Maximum, limit.Default = jsonschema.Ptr(1.0), jsonschema.Ptr(50.0), []byte(`10`)

	s := mcp.NewServer(&mcp.Implementation{Name: "docs", Version: "1.0.0"}, &mcp.ServerOptions{
		Instructions: "Document search. Use search_docs to find documents.",
		Logger:       logger,
		// A fixed tool list: no "logging", and no listChanged streams that hold up shutdown.
		Capabilities: &mcp.ServerCapabilities{Tools: &mcp.ToolCapabilities{}},
	})
	mcp.AddTool(s, &mcp.Tool{
		Name:        "search_docs",
		Title:       "Search documents",
		Description: "Search documents by keyword. Returns ids and titles.",
		InputSchema: schema,
		Annotations: &mcp.ToolAnnotations{ReadOnlyHint: true, OpenWorldHint: jsonschema.Ptr(false)},
	}, searchDocs)
	s.AddReceivingMiddleware(recoverPanics)
	return s
}

// recoverPanics keeps one bad call from killing the process: the SDK does not recover.
func recoverPanics(next mcp.MethodHandler) mcp.MethodHandler {
	return func(ctx context.Context, method string, req mcp.Request) (res mcp.Result, err error) {
		defer func() {
			if p := recover(); p != nil {
				slog.Error("handler panic", "method", method, "panic", p, "stack", string(debug.Stack()))
				res, err = nil, errors.New("internal error")
			}
		}()
		return next(ctx, method, req)
	}
}

func main() {
	addr := flag.String("http", "", "HTTP address, for example 127.0.0.1:8080 (default: stdio)")
	flag.Parse()
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()
	logger := slog.New(slog.NewTextHandler(os.Stderr, &slog.HandlerOptions{Level: slog.LevelWarn})) // never stdout
	server := newServer(logger)

	if *addr == "" {
		if err := server.Run(ctx, &mcp.StdioTransport{}); err != nil && !errors.Is(err, context.Canceled) {
			log.Fatal(err)
		}
		return
	}

	handler := mcp.NewStreamableHTTPHandler(func(*http.Request) *mcp.Server { return server }, &mcp.StreamableHTTPOptions{
		Stateless:                    true, // required to serve 2026-07-28 over HTTP
		PropagateRequestCancellation: true,
		Logger:                       logger,
	})
	mux := http.NewServeMux()
	mux.Handle("/mcp", http.NewCrossOriginProtection().Handler(handler))
	srv := &http.Server{Addr: *addr, Handler: mux, ReadHeaderTimeout: 10 * time.Second}
	go func() {
		if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
			log.Fatal(err)
		}
	}()
	<-ctx.Done()
	sctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err := srv.Shutdown(sctx); err != nil {
		srv.Close() // open subscriptions/listen streams never go idle
	}
}
```

On a public address add a `Host` check, authentication, and `AddTrustedOrigin` for your own web clients.

## HTTP Handler

- **`getServer(*http.Request)`** runs for each request when stateless and once per new session otherwise. Returning nil gives `400`.
- **Stateless GET and DELETE** answer `405` on their own. OPTIONS does too, and there are no CORS headers: browser clients need CORS middleware.
- **`Accept`** must cover both `application/json` and `text/event-stream` (`*/*` passes), or the answer is `400`. A non-JSON body gets `415`; a body over 4 MiB gets `413` (`MaxRequestBodyBytes`).
- **`JSONResponse: true` drops progress.** The default SSE response delivers it and writes a keep-alive comment every 30 s (`StreamKeepAlive`), so prefer it for slow tools.
- **`SessionTimeout: 0` (the default) never closes idle sessions.** Set it if you run stateful.
- **Avoid `http.Server.WriteTimeout`**: it cuts slow calls off with `EOF`. Use `ReadHeaderTimeout`.
- **Shutdown**: the handler has no `Close` ([#440](https://github.com/modelcontextprotocol/go-sdk/issues/440)). `Shutdown` waits for open `subscriptions/listen` streams until its deadline, so call `srv.Close()` after it. With `Tools: &mcp.ToolCapabilities{}` (no `listChanged`) no such stream stays open.
- **A disconnect does not cancel the handler** unless `PropagateRequestCancellation: true`, and then only on 2026-07-28.

## Schemas

`mcp.AddTool[In, Out]` infers both schemas, applies defaults and validates. **The low-level `Server.AddTool` validates nothing.**

| Go | Published |
|---|---|
| no `omitempty`/`omitzero` | in `required`, **even a pointer** |
| `*int` | `["null","integer"]` |
| `[]T` | `["null","array"]` |
| struct | `additionalProperties: false`, nested too |
| `struct{}` | a closed schema: right for tools without arguments |
| `time.Time` | `string` without a `format`; a bad value gives an unhelpful error, so take a string and parse it yourself |
| `time.Duration` | `integer` (nanoseconds) |
| `json.RawMessage`, `[]byte` | **an array of integers, which is wrong**: use `any`, or map the type in `ForOptions.TypeSchemas` |
| field without a `json` tag | the Go field name |

- **The `jsonschema` tag is only a description.** `jsonschema:"enum=a"` panics at registration. Set enums, limits and defaults on the result of `jsonschema.For[T]`, as in the example.
- **Also panics at registration**: a recursive type ([#749](https://github.com/modelcontextprotocol/go-sdk/issues/749)), a non-object `In`, a default that fails its own schema.
- **Keep both schema roots objects.** A slice as `Out` publishes `["null","array"]`, which 2025-era clients cannot use ([#1188](https://github.com/modelcontextprotocol/go-sdk/issues/1188)).
- **Unknown arguments are rejected**, but the message names only the bad one. This middleware lists the valid names and accepts unpublished aliases. Tested in both eras; `schemas` maps each tool name to the `InputSchema` you registered:

```go
// Unpublished names that agents send, per tool.
var aliases = map[string]map[string]string{"search_docs": {"q": "query", "max_results": "limit"}}

// fixArguments renames known aliases and lists the valid names when an argument is unknown.
func fixArguments(schemas map[string]*jsonschema.Schema) mcp.Middleware {
	return func(next mcp.MethodHandler) mcp.MethodHandler {
		return func(ctx context.Context, method string, req mcp.Request) (mcp.Result, error) {
			call, ok := req.(*mcp.CallToolRequest)
			if !ok || schemas[call.Params.Name] == nil {
				return next(ctx, method, req)
			}
			var args map[string]json.RawMessage
			if json.Unmarshal(call.Params.Arguments, &args) != nil {
				return next(ctx, method, req) // the SDK reports malformed arguments
			}
			valid := schemas[call.Params.Name].Properties
			for name, value := range args {
				if valid[name] != nil {
					continue
				}
				target, known := aliases[call.Params.Name][name]
				if _, taken := args[target]; !known || taken {
					return &mcp.CallToolResult{IsError: true, Content: []mcp.Content{&mcp.TextContent{Text: fmt.Sprintf(
						"unknown argument %q. Valid arguments: %s", name, strings.Join(slices.Sorted(maps.Keys(valid)), ", "))}}}, nil
				}
				delete(args, name)
				args[target] = value
			}
			call.Params.Arguments, _ = json.Marshal(args)
			return next(ctx, method, req)
		}
	}
}
```

Register it with `s.AddReceivingMiddleware(recoverPanics, fixArguments(schemas))`; the first one runs outermost.

## Results and Errors

| You return | The client gets |
|---|---|
| typed `Out`, nil result | `structuredContent` plus the same JSON as text |
| typed `Out` and your own `Content` | both, **possibly different**: see "Text and structured results" in `SKILL.md` |
| `Out` declared as `any`, `&mcp.CallToolResult{Content: ...}, nil, nil` | text only, no `outputSchema` |
| a plain `error` | `isError: true` with `err.Error()` as text. Never return raw internal errors |
| `*jsonrpc.Error` returned directly | a protocol error. Wrapped with `%w` it becomes `isError` |
| result with `IsError: true`, `Content`, `StructuredContent`, and a nil error | all of it, for structured errors such as payment challenges |
| output that fails its schema or cannot be marshaled | a protocol error the model may never see |
| any error from the low-level `Server.AddTool` | a protocol error |

**A nil slice is published as `null`**: start with `[]T{}`.

## Security

**Version floor: server >= 1.4.1, client >= 1.9.0.** All five [advisories](https://github.com/modelcontextprotocol/go-sdk/security/advisories):

| Advisory | Affected | Issue |
|---|---|---|
| [GHSA-wvj2-96wp-fq3f](https://github.com/modelcontextprotocol/go-sdk/security/advisories/GHSA-wvj2-96wp-fq3f) / CVE-2026-27896 | < 1.3.1 | JSON keys matched case-insensitively |
| [GHSA-xw59-hvm2-8pj6](https://github.com/modelcontextprotocol/go-sdk/security/advisories/GHSA-xw59-hvm2-8pj6) / CVE-2026-34742 | < 1.4.0 | DNS rebinding protection off by default |
| [GHSA-89xv-2j6f-qhc8](https://github.com/modelcontextprotocol/go-sdk/security/advisories/GHSA-89xv-2j6f-qhc8) / CVE-2026-33252 | <= 1.4.0 | cross-site tool execution |
| [GHSA-q382-vc8q-7jhj](https://github.com/modelcontextprotocol/go-sdk/security/advisories/GHSA-q382-vc8q-7jhj) | <= 1.4.0 | null character in key matching |
| [GHSA-gmc3-mcxv-gqgv](https://github.com/modelcontextprotocol/go-sdk/security/advisories/GHSA-gmc3-mcxv-gqgv) | client < 1.9.0 | cross-origin redirects followed |

- **Origin is not checked.** Wrap the handler in the standard library's `http.NewCrossOriginProtection()`: a foreign Origin gets `403`, a missing one passes.
- **Host is checked only on loopback.** A tunnel or sidecar that forwards a public `Host` to `127.0.0.1` therefore gets `403`: rewrite the header, or check it yourself and set `DisableLocalhostProtection`. On other addresses nothing checks it.
- **`auth.RequireBearerToken` never checks the audience**, and `TokenInfo` has no field for it. Compare `aud` in your `TokenVerifier` and return an error wrapping `auth.ErrInvalidToken`. A missing `Expiration` gives `401`.
- **Other verifier errors are sent to the unauthenticated caller as text** with a `500`. Return a generic error until the fix ([#1581](https://github.com/modelcontextprotocol/go-sdk/pull/1581), unreleased) ships.
- Set `TokenInfo.UserID` to bind sessions to a user, read the token at `req.Extra.TokenInfo`, and serve metadata with `auth.ProtectedResourceMetadataHandler`.

## Other Features

- **Progress**: use the handler's `ctx` (with `context.Background()` it is not delivered), and only when `req.Params.GetProgressToken() != nil`.
- **Elicitation**: return `InputRequests` in the result and read `req.Params.InputResponses` on the retry. `req.Session.Elicit` fails on 2026-07-28. **A 2025-era client on a stateless server gets a protocol error**, so accept a `confirm` argument too.
- **Paging of lists** is automatic (`PageSize` 1000, sorted by name). `cs.Tools(ctx, nil)` walks every page.
- **Tool changes**: `AddTool`/`RemoveTools` on the shared server notifies listeners in this process only.
- **Extensions**: `ServerCapabilities.AddExtension`; `mcp.AddReceivingCustomMethod` for new methods. No Tasks ([#626](https://github.com/modelcontextprotocol/go-sdk/issues/626)) or MCP Apps helper yet.
- **Logs**: `ServerOptions.Logger`, on stderr. A stateless server logs a session start and end for every request at info; `MCPGODEBUG=demotesessionlifecyclelog=1` lowers that.

## Testing

`mcp.NewInMemoryTransports()` covers both eras but has no HTTP headers. For the full path, use `httptest` once per era, and run with `-race` because handlers of a shared server run concurrently:

```go
func TestBothEras(t *testing.T) {
	s := newServer(slog.New(slog.NewTextHandler(io.Discard, nil)))
	ts := httptest.NewServer(mcp.NewStreamableHTTPHandler(func(*http.Request) *mcp.Server { return s },
		&mcp.StreamableHTTPOptions{Stateless: true}))
	defer ts.Close()
	for _, version := range []string{"2025-11-25", "2026-07-28"} {
		t.Run(version, func(t *testing.T) {
			c := mcp.NewClient(&mcp.Implementation{Name: "test", Version: "1"}, nil)
			cs, err := c.Connect(context.Background(), &mcp.StreamableClientTransport{Endpoint: ts.URL},
				&mcp.ClientSessionOptions{ProtocolVersion: version})
			if err != nil {
				t.Fatal(err)
			}
			defer cs.Close()
			if got := cs.InitializeResult().ProtocolVersion; got != version {
				t.Fatalf("negotiated %s, want %s", got, version)
			}
			res, err := cs.CallTool(context.Background(), &mcp.CallToolParams{Name: "search_docs", Arguments: map[string]any{"query": "ab"}})
			if err != nil || !res.IsError {
				t.Fatalf("want an isError result, got %+v, %v", res, err)
			}
		})
	}
}
```

## Open Bugs

| Issue | Effect |
|---|---|
| [#1061](https://github.com/modelcontextprotocol/go-sdk/issues/1061) | stdio drops responses when stdin closes right after the request: `echo ... \| server` prints nothing. Keep stdin open in smoke tests |
| [#1209](https://github.com/modelcontextprotocol/go-sdk/issues/1209) | one malformed line on stdio ends the session |
| [#1310](https://github.com/modelcontextprotocol/go-sdk/issues/1310) | numbers above 2^53 in schemas and `_meta` are rounded |
| [#1643](https://github.com/modelcontextprotocol/go-sdk/issues/1643) | gateways that copy all incoming headers fail since 1.9.0 on a repeated `Mcp-Protocol-Version` |
| [#892](https://github.com/modelcontextprotocol/go-sdk/issues/892) | no option to allow unknown arguments: set `AdditionalProperties = nil` on the root schema |
