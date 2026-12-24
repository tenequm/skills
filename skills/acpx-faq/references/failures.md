# acpx error catalog

Error string -> cause and fix. Find an entry with `rg -F '<part of the message>'` on this
file. Exit codes and the silent failures (a clean exit that is not a success) are in
SKILL.md. Under `--format json` a failure is one JSON-RPC error line: branch on
`error.data.acpxCode` / `detailCode` / `retryable`, not on message text.

## Usage (exit 2)

- `error: unknown option '--cwd'` - a global flag after the agent or subcommand, or `-s` /
  `--no-wait` on `exec`. Global flags go before the agent.
- `error: unknown option '--one-shot'` - not a verb; `exec` is the one-shot form.
- `Do not combine positional agent with --agent override` - drop the positional
  `claude`/`codex`.
- `Agent command must not be empty` - an empty `--agent` (unset variable).
- `Invalid --agent command: unterminated quote` / `empty command` - a broken quote, or a
  quoted empty string, in `--agent`.
- `Prompt is required ...` / `Prompt from stdin is empty` / `Prompt from --file is empty` -
  no prompt argument, no `-f`, and a terminal or empty stdin; or an empty brief file.
- `Prompt file must not be empty` / `Expected record id must not be empty` - an empty
  value for `-f` or `--expect-record`.
- `--timeout 0`, and conflicting flags, also exit 2.

## Sessions and files

- `⚠ No acpx session found (searched up to <dir>)` (exit 4) - `-s` never creates:
  `sessions ensure --name <n>` first; confirm `--cwd` is inside the same repo boundary
  (the walk stops at the nearest `.git` directory or file).
- `No named session "<n>" for cwd <cwd> and agent <agent>` (exit 1, `RUNTIME`, never
  `NO_SESSION`) - `sessions close|show|history|watch` with a wrong name, cwd or agent
  command; `sessions list --local`. At the end of a chain that ran: the agent's config
  entry changed meanwhile (adapters.md).
- `SESSION_RECORD_MISMATCH` (exit 4) - `prompt --expect-record <id>` named a different
  record than `-s` resolved; nothing was queued.
- `Failed to resume ACP session <id>: Internal error` - `--resume-session` got a record
  `id:` from a different agent command, passed through as an ACP id; use that record's
  `sessionId:`.
- `Cannot replay saved model "<id>": ...` - the adapter no longer advertises the model a
  saved session was created with (a pin change); start a new session.
- `Failed to replay saved session config option <key> = "<value>" ...`
  (`SESSION_CONFIG_OPTION_REPLAY_FAILED`) - a saved `set` value the agent no longer offers;
  every reconnect fails until `set <key> <advertised value>` replaces it, or start a new
  session.
- `already has an active writer (code -32600)` - `codex resume` while acpx still owns the
  thread; `sessions close <n>` first.
- `Prompt file not found: <path>` / `Prompt file is not a file: <path>` (exit 1) - a
  relative `-f` resolves against `--cwd`.
- `Working directory is unavailable: <cwd>` - the `--cwd` was removed or is unreadable. A
  session whose cwd you deleted still closes with `--cwd <old path>`.
- `exec subcommand is disabled by configuration (disableExec: true)` (exit 1,
  `EXEC_DISABLED`) - a config or `.acpxrc.json` sets `disableExec`, which blocks `compare`
  too; use a named session.
- `Agents "<a>" and "<b>" use the same command with different environments` (exit 1) -
  per-agent `env` keys on a command another agent shares; give that agent its own
  command (adapters.md).
- `Path is outside allowed cwd subtree` - file I/O the agent delegates to acpx (ACP
  `fs/*`) is confined to `--cwd`; symlinks out are refused, and under `--deny-all` even
  reads fail. `--no-fs` hands I/O back to the agent.

## Models and config options

- `Cannot apply --model "<id>": the ACP agent did not advertise that model. Available
  models: ...` (exit 1, any agent) - pick from that list; codex: or pin a newer adapter. A
  claude id rejected against a list of gpt ids means the agent name was omitted and acpx
  fell back to the configured `defaultAgent` (codex unless a config sets it).
- `Agent rejected session/set_config_option for model "<id>": ... Invalid value for config
  option model: <id>` (ACP -32602) - `set model` with no match; pass `--model` at session
  creation. Session-control errors can append the adapter's reason (`adapter reported
  "..."`) - match on the prefix.
- `Model '<id>' not found` (`RUNTIME:`, or `Failed session/set_config_option for model
  "<id>": ...` at creation) - a `--model` typo or an id the harness lacks; a 404 mid-turn
  reads `There's an issue with the selected model (<id>)`.
- `[acpx] warning: requested model ... was not in the Claude ACP advertised model list` -
  not an error: claude forwards the id as given (see adapters.md).
- `Claude Code 2.1.2xx does not support this model` - adapter too old; pin a newer one
  (adapters.md).
