# Changelog

All notable changes to this skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/),
and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.2.0] - 2026-12-24

### Added
- Content scripts: asset URLs, tabs already open at install or update (Chrome only), `event.isTrusted`, `isolateEvents`, and the `web_accessible_resources` entry `createIframeUi` needs.
- What dev builds change (extra permissions, a worker that never stops), `action: {}` for a button without a popup, one-level auto-import, ESLint globals, failed storage migrations.
- Chrome 155-158: Split View, `runtime.onEnabled`, `runtime.onExtensionLoaded`, `alarms.clearAll()`, popup URL, `_favicon` and header-value rules; `message_serialization` and `OffscreenCanvas` in the worker.
- Chrome Web Store API v2 variables in the GitHub Actions workflow, and the line-break format of the private key secret.
- Which hidden files the Firefox sources zip includes.

### Changed
- `metadata.upstream` tracks `chrome@159`.
- The main-world injection example moved from `SKILL.md` to `references/chrome-mv3.md`.

### Fixed
- Chrome Web Store API v1 did not stop on 15 October 2026, as 2.0.0 said. It shuts down on 30 June 2027, and `wxt submit` still uses it unless `CHROME_API_VERSION=v2`.
- Top-level browser code in an entrypoint can pass the build silently; the quoted error was wrong.
- The single-page app example ignored the first URL.
- `WxtVitest` does not apply Vite plugins from `wxt.config.ts`.
- Base styles on `:root, :host` have no effect in a shadow-root UI, except custom properties, because of WXT's reset; use a wrapper element.
- `ctx.addEventListener` does not check the context on each event; only the React template omits `vite`.
- MV2 builds drop `optional_host_permissions`; runtime-registered scripts need the `scripting` permission.
- Clipboard writes need no offscreen document from Chrome 157 with the `clipboardWrite` permission.
- The minimum alarm period is 1 second from Chrome 153; removed import paths fail with a different message under Vite 8; `undefined` properties are dropped from messages.

Verified against: wxt@0.21.5, @wxt-dev/module-react@1.2.2, chrome@159

## [2.1.1] - 2026-11-12

### Fixed
- `references/chrome-mv3.md` trigger now covers choosing permissions.
- Popup example states that `activeTab` is the minimal permission for reading the active tab's URL.
- Templates' missing `vite` dependency explained (npm and pnpm install the peer).
- Guidance on keeping Firefox on the MV2 default.
- Icon file names match the templates' `public/icon/16.png` layout.

## [2.1.0] - 2026-11-12

### Added
- "Before you start" (confirm a WXT project and its version), "What WXT recommends" (a sourced outline of WXT's and Chrome's own recommendations) and a "Verify your work" loop.
- Firefox runtime differences: `browser.action ?? browser.browserAction` for MV2 builds, `gecko.id` and `data_collection_permissions`.
- Reading a tab's page without the `tabs` permission; the `web_accessible_resources` entry `cssInjectionMode: 'ui'` adds.
- Tables of contents in all three references.

### Changed
- Service worker lifecycle and messaging rules moved from `references/chrome-mv3.md` into `SKILL.md`; duplicate troubleshooting rows folded into the rules.
- Description in third person without a version number; `metadata.upstream` now tracks `chrome@157`.

### Fixed
- shadcn/ui setup: `init` fails in WXT projects and `add` writes outside the project; replaced with a tested manual recipe.

## [2.0.0] - 2026-11-12

### Changed
- **Breaking:** rewritten against WXT 0.21: `npx wxt@latest init`, auto-imports and `#imports`, awaited shadow-root UI, Node 22 and Vite peer requirements.
- Messaging uses `@webext-core/messaging`; tests use `WxtVitest` and `fakeBrowser`; Tailwind v4, zustand v5 and current shadcn setup.
- References consolidated into `chrome-mv3.md`, `react.md` and `testing-publishing.md`.

### Added
- `storage.defineItem` with versioned migrations, entrypoint types, per-browser targeting, main-world injection, `wxt submit`.
- Chrome 141-153 platform changes: `browser` namespace, promise `onMessage`, side panel events.

### Removed
- **Breaking:** generic Chrome API dump, the Chrome 140 reference, generic React patterns, and two stale template links.

### Fixed
- Blocking `webRequest` examples (not available to MV3 extensions), an `'unsafe-eval'` CSP that MV3 rejects, invalid option values and storage keys.

### Security
- Chrome Web Store API v1 stopped working on 2026-10-15; `wxt submit` needs v2 service-account auth.

Verified against: wxt@0.21.5, @wxt-dev/module-react@1.2.2

## [1.1.5] - 2026-11-05
- Initial CHANGELOG; tracking established.
