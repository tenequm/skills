# Changelog

All notable changes to this skill are documented in this file, following [Keep a Changelog v2.0.0](https://keepachangelog.com/en/2.0.0/).

## [Unreleased]

## [0.16.0] - 2026-12-24

Refreshed for acpx 0.27.4. The recipes and every changed command were run live on it with
claude-agent-acp 0.119.2, codex-acp 2.18.0 and agy 1.6.4. Exceptions: items marked "not
re-run" or "source", and codex's provider failures (a rejected model, the content filter),
which ran against a local stub provider.

### Changed

- **Breaking:** the floor is acpx 0.27.4 (`-s <n>` before `sessions` selects that session;
  older versions ignored it and closed the default one).
- codex: the built-in range is `^2.16.0`, so a provider failure (a rejected model, an
  overload, the content filter) exits 1 with `Codex turn failed.` instead of ending clean.
- agy 1.6.3 and 1.6.4: a fixed-choice question ends the turn with exit 0, not 5.
- Pin examples: claude-agent-acp 0.119.2 (Claude Code 2.1.355; source: `--model` now wins
  over `ANTHROPIC_MODEL` and `settings.model`), codex-acp 2.18.0 (`@openai/codex ^0.180.0`).
- claude: an unknown `--model` passes `sessions ensure` on 0.119.2 and fails at the first
  prompt.

### Added

- `--permission-policy`, which overrides `--approve-all`; headless `--approve-reads`
  refuses everything but reads and searches.
- codex: `agent-full-access` refuses `rm -f`; the effort suffix on a model id is rejected;
  `CODEX_CONFIG` for per-agent config.
- An edited agent config breaks the close of a running lane, and how to close it.
- agy: `--agent ... prompt -s <n>`; background self-update and its off switch; what a
  missing network looks like.
- `QUEUE_MCP_CONFIG_CONFLICT`, `MCP config file is not a file`; amesh reaches agy children
  through its hooks (source).

### Fixed

- codex sandbox: the network is off unless `network_access = true` is configured, and in
  `agent` codex's own reviewer can approve commands outside the sandbox even under
  `--deny-all`; `workspace-write` sends those requests to acpx.
- The codex clean room loaded the login's ChatGPT apps (`apps = false` drops them); the
  claude one loaded Claude Code's built-in MCP servers (now in the deny list).
- The `codex-lane` example's `-c model_reasoning_effort` did nothing.
- A model switch can reset claude's effort: it did on a session with no live owner, not on
  a warm one.
- `fast-mode` lost `on` in codex-acp 2.16.0, not 2.0; acpx translates a saved `on`.

### Removed

- Content-filter triggers on ordinary work: no source.
- `QUEUE_SHARED_RUNTIME_UNSUPPORTED` (embedded runtime only, source).

Verified against: acpx 0.27.4, claude-agent-acp 0.119.2, codex-acp 2.18.0, agy 1.6.4.

## [0.15.2] - 2026-12-21

### Changed

- The claude recipes use `claude-opus-5-6`. The adapter pin example is claude-agent-acp
  0.119.0 with `CLAUDE_CODE_EXECUTABLE=claude` in the agent's `env`, so the installed,
  self-updating Claude Code runs and a new model needs no re-pin; the bundled 2.1.353 ran
  `claude-opus-5-6` as an unknown custom model.

Verified against: acpx@0.27.1, @agentclientprotocol/claude-agent-acp@0.119.0, Claude Code 2.1.354

## [0.15.1] - 2026-12-21

### Changed

- The brief section gives the reasons for a brief file (quoting, a reviewable record), adds
  a vendor-privacy note, and settles scope and permissions with the user before launch;
  the executor preamble names the approved scope and actions, and anything outside them
  ends the turn as `BLOCKED:`.
- `--approve-all` and `agent-full-access` are explained where used: they grant every
  escalated action, so they are for a task the user approved, in a checkout scoped to it.
  The recipes say model ids are examples billed to the user's own account.
- A codex content-filter stop is reported to the user.
- The description's trigger is limited to acpx commands and agents.
- The codex clean-room example is its own section, with its heredoc at column 0.

### Fixed

- The legacy agy `.par` auth step no longer overwrites an existing `settings.json` and
  honors `GEMINI_HOME`; the `doneCh` recovery moves the conversation file aside and warns
  that its history is lost; `sessions prune` notes that it deletes history.

## [0.15.0] - 2026-12-21

Refreshed for acpx 0.27.1. Every changed recommendation that can be reproduced on demand was
run live against acpx 0.27.1 with claude-agent-acp 0.118.1, codex-acp 2.16.1 and agy 1.6.1;
the rest (an `initialize` hang under load, a stack that ignores SIGTERM, codex-acp's
provider-failure handling, `[compaction]` lines) is from source and lane history.

### Changed

- **Breaking:** the floor is acpx 0.27.1 (`steer`, codex-acp 2.x built in, agy questions
  cancelled since 0.24.0).
- Built-in adapters: codex `^2.14.1`, claude `^0.100.0` (Claude Code 2.1.316). Pin examples:
  claude-agent-acp 0.118.1 (Claude Code 2.1.347), codex-acp 2.16.1 (`@openai/codex
  ^0.178.0`; 2.16.0+ fails a turn on a terminal provider error). Recipe model
  `claude-opus-5-5`.
- claude start mode: the adapter reads `permissions.defaultMode` from the user's
  `settings.json` itself, even without `ACPX_CLAUDE_INCLUDE_USER_SETTINGS`; with none set,
  0.101.0+ starts in `auto` and the built-in 0.100 in `default`.
- agy 1.6.1: effort is `thought_level` (`thinking_level` still accepted); `--gemini-dir`
  and `--app-data-dir` now go after `acp`; ACP logs live in
  `antigravity-cli/log/acp-server-*.log`.
- The ACP registry ships the Antigravity CLI (`antigravity acp`), not
  `agy_acp_server.par`; the `.par` section is now legacy, with
  `agents.antigravity.argv: ["agy","acp"]` as the named-agent alternative to `--agent`.
- Scope: a stateless one-shot of one agent on the launcher's own login is simpler as that
  CLI's headless mode (`claude -p`).

### Added

- `acpx <agent> steer -s <n> "text"` for claude and codex, with its exit-1 codes
  (`ACP_TURN_NOT_ACTIVE`, `ACP_STEERING_UNSUPPORTED` on agy, `QUEUE_REQUEST_INVALID`
  against an older owner).
- Per-agent `env` / `envAllow` / `envBlock` (named agents only, distinct command
  required); unadvertised MCP transports skipped with a text-format-only stderr warning;
  `[compaction]` log lines; `--append-system-prompt` (claude, agy); `set-mode` kept across
  respawns; codex `fast-mode` values; saved-config replay failures; detail codes
  `AUTH_REQUIRED`, `AGENT_SPAWN_ENOENT`, `EXEC_DISABLED`, `ACP_MESSAGE_TOO_LARGE`.
- Usage: sizing `--timeout` and the wrapping `timeout -k`; user settings carry
  `effortLevel`; subagents keep their own model; resuming an early-ended lane under a new
  name; stale-result cleanup outside the launch line; host sleep; no `sleep N; <check>`
  from the driver; harness identity variables leak too.

### Fixed

- A `Timed out` whose log stops at `[client] initialize` is an adapter that never started
  (only Gemini has an initialize deadline), not a slow turn.
- A hung stack can ignore SIGTERM: escalate to `kill -9`.
- agy writes without `--approve-all` when agy's own `toolPermission` is `always-proceed`.

Verified against: acpx 0.27.1, claude-agent-acp 0.118.1, codex-acp 2.16.1, agy 1.6.1.

## [0.14.1] - 2026-12-21

### Changed

- The codex recipe and the clean-room `config.toml` example use `gpt-6.3-astra`, which
  replaced `gpt-6.2-astra` as the current Astra model in Codex.

## [0.14.0] - 2026-12-09

Rebuilt around the typical lane: SKILL.md (47 KB -> 28 KB) is the runbook for codex, claude
and agy, and two references hold what a typical run never touches. The three recipes,
signals, agy's effort option and amesh delivery were re-tested live against acpx 0.23.0;
usage learnings come from about 180 sessions of lane history.

### Changed

- **Breaking:** new layout. SKILL.md opens with the flow (preflight, brief, launch, wait,
  verify, tear down) and keeps the rules, per-agent recipes, sessions, completion, live
  sessions, messaging, teardown, MCP, exit codes and the common failures. The full error
  catalog moved to `references/failures.md`; adapter pins, model-id quirks, a second
  account, the agy registry server and clean-room runs moved to `references/adapters.md`.
- **Breaking:** the floor is acpx 0.23.0; "before version X" qualifiers are gone (this
  file keeps that history).
- The codex and claude recipes run as a subshell with the exit code appended to the log
  and one flags array reused for every call; no trailing `&`, which the skill's own
  harness rule forbids.
- The agy recipe uses the CLI's own `agy acp` server; the registry `.par` server is in
  `references/adapters.md`. agy models depend on the sign-in (Workspace Starter Quota vs
  Vertex ADC billing).
- Pin examples: claude-agent-acp 0.116.0 (Claude Code 2.1.337), codex-acp 2.13.0
  (`@openai/codex ^0.172.0`, which floats only the patch). Recipe models `gpt-6.2-astra`,
  `claude-fable-5-2`.

### Fixed

- A signal on a blocking `-s` submitter cancels only its own prompt and exits 130 with the
  owner and session kept; before queueing it still exits 143. A driver restart that kills
  only the launching shell leaves the turn running and loses the chained close.
- A claude child can own a long wait: background the job, then wait in bounded foreground
  loops. The old "a child cannot own a long wait" advice lost results to the close.
- Only Antigravity's fixed-choice questions fail with exit 5, not every agent's.
- The queue owner start wait is 60 s (openclaw/acpx#1001 shipped); exit 130 is no longer
  racy for `exec` (openclaw/acpx#983).

### Added

- A verbatim preflight line and brief preamble; brief content rules; the background-task
  notification as the completion signal and the driver's 2 h background cap; one-call
  fan-out; `nice -n 19` lanes; post-lane git and open-record checks; `--cwd` as project
  context.
- `prompt --expect-record` (exit 4, `SESSION_RECORD_MISMATCH`); a JSON-array `-f` file is
  sent as content blocks; catalog entries for `QUEUE_OWNER_CLOSED`, a timed-out cancel,
  prompt-file errors, an unavailable cwd and `Cannot replay saved model`.
- agy: `thinking_level` effort, the hidden `--gemini-dir` and `--app-data-dir` flags, ADC
  billing and its `invalid_rapt` failure.
- amesh: one `send_message` reaches claude and codex children; codex child addresses
  change with the thread title; the daemon needs `codex` on its own PATH; lane mode.
- Clean-room runs: codex (per-job `CODEX_HOME`), claude (outside `$HOME` with a deny list)
  and agy (a `session/new` filter).
- claude one-shot effort; codex stale app-server daemons after a re-login; codex sandbox
  limits for `/dev/stdout` and SwiftPM; a same-named `--mcp-config` server wins; `cancel`
  inside a chained close; second-config children and transient registrations;
  throwaway-child cleanup.

### Removed

- Version archaeology, repeated statements of the same rule, the `[tool]`-count and
  `compare` signal details.

Verified against: acpx 0.23.0, claude-agent-acp 0.116.0 (source; live runs on 0.115.0),
codex-acp 2.13.0, agy 1.5.27, agy_acp_server 1.5.2 (registry).

## [0.13.0] - 2026-11-19

### Added

- "Messaging a running child": acpx claude children bind a cross-session inbox socket, are
  listed by the parent's `ListAgents` and wake on native `SendMessage`; a parent-child
  convention with `notify_when_idle`; codex wake through `codex queue`, its sandbox blocking
  Unix sockets; agy's only inbound path; parent `CLAUDE_*` variables leaking into codex and
  agy shells.

### Removed

- From "What acpx cannot do": ACP sessions never wake, `codex queue --thread` cannot reach an
  acpx-driven codex session, acpx-spawned Claude sessions bind no IPC socket. All three are
  wrong on acpx 0.22.0 with claude-agent-acp 0.107.3, codex-acp 2.7.0 and codex 0.166.0.

## [0.12.0] - 2026-11-17

Re-tested live against acpx 0.22.0: the claude, codex and agy recipes (adapter pins in
the `--package=` form), `sessions watch`, teardown, the ensure ancestor walk, SIGTERM
and codex sandbox network. Source-only: fs confinement, `compare` exit order, the
reconnect fallback rules.

### Fixed

- A flag after the agent (and any subcommand usage error) exits 2, not 1, and reports
  `acpxCode: USAGE`; `exec` rejects `-s` and `--no-wait`.
- An adapter installed alongside acpx wins over the npx fallback; PATH is not consulted.
- codex: network access does not follow the mode - on codex-acp 2.7.0 (macOS)
  `read-only` and `agent` lanes reached the network although the adapter sends a
  no-network policy; give network-bound lanes `agent-full-access` and test with `curl`.
- A project `.acpxrc.json` applies only at its exact `--cwd`; a SIGTERM'd turn keeps
  the text streamed before the kill.
- `Session queue owner failed to start` is a slow owner start (~6 s wait), not a
  launch collision; relaunch, no stagger needed (openclaw/acpx#1001 on main).
- A failed reconnect falls back to a new conversation only for not-found / unsupported
  load errors; timeouts never fall back, and imported or explicitly resumed sessions
  fail instead.

### Changed

- claude: no `permissions.defaultMode` now starts in `auto` (adapter 0.101.0+); pin
  example 0.107.3 (Claude Code 2.1.325) in the `--package=` form; `claude-fable-5-1`
  is advertised; unmatched `set model` ids go to Claude Code (0.107.3).
- codex: four built-in modes plus `permission-profile:<id>`; pin example 2.7.0
  (`@openai/codex ^0.166.0`); built-in 2.x upgrade deferred upstream (openclaw/acpx#1013).
  The sandbox also blocks HOME toolchain caches and, on macOS, the login Keychain;
  commands run in a login shell, so `.zprofile` runs after `.zshenv`.
- agy server 1.5.0 adds `gemini-4-hydrogen`. Shipped reference is ~45k chars.
- Session-control errors carry the adapter's reason; match on the stable prefix.

### Added

- `sessions ensure` also walks up to the git root; `ensure --model` on an existing
  session goes through fuzzy `set model`; a failed resume leaves the record closed.
- ACP fs callbacks are confined to `--cwd`; `compare` exit precedence, 300s default
  per-agent timeout and local flags; the 16-deep queue cap.
- Catalog: Claude spend-limit and login-expiry wordings, `QUEUE_OWNER_OVERLOADED`.
- Driving from an agent harness: background the launch with the harness's own
  mechanism; a classifier denial of a full-access launch goes to the user; `| tail`
  masks the exit code. Proving which claude model ran; sizing a fan-out to the host.

### Removed

- The `--allowed-tools ""` clarification (the shipped reference covers it now).

Verified against: acpx 0.22.0, claude-agent-acp 0.107.3, codex-acp 2.7.0, agy 1.5.0,
agy_acp_server 1.5.0.

## [0.11.0] - 2026-11-05

Every row re-tested live against acpx 0.21.1 unless noted.

### Fixed

- claude: the built-in adapter range is `^0.95.0` since acpx 0.21.1 (Claude Code
  2.1.309); the pin example moves to 0.100.0 (Claude Code 2.1.316).
- codex: pin example 2.5.0 (`@openai/codex ^0.165.0`); recipe model `gpt-6-astra`.
- A malformed `--agent` and a missing prompt exit 2 (0.21.0, 0.21.1); new catalog
  strings for both.
- claude `set` rejections are ACP -32602 with the adapter's reason
  (`Unknown config option: reasoning_effort`, `Invalid value for config option model`),
  no longer `Internal error`.
- `--mcp-config` replaces only the servers acpx passes; codex's `config.toml` servers
  and claude's user-scope servers (with `ACPX_CLAUDE_INCLUDE_USER_SETTINGS=1`) still
  load on top.
- An omitted agent falls back to the configured `defaultAgent`, not always codex.
- agy server 1.4.5 advertises the same model ids; the shipped reference is ~43k chars.

### Added

- claude: `session/new` has a 60s deadline independent of `--timeout` (exit 3,
  `CLAUDE_ACP_SESSION_CREATE_TIMEOUT`); `ACPX_CLAUDE_ACP_SESSION_CREATE_TIMEOUT_MS`
  raises it.
- `disableExec: true` in a config or `.acpxrc.json` fails every `exec` (exit 1).
- codex: the sandbox cannot commit in a linked worktree (gitdir outside `--cwd`);
  `set-mode agent-full-access` on a live session lifts it, like `INITIAL_AGENT_MODE`.
- Executors inherit the launcher's environment, and codex's zsh re-reads `.zshenv`.
- `--format json` error envelope: branch on `acpxCode`, `detailCode`, `retryable`.
- An adapter binary on PATH wins over the npx fallback (source-verified).
- Fixed-choice questions fail with exit 5 for any agent (docs-verified).
- Brief hygiene: no nested delegation, a fresh result file per relaunch, no shared
  fixed temp paths across parallel lanes.
- Catalog: message-cap overflow, usage limit (do not retry), the unlisted-model
  warning; claude forwards unknown `--model` ids instead of rejecting at preflight.

### Removed

- Detail the shipped reference now covers: `exec --config-option` ordering, the
  built-in range migration parenthetical.

Verified against: acpx 0.21.1, claude-agent-acp 0.100.0, codex-acp 2.5.0, agy 1.5.0,
agy_acp_server 1.4.5.

## [0.10.1] - 2026-11-05

### Removed

- Per-skill `LICENSE.txt`: ClawHub licenses every published skill MIT-0.

## [0.10.0] - 2026-10-23

### Fixed

- agy: the `gemini-3.7-flash-*` ids are gone; server 1.4.1 advertises `gemini-4-argon`
  and `gemini-3.8-flash`. The recipe uses `gemini-3.8-flash`; effort is no longer in
  the id.
- claude: the built-in adapter range is `^0.81.2` (Claude Code 2.1.280, enough for
  `claude-opus-5-5`); the pin example moves to 0.94.0 (Claude Code 2.1.303).
- `--resume-session` with a record `id:` of the same agent command works since 0.19.4
  (same record, context kept); the catalog entry now covers a foreign record id.
- Exit 2 covers an empty `--agent` and `--timeout 0`; an unterminated `--agent` quote
  is still exit 1 on 0.20.0.
- The shipped reference is ~41k chars.

### Changed

- Built-in adapter range bumps migrate saved sessions (0.19.4); only custom argv pins
  and `.acpxrc.json` overrides re-key them.
- codex: pin example 2.2.2; `@openai/codex` floats inside an exact adapter pin; the
  advertised model list differs per account.
- Fable: `claude-fable-5-1` runs; unadvertised ids still pass through `--model`.
- Invariant 1 scoped to the prompt form; steering ships in both adapters
  (openclaw/acpx#836 still open); codex handoff prefers `agentSessionId`.
- Trimmed what the shipped reference now covers (prune flag detail, `sessions list
  --local`, cleanup past the deadline).

### Added

- `--allowed-tools` grants approvals and never restricts; `--help`'s `""` wording
  misleads.
- `--prompt-retries` never retries a turn that produced any session update.
- A warm owner keeps flags, byte limits, credentials and environment it started with.
- `WATCH_CURSOR_EXPIRED` handling for the Monitor recipe; queue guard and identity
  errors; `compare` semantics; serialize dependent lanes with `&&`, not `pgrep` loops.
- Catalog: `Session queue owner failed to start`, `Authentication required` beyond
  agy, the 0.19.6 provider-detail error line with its rate-limit hint, an omitted
  agent name falling back to codex. agy: the installed helper is read-only.

Verified against: acpx 0.20.0, claude-agent-acp 0.94.0, codex-acp 2.2.2, agy 1.2.14,
agy_acp_server 1.4.1.

## [0.9.0] - 2026-10-06

### Changed

- Default reversed from 0.8.0: dispatch is one-shot - `ensure && prompt && close` in
  one chained call. Two weeks of fleet data showed ~95% of persistent sessions never
  got a second prompt, while unchained closes produced multi-day orphaned records and
  reused sessions grew to ~6x a fresh brief's context, degrading rework quality.
- Blockers are answered with a fresh session fed the brief plus the result file
  (which must carry the partial findings), never a follow-up into the old session:
  the blocking state (credentials, browser, partials) lives outside the conversation.
- Rework - correction, review, polish of a session's output - goes to a fresh session;
  an agent re-reading its own context misses what fresh eyes catch.
- Teardown: with chained dispatch the close runs itself; a failed turn (exit 3/5)
  skips the chain's close, leaving the session open for recovery (verified 0.19.4).
- upstream: claude-agent-acp 0.85.1, codex-acp 2.1.1.

### Added

- Trap: `sessions close` drops pending `--no-wait` prompts silently and cancels the
  active turn (submitter exits 0, `[done] cancelled`) - never `--no-wait` into a
  session whose launch line carries the close; a blocking prompt before close is safe.
- Trap: killing a blocking submitter kills the child's turn (SIGTERM: exit 143).
- A `completed` turn_result does not prove provider success (openclaw/acpx#850);
  `requestId` is not an idempotency key.
- Mid-turn steering status: claude-agent-acp ships `_session/steering` since 0.84.0;
  acpx has no verb for it yet (openclaw/acpx#836) - the progress/answer file poll
  remains the only mid-turn inbound, and resolves blockers inside the turn.

## [0.8.0] - 2026-10-02

### Changed

- Default is now a named persistent session (ensure once, follow up with `--no-wait`,
  close when the task is done); `exec` is for true one-shots. The claude recipe no
  longer closes after every run.
- Invariant 6 and Teardown: the idle TTL frees the stack between turns and the session
  stays resumable; close ends the task.
- claude: settings from `ACPX_CLAUDE_INCLUDE_USER_SETTINGS` are re-applied whenever the
  session's process spawns, not only at creation; set account env vars on every call.
- When this lane: no longer routes to another tool.
- upstream: acpx 0.19.4.

### Added

- Talking to a live session: queue order, cancel-then-prompt, `BLOCKED:` answered in
  the same session, a mid-turn progress/answer file channel, recovery after a failed or
  timed-out turn, the `sessionId` check after a respawn.
- Completion: `sessions watch` under the Claude Code Monitor tool; `--no-wait` prints
  nothing under `--format quiet`.
- claude: edits need no `--approve-all` under `auto`/`acceptEdits`; the child refuses
  long foreground sleeps; subagents inside a child work; send prompts as `-f <file>`.

## [0.7.0] - 2026-09-30

### Added

- Traps: changing `agents.<name>.argv` or a project `.acpxrc.json` re-keys sessions
  (close before re-pinning); a Claude executor that fans out to background subagents
  can end its turn before they report; executors inherit the user's global
  instruction files; a fresh HOME on macOS hides the login Keychain from the claude
  adapter.
- agy: `ANTIGRAVITY_HARNESS_PATH`; neither acpx nor `agy update` refreshes the `.par` -
  compare `--version` `Build label:` against the ACP registry.
- `--allowed-tools` / `--max-turns` reach only claude (and qoder); no effect on codex
  or agy.
- Completion: codex rollout JSONL for watching an `exec` run; the quiet-mode
  `[acpx] error:` line.
- Catalog: `Cannot apply --model ... did not advertise that model`, `MCP config file
  not found`.

### Changed

- Invariant 5 now names API errors (401 during a token refresh, 400 model rejection)
  as exit-0 `[done] end_turn` failures, with a preflight `exec`.
- codex: adapter package named; a stale pin rejects newer model ids; 2.x is outside
  the built-in `^1.1.5` range; pin example added.
- claude: newer-adapter pin example 0.81.0 -> 0.84.0.
- Exit 5 is per turn and includes `--non-interactive-permissions fail`.

### Fixed

- `--resume-session` with an open record's `id:` retires that owner first; a failed
  resume leaves the record closed.
- `sessions watch` replays the retained window without `--cursor` - match `requestId`.
- `Queue owner disconnected ... outcome unknown` also means a slow reader was dropped
  while the prompt kept running.
- A failed reconnect silently falls back to `session/new`, so re-prompted context is
  not guaranteed.
- Prune needs `--include-history` to reclaim event streams; a lingering-owner TTL can
  come from a project `.acpxrc.json` (`acpx config show`).

Verified against: acpx 0.19.3, claude-agent-acp 0.84.0, codex-acp 2.0.1, agy 1.2.14,
agy_acp_server 1.2.1.

## [0.6.1] - 2026-09-22

### Fixed

- Restored the Fable bullet, re-tested live: `--model 'claude-fable-5[1m]'` runs on
  claude-agent-acp 0.76.0 and 0.81.0 even though the id is absent from the
  advertised model list.

## [0.6.0] - 2026-09-22

Every claim re-tested live against acpx 0.19.1 (codex-acp 1.13.0, claude-agent-acp
0.76.0 and 0.81.0, agy_acp_server 1.1.1).

### Added

- Completion: `sessions watch` and its `turn_result` event as the settlement signal
  (`WATCH_OUTCOME_UNKNOWN` = do not resubmit blindly); `sessions read --tail` for
  in-flight progress.
- Sessions: `sessions list --local`, `--resume-session` (takes `sessionId:`, not `id:`),
  closing a session whose cwd was deleted.
- agy: fixed-choice questions fail the prompt with exit 5 even under `--approve-all`;
  list advertised model ids with a deliberately bad `--model`; the reported
  checkpoint-corruption failure as a reason to prefer `exec`.
- claude: pinning a newer adapter via `agents.claude.argv` (`claude-opus-5-5` needs
  Claude Code 2.1.280+); `~/.claude/CLAUDE.md` still loads for a `--cwd` under `$HOME`.
- codex: `mcp_optional_startup_grace_ms = 0` for MCP servers dropped at startup.
- Limits: `--non-interactive-permissions fail`; exit 3 leaves partial work; shared
  `npm_config_cache` and exact adapter pins.
- Teardown: close pre-0.19 owners before upgrading. Catalog: nine new error strings.

### Changed

- **Breaking:** invariant 4 rewritten. Claude permission requests do reach acpx:
  the adapter starts in the Claude settings' `permissions.defaultMode`, and
  `--deny-all` refuses whatever that mode escalates (exit 5). codex's real control is
  its workspace-write sandbox rooted at `--cwd`.
- **Breaking:** the agy recipe now carries `--approve-all` (without it every write is
  refused) and double-quotes the prompt (single quotes passed a literal `$D`).
- agy: the built-in `acpx antigravity` (acpx 0.17.1) needs the `.par` on PATH or a
  config override; the registry archive is a valid source.
- agy auth rewritten: no `auth.type` fails fast with exit 1; a hang means `auth.type`
  is set but never signed in. On macOS the credential lives in the Keychain, and
  `GEMINI_HOME` alone does not isolate it.
- Invariant 2: the lookup stops at the nearest `.git` directory or file (worktrees);
  outside git only the exact `--cwd` is checked.
- Teardown: SIGKILL no longer strands the adapter stack on 0.19. Liveness uses PIDs
  and `comm` only, with a pattern that actually matches queue owners.
- claude: bundled Claude Code is 2.1.257 via the built-in adapter `^0.76.0`.

### Removed

- The Fable model-id example: adapters now advertise a different id; pass the exact
  advertised id with `--model`.

### Fixed

- A global flag after the agent exits 1, not 2.
- claude has an effort knob: `set effort`.
- `set model` fuzzy-matches rather than rejecting; an unknown `--model` reads
  `Model '<id>' not found`.
- Status: an owner that is gone reads `idle`; JSON reports `alive`; `dead` means an
  unhealthy lease or an abnormal exit.
- `--format quiet` no longer contradicts the log-based supervision advice.
- An object-shaped `--mcp-config` fails with one clean line, not a stack trace; agy
  MCP failures read `failed to initialize`.
- `ACPX_TERMINAL_MAX_OUTPUT_BYTES` only lowers the 64 KiB default. Exit 130 is racy.
- The previous `pgrep -fl` liveness command could print secrets from wrapper-shell
  command lines.

Verified against: acpx 0.19.1, claude-agent-acp 0.76.0, agy 1.2.8, agy_acp_server 1.1.1.

## [0.5.1] - 2026-09-11

### Removed

- Content agents never act on mid-run: the agy OAuth-URL capture choreography (the
  Failures catalog still routes both auth signatures to the compressed auth bullet),
  the session-creation-stall bullet (acpx prints its own remedy at failure time),
  issue/build provenance, the adapter float/pin backstories (kept as one-liners), the
  hand-install note and duplicate invocation block in Linux / NixOS. 20,097 -> 18,493
  chars.

## [0.5.0] - 2026-09-11

### Added

- Syntax authority section: `acpx --skill show acpx` is the syntax source of truth,
  retrieved tiered (`--help` first, grep/sed a topic second, dump-to-scratch-file only
  for novel authoring - never into the transcript; the reference is ~29k chars).
- When this lane section: the herdr-vs-acpx-vs-in-session routing rule, so the skill is
  self-contained instead of relying on a private harness config.
- agy: sibling-file reads warning (one directory per agent) - previously only in the
  herdr-faq sibling skill.

### Changed

- The file now carries only the vendor-reference delta: exit codes, failure semantics,
  traps, and per-agent recipes. Invariant 4 absorbed the "permission flags are not a
  sandbox" bullet; the Failures catalog is compressed to error string -> fix + section
  pointer.
- Description names the lane condition (outside a herdr pane / no HERDR_ENV).

### Removed

- Everything retrievable verbatim from `acpx --skill show acpx`: the sessions verb
  table, `Ctrl+C`/`cancel` semantics, `--format` enumeration, prune how-to, headful
  takeover walkthrough. MCP era-mismatch history, `.par` provenance, and measurement
  backstories compressed to their actionable clauses. 27,963 -> 20,128 chars.

## [0.4.0] - 2026-09-11

### Added

- Invariant 6: a persistent session leaves a resident process stack (~700 MB per executor)
  until `sessions close`; the idle TTL is the backstop and `--ttl 0` removes it. Learned
  from a real incident: seven forgotten owners from dispatched runs held ~4.9 GB RSS for
  hours, all heartbeating `queueDepth: 0` lock files.
- Teardown section: close as the last line of every scripted run, the pgrep leak check,
  plain `kill` (never `kill -9`) for stragglers - acpx 0.15.1 kills the adapter by PID only,
  so SIGKILL strands the `npm exec -> node -> agent` subtree on PID 1 - plus the
  `~/.acpx/config.json` `ttl` key and a `sessions prune --older-than 7` cadence.
- Per agent now opens with the exec-vs-session fork: `exec` is temporary, unsaved, and not
  queue-aware (nothing to leak), so it is the default for dispatched work; `-s <name>` is
  for queued follow-ups or reading `sessions history` afterwards.

### Changed

- Both launch recipes (codex, claude) now end with `sessions close` instead of stopping at
  "background it and read the log".
- Dropped `--ttl 0` from the codex recipe and from the Limits guidance; both spots now say
  what it costs and reserve it for human-driven warm sessions.
- The `sessions close` row in the Sessions table leads with teardown (per upstream
  docs/sessions.md: marks closed, sends ACP `session/close`, tears down adapter processes)
  instead of reading as a mere precondition for `codex resume` / `sessions export`.

## [0.3.0] - 2026-09-09

### Added

- agy: provenance of `agy_acp_server.par` - shipped by the Antigravity install, sha512-verified
  against Google's manifest, never downloaded by acpx or by this skill. Build
  `20260818_01_RC01` is pinned and does not update itself. Clears the Socket alert on unverified
  executable provenance.
- agy: Linux / NixOS section - the `--uid=` wrapper, the mandatory `SSL_CERT_FILE` export, and
  installing `agy` by hand rather than piping the installer (its `agy install` step writes to
  `~/.bashrc` / `~/.profile`).
- agy: how to capture the OAuth URL the server opens silently, and how to complete the callback
  by hand on a headless box.
- Failures: `502 Bad Gateway: Failed to connect to backend API` (a missing CA bundle on NixOS,
  surfacing as invariant 5 - exit 0 with `[done] end_turn`), and `authenticate` never returning.

### Changed

- agy: the credential split is now stated exactly - the server reads
  `~/.gemini/antigravity-acp/acp_token.json` and never the CLI's token; `GEMINI_HOME` relocates
  the whole tree.

### Removed

- `ACPX_AUTH_OAUTH_PERSONAL=1` as auth guidance. It is dead in build `20260818_01_RC01`
  ("Environment-based auth selection has been removed") and its absence makes the server hang
  on `authenticate` rather than error. Replaced by `auth.type` in
  `~/.gemini/antigravity-acp/settings.json`.

Verified against: agy 1.1.28, agy_acp_server 20260818_01_RC01, acpx 0.15.1 on NixOS.


## [0.2.1] - 2026-09-09

### Added

- `gemini-3.7-flash-medium` named as the recommended agy default, with the measurement behind
  it: on par with Opus for rubric-driven bulk work and far faster, while 3.8-flash-high scored
  worse on the same task.

## [0.2.0] - 2026-09-09

### Added

- The mechanism behind the permission finding: the claude adapter spawns its binary with
  `--allow-dangerously-skip-permissions --setting-sources=project,local`, so no permission
  request ever reaches acpx's policy layer. `--deny-all` is not ignored, it is unreachable -
  and the same flag list independently explains why user-scope settings are excluded.
- agy auth guidance: `security.auth.selectedType: "oauth-personal"` is the subscription path
  and the intended default, there is no tier setting and no `agy` auth subcommand, and
  re-running with `ACPX_AUTH_OAUTH_PERSONAL=1` is non-destructive and needs no browser while
  the token is valid. Entitlement problems are server-side; do not "fix" them with an API key.
- agy verification prompts must ask for a bare reply and have their whole log read - agy
  routes answers into brain artifact files, so a `tail` cannot distinguish "no tools" from
  "answered elsewhere".

### Changed

- Rewrote the MCP section around stdio as the normal case. An era mismatch (MCP 2026-07-28
  retired the `initialize` handshake; dual-era clients probe stdio with `server/discover` and
  fall back) is now described generically: a conforming legacy server answers with an error,
  one that aborts kills the pipe. agy probes, the codex and claude adapters do not. Removed
  the transport-specific setup recipe.

## [0.1.2] - 2026-09-09

### Added

- Worked recipe for giving agy an MCP server it does not already have - the case that kept
  being re-derived from scratch. Covers serving over HTTP (and that a 406 is the normal
  handshake reply), the fact that the same server needs an OBJECT map for the plain `agy` CLI
  and an ARRAY for acpx, why the acpx config must be a dedicated file rather than the CLI's,
  the one-line verification exec, and the fan-out shape with one directory per agent.
- Note that an HTTP MCP server is unsupervised: if it dies mid-run every agent silently loses
  its tools and the turn still ends `[done] end_turn`.

## [0.1.1] - 2026-09-09

### Changed

- Shortened the frontmatter description to 219 characters (was 279) so it stays under the
  250-character budget; triggers are unchanged.

## [0.1.0] - 2026-09-09

### Added

- Launch-and-drive playbook for acpx subagents (agy/Antigravity, codex, claude), distilled
  from ~180 real invocations across eight sessions and re-verified against acpx 0.15.1. Five
  invariants, a complete recipe per agent, plus Sessions, Completion, MCP, Limits, and a
  failure catalog keyed by the exact error string.
- The Antigravity escape hatch as a first-class recipe: acpx has no agy adapter and issue #362
  is closed as externally blocked, the built-in `gemini` agent is the public Gemini CLI and is
  dead for Code Assist, so `--agent <agy_acp_server.par>` is the only route - with its one-time
  `ACPX_AUTH_OAUTH_PERSONAL=1` auth, real-cwd requirement, and effort-in-the-model-id rule.
- `--mcp-config` requires a JSON *array* of named servers; the standard object-keyed
  `mcpServers` map throws an uncaught Node exception rather than a clean error. Not mentioned
  at all in the shipped acpx reference.
- Exit-code table (0/1/2/3/4/5/130) and the `status` state semantics, both absent from the
  shipped acpx reference.
- "What acpx cannot do": ACP sessions never wake on injected messages, `codex queue --thread`
  cannot reach an acpx-driven session, acpx-spawned Claude sessions bind no IPC socket, and
  acpx cannot attach to a session it did not start.
- Limits new in 0.15.1: the 64 MiB incoming ACP message cap
  (`ACPX_MAX_ACP_MESSAGE_BYTES`) and `ACPX_TERMINAL_MAX_OUTPUT_BYTES`; and `exec
  --config-option` (0.14.0+) as the way to set model and effort without a named session.

### Fixed

- Corrects three beliefs carried in prior notes, each re-tested against 0.15.1: permission
  flags do **not** gate file writes (both adapters write under `--deny-all`, because neither
  raises a permission request); Fable **does** run through acpx (`--model
  'claude-fable-5[1m]'`); and `--model claude-opus-5` still works even though `set model`
  rejects it, because the two paths validate differently.

Verified against: acpx 0.15.1
