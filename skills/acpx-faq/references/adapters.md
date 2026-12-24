# Adapters, pins, accounts and clean-room runs

What a typical lane never touches: which adapter build runs, per-agent environment,
model-id quirks, a second account, the legacy agy `.par` server, and runs isolated from
the user's global setup.

## How acpx finds an adapter

Adapters run through `npm exec` unless the adapter package (`claude-agent-acp`,
`codex-acp`) is installed alongside acpx (its own `node_modules` tree; PATH is not
consulted) - that copy wins over the package fallback, and upgrading acpx never updates
it. A fresh HOME per job re-downloads them (hundreds of MB each); share one
`npm_config_cache`. The npx cache also reuses stale builds, so pin exact adapter versions
in `~/.acpx/config.json` (`agents.<name>.argv`), in the `--package=` form the built-ins use
(`["npx","-y","--package=<pkg>@<ver>","--","<bin>"]`) - the positional `npx -y <pkg>@<ver>`
breaks when acpx itself runs under npx.

A pin freezes which model ids work. **Changing `agents.<name>.argv` or a
`<cwd>/.acpxrc.json` override changes the agent command, so existing `-s` sessions stop
resolving (exit 4)** - close them before re-pinning. The edit also hits a lane that is
running: its turn finishes, then the chained close fails `No named session "<n>"` (exit 1).
Check the result file, then close it with the old command: `acpx --cwd <dir> --agent "<old
argv as one string>" sessions close <n>`. acpx moving its own built-in range does not
orphan sessions. `acpx --cwd <dir> config show` prints the effective config.

## Per-agent environment

An `agents.<name>` entry (global config or `<cwd>/.acpxrc.json`) can carry `env` (values
set on the agent), `envBlock` (inherited names removed) and `envAllow` (inherit only these
plus process essentials):

```json
{"agents":{"codex-lane":{"argv":["npx","-y","--package=@agentclientprotocol/codex-acp@2.18.0","--","codex-acp","--lane-a"],
  "env":{"CODEX_CONFIG":"{\"model_reasoning_effort\":\"high\"}"},"envBlock":["CLAUDE_CODE_ENTRYPOINT"]}}}
```

`CODEX_CONFIG` (a JSON object merged into the codex config) sets the effort; `codex-acp`
ignores extra arguments, a `-c key=value` included, so `--lane-a` only makes the command
distinct.

- They apply only to agents selected by name (`acpx codex-lane ...`); `--agent <command>`
  ignores them.
- Sessions key on the command, so two agents with the same `argv` and different env keys
  are refused (`Agents "<a>" and "<b>" use the same command with different
  environments`, exit 1) - give the entry a command no other agent uses, as above.
- A warm owner keeps its environment: close the session after changing them.

## codex

- **Built-in adapter**: `@agentclientprotocol/codex-acp` floats on `^2.16.0`, the first
  version that fails a turn on a terminal provider error (exit 1) instead of ending it
  clean (openclaw/acpx#850). An older pin, or an older copy installed beside acpx, still
  prints the error as text and ends `[done] end_turn`, exit 0. For a reproducible lane pin
  a current one:
  `{"agents":{"codex":{"argv":["npx","-y","--package=@agentclientprotocol/codex-acp@2.18.0","--","codex-acp"]}}}`.
  An exact pin still floats the codex binary inside it by patch (2.18.0 depends on
  `@openai/codex ^0.180.0`; a caret on 0.x locks the minor).
- **`fast-mode` values are `off`, `fast` and `ultrafast`** since 2.16.0, only on models with
  a faster tier; `on` fails `Invalid params`. acpx 0.27.4 translates a saved `on` when it
  reconnects.
- **The advertised model list differs per account**: a model the account lacks is rejected
  as unadvertised, or fails the turn. Preflight under the lane's own login.
- **Commands run in a zsh login shell** that re-reads `$ZDOTDIR/.zshenv` (default
  `~/.zshenv`) and then `.zprofile`: unsetting a secret in the launcher does not keep it
  out, a PATH order set in `.zshenv` can be undone by `.zprofile` (the lane then runs a
  different binary or account than you tested), and whatever the shell prints lands in the
  rollout files under `~/.codex/sessions`.
- **MCP servers still starting when codex builds its tool list are dropped** (1 s shared
  grace). `mcp_optional_startup_grace_ms = 0` in `config.toml` waits for each server's own
  `startup_timeout_sec` instead.
- **Handing off to a human TUI**: `sessions close` first, then `codex resume <id>` -
  `agentSessionId` from `sessions show` when it prints one, else `sessionId` (the ordinary
  codex rollout id).

### codex clean-room run

`--mcp-config` cannot stop codex's own `config.toml` servers, and the global `AGENTS.md`
lives in the codex home, so give the job its own home and keep only the login. `apps =
false` matters: without it the login's ChatGPT apps load as `codex_apps` tools (sites,
documents, connected services) that can act on the account. The job gets no shell and no
web search, but keeps `apply_patch` and subagents; add only servers the user approved for
it.

