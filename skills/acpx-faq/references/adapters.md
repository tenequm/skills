# Adapters, pins, accounts and clean-room runs

What a typical lane never touches: which adapter build runs, model-id quirks, a second
account, the agy registry server, and runs isolated from the user's global setup.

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
resolving (exit 4)** - close them before re-pinning. `acpx --cwd <dir> config show` prints
the effective config.

## codex

- **Built-in adapter**: `@agentclientprotocol/codex-acp` floats on `^1.1.5` (1.13.1); the
  breaking 2.x is out of range and upstream deferred the bump (openclaw/acpx#1013). A stale
  adapter rejects newer model ids: `[error] RUNTIME: Invalid params` at
  `session/set_config_option` (exit 1), or a 400 `model is not supported` that still ends
  `[done] end_turn`, exit 0. Pin a current one:
  `{"agents":{"codex":{"argv":["npx","-y","--package=@agentclientprotocol/codex-acp@2.13.0","--","codex-acp"]}}}`.
  An exact pin still floats the codex binary inside it by patch (2.13.0 depends on
  `@openai/codex ^0.172.0`; a caret on 0.x locks the minor).
- **The advertised model list differs per account** - the same symptoms hit a current
  adapter when the account lacks the model. Preflight under the lane's own login.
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
- **Clean-room run** - `--mcp-config` cannot stop codex's own `config.toml` servers, and
  the global `AGENTS.md` lives in the codex home, so give the job its own home and keep
  only the login:

  ```bash
  D=/abs/job/dir
  H=$(mktemp -d)
  ln -s ~/.codex/auth.json "$H/auth.json"      # same login; shares the refresh token
  cat > "$H/config.toml" <<'EOF'
  model = "gpt-6.2-astra"
  model_reasoning_effort = "medium"
  web_search = "disabled"
  mcp_optional_startup_grace_ms = 0

  [features]
  shell_tool = false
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
  first, which refuses with `... Model '<id>' not found`). An unknown `--model` at creation
  fails with `Model '<id>' not found`. Quote ids with brackets (`'...[1m]'`) - globs.
- **Unadvertised ids still run.** acpx prints `[acpx] warning: requested model ... was not
  in the Claude ACP advertised model list` and forwards the id as given
  (`'claude-fable-5-2[1m]'`, a model newer than the adapter). The warning is not proof of
  what ran - ask for "OK <your model id>" under `--format json` and read the model usage (a
  background haiku entry is normal).
- **The bundled Claude Code is whatever the adapter pins.** The built-in adapter range is
  `^0.95.0` (Claude Code 2.1.309); a caret on 0.x locks the minor, so upgrading acpx does
  not reach newer builds. An older pin fails newer models with `Claude Code 2.1.2xx does
  not support this model` - pin a newer adapter:
  `{"agents":{"claude":{"argv":["npx","-y","--package=@agentclientprotocol/claude-agent-acp@0.116.0","--","claude-agent-acp"]}}}`
  (Claude Code 2.1.337). Any command containing `claude-agent-acp` keeps acpx's claude
  handling.
- **Start mode.** With no `permissions.defaultMode` in the Claude settings the adapter
  starts in `auto`; `disableAutoMode: "disable"` starts it in `default`.
- **User settings.** acpx reads `ACPX_CLAUDE_INCLUDE_USER_SETTINGS` from its own
  environment and re-applies settings whenever the session's process spawns (create, load,
  resume); a live owner keeps what it started with, so after changing it close the session
  or let the owner idle out. A `--cwd` under `$HOME` still loads `~/.claude/CLAUDE.md`
  through the ancestor walk, with or without the variable.
- **Second account**: export `CLAUDE_CONFIG_DIR` and `CLAUDE_SECURESTORAGE_CONFIG_DIR`
  before `acpx`; the child inherits them. Set them on **every** call, not only the first -
  whichever call respawns an idle session decides its account. A tiny wrapper script that
  exports them and execs acpx makes that hard to forget. On macOS a fresh HOME hides the
  login Keychain (`Could not resolve authentication method`) - keep HOME.
- **Clean-room run** - put the run directory outside `$HOME` (no ancestor CLAUDE.md) and
  give it a project deny list; without the user-settings variable, the `--mcp-config`
  array names the only servers the job gets:

  ```bash
  D=$(mktemp -d)
  mkdir -p "$D/.claude"
  echo '{"permissions":{"deny":["WebSearch","WebFetch","Bash","Agent","Write","Edit"]}}' \
    > "$D/.claude/settings.json"
  acpx --cwd "$D" --model claude-opus-5 --mcp-config "$D/mcp.json" --approve-all \
       claude exec -f "$D/brief.md"
  ```

## agy

Two ACP servers drive Antigravity. SKILL.md uses the CLI's own (`--agent "agy acp"`).
Switching servers re-keys sessions - start a new one.

### `agy acp` details

- **Home override**: `agy acp --help` shows flags `agy --help` hides - `--gemini-dir`
  (default `.gemini`) and `--app-data-dir`. They work only before the subcommand:
  `--agent "agy --gemini-dir /abs/home acp"`.
- **Models follow the sign-in.** A Workspace Google sign-in gets the Starter Quota
  (`gemini-4-hydrogen`, `gemini-3.8-flash`, a weekly limit). Vertex billing reaches the
  rest, per token, by starting the server with `AGY_ADC_AUTH=true`,
  `GOOGLE_APPLICATION_CREDENTIALS=<adc.json>`, `GOOGLE_CLOUD_PROJECT`,
  `GOOGLE_CLOUD_QUOTA_PROJECT` and `GOOGLE_CLOUD_LOCATION=global`. An ADC login lapses
  after a few days and shows only as `invalid_rapt` in
  `<gemini dir>/antigravity-cli/cli.log`. An entitlement problem on a personal sign-in is
  server-side; switching to `gemini-api-key` is separate billing, not a fix.
- Model ids carry no effort suffix, even where `agy models` (a different list) shows one
  row per effort.

### The registry server: `agy_acp_server.par`

The built-in `acpx antigravity` runs `agy_acp_server.par` **from PATH**, and the copy
Antigravity installs under `~/.local/lib/antigravity-acp/` is not on PATH - bare `acpx
antigravity` exits 1 with `Failed to spawn agent command: agy_acp_server.par`. Prepend that
directory to PATH, set `agents.antigravity.argv`, or use `--agent <path>`:

```bash
D=/abs/real/dir                              # must exist: roots resolve through realpath
acpx --agent ~/.local/lib/antigravity-acp/agy_acp_server.par \
     --cwd "$D" --model gemini-3.8-flash --approve-all --timeout 1800 \
     exec "Carry out $D/brief.md. Write your report to $D/report.md."
```

- The `.par` comes from the Antigravity install or the official ACP registry archive; keep
  it beside its `localharness_external` helper from the same release (a missing helper
  only logs `Localharness not found.` and carries on), or point `ANTIGRAVITY_HARNESS_PATH`
  at it. Neither acpx nor `agy update` refreshes the `.par`: compare its `--version`
  `Build label:` with the
  [ACP registry](https://github.com/agentclientprotocol/registry/blob/main/antigravity-acp/agent.json)
  and swap both files together (the installed helper is read-only - `rm -f` it first).
- **Auth needs `auth.type` in `<GEMINI_HOME>/antigravity-acp/settings.json`** (one-time):

  ```bash
  mkdir -p ~/.gemini/antigravity-acp
  echo '{"auth":{"type":"oauth-personal"}}' > ~/.gemini/antigravity-acp/settings.json
  ```

  Without it: immediate `[error] RUNTIME: Authentication required` (exit 1). With it but
  never signed in: `session/new` blocks on a browser sign-in until `--timeout` (exit 3) -
  sign in once interactively. The server's credential is separate from the `agy` CLI's:
  the macOS Keychain (service `gemini`, account `antigravity-acp`), or
  `<GEMINI_HOME>/antigravity-acp/acp_token.json` off macOS or with
  `AGY_ACP_FORCE_FILE_STORAGE=1`. `GEMINI_HOME` alone does not isolate the macOS
  credential.
- **Linux / NixOS**: the built-in agent adds the required `--uid=` itself. NixOS also
  needs a CA bundle, so point `--agent` (or `agents.antigravity.argv`) at a wrapper:

  ```bash
  #!/usr/bin/env bash
  export SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
  exec ~/.local/lib/antigravity-acp/agy_acp_server.par --uid= "$@"
  ```

  Without `SSL_CERT_FILE` the `.par`'s embedded OpenSSL has no valid CA paths; its local
  proxy reports `502 Bad Gateway: Failed to connect to backend API` and the turn still
  ends `[done] end_turn` with **exit 0**. The real `CERTIFICATE_VERIFY_FAILED` appears
  only under `--alsologtostderr`.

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
The key is read by the registry server; check the tool list before relying on it with
`agy acp`. agy's tool outputs are not recorded anywhere readable,
unlike codex rollouts.
