# MCP Apps

Interactive HTML interfaces rendered inside MCP hosts. The MCP Apps spec (SEP-1865) reached **Stable** status on 2026-01-26 as the first official MCP extension (`io.modelcontextprotocol/ui`).

> **`@modelcontextprotocol/ext-apps` 2.0.0 (2026-09-08; current 2.2.0, 2026-12-16) is a breaking release - of the TypeScript API, not the protocol.** *"The MCP Apps wire protocol is unchanged: 2.x Views run in 1.x hosts and 2.x hosts render 1.x Views (covered by a test that runs the published 1.7.5 against this release in both directions). What breaks is dependencies and the TypeScript API."* You can upgrade either side independently. See [Migrating to 2.0](https://github.com/modelcontextprotocol/ext-apps/blob/main/docs/migrate-to-2.md).

## Upgrading to ext-apps 2.0

| Change | Detail |
|---|---|
| **Peer packages** | `@modelcontextprotocol/sdk@^1` is replaced by `@modelcontextprotocol/client@^2.0.0` and `@modelcontextprotocol/core@^2.0.0` (both **required** - `App` and `AppBridge` extend the client's `Protocol`) and `@modelcontextprotocol/server@^2.0.0` (optional, only for the `./server` helpers). Node.js 20+. |
| **Zod** | **zod 3 is dropped**; the peer range is `zod@^4.2.0`. Schemas must implement Standard JSON Schema (`~standard.jsonSchema`) - *"zod 4.0 and 4.1 do not expose `~standard.jsonSchema`"*, so 4.2.0 is a real floor, not a suggestion. ArkType and Valibot also qualify. |
| **Handler context** | *"Custom handlers receive the SDK 2.x `BaseContext`: `extra.signal` is now `extra.mcpReq.signal`, `extra.requestId` is `extra.mcpReq.id`."* |
| **Registration** | The 1.x `(Schema, handler)` form *"still works as a deprecated overload with a one-time warning ... and goes away in 3.0."* Move to the config-object form now. |

The examples below are for ext-apps 2.x with `@modelcontextprotocol/server` 2.x.

## Table of Contents
- [Architecture](#architecture)
- [Server Implementation](#server-implementation)
- [UI Implementation](#ui-implementation)
- [Project Setup](#project-setup)
- [CSP and Security](#csp-and-security)
- [Testing](#testing)
- [When to Use](#when-to-use)
- [Client Support](#client-support)

## Architecture

MCP Apps combine two MCP primitives: a **tool** that declares a UI resource in its metadata, and a **resource** that serves HTML rendered in a sandboxed iframe.

### Flow

1. **Tool registration**: Tool includes `_meta.ui.resourceUri` pointing to a `ui://` resource
2. **UI preloading**: Host can preload the resource before the tool is called (enables streaming inputs to the app)
3. **Resource fetch**: Host fetches the HTML from the server via `resources/read`
4. **Sandboxed rendering**: Host renders HTML in a sandboxed iframe (no parent DOM/cookie/storage access)
5. **Bidirectional communication**: App and host communicate via postMessage using a JSON-RPC dialect of MCP

```
Agent ──tools/call──────> MCP Server
Agent <──result────────── MCP Server
Agent ──result pushed────> MCP App (iframe)
User  ──interaction──────> MCP App (iframe)
App   ──tools/call───────> Agent ──> MCP Server
Agent <──result────────── MCP Server
Agent ──result───────────> MCP App (iframe)
App   ──context update───> Agent (updates model context)
```

### Key Packages

| Package | Purpose |
|---------|---------|
| `@modelcontextprotocol/ext-apps` | Server helpers (`registerAppTool`, `registerAppResource`) + client `App` class |
| `@mcp-ui/client` | React components for hosts rendering MCP Apps ([docs](https://mcpui.dev/)) |

## Server Implementation

```typescript
import { McpServer } from "@modelcontextprotocol/server";
import {
  registerAppTool,
  registerAppResource,
  RESOURCE_MIME_TYPE,
} from "@modelcontextprotocol/ext-apps/server";
import fs from "node:fs/promises";
import path from "node:path";
import { z } from "zod";

// ui:// scheme tells hosts this is an MCP App resource
const resourceUri = "ui://my-tool/mcp-app.html";

// A factory: one server per request. A shared module-level server fails as soon as two requests overlap.
export function buildServer() {
  const server = new McpServer({ name: "My App Server", version: "1.0.0" });

  // Register tool with UI metadata
  registerAppTool(server, "my-tool", {
    title: "My Tool",
    description: "Does something and shows an interactive UI",
    inputSchema: z.object({ query: z.string().describe("Search query") }),
    _meta: { ui: { resourceUri } },
  }, async ({ query }) => {
    const result = await doWork(query);
    return { content: [{ type: "text", text: JSON.stringify(result) }] };
  });

  // Register resource serving bundled HTML
  // Signature: registerAppResource(server, name, uri, config, readCallback)
  registerAppResource(server, "my-app-ui", resourceUri, {
    mimeType: RESOURCE_MIME_TYPE,
  }, async () => {
    const html = await fs.readFile(
      path.join(import.meta.dirname, "dist", "mcp-app.html"), "utf-8"
    );
    return { contents: [{ uri: resourceUri, mimeType: RESOURCE_MIME_TYPE, text: html }] };
  });

  return server;
}
```

**Key points**:
- `registerAppTool` sets `_meta.ui.resourceUri` on the tool definition
- `registerAppResource(server, name, uri, config, readCallback)` - the `name` is a human-readable label, distinct from the `ui://` URI
- `RESOURCE_MIME_TYPE` = `text/html;profile=mcp-app`
- The `ui://` path structure is arbitrary - organize however makes sense
- **`_meta.ui.visibility`** on the tool (default `["model", "app"]`): set `["app"]` for tools only the view should call - refresh, paginate, mutate-from-a-button. *"Host MUST NOT include tools in the agent's tool list when their visibility does not include `"model"`"*, so app-only tools cost no model context. **Visibility is a display rule, not access control**: the host enforces it, and a host has shipped without enforcing it ([Inspector < 2.19.0](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6977-jcvm-w66h)). A tool that sends, pays or deletes must check the caller on the server.
- **Draft spec, SDK 2.2.0** (hosts may not support them yet): `_meta.ui.entrypoints` on a tool lets the user open the view without the model (its `inputSchema` must then accept `{}`), and `availableDisplayModes` / `preferredDisplayMode` on the UI resource declare how it can be shown.

### Express Server Boilerplate

```typescript
import { createMcpExpressApp } from "@modelcontextprotocol/express";
import { toNodeHandler } from "@modelcontextprotocol/node";
import { createMcpHandler } from "@modelcontextprotocol/server";

const app = createMcpExpressApp();   // Host/Origin checks for localhost, JSON parsing up to 100 kB
const node = toNodeHandler(createMcpHandler(buildServer));
app.all("/mcp", (req, res) => void node(req, res, req.body));   // req.body: Express already read the stream

app.listen(3001);
```

Behind a tunnel or on a public host, pass `allowedHosts` (see `transport-patterns.md`) - the localhost default answers any other `Host` with `403`.

## UI Implementation

```html
<!-- mcp-app.html -->
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8" /><title>My App</title></head>
<body>
  <div id="app">Loading...</div>
  <button id="refresh">Refresh</button>
  <script type="module" src="/src/mcp-app.ts"></script>
</body>
</html>
```

```typescript
// src/mcp-app.ts
import { App } from "@modelcontextprotocol/ext-apps";

const app = new App({ name: "My App", version: "1.0.0" });

// Handle tool results pushed by host. Register before connect(), or the first one can be missed
app.addEventListener("toolresult", (result) => {
  const text = result.content?.find((c) => c.type === "text")?.text;
  document.getElementById("app")!.textContent = text ?? "[ERROR]";
});

// Establish communication with host (call once on init, await before calling other methods)
await app.connect();

// Proactively call tools from UI interactions
document.getElementById("refresh")!.addEventListener("click", async () => {
  const result = await app.callServerTool({
    name: "my-tool",
    arguments: { query: "updated" },
  });
  const text = result.content?.find((c) => c.type === "text")?.text;
  document.getElementById("app")!.textContent = text ?? "[ERROR]";
});
```

### App Class API (ext-apps 2.2.0)

Verified against [`src/app.ts`](https://github.com/modelcontextprotocol/ext-apps/blob/main/src/app.ts).

| Method | Purpose |
|--------|---------|
| `app.connect()` | Establish postMessage communication with host (call once on init) |
| `app.addEventListener("toolresult", fn)` | Host pushed a tool result to the app. The `app.ontoolresult = fn` setter is deprecated |
| `app.getHostContext()` / `app.getHostCapabilities()` | Theme, display mode, locale and what the host supports |
| `app.sendMessage(...)` | Post a message to the conversation |
| `app.callServerTool({ name, arguments })` | Call any tool on the MCP server |
| `app.readServerResource({ uri })` / `listServerResources()` | Resource access from the view |
| `app.sendLog(params)` | Emit a `LoggingMessageNotification` to the host |
| `app.openLink(params)` | Request the host to open a URL |
| `app.updateModelContext(...)` | Update model context with structured data from the view |
| `app.createSamplingMessage(...)` | Sampling support via stock SDK types (added v1.7.0) |
| `app.registerTool(...)` / `app.sendToolListChanged()` | Views can expose tools for the host to call (added v1.7.0). Since 2.1.0 they are also mirrored to the page's `document.modelContext` (WebMCP) and page tools are served to the host; `webMcpBridge: false` in `AppOptions` turns that off |
| `app.setViewState(...)` | Let the host store view state (2.2.0, draft spec). Check `hostCapabilities.viewState`; read it back from `getHostContext()?.viewState` |
| `app.requestDisplayMode(...)` / `requestTeardown(...)` / `sendSizeChanged(...)` / `downloadFile(...)` | Host-coordination helpers |

`AppOptions.allowUnsafeEval` (default `false`, added v1.7.0) sets `z.config({ jitless: true })` so views run under strict CSP without `unsafe-eval`.

The `App` class is a convenience wrapper, not a requirement. You can implement the [postMessage protocol](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx) directly.

## Project Setup

### Directory Structure

```
my-mcp-app/
├── package.json
├── tsconfig.json
├── vite.config.ts
├── server.ts          # MCP server with tool + resource
├── mcp-app.html       # UI entry point
└── src/
    └── mcp-app.ts     # UI logic
```

### Dependencies

```bash
npm install @modelcontextprotocol/ext-apps @modelcontextprotocol/server @modelcontextprotocol/client @modelcontextprotocol/core \
  @modelcontextprotocol/express @modelcontextprotocol/node express zod@^4.2.0
npm install -D typescript vite vite-plugin-singlefile tsx @types/express @types/node
```

### Configuration

```json
// package.json
{
  "type": "module",
  "scripts": {
    "build": "INPUT=mcp-app.html vite build",
    "serve": "npx tsx server.ts"
  }
}
```

```typescript
// vite.config.ts
import { defineConfig } from "vite";
import { viteSingleFile } from "vite-plugin-singlefile";

export default defineConfig({
  plugins: [viteSingleFile()],
  build: {
    outDir: "dist",
    rollupOptions: { input: process.env.INPUT },
  },
});
```

`vite-plugin-singlefile` bundles all CSS/JS into a single HTML file, avoiding CSP issues. Optional - you can serve unbundled files if you [configure CSP](https://apps.extensions.modelcontextprotocol.io/api/documents/Patterns.html#configuring-csp-and-cors).

### Build and Run

```bash
npm run build && npm run serve
```

## CSP and Security

MCP Apps render in sandboxed iframes with **deny-by-default CSP**. The sandbox prevents:
- Accessing parent window DOM
- Reading host cookies or localStorage
- Navigating the parent page
- Executing scripts in parent context

All communication goes through postMessage. The host controls which capabilities the app can access.

CSP and permissions are declared on the **UI resource**, not on the tool - the resource's `_meta.ui` (`UIResourceMeta`), returned from `resources/read` alongside the HTML:

| Field | Purpose |
|---|---|
| `csp.connectDomains` | Origins the view may `fetch`/WebSocket to |
| `csp.resourceDomains` | Origins for scripts, styles, images, fonts, media |
| `csp.frameDomains` | Origins the view may embed in nested iframes |
| `csp.baseUriDomains` | Allowed `<base href>` origins |
| `permissions` | `camera`, `microphone`, `geolocation`, `clipboardWrite` (each `{}`), mapped to Permission Policy |
| `prefersBorder` | Whether the host should draw a border; set it explicitly, defaults differ |
| `domain` | A dedicated sandbox origin when the view needs a stable origin (e.g. for OAuth or CORS allowlists) - host-specific format |

Or skip `csp` entirely by bundling everything into a single HTML file (see Project Setup).

## Testing

### With basic-host (local development)

```bash
git clone https://github.com/modelcontextprotocol/ext-apps.git
cd ext-apps/examples/basic-host && npm install
SERVERS='["http://localhost:3001/mcp"]' npm start
# Navigate to http://localhost:8080
```

### With Claude (via cloudflared tunnel)

```bash
# Terminal 1: Run your server
npm run build && npm run serve

# Terminal 2: Expose to internet
npx cloudflared tunnel --url http://localhost:3001
```

Copy the generated URL and add as a custom connector in Claude: Profile > Settings > Connectors > Add custom connector. Requires paid Claude plan (Pro, Max, or Team).

## When to Use

MCP Apps fit when your use case involves:
- **Complex data exploration** - interactive charts, maps, drill-down views
- **Multi-option configuration** - forms with validation, defaults, interdependencies
- **Rich media** - PDF viewers, 3D models, image previews, video players
- **Real-time monitoring** - live dashboards, logs, system status
- **Multi-step workflows** - approval flows, triage, code review

If you don't need conversation-integrated UI, a regular web app is simpler.

## Client Support

Claude (web and Desktop), ChatGPT, VS Code Copilot, Microsoft 365 Copilot, Goose, Cursor, Glean, Postman, MCPJam, the MCP Inspector and Archestra.AI render MCP Apps; Kiro does partially. Claude Code does not. Full table in `extensions-registry.md`, current list in the [official client matrix](https://modelcontextprotocol.io/extensions/client-matrix).

### Framework Templates

The [ext-apps repo](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples) includes starters for React, Vue, Svelte, Preact, Solid, and vanilla JS.

### Building a Host

Two approaches for rendering MCP Apps in your own client:
1. **`@mcp-ui/client`** - React components ([docs](https://mcpui.dev/))
2. **App Bridge** - SDK module for iframe rendering, message passing, tool proxying, security ([docs](https://apps.extensions.modelcontextprotocol.io/api/modules/app-bridge.html))

Full API documentation: [apps.extensions.modelcontextprotocol.io](https://apps.extensions.modelcontextprotocol.io/api/)
