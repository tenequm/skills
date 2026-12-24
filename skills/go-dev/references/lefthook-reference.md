# Lefthook Reference

Latest: **v2.3.3** (2026-12-14). Single Go binary, no runtime dependency. `go install github.com/evilmartians/lefthook/v2@v2.3.3` needs go1.27.4: v2.2.3 raised its `go.mod` to `go 1.27.4` ("deps: bump Go to 1.27.4", [#1634](https://github.com/evilmartians/lefthook/pull/1634)), while upstream's install page still says "The minimum Go version required is 1.27", so an older 1.27 patch fails under `GOTOOLCHAIN=local` with `requires go >= 1.27.4`. Homebrew, npm, and the GitHub release binaries avoid that floor. A `go get -tool` of v2.2.3 or later raises your own module's `go` line to `1.27.4`.

The config has a JSON schema - "The JSON schema for the config is published at `https://lefthook.dev/schema.json`" - so a `# yaml-language-server: $schema=https://lefthook.dev/schema.json` first line gives editor completion and validation.

Config is discovered at the repo root or in `.config/`, and read fresh on every hook run - "Reinstall is not required when you modify `lefthook.yml`, the configuration file is read every time a git hook is run." Keep exactly one config file: "If there are more than 1 file in the project, only one will be used, and you'll never know which one."

**Hooks re-sync themselves.** "By default, lefthook automatically installs and updates hooks when you run `lefthook run` if the configuration has changed" (`internal/command/run.go:107` at v2.3.3): the next hook run after a config change rewrites every configured shim and installs newly added hook sections, baking in the current `assert_lefthook_installed` and `lefthook:` values (live on 2.2.2: `sync hooks: (pre-push, pre-commit)`). Hooks removed from config are still not pruned. Opt out with `no_auto_install: true`, `lefthook run --no-auto-install`, or (v2.2.3+) `LEFTHOOK_NO_AUTO_INSTALL=1` on one git command - "Unlike the `no_auto_install` configuration option, it applies only to the commands that have it set." - which suits wrappers and CI helpers that run git on someone's behalf. Auto-sync needs one installed hook to fire, so a clone that never ran `lefthook install` stays dormant.

## v2.1.15 - v2.3.3 Notes

- **Git hook arguments are shell-escaped** (v2.3.3) - in `{0}` and `{1}`-style templates "an argument with spaces stays a single argument", so leave the quotes off the template (lefthook drops them) ([#1620](https://github.com/evilmartians/lefthook/pull/1620)).
- **Long file lists are no longer cut** (v2.3.3) - "fix: don't drop files when splitting a command with several templates" ([#1704](https://github.com/evilmartians/lefthook/pull/1704)). Before, a file list long enough to be split into batches, in a `run` with a second template such as the `{wrap}` below, silently lost the files after the second batch.
- **Telemetry is opt-in** (v2.3.3) - "With `metrics` unset or `false`, lefthook makes no network calls."
- **New output format** (v2.3.0, v2.3.2) - "chore: improve output readability" ([#1689](https://github.com/evilmartians/lefthook/pull/1689)) replaced the emoji output and the `SUMMARY: (done in 0.01 seconds)` line with symbols and a table, e.g. `✗ 1 failed · 10ms`. Anything that greps lefthook's output breaks; read the exit status instead.
- **`root` matches on a path boundary** (v2.3.2) - "fix: match root directory on a path boundary" ([#1695](https://github.com/evilmartians/lefthook/pull/1695)). Before, "`root: app` also selected files from sibling directories such as `application/` or `app-old/`". A slash-only `root` is now ignored ([#1685](https://github.com/evilmartians/lefthook/pull/1685)).
- **File lists are NUL-separated** (v2.3.2) - "fix: use zero separated files where possible" ([#1702](https://github.com/evilmartians/lefthook/pull/1702)) runs git with `-z`, so names git would C-quote, or with leading or trailing spaces, reach `{staged_files}`, `{push_files}` and `{all_files}` intact. v2.3.3 fixes a regression for names containing backticks or quotes ([#1706](https://github.com/evilmartians/lefthook/pull/1706)).
- **Interrupted hooks restore hidden changes** (v2.2.3) - "fix: stop hooks on SIGTERM and SIGHUP like on SIGINT" ([#1615](https://github.com/evilmartians/lefthook/pull/1615)), so an IDE cancel or a closed terminal no longer leaves partially staged work stashed.
- **Parallel `use_stdin` jobs each get the full stdin** (v2.2.3) - "fix: give each stdin consumer an independent reader" ([#1622](https://github.com/evilmartians/lefthook/pull/1622)); before, jobs sharing one reader saw empty or truncated pre-push ref lines. A file matching several `glob` patterns is also no longer listed twice ([#1630](https://github.com/evilmartians/lefthook/pull/1630)).
- **lefthook's own `git status` no longer takes `.git/index.lock`** (v2.2.4) - "fix: run git status with --no-optional-locks" ([#1655](https://github.com/evilmartians/lefthook/pull/1655)), which made concurrent git processes fail under `fail_on_changes`. Parallel jobs in nested groups also stopped overwriting each other's names and `exclude` lists ([#1654](https://github.com/evilmartians/lefthook/pull/1654)).

- **Worktree backups no longer collide** (v2.2.1, v2.2.2) - "fix: generate different patch names when in a worktree" ([#1582](https://github.com/evilmartians/lefthook/pull/1582)) and "fix: cleanup only current stash hash" ([#1597](https://github.com/evilmartians/lefthook/pull/1597)). See the worktree hazard under `stage_fixed`.
- **AI hook files lost the absolute path** (v2.2.0) - "fix: don't write an install-time lefthook path into AI hook configs" ([#1544](https://github.com/evilmartians/lefthook/pull/1544)). See Agent Hooks below.
- **The shim fix needs a reinstall.** "fix: quote paths in the generated hook shim" ([#1509](https://github.com/evilmartians/lefthook/pull/1509)) shell-escapes the lefthook binary path baked into `.git/hooks/<hook>` (`internal/templates/hook.tmpl:36-38`). Upgrading the binary alone changes nothing; the fix lands only once `lefthook install` rewrites the shims.
- **Forced colours reach your jobs.** "feat: propagate forced colors to hook commands via CLICOLOR_FORCE" ([2388dde](https://github.com/evilmartians/lefthook/commit/2388dde2b31dc9a782e967764046b41b404cece9)): with colours explicitly on, lefthook sets `CLICOLOR_FORCE=1` for the commands it runs - "An existing `CLICOLOR_FORCE` is never overwritten."
- **Upgrade past v2.1.15 if lefthook is in your `go.mod`.** v2.1.15 pins `golang.org/x/mod v0.37.0` and `golang.org/x/text v0.38.0`, which carry [GO-2026-6179](https://pkg.go.dev/vuln/GO-2026-6179) and [GO-2026-6180](https://pkg.go.dev/vuln/GO-2026-6180) (x/mod, fixed in 0.40.0) and [GO-2026-5970](https://pkg.go.dev/vuln/GO-2026-5970) (x/text, fixed in 0.39.0), so a lefthook tracked with `go get -tool` pulls them into your module graph and module-level scanners (`govulncheck -scan module`, Dependabot, osv-scanner) flag it. v2.1.16 fixes this - "deps: bump mod and text deps to resolve CVEs" ([#1560](https://github.com/evilmartians/lefthook/pull/1560)) - moving to x/mod v0.41.0 and x/text v0.42.0.
- **A conflicting re-apply no longer wipes unrelated files** (v2.1.16) - "fix: preserve unrelated unstaged changes on conflict" ([#1483](https://github.com/evilmartians/lefthook/pull/1483)). See the worktree hazard under `stage_fixed`.
- **`{push_files}` on a first push** (v2.1.17) - "fix: diff push files against the merge base with the default branch" ([#1565](https://github.com/evilmartians/lefthook/pull/1565)). Before, a branch with no `@{push}` used a two-dot diff, so files changed only upstream after branching showed up in `{push_files}` and woke `glob`-gated pre-push jobs.
- **Staged submodules no longer break `fail_on_changes`** (v2.1.17) - "fix: don't hash submodules when checking fail_on_changes" ([#1566](https://github.com/evilmartians/lefthook/pull/1566)); before, the hook failed before any job ran.

## Job Filtering (the part that silently skips work)

**`glob` gates the job even when `run` has no file template.** This is the trap. The obvious reading is that `glob` only filters the list passed to `{staged_files}`, but the docs are explicit:

> If you've specified `glob` but don't have a files template in `run` option, lefthook will check `{staged_files}` for `pre-commit` hook and `{push_files}` for `pre-push` hook and apply filtering. If no files left, the command will be skipped.

So a whole-project job carrying a glob quietly does nothing on commits that touch no matching file:

```yaml
pre-commit:
  commands:
    # WRONG when you want this to always run: skipped on a docs-only commit
    typecheck:
      glob: "*.go"
      run: go build ./...
```

**Rule of thumb: a job that checks the project carries no `glob`; a job that consumes `{staged_files}` keeps one.** For `go mod tidy` the glob is right - a commit touching no `.go`, `.mod`, or `.sum` file genuinely has nothing to tidy - but that should be a decision, not an accident.

More filtering surprises:

- **A pre-push job with no file template skips empty pushes, `glob` or not.** "This command does not reference `{push_files}`, so lefthook skips it when a push has no file changes (for example a push of an empty commit)." - a whole-project `go test` included. `lefthook run --force` ("do not skip if no files changed") overrides it.
- **Pre-push files come from the checked-out branch, not the pushed refs** ([#1612](https://github.com/evilmartians/lefthook/issues/1612), open; fix [#1627](https://github.com/evilmartians/lefthook/pull/1627) unmerged). lefthook builds the push file list from `git diff --name-only HEAD @{push}` and never reads the refs git passes on stdin, so with `main` checked out and in sync, `git push origin feature` skips every `run` job and the push goes through. `script` jobs are outside the skip. See Per-Ref Pre-Push Checks below.
- **`root` gates the job too** - see Monorepos below.
- **`exclude` gates the job exactly like `glob`.** "If you've specified `exclude` but don't have a files template in `run` option, lefthook will check `{staged_files}` for `pre-commit` hook and `{push_files}` for `pre-push` hook and apply filtering. If no files left, the command will be skipped."
- **`**` matches one or more directories, not zero or more.** `glob: "src/**/*.go"` does *not* match `src/file.go`. Use separate patterns, or opt into standard semantics with `glob_matcher: doublestar` - but that flips the meaning of `*` too. The default (gobwas) matcher lets `*` cross `/`, so `glob: "*.go"` matches `internal/user/user.go`; under doublestar `*` stops at a separator and `*.go` matches only root-level files (`internal/run/controller/filter/filter.go:113-133`). Rewrite every glob as `**/*.go` in the same commit that sets `glob_matcher`.
- **Globs ignore `root`.** "Globs are still calculated from the actual root of the git repo."

## Skipping During Rebase and Merge

`skip` takes `true`, or a list of conditions (`docs/configuration/skip.md`): `merge` ("when in merge git state"), `rebase` ("when in rebase git state"), `merge-commit` ("when current HEAD commit is the merge commit"), `ref: <branch>` (globs allowed, e.g. `ref: dev/*`), and `run: <cmd>` (skip when the command exits 0). It works on a single job or on the whole hook.

Skip `go mod tidy` and lint jobs in rebase and merge state, so they do not fire on the commits you make while resolving conflicts:

```yaml
pre-commit:
  commands:
    mod-tidy:
      glob: "*.{go,mod,sum}"
      skip:
        - merge
        - rebase
      run: go mod tidy
    lint:
      skip:
        - merge
        - rebase
      run: golangci-lint run ./...
```

**A clean merge skips `pre-commit` entirely.** git runs `pre-merge-commit` for a conflict-free `git merge`; `pre-commit` fires only when a conflicted merge is finished with `git commit` - "At that point, this hook will not be executed, but the pre-commit hook will" (`git help githooks`). lefthook supports the hook name, so mirror the checks that must gate merges:

```yaml
pre-merge-commit:
  commands:
    check:
      run: just check
```

## Per-Ref Pre-Push Checks

A pre-push race suite repeats what CI already runs. Once it takes minutes, drop it or scope it to changed packages, or developers learn to push with `LEFTHOOK=0`.

git hands `pre-push` one line per ref on stdin: `<local ref> <local sha> <remote ref> <remote sha>`. Gate on the **remote** ref (field 3): the local ref is `HEAD` for `git push -u origin HEAD` and for `HEAD:refs/heads/<b>` (what `gh pr create` pushes), or a bare SHA, so a filter on field 1 silently skips those. Keep it one inline `use_stdin` command rather than a `.lefthook/` script, and let tag-only pushes and deletes through - a tag points at a commit the gate already passed (one suite went from 10.7 s to 0.1 s on a tag push):

```yaml
pre-push:
  commands:
    gate:
      use_stdin: true
      run: |
        gate=0
        while read -r _ sha ref _; do
          case "$ref" in refs/heads/*) ;; *) continue ;; esac   # tags and other refs
          case "$sha" in *[!0]*) gate=1 ;; esac                  # all zeros: a delete
        done
        [ "$gate" = 0 ] || just check-ci
```

Until [#1627](https://github.com/evilmartians/lefthook/pull/1627) lands, a `run` job is still skipped when the checked-out branch has nothing to push (#1612 above); if you push other branches from an in-sync checkout, move the same loop into a `scripts:` file, which the skip does not touch. Before shipping, test every push shape against a local bare repo (`git init --bare`): by name, `HEAD:<b>`, `-u origin HEAD`, `<sha>:<b>`, two branches with one failing, a tag, a delete, and a second remote.

**Hook environment leaks into tests.** git exports `GIT_DIR`, `GIT_WORK_TREE` and (for `pre-commit`) `GIT_INDEX_FILE` to hooks "so that Git commands run by the hook can correctly locate the repository" - and a hook that runs `go test` passes them on. A test helper that runs `git init` or `git commit` in `t.TempDir()` then operates on the real repository. Build the helper's `cmd.Env` without those variables, as git's own docs advise: a hook invoking git elsewhere "should clear these environment variables".

## File Templates

| Template | Contents |
|----------|----------|
| `{staged_files}` | Staged files (`pre-commit`) |
| `{push_files}` | Files in the push range (`pre-push`) of the *checked-out* branch (see #1612 above); with no `@{push}` yet, the diff from the merge base with the default branch (v2.1.17+) |
| `{all_files}` | All tracked files |
| `{files}` | Output of the job's custom `files` command |

## Monorepos: `root`

`root` changes the working directory for the job - "You can change the CWD for the command you execute using `root` option." Without it, `go mod tidy` and `go tool` run at the repo root and fail against a module that lives deeper. It also filters, exactly like `glob`: "For `pre-push` and `pre-commit` hooks and for the custom `files` command `root` option is used to filter file paths. If all files are filtered the command will be skipped." So a module's job never runs on a commit that touches only another module - right for `go mod tidy`, wrong for a check that must always run. Before v2.3.2 the filter was a plain string prefix, so `root: services/api` also matched `services/api-gateway/`:

```yaml
pre-commit:
  commands:
    mod-tidy:
      root: "services/api/"
      glob: "services/api/**/*.{go,mod,sum}"
      run: go mod tidy
```

## Ordering and Failure Behaviour

- **Sequential is the default.** "Lefthook runs commands and scripts **sequentially** by default." `parallel: true` opts into concurrency; `piped: true` is fail-fast - "Stop running commands and scripts if one of them fail." The two are mutually exclusive and lefthook errors if both are set.
- **`priority`** orders jobs when `parallel: false` or `piped: true`. Values run low-to-high from 1; "Value `0` is considered an `+Infinity`", so unprioritised jobs run last.
- **`commands:` is a map, and lefthook sorts it before running it.** Written order is not run order. The sort is `priority` first (0 last), then a leading numeric prefix in the name, then plain alphabetical comparison of the names (`internal/config/command.go:60-92`, same logic in `internal/config/script.go:54-85`). So a `piped: true` block of unprioritised commands runs alphabetically: `fmt` before `secrets`, `lint` before `test`. `jobs:` is a list and preserves declaration order - and its `Job` struct carries no `Priority` field at all, so `priority` is a `commands:`/`scripts:` option only.
- **`setup`** (2.1.2+) runs first - "A list of instructions to run before any job." When configs merge, `setup` entries from `lefthook-local.yml` or `extends` "get **prepended**".
- **`fail_on_changes`** decides whether a job that modified tracked files fails: `never` (default), `always`, `ci` ("exit with a non-zero status only when the `CI` environment variable is set ... useful when combined with `stage_fixed` to ensure a frictionless devX locally, and a robust CI"), or `non-ci`. `fail_on_changes_diff` prints the detected diff when it trips - by default "outputs diff only in CI"; set it `true` to see what a fixer changed locally too.
- **`env`** sets variables per job - "You can specify some ENV variables for the command or script." - the hook-side answer to settings exported only inside a Justfile: `env: { GOFLAGS: -trimpath }` keeps a hook's `go test` on the same cache as the recipes.
- **`follow: true`** streams a job's output live - "Follow the STDOUT of the running commands and scripts." - so a minutes-long pre-push `go test` does not look hung. "If used with `parallel` the output can be a mess."
- **`only`** is the inverse of `skip` - it "acts like the opposite of `skip`. It accepts the same values but skips execution only if the condition is not satisfied" - e.g. `only: [{ref: main}]`, or `only: [run: '[ "$CI" = true ]']`. "`skip` option takes precedence over `only` option."

## `stage_fixed`

Re-stages files after a fixer rewrote them - "Works **only** for the `pre-commit` hook.", so a `pre-merge-commit` or `pre-push` fixer leaves its rewrite unstaged. Since v2.1.12 a failed re-stage fails the hook - "If the `git add` call fails, the hook fails too. Otherwise the commit would silently go through with the unfixed content."

**It re-stages the substituted file list, not the files the command actually touched.** Lefthook stages the same list it handed the job - the filtered `{staged_files}` expansion, or the filtered staged set when the job used no file template (`internal/run/controller/job.go:154-180`). A file the command *created*, or fixed while absent from that list, is left unstaged and the commit goes through without the fix.

**Unstaged work is hidden only for *partially staged* files.** The guard asks git for files dirty in *both* the index and the worktree, and if that list is empty it runs the hook with no stash at all (`internal/git/repo.go:219`, `internal/run/controller/guard.go:73-88`). A file carrying only unstaged changes - never `git add`ed - is not hidden, so the hook judges the on-disk file, not the indexed one. Verified live: an unstaged `Justfile` edit was the version the hook executed. Treat any claim that lefthook hides *all* unstaged changes for the hook's duration as wrong.

**Worktree hazard: upgrade to 2.2.2, then keep worktree commits serial.** With partially staged files present, lefthook writes two backup patches - `lefthook-unstaged.patch` for those files and, since v2.1.16, `lefthook-unstaged-all.patch` for every unstaged change - and stores a safety stash under the message `lefthook auto backup` (`internal/git/wrapper/wrapper.go:18-19`, `internal/git/wrapper/store_stash.go:3`). Both resolve through the *common* git dir - `git rev-parse --git-path info` and `refs/stash` are shared, not per worktree. Up to 2.2.0 that meant every linked worktree contended for the same patch files and stash entry, so concurrent commits could destroy each other's unstaged changes ([#1529](https://github.com/evilmartians/lefthook/issues/1529)). v2.2.1 names the patches per worktree (`lefthook-unstaged.<worktree>.patch`) and v2.2.2 drops only its own stash, found by hash. One narrower race is still open: [#1619](https://github.com/evilmartians/lefthook/issues/1619) - the backup is found by hash but dropped by position, so a sibling worktree's concurrent stash can be dropped instead (fix in PR [#1626](https://github.com/evilmartians/lefthook/pull/1626), unmerged). Fixed in 2.1.16: [a failed patch re-apply falling back to a bare `git checkout .`](https://github.com/evilmartians/lefthook/issues/1480) that discarded unstaged changes in unrelated files. The `git checkout .` fallback still runs on a conflict (`internal/git/wrapper/discard_all_unstaged_changes.go:3`), but lefthook now re-applies the full-unstaged patch afterwards (`internal/run/controller/guard.go:118-147`).

## Guardrails

```yaml
assert_lefthook_installed: true   # bake an exit-1-if-missing check into the installed hook script
min_version: 2.3.3               # refuse to run under an older lefthook
```

`assert_lefthook_installed` is the fix for the dormancy failure mode - "fail (with exit status 1) if `lefthook` executable can't be found in $PATH, under node_modules/, as a Ruby gem, or other supported method."

**But it is not a runtime guard.** The flag is only a template argument, baked into the generated `.git/hooks/<hook>` script when the shims are written (`internal/command/install.go:332`, `internal/templates/hook.tmpl:103-108`); `lefthook run` never checks it itself. Flipping it in config takes effect only when the shims are rewritten - on `lefthook install`, or at the next hook run through auto-sync (above) unless `no_auto_install` is set - and it does nothing at all for a CI job that invokes `lefthook run` directly.

**Turn a missing tool into a message.** A hook whose tool is absent fails with a bare `exit 127`; `fail_text` names the fix - "You can specify a text to show when the command or script fails":

```yaml
pre-commit:
  commands:
    lint:
      run: golangci-lint run ./...
      fail_text: "install golangci-lint v2.16.0: see CONTRIBUTING.md"
```

GUI git clients (VS Code, for one) run hooks without your shell's `PATH`, which hides tools installed by a version manager. A per-developer `rc: ~/.lefthookrc` in `lefthook-local.yml` points at "a simple `sh` script" that lefthook sources first, for example `PATH=$PATH:$HOME/go/bin`.

**Scan the staged diff for secrets, first.** Give the scanner `priority: 1` so it runs before any fixer - otherwise a fixer can rewrite the file holding a credential before the scan reads it - and scope it to the staged diff: `gitleaks git --pre-commit --staged --redact` takes well under a second, where a whole-directory scan hung past two minutes. For a working-tree scan use `gitleaks dir .`; plain `gitleaks git` scans *history*, which a shallow CI checkout makes pointless. Run the same scan in CI. Prefer inline allow comments (`gitleaks:allow`) over `.gitleaksignore` fingerprints, which embed a line number and go stale - then fail every later commit - as soon as an edit moves the line:

```yaml
pre-commit:
  piped: true
  commands:
    secrets:
      priority: 1
      run: gitleaks git --pre-commit --staged --redact
    check:
      priority: 2
      run: just check
      stage_fixed: true
```

## Sharing Config

- **`extends:`** merges other local config files into this one.
- **`remotes:`** pulls shared config from a git repo (`git_url`, `ref`, `configs`), with `refetch` and `refetch_frequency` controlling staleness. Useful for one lint policy across many services.
- **`lefthook-local.yml`** is the gitignored per-developer override - "useful when you want to use lefthook locally without imposing it on your teammates."
- **`templates:`** (1.10.8+) defines `{name}` placeholders for `run`, which `lefthook-local.yml` can override - "what can be overridden via `lefthook-local.yml` without a need to overwrite every jobs in your configuration." Ship an empty wrapper, and let a developer who runs tools in a container fill it in locally:

```yaml
# lefthook.yml
templates:
  wrap: ""   # a bare `wrap:` is null and fails `lefthook validate`
pre-commit:
  commands:
    lint:
      run: "{wrap} golangci-lint run ./..."
```

```yaml
# lefthook-local.yml
templates:
  wrap: docker compose run --rm dev
```

Named jobs merge across `extends` and local config; unnamed jobs append in definition order.

## CLI

| Command | Purpose |
|---------|---------|
| `lefthook install` | Write the git hook shims; `install <hook>...` for specific hooks |
| `lefthook uninstall` | Remove shims and restore any `.old` hooks |
| `lefthook run <hook>` | Run a hook manually (this is what CI should call); `--job <name>`, `--command <name>` (singular and repeatable; `--commands` fails with `flag provided but not defined`) and `--tag <tag>` select jobs, `--file <path>` (repeatable) or `--all-files` replace the staged list, `--force` runs jobs that would skip for lack of files, `--fail-on-changes` exits 1 if a job changed files, `--no-stage-fixed` ignores `stage_fixed`, `--no-auto-install` skips the hook re-sync |
| `lefthook validate` | Check the config is well-formed |
| `lefthook dump` | Print the merged effective config |
| `lefthook add <hook>` | Install a hook; `--dirs` also creates its script directory `.git/hooks/<hook>/` |
| `lefthook check-install` | Exit 0 if hooks are installed and synchronized, 1 "if hooks not installed or need a sync" |
| `lefthook self-update` | Update the binary in place - GitHub-release and source builds only; package-manager builds such as Homebrew compile it out (build tag `no_self_update`) |
| `lefthook version` | Print the version (`--full` includes the commit) |

Three install behaviours worth knowing:

- **A pre-existing foreign hook is preserved, not clobbered** - it is renamed to `.git/hooks/<hook>.old`, and `uninstall` restores it. This is what makes a pre-commit-to-lefthook migration safe.
- **A set `core.hooksPath` leaves hooks dormant.** If it is set locally (to anything but `.git/hooks`) or globally - a leftover husky or pre-commit setup, say - `lefthook install` logs an error and writes no hooks (`internal/command/install.go:97`, `:514-551`); the npm postinstall stops the same way (`docs/usage/commands/install.md:18`). `--force` ("overwrite .old files and proceed even if core.hooksPath is set") installs into the `core.hooksPath` directory; `--reset-hooks-path` ("automatically unset core.hooksPath configuration") unsets it - the global value too, if one is set (`:592-605`).
- **`install -f` does not prune hooks you deleted from config.** It syncs the hooks it knows about; a shim for a removed hook keeps firing until you delete it from `.git/hooks` by hand.
- **From a linked worktree, `install` writes into the main checkout.** Hooks live in the common git dir, so a sandbox scoped to the worktree fails with `could not add the hook: open <main>/.git/hooks/pre-commit: operation not permitted`. Keep `lefthook install` out of recipes agents run (install once from the main checkout), and set `LEFTHOOK_NO_AUTO_INSTALL=1` for sandboxed git commands so auto-sync does not try the same write.

## Lefthook and Hook Tools as Go Tools

Track lefthook in `go.mod` (`docs/installation/go.md`) and point the shim at it with the `lefthook:` key - "Provide a full path to lefthook executable or a command to run lefthook. Bourne shell (`sh`) syntax is supported."

```bash
go get -tool github.com/evilmartians/lefthook/v2@v2.3.3
go tool lefthook install
```

```yaml
# lefthook.yml
lefthook: go tool lefthook
```

The value is baked into the shim whenever it is written (install, or auto-sync after a config change) and tried before any PATH lookup, with only `LEFTHOOK_BIN` ahead of it (`internal/templates/hook.tmpl:18-24`), so every clone runs the version pinned in `go.mod`. It is not merged from `remotes` or `extends`. `go tool` resolves against the current module and git runs hooks from the worktree root, so this form assumes `go.mod` (or a `go.work` that includes the module tracking lefthook) sits at the root. Tracking v2.2.3 or later this way raises your module's `go` line to `1.27.4`.

The same applies to the jobs themselves: hook commands resolve tools from the caller's PATH, so a developer without the binary gets a commit that fails with a bare `exit 127`. Run small tools through `go tool` to make them reproducible - but not golangci-lint, which upstream says not to install as a tool directive (see SKILL.md); pin its binary in the repo's version-manager config (`.mise.toml`, `.tool-versions`) instead:

```yaml
pre-commit:
  commands:
    fmt-check:
      glob: "*.go"
      run: go tool gofumpt -l {staged_files}
    test:
      run: go tool gotestsum --format testname -- -short ./...
```

## Environment Variables

| Variable | Effect |
|----------|--------|
| `LEFTHOOK=0` / `LEFTHOOK=false` | Disable lefthook entirely for this command |
| `LEFTHOOK_EXCLUDE=lint,security` | Skip commands or scripts by tag or name - "{list of tags or command names to be excluded}" |
| `LEFTHOOK_NO_AUTO_INSTALL=1` | Skip the hook re-sync for this command only (v2.2.3+) |
| `LEFTHOOK_OUTPUT` | Control which output sections print |
| `LEFTHOOK_VERBOSE=1` | Verbose logging |
| `LEFTHOOK_BIN` | Path to the lefthook binary to use |
| `LEFTHOOK_CONFIG` | Path to the config file, overriding discovery |
| `CI` | Recognised by `fail_on_changes: ci` and skip/only conditions |
| `NO_COLOR` / `CLICOLOR_FORCE` | Disable / force colour |

**`LEFTHOOK=0` fails silently open.** `lefthook run` checks the variable before anything else and returns success having done nothing (`internal/command/run.go:57`, which also accepts `false`), and the generated `.git/hooks/*` script exits 0 on the literal `0` before it even looks for the binary (`internal/templates/hook.tmpl:7-9`). A CI job that inherits `LEFTHOOK=0` from its environment goes green without running a single check, and nothing in the output says so.

## Agent Hooks (`ai:`, beta)

Declares LLM agent hooks in the same config - "During `lefthook install`, lefthook generates the provider-specific settings file so that the agent calls `lefthook run <hook>` when the event fires." Providers and their generated files: `claude` (`.claude/settings.json`), `codex` (`.codex/hooks.json`), `cursor` (`.cursor/hooks.json`), `copilot` (`.github/hooks/lefthook.json`).

```yaml
ai:
  claude:
    Stop: validate
```

Since v2.2.0 the generated command is not an absolute install path: "Generated hook commands use the [`lefthook`](./lefthook.md) config value when set. Otherwise they use plain `lefthook`, so it must be on `PATH` for the AI tool." With `lefthook: go tool lefthook` above, the agent runs `go tool lefthook run <hook>`. Keys under a provider must be that provider's own event names. Claude, Codex, and Cursor keep user-authored entries in their settings files across install and uninstall; Copilot's file is rewritten wholesale.

## CI

Run hooks in CI through `lefthook run`, and validate the config so a malformed file cannot silently disable every rule. Add `--fail-on-changes`: without it a fixer job (`golangci-lint fmt`, `stage_fixed`) rewrites the checkout and the step still passes:

```yaml
- run: lefthook validate
- run: lefthook run pre-commit --all-files --fail-on-changes
```