```bash
D=/abs/job/dir
H=$(mktemp -d)
ln -s ~/.codex/auth.json "$H/auth.json"      # same login; shares the refresh token
cat > "$H/config.toml" <<'EOF'
model = "gpt-6.3-astra"
model_reasoning_effort = "medium"
web_search = "disabled"
mcp_optional_startup_grace_ms = 0

[features]
shell_tool = false
apps = false
EOF
CODEX_HOME="$H" acpx --cwd "$D" --approve-all --timeout 1800 codex exec -f "$D/brief.md"
```

Add the servers the job may use as `[mcp_servers.<name>]` tables. Rollouts land under
`$H/sessions/YYYY/MM/DD/`. Ask the model to list its tools before trusting the setup.

## claude

- **Model ids.** `set model` fuzzy-matches against the adapter's advertised list and can
  silently land on a different entry (e.g. `opus[1m]`; an unversioned alias takes the
  newest row) - and so does `sessions ensure --model` on a session that already exists.
  An id with no match fails `Invalid value for config option model` (it goes to Claude Code
  first, which refuses with `... Model '<id>' not found`). An unknown `--model` passes
  `sessions ensure` on adapter 0.119.2 and fails at the first prompt with `Model '<id>' not
  found`; the built-in 0.100 already fails it at creation. Quote ids with brackets
  (`'...[1m]'`) - globs.
- **Unadvertised ids still run.** acpx prints `[acpx] warning: requested model ... was not
  in the Claude ACP advertised model list` and forwards the id as given
  (`'claude-fable-5-2[1m]'`, a model newer than the adapter). The warning is not proof of
  what ran - ask for "OK <your model id>" under `--format json` and read the model usage (a
  background haiku entry is normal).
- **The bundled Claude Code is whatever the adapter pins.** The built-in adapter range is
  `^0.100.0` (Claude Code 2.1.316); a caret on 0.x locks the minor, so upgrading acpx does
  not reach newer builds. An older pin fails newer models with `Claude Code 2.1.2xx does
  not support this model`, or runs one as an unknown custom model (Claude Code 2.1.353 and
  `claude-opus-5-6`: the picker row is named by its raw id, not "Opus 5.6"). Point the
  adapter at the installed, self-updating `claude` instead, so new models need no re-pin
  (`CLAUDE_CODE_EXECUTABLE` takes a path or a name on PATH; Claude Code 2.1.327+):
  `{"agents":{"claude":{"argv":["npx","-y","--package=@agentclientprotocol/claude-agent-acp@0.119.2","--","claude-agent-acp"],"env":{"CLAUDE_CODE_EXECUTABLE":"claude"}}}}`.
  Without the `env`, 0.119.2 runs its bundled Claude Code 2.1.355. 0.119.2 also puts
  `--model` first: earlier adapters could move a session to `ANTHROPIC_MODEL` or the
  user's `settings.model`. Any command containing `claude-agent-acp` keeps acpx's claude
  handling.