- `[error] RUNTIME: Codex turn failed.` (exit 1) - codex's provider refused or dropped the
  turn: a model the account lacks, an overload, the content filter. The reason is the
  agent text just above it; `--format json` adds `codexErrorInfo`. An adapter below 2.16.0
  prints the same text and exits 0 (adapters.md).
- `Unknown config option: reasoning_effort (ACP -32602)` - that is codex's knob; claude's
  is `effort`, agy's `thought_level` (`thinking_level` is accepted too).
- `Thinking level "<v>" is not offered for model "<name>"` (agy) - pick a level that
  model offers.
- `Agent rejected session/set_config_option for "fast-mode"="on": Invalid params` (codex
  2.16.0+) - the values are `off`, `fast`, `ultrafast`.

## Auth and quota

- `Authentication required` (exit 1, `detailCode=AUTH_REQUIRED`) - the agent's own login
  is missing or expired.
  - agy legacy `.par` server: no `auth.type` in its `settings.json` (adapters.md).
  - claude: `OAuth session expired` (`QUEUE_RUNTIME_PROMPT_FAILED`), or at session start
    `Unable to validate model: OAuth refresh token is no longer valid; run /login` - log in
    again under the same config dir. `this login reached its time limit and cannot be
    renewed` needs a new login; for unattended jobs its own hint is `claude setup-token`
    plus `CLAUDE_CODE_OAUTH_TOKEN`.
  - codex: parallel lanes on one login race on refresh-token rotation - preflight once,
    then stagger launches. After the race a fresh `codex login` is not enough: codex's
    shared `app-server-daemon` processes keep serving the invalidated login:
    `Your access token could not be refreshed ...`. Stop your own codex daemons, then
    relaunch about 60 s apart.
  - Other agents (`grok-build`): log in with the agent's own CLI.
  - A failed `ensure && prompt` leaves the record open - close it.
- `RUNTIME: Unable to validate model: Could not resolve authentication method` (claude) -
  a fresh HOME hides the macOS login Keychain; keep HOME.
