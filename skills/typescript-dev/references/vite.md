# Vite 8

Build tooling and dev server. Vite 8 (stable, latest `8.4.6`) ships **Rolldown** - a Rust-based bundler from the Vite team - as its single default bundler, replacing both esbuild and Rollup. It is ESM-only and requires Node.js 20.19+ / 22.12+ (this stack needs more: 22.18+ or 24.11+, see the Node note in SKILL.md).

> **Security:** a dev server exposed to the network (`--host`, `server.host`) on an unpatched Vite allows remote code execution (GHSA-p4f5-76q4-ffq7, critical). Fixed in 8.3.7, 8.2.6, 8.1.7, 7.3.8, and 6.4.6 (the advisory names 8.2.5, which is not on npm).

## Vite 8 essentials

- **Rolldown is the default**, no opt-in. "Vite 8 ships with Rolldown as its single, unified, Rust-based bundler." Build times drop dramatically vs the old esbuild+Rollup split.
- **ESM-only config.** `vite.config.ts` must use `import`/`export`; `require()` is not supported in config files. Set `"type": "module"` in `package.json`: since 8.2 a `.ts` config loaded as CommonJS warns that it uses features unsupported by `configLoader: 'native'`, which "is planned to become the default in a future major version" (native TS config loading needs Node 22.18+).
- **Default browser target** is `'baseline-widely-available'`, which in Vite 8 resolves to `['chrome111', 'edge111', 'firefox114', 'safari16.4', 'ios16.4']` (bumped from Vite 7's 107/107/104/16). Override with `build.target: 'es2022'` or an explicit list.
- **Default minifiers changed:** JavaScript is minified by **Oxc** (`build.minify` default `'oxc'`), CSS by **Lightning CSS** (`build.cssMinify` default `'lightningcss'`). `build.minify: 'esbuild'` still works but is deprecated and requires installing `esbuild` yourself.
- **Install grew ~15 MB** vs Vite 7 (Lightning CSS + the Rolldown binary are now regular dependencies).
- **Vite never type-checks** - "Vite only performs transpilation on `.ts` files and does **NOT** perform type checking." Gate builds with `tsc -b && vite build` (see [typescript.md](typescript.md)).

## New in Vite 8.1 - 8.4

- **Wasm ESM integration (stable)** - import a `.wasm` file and call its exports directly: `import { add } from './add.wasm'`. No plugin needed.
- **Experimental Bundled Dev Mode** (`experimental.bundledDev: true` or `--experimental-bundle`) - serves bundled files in dev instead of the classic unbundled server. Aimed at huge apps that suffer from module count (~15x faster startup in a 10k-component test); may not work with all third-party plugins yet.
- **Experimental Chunk Import Map** (`build.chunkImportMap`) - uses an import map so a changed chunk's hash doesn't cascade new hashes to every importer, improving long-term cache hit rates. Does not compose with `experimental.renderBuiltUrl`.
- **Lightning CSS as the future default** - Vite is working toward making Lightning CSS the default CSS transformer in the next major. Opt in early with `css: { transformer: 'lightningcss' }`.
- `import.meta.glob` gained a `caseSensitive` option; `html.additionalAssetSources` lets asset discovery see custom HTML elements/attributes.
- **Top-level `input`** (8.2) - one place to declare entry points; it becomes the default for `build.rolldownOptions.input`, `build.lib.entry`, `build.ssr`, and `optimizeDeps.entries`.
- **Top-level `tsconfig`** (8.3) - forces one tsconfig for all files. Discouraged: it "overrides Vite's per-file tsconfig discovery."
- **`devtools`** option (8.3, experimental) - Vite DevTools now covers the dev server too: install the base `@vitejs/devtools` package plus `@vitejs/devtools-vite` (dev server) and/or `@vitejs/devtools-rolldown` (build analysis); it runs for both `serve` and `build` unless limited with `apply`.
- **One process per command (8.4)** - a second `vite`, `vite build`, or `vite preview` exits 1 while the same command runs with the same root, config, and mode (`Found another Vite dev process for this project`). For dev and preview the message includes the running URL: use that server, or pass `--bypass-lock`. A build next to a dev server is fine, but parallel builds that differ only in `--outDir` collide.
- **`server.fs.strict: 'extended'` with `server.fs.allow: []` (8.4)** - the dev server serves only files the app actually imports; planned as the default in the next major. Worth turning on when you use `--host` or a tunnel; needs plugin-react 6.3.1+.
- **Subpath imports** (`package.json` `imports`, e.g. `#/*`) work in dynamic `import()` and, since 8.4, CSS `url()`. Vite now recommends them over `resolve.alias` because Node and TypeScript understand them too; `@/` stays the default here because shadcn/ui generates it.
- 8.4 deprecates `css.devSourcemap` (use `dev.sourcemap.css`) and `--configLoader=runner`.

## Configuration

### SPA with TanStack Router

```ts
import { defineConfig } from 'vite'
import { tanstackRouter } from '@tanstack/router-plugin/vite'
import react, { reactCompilerPreset } from '@vitejs/plugin-react'
import babel from '@rolldown/plugin-babel'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    tanstackRouter({ autoCodeSplitting: true }), // framework plugin first
    tailwindcss(),
    react(),
    babel({ presets: [reactCompilerPreset()] }),
  ],
  resolve: { alias: { '@': `${import.meta.dirname}/src` } },
})
```

### Full-stack with TanStack Start + Cloudflare

```ts
import { defineConfig } from 'vite'
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import { cloudflare } from '@cloudflare/vite-plugin'
import react, { reactCompilerPreset } from '@vitejs/plugin-react'
import babel from '@rolldown/plugin-babel'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    cloudflare(),        // plugin v2; on v1: cloudflare({ viteEnvironment: { name: 'ssr' } })
    tanstackStart(),     // includes the router plugin internally - do NOT add both
    tailwindcss(),
    react(),
    babel({ presets: [reactCompilerPreset()] }),
  ],
})
```

`tanstackStart({ spa: { enabled: true } })` runs SPA mode; `tanstackStart({ prerender: { enabled: true, crawlLinks: true } })` enables SSG.

### Path aliases

Two options. Manual alias (works everywhere):

```ts
resolve: { alias: { '@': `${import.meta.dirname}/src` } }
```

(Not `new URL('./src', import.meta.url).pathname`: it is percent-encoded, so the build fails when the project path contains a space.)

Or **new in Vite 8**, let Vite read tsconfig `paths` directly so you don't mirror them:

```ts
resolve: { tsconfigPaths: true }
```

It is no longer experimental (8.2) and does follow project references - "A config referenced by that config's `references` field is used when it matches the file" - so solution-style setups (`tsconfig.json` -> `tsconfig.app.json`) work. The real limits: `paths` only apply to a file matched by a tsconfig's `files`/`include` (non-TS files such as CSS must be included explicitly), and they do not apply inside `.less` files. Footgun: Rolldown resolves tsconfig `paths` on its own at build time, so with `tsconfigPaths` off and no `resolve.alias`, `vite build` succeeds while `vite dev` fails with `Failed to resolve import "@/..."` - set one or the other deliberately.

### Environment variables

Files: `.env`, `.env.local`, `.env.[mode]`, `.env.[mode].local`. Only `VITE_`-prefixed vars are exposed to client code via `import.meta.env`; everything else stays server-side. Built-in constants: `import.meta.env.MODE`, `.DEV`, `.PROD`, `.SSR`, `.BASE_URL`. Type them in `src/vite-env.d.ts`:

```ts
interface ImportMetaEnv { readonly VITE_API_URL: string }
interface ImportMeta { readonly env: ImportMetaEnv }
```

On Cloudflare, keep two channels straight: `VITE_`-prefixed `.env` values are statically injected into the **client** bundle at build time, while `.dev.vars` / Worker bindings are **runtime** server env passed to the handler - they are not available to client code, and vice versa.

## Plugin ecosystem

- **`@vitejs/plugin-react`** (v6) - Fast Refresh + JSX transform. v6 dropped Babel as a dependency (React Refresh runs through Oxc) and **removed the inline `babel` option**; run Babel-based transforms like the React Compiler through `@rolldown/plugin-babel` instead. Place last among framework plugins. v6 requires Vite 8 (use v5 if you must stay on Vite 7). 6.2.1+ adds `refreshInclude`/`refreshExclude` to skip Fast Refresh for files that never run in the browser. On large projects `babel({ parallel: true, presets: [reactCompilerPreset()] })` runs the compiler in worker threads (plugin-react 6.3+).
- **`@tailwindcss/vite`** - native Tailwind v4 integration, no PostCSS config. API unchanged across v4.x.
- **`@tanstack/router-plugin/vite`** - file-based routes; `tanstackRouter({ autoCodeSplitting: true })`. Must precede `react()`. Test files kept beside routes only log a `does not export a Route` warning; silence it with `routeFileIgnorePattern: '\\.test\\.'`.
- **`@tanstack/react-start/plugin/vite`** - full-stack TanStack Start; bundles the router plugin (don't add both).
- **`@cloudflare/vite-plugin`** - runs Worker code in `workerd` during dev via the Environment API, matching production. v2 reads `cloudflare.config.ts`, not `wrangler.jsonc` (see Deployment).

## Dev server

### Proxy

```ts
server: {
  proxy: {
    '/api': { target: 'http://localhost:8787', changeOrigin: true, rewrite: (p) => p.replace(/^\/api/, '') },
    '/ws': { target: 'ws://localhost:8787', ws: true },
  },
}
```

Vite restarts the dev server by itself when the config file, a file it imports, or a `.env` file changes, so `server.*` edits apply without a manual restart.

### allowedHosts (tunnels and custom domains)

By default Vite rejects requests whose Host header it doesn't recognize, which surfaces as `Blocked request. This host (...) is not allowed.` when you hit the dev server through ngrok, a custom domain, or a fallback port. Add the host:

```ts
server: { allowedHosts: ['.ngrok-free.app', 'dev.example.com'] }
```

Setting it to `true` disables the check entirely and is a DNS-rebinding risk - scope it to known hosts.

### forwardConsole (new in Vite 8)

`server.forwardConsole` forwards browser runtime errors to the Vite server terminal - `true` forwards unhandled errors plus `console.error`/`console.warn` (not every log). It defaults to auto - **on when an AI coding agent is detected**, off otherwise - which is handy when an agent is driving the build and can't see the browser console. For finer control pass an object: `{ unhandledErrors: true, logLevels: ['error', 'warn', 'info'] }`.

### HMR troubleshooting

| Symptom | Fix |
|---------|-----|
| Full reload instead of HMR | Ensure `@vitejs/plugin-react` is loaded and the file exports only React components |
| HMR not connecting behind a proxy | Set `server.ws.clientPort` (e.g. `443`) |
| CSS not updating | Confirm `@tailwindcss/vite` is in plugins and `@import "tailwindcss";` is in your CSS entry |
| Stale chunk after a build | Hard-refresh (`Cmd/Ctrl+Shift+R`) to bust the cached bundle |
| Error overlay shows failed imports right after `git pull` | Dependencies changed: reinstall (`pnpm install --frozen-lockfile`), then restart with `vite --force` to re-run dependency optimization |
| `Tsconfig not found` from `builtin:vite-transform` in Docker/CI only | Vite's transform reads the full tsconfig `extends` chain - copy every extended tsconfig (e.g. the repo-root one) into the image |

The WebSocket knobs (`protocol`/`host`/`port`/`path`/`clientPort`/`timeout`/`server`) moved from `server.hmr.*` to `server.ws.*`. The old `server.hmr.*` keys are deprecated but auto-synced, so existing configs keep working; write new ones under `server.ws`.

### File warmup

```ts
server: { warmup: { clientFiles: ['./src/routes/__root.tsx', './src/components/*.tsx'] } }
```

### `cloudflare:workers` import errors

`Failed to resolve import "cloudflare:workers"` (or `node:*` / `buffer` "externalized for browser compatibility") means Worker-only code is reaching the client graph - common with `createServerFn` + `import { env } from "cloudflare:workers"`, or web3/Solana SDKs that pull Node built-ins. Keep server-only imports in server modules; if a dependency forces it, externalize via `build.rolldownOptions.external`.

## Build optimization

### Code splitting (Rolldown)

The object form of `output.manualChunks` is **removed** in Vite 8 and fails the build; the function form is deprecated but still works. Use Rolldown's `codeSplitting` via `build.rolldownOptions` (note: `build.rollupOptions` is now a deprecated alias of `build.rolldownOptions`, and the earlier `advancedChunks` name is deprecated - same shape, Vite warns `advancedChunks option is deprecated, please use codeSplitting instead`):

```ts
build: {
  rolldownOptions: {
    output: {
      // see https://rolldown.rs/in-depth/manual-code-splitting
      codeSplitting: {
        groups: [
          { name: 'react-vendor', test: /node_modules\/(react|react-dom)\// },
          { name: 'tanstack', test: /node_modules\/@tanstack\// },
        ],
      },
    },
  },
}
```

Group only what every page needs: a vendor group that also catches on-demand libraries (charts, editors) can pull them into the entry. Check the entry chunk after changing groups. Route-based splitting still comes for free with `tanstackRouter({ autoCodeSplitting: true })` - each route becomes its own chunk and shared code is extracted automatically.

### Build defaults

| Option | Default | Note |
|--------|---------|------|
| `build.target` | `baseline-widely-available` | chrome111/edge111/firefox114/safari16.4 |
| `build.minify` | `'oxc'` (client), `false` (SSR) | Oxc minifier, 30-90x faster than terser |
| `build.cssMinify` | `'lightningcss'` | set `'esbuild'` to revert (must install esbuild) |
| `build.sourcemap` | `false` | use `'hidden'` for error tracking without exposing source |
| `build.assetsInlineLimit` | `4096` | bytes below which assets inline as base64 |
| `build.cssCodeSplit` | `true` | CSS stays with its async chunk |
| `build.chunkSizeWarningLimit` | `500` | kB; large web3 deps routinely trip this (informational) |

### Bundle analysis

```ts
import { visualizer } from 'rollup-plugin-visualizer'
// in plugins, gated to a mode:
mode === 'analyze' && visualizer({ filename: 'stats.html', open: true, gzipSize: true })
```

Vite DevTools (`devtools` option, `@vitejs/devtools-rolldown`) analyzes production builds without a plugin. Run the visualizer variant with `pnpm vite build --mode analyze`.

### Noisy `INVALID_ANNOTATION` warnings

Rolldown warns when a dependency ships a misplaced `/*#__PURE__*/` hint. It is the dependency's bug, not yours - filter that one code from `node_modules` rather than silencing logs wholesale, so real warnings still surface:

```ts
build: {
  rolldownOptions: {
    onLog(level, log, defaultHandler) {
      if (log.code === 'INVALID_ANNOTATION' && log.id?.includes('/node_modules/')) return
      defaultHandler(level, log)
    },
  },
}
```

### Tree shaking

Rolldown tree-shakes unused exports. Help it: use named ESM imports (`import { Button }`, not `import * as UI`), mark side-effect-free packages with `"sideEffects": false`, and avoid barrel files that re-export everything.

### Chunk load errors after deploy

```ts
window.addEventListener('vite:preloadError', (e) => { e.preventDefault(); window.location.reload() })
```

Serve `index.html` with `Cache-Control: no-cache` so clients don't hold stale asset references.

## Migrating Vite 7 to Vite 8

Rolldown is built in, so remove any `rolldown-vite` aliasing. If you're coming straight from stock Vite 7, the team recommends an intermediate hop to isolate Rolldown-specific issues: first alias `vite` to `rolldown-vite` on Vite 7, fix any fallout, then upgrade to Vite 8 and undo the alias.

```jsonc
// Vite 7 intermediate step, then drop this for "vite": "^8.0.0"
{ "devDependencies": { "vite": "npm:rolldown-vite@7.2.2" } }
```

`rolldown-vite` lives at `github.com/vitejs/rolldown-vite` (now **archived** - it was a technical preview, not an unrelated `nicepkg` repo). Other Vite 8 migration notes: `optimizeDeps.esbuildOptions` -> `optimizeDeps.rolldownOptions`; the `esbuild` config option -> `oxc`; `worker.rollupOptions` -> `worker.rolldownOptions`; consistent CJS interop and dropped format-sniffing resolution may surface edge cases (see https://vite.dev/guide/migration).

## Environment API

The Environment API (formalized in Vite 6, now in **Release Candidate**) gives each target - browser, Node, edge - its own module graph, plugin pipeline, and build config. Most apps never touch it directly: `@cloudflare/vite-plugin` and `@tanstack/react-start` configure environments for you. Frameworks coordinate multi-environment builds through the `buildApp` builder hook. Direct use is for framework/runtime authors.

## Deployment

### Cloudflare Workers (via TanStack Start)

`@cloudflare/vite-plugin` v2 (what a plain install gives since 2026-12-08) no longer reads `wrangler.jsonc`, and `wrangler deploy` cannot deploy its output. Use `cloudflare.config.ts` and the `cf` CLI (beta):

```bash
pnpm add -D @cloudflare/vite-plugin cf
```

```ts
// cloudflare.config.ts
import { defineConfig } from 'cf/config'

export default defineConfig({
  worker: {
    name: 'my-app',
    entrypoint: '@tanstack/react-start/server-entry',
    compatibilityDate: '2026-12-01',
    compatibilityFlags: ['nodejs_compat'],
  },
})
```

With pnpm 11+, set `allowBuilds: { workerd: true }` in `pnpm-workspace.yaml`, or the install and every later `pnpm exec` fail with `ERR_PNPM_IGNORED_BUILDS`. `pnpm cf deploy` builds, then deploys (`--dry-run` to check first). Gitignore `.cloudflare/`. Migrate an existing config with `npx cf migrate --wrangler-config <path>`. To stay on Wrangler, pin `@cloudflare/vite-plugin@1`, call `cloudflare({ viteEnvironment: { name: 'ssr' } })`, and set `"main": "@tanstack/react-start/server-entry"` in `wrangler.jsonc`. Guides that combine an unpinned install with `wrangler.jsonc` fail.

### Static SPA / SSG

`vite build` produces `dist/` for any static host. For prerendering, enable `tanstackStart({ prerender: { enabled: true, crawlLinks: true } })`.

## Resources

- Guide: https://vite.dev/guide/ - Vite 8 blog: https://vite.dev/blog/announcing-vite8
- Migration: https://vite.dev/guide/migration - Build options: https://vite.dev/config/build-options
- Rolldown: https://rolldown.rs - Cloudflare plugin: https://developers.cloudflare.com/workers/vite-plugin/