- **Start mode.** The adapter reads `permissions.defaultMode` from `<claude config
  dir>/settings.json`, project and managed settings itself, so the user's value applies
  even without `ACPX_CLAUDE_INCLUDE_USER_SETTINGS`. With none set, 0.101.0+ starts in
  `auto` and the built-in 0.100 in `default`; `disableAutoMode: "disable"` starts it in
  `default`.
- **User settings.** acpx reads `ACPX_CLAUDE_INCLUDE_USER_SETTINGS` from its own
  environment and re-applies settings whenever the session's process spawns (create, load,
  resume); a live owner keeps what it started with, so after changing it close the session
  or let the owner idle out. A `--cwd` under `$HOME` still loads `~/.claude/CLAUDE.md`
  through the ancestor walk, with or without the variable.
- **Second account**: export `CLAUDE_CONFIG_DIR` and `CLAUDE_SECURESTORAGE_CONFIG_DIR`
  before `acpx`; the child inherits them. Set them on **every** call, not only the first -
  whichever call respawns an idle session decides its account. A tiny wrapper script that
  exports them and execs acpx makes that hard to forget; so does a named agent with its own
  command and those two in `env` (Per-agent environment). On macOS a fresh HOME hides the
  login Keychain (`Could not resolve authentication method`) - keep HOME.
- **Clean-room run** - put the run directory outside `$HOME` (no ancestor CLAUDE.md) and
  give it a project deny list in that new temp directory (tools the job must not use).
  Without the user-settings variable the job gets the `--mcp-config` servers plus Claude
  Code's own (2.1.357 loads `claude-artifacts` and `claude-code-remote`), which the deny
  list drops:

  ```bash
  D=$(mktemp -d)
  mkdir -p "$D/.claude"
  echo '{"permissions":{"deny":["WebSearch","WebFetch","Bash","Agent","Write","Edit",
    "mcp__claude-artifacts","mcp__claude-code-remote"]}}' \
    > "$D/.claude/settings.json"
  acpx --cwd "$D" --model claude-opus-5-6 --mcp-config "$D/mcp.json" --approve-all \
       claude exec -f "$D/brief.md"
  ```

## agy

Two ACP servers drive Antigravity. SKILL.md uses the CLI's own (`--agent "agy acp"`), which
is also what the ACP registry now distributes (`antigravity acp --process-per-session`);
the standalone `.par` server below is legacy. Switching servers re-keys sessions - start a
new one.

### `agy acp` details

- **Named agent instead of `--agent`**: `{"agents":{"antigravity":{"argv":["agy","acp"]}}}`
  in `~/.acpx/config.json` or a project `.acpxrc.json` makes `acpx antigravity sessions
  ensure`, `-s` and `close` work without repeating the `--agent` string, and lets the
  per-agent env keys apply. It shadows the built-in `.par` command.
- **Home override**: `--gemini-dir` (default `.gemini`) and `--app-data-dir` go after the
  subcommand: `--agent "agy acp --gemini-dir /abs/home"`. Before it (`agy --gemini-dir X
  acp`) agy 1.6.4 exits 2 with `flags provided but not defined`.
- **Other flags** (`agy acp --help`): `--process-per-session` (an isolated worker per
  session), `--sandbox` (terminal restrictions), `--add-dir`, `--log-file`, `--login`
  (interactive sign-in, then exit), and `--dangerously-skip-permissions` (avoid: it grants
  every action with no request reaching acpx).
- **Models follow the sign-in** - a bad `--model` lists this sign-in's ids. A Workspace
  Google sign-in gets the Starter Quota (a few models, a weekly limit). Vertex billing
  reaches the rest, per token, by starting the server with `AGY_ADC_AUTH=true`,
  `GOOGLE_APPLICATION_CREDENTIALS=<adc.json>`, `GOOGLE_CLOUD_PROJECT`,
  `GOOGLE_CLOUD_QUOTA_PROJECT` and `GOOGLE_CLOUD_LOCATION=global`. An ADC login lapses
  after a few days and shows only as `invalid_rapt` in
  `<gemini dir>/antigravity-cli/log/acp-server-*.log` (`cli.log` is the interactive CLI's
  log). An entitlement problem on a personal sign-in is server-side; switching to
  `gemini-api-key` is separate billing, not a fix.