- `[acpx] error: ...` followed by `hint: the provider appears rate-limited; retry later,
  switch model, or check provider quota/billing.` (exit 1) - quota, usage-limit and auth
  failures carry the provider's own text; codex-acp below 2.16.0 ends an overload clean
  (openclaw/acpx#850).
- `QUEUE_RUNTIME_PROMPT_FAILED You've hit your usage limit ... try again at <date>`, or
  `You've hit your individual spend limit ... your 5-hour limit resets <time>` (exit 1,
  `RUNTIME` with no detail code on `exec`) - an account quota with a reset time, not a
  transient. It lands mid-turn and stops every lane on that login: stop the fan-out, do
  not retry before the reset; switch account or model, or re-prompt the open session after
  the reset (match on `hit your`, not the detail code).
- `invalid_rapt` in agy's `antigravity-cli/log/acp-server-*.log` - the ADC login lapsed:
  `gcloud auth application-default login`.

## Queue owner

- `Session queue owner failed to start for session <id>` (exit 1) - the new owner took
  longer than acpx's 60 s start wait (a loaded host), not a launch collision: relaunch.
- `Queue owner disconnected before prompt completion; outcome unknown` (exit 1) - the
  owner died mid-turn, or dropped a slow reader (a stalled stdout consumer, a full output
  spool) while the prompt kept running; check `sessions history` and the cwd before
  resubmitting.
- `[acpx] error: RUNTIME QUEUE_OWNER_CLOSED Queue owner is shutting down` (exit 1) - the
  owner went down mid-turn (a driver restart, a close from elsewhere); the record
  survives: check `sessions history`, then re-prompt the same `-s`.
- `Timed out cancelling foreground prompt; request outcome is unknown` - an interrupted
  submitter's cancel did not settle within 2.5 s; inspect `sessions history` or `sessions
  watch` before resubmitting.
- `Queue owner is overloaded (16/16 queued)` (`QUEUE_OWNER_OVERLOADED`, retryable) - a
  session queues at most 16 prompts; `queueMaxDepth` in config raises it.
- `QUEUE_OWNER_IDENTITY_UNVERIFIED` / `QUEUE_OWNER_RETIREMENT_INCOMPLETE` - acpx kept a
  live owner's lease rather than guess: close or wait. A leftover
  `.acpx/queues/<key>.lock.guard` (or its `.reclaim` dir) blocks recovery until you stop
  every acpx process using that home and remove it by hand. Never share one queue home
  across hosts or namespaces.
- `Session queue owner uses a different MCP config; close the session before retrying`
  (exit 1, `QUEUE_MCP_CONFIG_CONFLICT`) - `--mcp-config` changed under a live owner.
- `Invalid queue request` (`QUEUE_REQUEST_INVALID`, exit 1) - a newer request (`steer`)
  sent to an owner an older acpx started; nothing was sent. Close the session (or let it
  idle out) and retry; better, close owners before upgrading acpx.
- Owners lingering with no `--ttl 0` on the command line - `acpx --cwd <dir> config show`:
  a `ttl` key in `~/.acpx/config.json` or the project's `.acpxrc.json` sets the default
  idle TTL, and `"ttl": 0` disables the self-reap for every invocation it covers.

## Timeouts and limits

- `Timed out after <ms>ms` (exit 3) - the wall clock ran out; check `sessions show` for
  `lastActivity`. Partial, uncommitted work stays in the cwd - say so in the relaunch
  prompt. An adapter-side timeout surfaces as exit 1 instead. A log that stops at
  `[client] initialize (running)` is an adapter that never started: claude has no
  initialize deadline (only Gemini does), so on an overloaded host it burns the whole
  `--timeout` - defer launches instead. A turn stuck on one model request that never
  returns also shows no error until the timeout.
- `Claude ACP session creation timed out before session/new completed.` (exit 3,
  `CLAUDE_ACP_SESSION_CREATE_TIMEOUT`) - `session/new` has its own 60 s deadline,
  independent of `--timeout` (its hint naming `--timeout` is wrong); a heavy MCP set or a
  cold npx cache trips it. Raise `ACPX_CLAUDE_ACP_SESSION_CREATE_TIMEOUT_MS`.
- `ACP message exceeded ACPX_MAX_ACP_MESSAGE_BYTES (<n> bytes)` (exit 1,
  `ACP_MESSAGE_TOO_LARGE`) - incoming ACP messages cap at 64 MiB; the variable raises it,
  `0` disables.
- `Permission prompt unavailable in non-interactive mode` (exit 5) -
  `--non-interactive-permissions fail` stops at the first request instead of denying it.

## MCP

- `Invalid mcpServers in <path>: expected array` (exit 1) - acpx wants a JSON array of
  named server objects, not the standard object-keyed map.
- `MCP config file not found: <path>` / `MCP config file is not a file: <path>` (exit 1) - a
  relative `--mcp-config` resolves against `--cwd`.
- `[acpx] Skipped MCP servers whose transport the agent did not advertise: <name> (sse)`
  (stderr, text format only; the turn exits 0 without that server) - codex and `agy acp`
  take HTTP, not SSE.
- `The MCP server '<name>' failed to initialize` (agy, exit 0) - a legacy stdio server
  that aborts on agy's `server/discover` probe; fix the server or reach it over HTTP.

## agy

- `Failed to spawn agent command: agy_acp_server.par` (exit 1, `AGENT_SPAWN_ENOENT`) - the
  built-in `antigravity` with the legacy `.par` off PATH; use `--agent "agy acp"` or
  `agents.antigravity.argv: ["agy","acp"]` (adapters.md). Any `--agent` or `argv` whose
  executable, interpreter or cwd is missing gets the same detail code.
- `Agent does not advertise _session/steering; nothing was sent.`
  (`ACP_STEERING_UNSUPPORTED`, exit 1) - `steer` into a running agy turn; `cancel` and
  re-prompt instead. On an idle session `steer` fails first with `No running turn to
  steer` (`ACP_TURN_NOT_ACTIVE`) for every agent.
- A stall at `[client] session/new (running)` until timeout (exit 3) - the legacy `.par`
  server has `auth.type` set but was never signed in; sign in once interactively.
- `502 Bad Gateway: Failed to connect to backend API` (exit 0) - missing CA bundle on
  NixOS (adapters.md).
- `Antigravity requested a user answer...` (exit 5, `PERMISSION_PROMPT_UNAVAILABLE`) - a
  fixed-choice question that reached acpx as a permission request (from acpx's docs; not
  re-run). On agy 1.6.3 and 1.6.4 the question is printed and the turn ends clean instead. Rewrite the brief so it never needs one.
- `did not advertise model support`, `Thinking level "<v>" is not available without an
  active model`, or `plan model not specified` with exit 0 - agy could not reach its
  backend at start; retry once the network is back.
- `RUNTIME: This client is no longer supported for Gemini Code Assist`, or `Gemini CLI ACP
  startup timed out before initialize completed` - you used the built-in `gemini` agent
  (the public Gemini CLI, a different product); use agy.
- `could not find doneCh for checkpoint` - a legacy `.par` server death mid-checkpoint broke a
  saved conversation; the only reported recovery is moving
  `~/.gemini/antigravity-acp/conversations/<id>.db` aside, which loses that conversation's
  history (keep the file until the new run works). Prefer `exec` with agy.

## Other

- `rm -f style commands are not permitted` (codex in `agent-full-access`, exit 0) - codex's
  own check refuses the whole command line. Leave cleanup to the driver.
- `The message could not be written to <address>` (amesh, to an idle codex thread) - the
  delivery failed; first check that the amesh daemon finds `codex`, `lsof` and `sqlite3`
  (its service `PATH`, or `AMESH_CODEX_BIN`).
- `Missing --skill action.` (exit 1) - `--skill` needs `show|list|install|export|help`.
- `WATCH_OUTCOME_UNKNOWN`, `WATCH_OWNER_UNSUPPORTED`, `WATCH_CURSOR_EXPIRED` - see
  Completion in SKILL.md.
