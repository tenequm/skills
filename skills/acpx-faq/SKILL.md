---
name: acpx-faq
description: Run coding agents (codex, claude, agy) through the acpx ACP CLI - one-shot dispatch into named sessions you can watch live. Use before launching or prompting an acpx agent, or when an acpx command fails, a session is missing, or a prompt is lost.
metadata:
  version: "0.15.1"
  categories: "agents, operations"
  topics: "acpx, acp, agent-orchestration, troubleshooting, headless-agents"
  upstream: "acpx@0.27.1, @agentclientprotocol/claude-agent-acp@0.118.1, @agentclientprotocol/codex-acp@2.16.1, agy@1.6.1"
  openclaw:
    homepage: https://github.com/tenequm/skills/tree/main/skills/acpx-faq
    emoji: "🔌"
---

# acpx FAQ

Drive coding agents headlessly through [acpx](https://github.com/openclaw/acpx) (>= 0.27.1):
another agent, vendor or account, run from a script or from another agent, in a plain
terminal, ssh or cron. In-session fan-out stays on the harness's own subagent tool. A
stateless one-shot of one agent on the launcher's own login (cron, a hook) is simpler as
that CLI's headless mode (`claude -p`): one less handshake to hang.

Syntax comes from the binary, not this file - never guess a flag:

1. `acpx --help` / `acpx <cmd> --help` - the flags you are about to compose.
2. One topic of the vendor reference (~49k chars - do NOT dump it into the transcript):
   `acpx --skill show acpx | rg -B2 -A12 '<term>'`.
3. Authoring something novel (a flow, an embedded runtime): dump it ONCE to a scratch file
   and grep that. The repo's `docs/` and `agents/<Agent>.md` cover more.

Read on demand:

- [references/failures.md](references/failures.md) - the error catalog. On a non-zero exit
  or an `[acpx] error` this file does not explain, `rg -F '<part of the message>'` it.
- [references/adapters.md](references/adapters.md) - adapter version pins, per-agent
  environment, model-id quirks, a second account, the legacy agy `.par` server, clean-room
  runs.

## The flow

One named session per task, one prompt, closed when the turn ends - `sessions ensure &&
prompt && sessions close` as one chained call. Use `exec` for a stateless answer with no
record worth keeping.

**1. Preflight** each agent and model under the lane's own login:

```bash
timeout 120 acpx --cwd "$D" --model <id> --format quiet <agent> exec \
  "Reply with exactly: OK <your model id>. Do not create any files." 2>&1 | tail -3
```

It catches auth and model errors before a fan-out. codex and agy reject an unadvertised
`--model` before the turn and print `Available models:` (a deliberately bad id is the
quickest model list); claude warns and forwards it. Do not stall on whether a login offers
a model: run this.

**2. Write the brief** to a file and pass it with `-f`: a long brief inline is hard to
quote and leaves no record to review. The brief, and every file the agent reads, goes to
that agent's vendor - keep out secrets and data the user has not cleared for that vendor.
Settle scope and permissions with the user before launch: a headless turn has nobody to
answer a question, and executors inherit the user's global instruction files, so a rule
like "ask before editing" ends the turn on an unanswered question and "use an
out-of-process executor" can launch a nested lane. Open every brief with:

> You are the executor for this task. Approved by the user: <scope, and the actions you may
> take without asking - e.g. edit files under <dir>, run tests, commit; no push>. Those
> actions need no further confirmation; do not wait for replies mid-turn. An action outside
> them is a blocker, not a judgment call. Do not hand this task to another agent
> (throwaway test sessions this brief asks for are the test, not delegation). Wait for
> every subagent you start and write <result file> before your final message; never end
> the turn with a background job or watcher running. If blocked, put `BLOCKED: <what,
> where>` at the top of <result file>, dump everything gathered so far below it, and end
> the turn.

Brief the outcome and where the data lives, not the commands. Keep a fix brief to the fix
(no measurement tasks, no scope added mid-run). Stage costly inputs (transcripts, logs,
run data) as a ready pack, and run deterministic checks (lint, tests, CI status) on the
driving side - a lane polling CI burns its time on waiting. Standing rules can also ride in
the system prompt: `--append-system-prompt "<text>"` (claude and agy; saved with the
session).

**3. Launch** the agent's chained line (Per agent) with the harness's own background
mechanism (Claude Code: the Bash tool's `run_in_background`), never a trailing `&` inside
the call - that child can die when the call returns. Claude Code stops a background
command at the call's `timeout` (default 30 min, max 2 h): set it above acpx's `--timeout`,
and split a job that would run past 2 h. Each parallel lane gets its own session name,
directory (ideally a worktree), temp paths and ports - worktrees do not isolate `/tmp`.
Several lanes in one call: `for n in a b c; do ( <chain for $n> ) > "lane-$n.log" 2>&1 &
done; wait`. Start lanes at `nice -n 19` and cap heavy ones: an oversubscribed host fails
test suites as timeouts. A sleeping host freezes every lane mid-edit (macOS: run the chain
under `caffeinate -i`); brief long lanes to commit at checkpoints. `--cwd` also carries
project context: at the project root the child picks up that project's `.mcp.json`,
AGENTS.md and skills; from a task subdirectory
it loses them, so pass task paths in the brief as absolute paths. If the harness's
classifier denies a full-access launch line, do not reword around it: hand the user the
exact line to run.

**4. Wait** for the background task's exit notification, then read the log's `exit=` line.
Never gate on `status`, never loop on `pgrep -f` (it matches other runs), and never
`sleep N; <check>` from the driver (Claude Code refuses even 25-30 s). Chain
dependent lanes with `&&`. A driver restart can kill only the launching shell: the turn
then finishes but the chained close is lost - check `sessions read <n> --tail` and the
result file before re-prompting (a re-prompt into a live turn queues a duplicate), then
close by hand.

**5. Verify** with the result file, not the exit code (Rules 5). After a lane that edits a
checkout also run `git -C "$D" status --porcelain` and `git -C "$D" log --oneline
origin/main..HEAD` - a lane can report a commit or push it never made. Rename the old
result file aside before a relaunch, as its own step rather than inside the launch line.

**6. Tear down.** The chain closes the session; a failed turn (exit 3 or 5) skips the
close and leaves it open for recovery. `acpx <agent> sessions list --local | rg -v closed`
lists that agent's open records across all directories - match yours by name and cwd. See
Teardown.

Rework - a correction, review or polish of a session's output - gets a fresh session fed
the brief plus the result file: an agent re-reading its own context misses what fresh eyes
catch. Do not park a session for expected follow-ups. The exception: a lane that ended early
with costly context (finished review reports) resumes with `sessions ensure --name <new>
--resume-session <sessionId>` and a continue brief saying what was lost.

## Rules

1. **Global flags precede the agent** (`--cwd`, `--model`, `--approve-all`, `--agent`,
   `--format`, `--timeout`, `--ttl`, `--mcp-config`). The prompt form accepts only `-s`,
   `--no-wait`, `-f` (the explicit `prompt` subcommand also `--expect-record <id>`); `exec`
   only `-f` and `--config-option`; other subcommands carry their own (`sessions watch
   --cursor`, `compare --timeout`). A misplaced or unknown flag exits **2** with `error:
   unknown option`.
2. **`-s <name>` never creates a session.** It resolves one, walking from `--cwd` up to
   the nearest `.git` - a directory *or file*, so each worktree and submodule is its own
   boundary; outside git only the exact `--cwd` is checked. No match exits **4**. Create
   it first with `sessions ensure --name <n>` in the same directory.
3. **`status` is not a turn signal.** It probes the queue-owner process, never the agent,
   and keeps saying `running` for the idle TTL after the turn has ended.
4. **Permission flags are not a sandbox.** The real filesystem control is which `--cwd`
   you hand it.
   - **claude** starts in the Claude settings' `permissions.defaultMode` (the adapter reads
     the user's `settings.json` itself, even without `ACPX_CLAUDE_INCLUDE_USER_SETTINGS`).
     With none set it starts in `auto` on adapter 0.101.0+ (a pin, adapters.md) and in
     `default` on the built-in 0.100. `acceptEdits` / `auto` apply edits with no
     permission request, so only what the mode escalates (in `auto`, also what its
     classifier cannot check) reaches acpx: `--deny-all` refuses those (exit 5).
     `--approve-all` grants them all - shell, network and MCP actions included, not only
     files under `--cwd` - so pass it only for a task the user approved, in a checkout
     scoped to it.
   - **codex** modes are `read-only`, `workspace-write`, `agent` (default),
     `agent-full-access` and `permission-profile:<id>`. Writes inside the sandbox (`--cwd`
     plus temp dirs) raise no request, so `--deny-all` still writes. Outside it they fail
     `Operation not permitted`: a linked worktree's gitdir (a sandboxed lane in a `git
     worktree` cannot commit: `index.lock`), toolchain caches under HOME (point `GOCACHE` and the like at temp), the macOS login
     Keychain (`gh auth token`), `/dev/stdout` from inside a tool, SwiftPM's nested
     `sandbox-exec`. **Do not infer network access from the mode** - `read-only` and
     `agent` lanes have reached the network; check with a one-line `curl` exec. A lane
     that commits in a worktree or needs the network gets `agent-full-access`; one that
     must not have network needs isolation outside codex. `--approve-all` does not change
     the mode; `INITIAL_AGENT_MODE=<mode id>` at spawn, or `codex set-mode <mode id> -s
     <n>` on a live session (kept across respawns), does (an unavailable id falls back to
     the default).
   - `--allowed-tools` / `--max-turns` reach only claude (and qoder).
5. **`[done] end_turn` and exit 0 are not proof of success.** A content-filter kill, an
   MCP load failure, an API error (a 401 during a token refresh, a 400 model rejection, a
   provider error - openclaw/acpx#850; codex-acp 2.16.0+ fails that turn instead), a
   truncated turn and an externally cancelled turn all end that way. Require a result file
   and check it.
6. **A session holds a resident process stack while busy or warm** - queue owner -> `npm
   exec` -> `node <adapter>` -> agent, plus its MCP servers, roughly 550-650 MB before
   MCP. After the idle TTL (default 300 s) the owner exits and the session stays
   resumable; the record stays open until `sessions close`. Do not add `--ttl 0`: it
   removes the only automatic reaper.
7. **Never `--no-wait` into a session whose launch line carries the close**: owner
   shutdown drops pending prompts silently and cancels the active turn.

## Per agent

`D` is the checkout the agent works in, `T` a task directory holding `brief.md`, the log
and the result file, `N` the session name. The array keeps cwd, agent and config
identical across the three calls (sessions key on agent command + cwd + name). The recipes
pass `--approve-all` because a headless turn has nobody to answer a permission request:
run them only for a task the user approved, with `D` a worktree or scratch directory
scoped to it (Rules 4). Model ids are examples: each runs on the user's own account with
that vendor and bills there.

### codex

```bash
D=/abs/checkout; T=/abs/task; N=work; A=(acpx --cwd "$D")
( "${A[@]}" codex sessions ensure --name "$N" &&
  "${A[@]}" codex set model gpt-6.3-astra -s "$N" &&
  "${A[@]}" codex set reasoning_effort high -s "$N" &&
  "${A[@]}" --approve-all --timeout 5400 --suppress-reads codex -s "$N" -f "$T/brief.md" &&
  "${A[@]}" codex sessions close "$N" ) > "$T/lane.log" 2>&1; echo "exit=$?" >> "$T/lane.log"
```

One-shot: `acpx --cwd "$D" --model <id> --approve-all codex exec --config-option
reasoning_effort=low -f "$T/brief.md"`.

- **Commits in a linked worktree, or network**: `export INITIAL_AGENT_MODE=agent-full-access`
  before the chain (Rules 4) - no sandbox at all, so only for an approved task in a
  checkout scoped to it.
- **OpenAI's content filter can stop a turn that still ends clean** (`[done] end_turn`,
  exit 0); security vocabulary in a filename, comment or prompt has triggered it on
  ordinary work. Read the transcript tail before believing completion, and report a
  filter stop to the user with what was finished rather than working around it.
- A model id the adapter or account lacks fails `Invalid params`, or a 400 that still ends
  clean - preflight. The built-in `^2.14.1` can resolve below 2.16.0; pin it (adapters.md).
- `exec` saves no session; `tail -f` the newest
  `~/.codex/sessions/<date>/rollout-*.jsonl` to watch it.

### claude

```bash
D=/abs/checkout; T=/abs/task; N=work; A=(acpx --cwd "$D" --model claude-opus-5-5)
( "${A[@]}" claude sessions ensure --name "$N" &&
  "${A[@]}" claude set effort high -s "$N" &&
  "${A[@]}" --approve-all --suppress-reads --timeout 2400 claude -s "$N" -f "$T/brief.md" &&
  "${A[@]}" claude sessions close "$N" ) > "$T/lane.log" 2>&1; echo "exit=$?" >> "$T/lane.log"
```

One-shot: `claude exec --config-option effort=high -f "$T/brief.md"`.

- **Pass the exact model id with `--model` at session creation** (`claude-fable-5-2` for
  Fable). `set model` fuzzy-matches and can silently land on another entry; a model switch
  resets effort.
- **Effort is `effort`**; `reasoning_effort` is codex's name and fails `Unknown config
  option` here.
- **User settings are excluded on purpose**, so user skills and user-scope MCP servers are
  missing (`/polish` "isn't available"). Set `ACPX_CLAUDE_INCLUDE_USER_SETTINGS=1` on
  every call. It also brings the user's `effortLevel` (`medium` without it, the setting's
  value with it): set effort explicitly when runs are compared. A `--cwd` under `$HOME`
  still loads `~/.claude/CLAUDE.md`.
- **Subagents run on their own configured model**, not `--model`: forbid them in a
  per-model run, or check the model usage before crediting a model.
- **A child can own a long wait, in the foreground.** A job it backgrounds dies when its
  turn ends (the chained close tears the stack down): `[done] end_turn`, exit 0, no
  result. Brief it to start the job with its Bash tool's `run_in_background` into a log,
  then wait in foreground loops of at most ~9 minutes, re-entered until done:
  `until rg -q '^DONE' job.log || [ $SECONDS -gt 500 ]; do sleep 15; done`. Cap the total
  and write `BLOCKED:` past it.
- **Subagents inside a child work**, but one spawned in the background can outlive the
  turn the same way - the preamble's "wait for every subagent" line is what prevents it.

### agy / Antigravity

```bash
D=/abs/real/dir; T=/abs/task       # D must exist: roots resolve through realpath
acpx --cwd "$D" --agent "agy acp" --approve-all --timeout 1800 \
     exec --config-option thought_level=medium -f "$T/brief.md" \
     > "$T/lane.log" 2>&1; echo "exit=$?" >> "$T/lane.log"
```

`agy acp` is the agy CLI's own ACP server (agy 1.5.0+), using the CLI's sign-in; the ACP
registry now ships the same CLI. The built-in `antigravity` agent still runs the legacy
`.par` server unless `agents.antigravity.argv` is `["agy","acp"]` (adapters.md), which
also gives `acpx antigravity -s <n>`. The built-in `gemini` agent is the public Gemini
CLI, a different product.

- **Writes need `--approve-all`** (with the scope rule in Rules 4). Without it every write
  is refused: exit 5 (or a stall to exit 3), with `[done] end_turn` still printed and no
  report. A lane writes without it
  only when agy's own `toolPermission` is `always-proceed` - do not rely on that.
- **Never pass a positional agent with `--agent`** (exit 2). With a named session, pass
  the identical `--agent` string on ensure, prompt and close.
- **Effort is `thought_level`** (`low|medium|high|xhigh`, per model; `thinking_level` is
  still accepted). Use only model ids the session advertises - a bad `--model` lists them,
  for this sign-in.
- **A fixed-choice question fails the prompt with exit 5** even under `--approve-all`
  (`Antigravity requested a user answer...`). Write briefs that never need a user choice.
- **agy reads sibling files unprompted** - agents sharing a directory reproduce each
  other's output. One directory per agent.
- **MCP failures hide inside a clean turn**: exit 0, `[done] end_turn`, and the reply is
  `The MCP server '<name>' failed to initialize: ...`. Grep every run that used MCP.
- **Prefer `exec`**, and for a verification prompt demand a bare reply and read the whole
  log: agy routes answers into artifact files, so add "Do not create any files".
- Flash suits rubric-driven bulk work; it misses real findings in review and bug-hunting.

## Sessions

- Sessions key on **(agent command, absolute cwd, optional name)**. `sessions ensure`
  walks up to the git root like `-s`: a same-named executor in a subdirectory of one repo
  reuses the ancestor's session (and its cwd) - give each executor its own name. A
  `.acpxrc.json` applies only at its exact `--cwd`.
- A target repo's `.acpxrc.json` can replace the adapter, the MCP set, the default agent
  or permission defaults, or disable `exec` - `acpx --cwd <dir> config show` before
  pointing acpx at a repo you do not control.
- `sessions close` marks the record closed, sends ACP `session/close` and takes down the
  owner and adapter processes. It is also required before `codex resume` and `sessions
  export`.
- **A warm owner keeps what it started with**: `--mcp-config`, `--no-fs` /
  `--no-terminal`, byte limits, `ACPX_CLAUDE_INCLUDE_USER_SETTINGS`, credentials,
  per-agent `env` keys and environment take effect only when the next owner spawns -
  close the session (or let it idle out) first.
- `sessions new|ensure --resume-session <id>` binds a record to a saved ACP session: pass
  a record `id:` of the same agent command (it retires that record's owner and rebinds it,
  context intact) or the ACP `sessionId:` from `sessions show`. A failed resume leaves the
  prior record closed, history kept. It loads a saved session
  into a new adapter; acpx cannot attach to a live process it did not start.

## Completion

`status` states: `running` (JSON: `alive` - the owner's socket answers), `idle` (no
owner), `dead` (an unhealthy lease, or an abnormal exit), `no-session`. Besides the
background task's notification and the result file:

- `acpx <agent> sessions watch -s <n>`: its `turn_result` event (`completed`, `cancelled`,
  `failed`) is the settlement signal for a tended multi-turn session. Without `--cursor`
  it first replays the retained window - match the `requestId` from `[queued] <id>`, and
  break out yourself (it never exits on an open session). `WATCH_OUTCOME_UNKNOWN` means
  the owner died mid-turn and the prompt may have run: check before resubmitting
  (`requestId` is not an idempotency key). `WATCH_OWNER_UNSUPPORTED` is an older owner -
  close it. A rotated cursor fails `WATCH_CURSOR_EXPIRED` - re-arm without it and dedupe.
- `sessions show <n>` (`lastActivity`, `historyEntries`), `sessions history <n>`, and
  `sessions read <n> --tail N` (shows in-flight tool calls).
- `--no-wait` acknowledges enqueueing (`[queued] <id>`), which is neither delivery nor
  completion - behind a running turn the prompt waits for the turn boundary.

From Claude Code, run a watch under the Monitor tool so each turn arrives as a
notification, keeping the last `cursor` when re-arming:

```bash
acpx --format json --cwd "$D" claude sessions watch -s work --cursor "$LAST" \
  | jq --unbuffered -c 'select(.type=="turn_started" or .type=="turn_result")
      | {type, requestId, status: .result.status}'
```

`--format quiet` prints only the final text (plus an `[acpx] tokens:` line on stderr) - no
`[tool]`, no `[done]`; judge quiet runs by exit code, result file and the one stderr line
`[acpx] error: <CODE> [<DETAIL_CODE>] <message>`. Supervise a text-format run by its log:
`rg -c '^\[tool\]' lane.log` and its mtime; `[compaction]` lines mark the agent compacting
its context. Check an exit code with `set -o pipefail`, bash `${PIPESTATUS[0]}` or zsh
`$pipestatus[1]` - `acpx ... | tail` reports tail's.

`acpx compare` runs its agents serially in one shared `--cwd` (each sees the others'
writes); a per-agent error does not stop the batch. Without `--timeout` each agent gets
300 s. It exits 1 if any row errored, else 5 if any was `permission_denied`, else 3 if any
was cancelled.

## Talking to a live session

- **Queue:** `--no-wait` prompts run in submission order after the running turn.
- **Steer:** `acpx <agent> steer -s <name> "text"` adds text to the running claude or
  codex turn without cancelling it (claude takes it at the next tool boundary) and prints
  `steered`; the reply continues in the original prompt's output. It never queues and
  exits 1 with `ACP_TURN_NOT_ACTIVE` when no turn runs, `ACP_STEERING_UNSUPPORTED` on a
  running agy turn, and `QUEUE_REQUEST_INVALID` against an owner an older acpx started
  (close the session, retry).
- **Redirect:** `cancel -s <name>`, then a new prompt - the only way to replace a turn,
  and the only way into a running agy turn. In a chained one-shot the cancelled prompt
  exits 0, so `&& close` runs and the session is gone: redirect into a fresh session fed
  the brief plus what is on disk.
- **Blockers:** the preamble's `BLOCKED:` result file, answered by a fresh session fed the
  brief plus that file - the blocking state (credentials, partial results) lives outside
  the conversation.
- **Mid-turn channel:** when a brief may need an answer mid-turn, tell the agent to append
  `PROGRESS:` / `QUESTION:` lines to a progress file and to poll an answer file with short
  foreground sleeps; tail the progress file from the driving side and write the answer.
  Steer carries instructions in; this channel carries the agent's questions out.
- **Recovery:** a failed or timed-out turn (exit 3, `turn_result: failed`) leaves the
  session intact - prompt the same name again, then close it yourself (the chain skipped
  the close). After the idle owner exits, the next prompt respawns and resumes the same
  conversation. A failed reconnect falls back to a new conversation only when the agent
  cannot find or load the saved one - silently, unless `--verbose` (`[acpx] session
  reconnect failed, started fresh session`); timeouts and interrupts never fall back.
  After any respawn check that `sessionId:` in
  `sessions show` is unchanged.
- **A signal on a blocking submitter** (SIGINT, SIGTERM, SIGHUP) cancels only its own
  prompt and exits 130; the owner and session survive, and only text streamed before it
  is saved. Before the prompt is queued the signal just kills the process (exit 143).

### Messaging a running child

- **A claude child is a full Claude Code session.** It binds its own inbox, the launching
  session's `ListAgents` lists it (as an ordinary peer, renamed on every respawn), and
  native `SendMessage` works both ways: an idle child starts a turn, a busy one reads the
  message between tool calls. Put the parent's session name in the first prompt so the
  child can answer, and subscribe with `SendMessage`'s `notify_when_idle` for a turn-end
  notice. These turns do not show in `sessions watch` or `sessions history`. A
  child under another `CLAUDE_CONFIG_DIR` is missing from `ListAgents`, but sends still
  work. `sessions ensure` briefly registers a short-lived process first - debounce
  anything that watches for lane starts.
- **A codex child** wakes when idle on `codex queue --thread <acp session id>`; a busy one
  takes `acpx codex steer`, and anything else waits for the turn boundary. Its sandbox
  blocks Unix sockets from the shell, so it cannot `SendMessage` out; an MCP server it
  loads runs outside the sandbox.
- **An agy child** has no inbox and no queue: `-s <name> --no-wait` is the only way in.
- **With [amesh](https://github.com/tenequm/amesh)** (a per-machine daemon plus the `amesh
  mcp` server, loaded by the child like any user-scope MCP server) one `send_message` tool
  reaches claude and codex children alike. A message to an idle codex child is queued and
  runs as its next turn. A codex child's address follows its thread title, which codex
  rewrites after the first turn - call `list_peers` right before each send. The daemon
  starts `codex app-server` itself, so under launchd or systemd it needs `codex`, `lsof`
  and `sqlite3` on its own `PATH`; without them every send to an idle codex thread is
  refused with `The message could not be written to <address>` (amesh after
  [#13](https://github.com/tenequm/amesh/pull/13) also takes `AMESH_CODEX_BIN`). A server run as `amesh mcp
  --parent <parent session id>` gives a child one tool, `send_to_parent`.
- **The parent's variables leak into children**: `CLAUDE_*` (session id, inbox socket,
  messaging token) into codex and agy shells, `CLAUDE_PID` and `TMUX` into claude
  children, plus the launching harness's own thread or session ids. Never use them for
  identity; `envBlock` on a named agent strips them (adapters.md).

## Teardown

`sessions close <n>` takes down the whole resident stack and marks the task finished. A
separate close is owed only after a failed turn's recovery or a tended multi-turn session.

Liveness and leak check - never `pgrep -l` or `ps -o args`: command lines of wrapper
shells can carry secrets, and the bracketed first letter keeps the pattern from matching
the shell that runs it:

```bash
PAT='[a]cpx.*__queue-owner|[c]odex-acp|[c]laude-agent-acp|[a]gy_acp_server|[l]ocalharness_external'
pgrep -f "$PAT" | wc -l                                      # 0 once your runs are closed
P=$(pgrep -d, -f "$PAT") && ps -o pid,ppid,etime,rss,comm -p "$P"   # no args column
```

- `close` returns before `npm exec` / `node` exit - poll for ~10 s before calling anything
  a straggler. Other people's runs count too; scope with `lsof -a -d cwd -Fn -p <pid>`
  (adapter and agent run in `--cwd`).
- **A straggler of your own run gets a plain `kill <owner pid>`**; SIGTERM normally takes
  the stack down within seconds. A hung stack can ignore it: `kill -9` each pid still
  there after ~15 s. A mid-turn kill loses the turn: `Queue owner disconnected before
  prompt completion; outcome unknown`.
- Closed records persist indefinitely; `sessions prune --older-than 7 --include-history`
  on a cadence deletes those records and their history (the event streams are the bulk of
  `~/.acpx/sessions`). Throwaway children in scratch dirs also leave
  `~/.claude/projects/<cwd-slug>/`, a trust entry in `~/.claude.json` and codex rollouts;
  prune cleans only acpx's records.

## MCP

`--mcp-config <path>` **replaces** the `mcpServers` acpx itself would pass (from
`~/.acpx/config.json` / `.acpxrc.json`) for that invocation. Servers the agent loads on
its own still load on top: codex's `config.toml` `mcp_servers`, and claude's user-scope
servers once `ACPX_CLAUDE_INCLUDE_USER_SETTINGS=1` - where a same-named `--mcp-config`
server wins. The path resolves against `--cwd`; paths *inside* the file are passed
verbatim.

**The file shape is not the standard one.** acpx wants a JSON *array* of named server
objects; the standard object-keyed map fails with `Invalid mcpServers in <path>: expected
array` (exit 1). `env` and `headers` are arrays of `{name, value}` too; a missing `type`
means stdio.

```jsonc
{ "mcpServers": [ { "name": "example", "type": "stdio", "command": "example", "args": ["mcp"],
                    "env": [ { "name": "LOG_LEVEL", "value": "info" } ] } ] }
```

- **A transport the agent does not advertise is skipped, not refused.** acpx forwards
  HTTP and SSE servers only to agents that advertise them (codex and `agy acp`: HTTP, not
  SSE) and warns once on stderr, `[acpx] Skipped MCP servers whose transport the agent
  did not advertise: <name> (sse)` - in text format only; `--format quiet` hides it. The
  turn runs without that server.
- **A stdio server that dies only under agy is an MCP era mismatch.** agy probes stdio
  with `server/discover`; a legacy server that *aborts* on the unexpected request kills
  the pipe. Fix the server (answer an error, or move to a current MCP SDK) or reach it
  over HTTP. The turn still exits **0**.
- **A live queue owner refuses a config change** (it carries the config path plus a
  fingerprint): `sessions close` first.
- **Verify the effective set, not the file** - a one-shot `exec` that asks the agent which
  MCP servers' tools it sees; the answer depends on the adapter's own config too.
- acpx does no `${...}` expansion; whatever the agent expands resolves in the environment
  it inherited from the **launcher**, so a variable like a session id resolves to *your*
  id. Never let an identity flow in through the environment.

## Limits

- Long unattended work: `--timeout 5400`, plus a wrapping shell `timeout -k` with a margin
  of minutes - teardown on a loaded host has taken ~5 min. For a recurring job, size
  `--timeout` to about twice its normal run: a model request that never returns shows no
  error. Exit 3 leaves partial, uncommitted work in the cwd - a relaunch prompt should say
  so.
- `--suppress-reads` on every long run; `--format quiet` for fleets you judge by exit code
  and result file.
- Headless permission requests nobody can answer are denied; a turn where none was
  approved and at least one was denied exits **5**.
- A `-f` file or stdin that parses as a JSON array is sent as ACP content blocks, not text.
- `--prompt-retries` retries only before the turn produced any session update, so a
  mid-turn provider failure still needs a re-prompt.
- Terminal output retention defaults to 64 KiB per call; `ACPX_TERMINAL_MAX_OUTPUT_BYTES`
  can only lower it. Incoming ACP messages cap at 64 MiB; a session queues at most 16
  prompts.

## Failures

| code | meaning |
|---|---|
| 0 | success - or one of the silent failures below; also `cancel` with nothing to cancel |
| 1 | agent / protocol / runtime error - the catch-all |
| 2 | usage error (`USAGE`): unknown, misplaced or conflicting flags, an empty or malformed `--agent`, `--timeout 0`, a missing prompt |
| 3 | `--timeout` exceeded; also claude's 60 s `session/new` deadline |
| 4 | no session found by the directory walk; an `--expect-record` mismatch |
| 5 | permission denied in this turn; an Antigravity fixed-choice question |
| 130 | interrupted (SIGINT/SIGTERM/SIGHUP once the prompt is queued) |

The common ones - everything else is in [references/failures.md](references/failures.md):

- `No acpx session found (searched up to <dir>)` (exit 4) - `sessions ensure --name <n>`
  first; confirm `--cwd` is inside the same repo boundary (Rules 2).
- `error: unknown option '--cwd'` (exit 2) - a global flag after the agent (Rules 1).
- `Timed out after <ms>ms` (exit 3) - the wall clock ran out; the session is intact,
  re-prompt it. If the log stops at `[client] initialize (running)`, the adapter never
  started (only Gemini has an initialize deadline) - usually an overloaded host: defer
  launches while load is far above the core count instead of raising `--timeout`.
- `Cannot apply --model "<id>": the ACP agent did not advertise that model` (exit 1) -
  pick from the list it prints. A claude id rejected against gpt ids means the agent name
  was omitted and acpx fell back to the default agent.
- `Authentication required` (exit 1) - the agent's own login is missing or expired; log in
  with that agent's CLI. Parallel codex lanes on one login race on token refresh: preflight
  once, then stagger launches.
- `You've hit your usage limit` / `hit your individual spend limit` (exit 1) - an account
  quota with a reset time, landing mid-turn on every lane of that login. Stop the fan-out;
  do not retry before the reset.
- `Session queue owner failed to start` (exit 1) - a slow owner start on a loaded host;
  relaunch.
- `Invalid mcpServers in <path>: expected array` (exit 1) - see MCP.

Silent failures worth an explicit check: content-filter kills, MCP load failures and
skipped MCP transports all end `[done] end_turn` with exit 0; a provider error can end as
a clean `end_turn`; a denied agy write ends `[done] end_turn` with exit 5; a `--no-wait`
prompt that "sent" may still be queued; `status` reads `running` long after completion;
`sessions close` drops pending `--no-wait` prompts with no error and cancels the active
turn, whose submitter exits 0 with `[done] cancelled`.