- **agy updates itself in the background**, so the version can change between two lanes;
  `AGY_CLI_DISABLE_AUTO_UPDATE=true` holds it.
- **No network at start looks like a model problem**: agy then has no model list, `--model`
  fails `did not advertise model support`, an effort option fails `not available without an
  active model`, and a plain run prints `plan model not specified` and exits **0**.
- Model ids carry no effort suffix, even where `agy models` (a different list) shows one
  row per effort.

### Legacy: the `.par` server (`agy_acp_server.par`)

The built-in `acpx antigravity` still runs `agy_acp_server.par` **from PATH**. The ACP
registry stopped shipping it on 2026-12-11 (its last `.par` was 1.5.2), so an existing copy
under `~/.local/lib/antigravity-acp/` gets no more updates - move to `agy acp`. Until then:

- Off PATH, bare `acpx antigravity` exits 1 with `Failed to spawn agent command:
  agy_acp_server.par` (`AGENT_SPAWN_ENOENT`): prepend its directory to PATH, set
  `agents.antigravity.argv`, or use `--agent <path>`. Keep it beside its
  `localharness_external` helper from the same release (a missing helper only logs
  `Localharness not found.` and carries on), or point `ANTIGRAVITY_HARNESS_PATH` at it.
- **Auth needs `auth.type` in `<GEMINI_HOME>/antigravity-acp/settings.json`** (one-time;
  add the key by hand if the file already exists - this creates it only when absent):

  ```bash
  F="${GEMINI_HOME:-$HOME/.gemini}/antigravity-acp/settings.json"
  mkdir -p "$(dirname "$F")" && [ -e "$F" ] || echo '{"auth":{"type":"oauth-personal"}}' > "$F"
  ```

  Without it: immediate `[error] RUNTIME: Authentication required` (exit 1). With it but
  never signed in: `session/new` blocks on a browser sign-in until `--timeout` (exit 3) -
  sign in once interactively. The server's credential is separate from the `agy` CLI's:
  the macOS Keychain (service `gemini`, account `antigravity-acp`), or
  `<GEMINI_HOME>/antigravity-acp/acp_token.json` off macOS or with
  `AGY_ACP_FORCE_FILE_STORAGE=1`. `GEMINI_HOME` alone does not isolate the macOS
  credential.
- **Linux / NixOS**: the built-in agent adds the required `--uid=` itself. NixOS also
  needs `SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt` in a wrapper script that execs
  the `.par` with `--uid= "$@"`. Without it the local proxy reports `502 Bad Gateway:
  Failed to connect to backend API` and the turn still ends `[done] end_turn` with **exit
  0**; the real `CERTIFICATE_VERIFY_FAILED` appears only under `--alsologtostderr`.

### Clean-room run

acpx has no flag to drop agy's built-in tools. Wrap the server in a stdin filter that sets
`_meta.antigravity.enabledTools` to an empty list on `session/new`, and give the job its
own home so the user's MCP servers do not load:

```python
#!/usr/bin/env python3
# run as  --agent "python3 /abs/agy-filtered.py /abs/agy_acp_server.par"
import json
import subprocess
import sys

child = subprocess.Popen(sys.argv[1:], stdin=subprocess.PIPE)
for line in iter(sys.stdin.buffer.readline, b""):
    try:
        msg = json.loads(line)
    except ValueError:
        msg = None
    if isinstance(msg, dict) and msg.get("method") == "session/new":
        msg.setdefault("params", {}).setdefault("_meta", {})["antigravity"] = {"enabledTools": []}
        line = (json.dumps(msg) + "\n").encode()
    child.stdin.write(line)
    child.stdin.flush()
child.stdin.close()
sys.exit(child.wait())
```

Point `GEMINI_HOME` at the job home (it needs its own `antigravity-acp/settings.json`).
The key is read by the legacy `.par` server; check the tool list before relying on it with
`agy acp`. agy's tool outputs are not recorded anywhere readable,
unlike codex rollouts.
