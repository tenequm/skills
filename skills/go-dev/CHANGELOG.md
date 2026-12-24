# Changelog

All notable changes to this skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/),
and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.12.0] - 2026-12-24

### Changed
- just `1.59.0` -> `1.60.0`, lefthook `v2.3.2` -> `v2.3.3`, govulncheck `v1.10.0` -> `v1.11.0`; the `golang:1.27.5` image digest was re-pushed upstream.
- golangci-lint v2.16.0 is the floor for go1.27.2 and later: v2.14.0 and v2.15.0 load that code, but revive rules that need type information silently report nothing.
- golangci-lint-action stays on `@v9`: v10.0.0 has no moving `v10` tag and changes no input.
- The go1.27.5 advisories are published (`GO-2026-7037` and five more), so `toolchain go1.27.4` now fails govulncheck.
- just 1.60.0: `--fmt` keeps trailing comments, `[cache]` reruns when an output changed, and the mise section is released.

### Fixed
- The lint template failed a hello-world project on golangci-lint v2.16.0 (revive `unhandled-error` on `fmt.Println`); the rule is now disabled.
- The template disables modernize's `omitzero`: under `--fix` it hid every modernize finding in the file and the gate exited 0 while CI exited 1. `go fix` examples pass `-omitzero=false`, because on Go 1.27 the fixer deletes `omitempty` tags.
- `go mod init` writes the full local version, not the previous minor (only go1.26.0 did). Quick Start now sets the `go` and `toolchain` lines, without which the template's `oldstable` CI leg failed.
- The fuzz command failed in modules with several packages and had no `-fuzztime`; sample emails in the table-driven test were corrupted.
- Race detector slowdown is 2-20x; export data version 5 starts at go1.27.2, not go1.27.3; an empty lefthook template must be `""`; `GOMEMLIMIT` covers all runtime-managed memory; the two-block `go mod tidy` rewrite depends on the `go` line; `dotenv-command` conflicts with four settings; golang-migrate #1444 is closed (fix unreleased); lefthook source line numbers.

### Added
- golangci-lint: `--fix` can exit 0 on skipped conflicting edits, `typecheck` errors cannot be disabled, `gci` instead of `goimports` on large repos, the action's cache key, `only-new-issues` with `working-directory: .`, `allow-serial-runners` for one checkout, the Minimal linter set for large existing codebases.
- just: stricter `.env` syntax (single-quote values containing `$`), `[dotenv(path)]`, recipe `--help`.
- lefthook v2.3.3: shell-escaped hook arguments, long file lists no longer cut, opt-in telemetry.
- What to change before Go 1.28.

Verified against: just@1.60.0, lefthook@v2.3.3

## [0.11.0] - 2026-12-09

### Changed
- Go `1.27.4` -> `1.27.5` (six stdlib security fixes, two amd64 miscompile fixes, and the fix for the 1.27.4 Rust-staticlib cgo regression). golangci-lint `v2.15.0` -> `v2.16.0`; v2.14.0 and later lint go1.27.5 code. lefthook `v2.2.4` -> `v2.3.2`.
- **Breaking:** one gate verb. The Justfile's `fmt`, `fmt-check` and `lint-fix` recipes collapse into `lint` (`golangci-lint run {{ fix }}`, fixing locally and verify-only under `CI=true`), and the pre-commit hook runs `just check` instead of re-spelling tool commands. A staged-only `check` plus whole-repo `check-ci` split is documented for large repos.
- SKILL.md trimmed from 40 KB to 24 KB: each footgun is now a short rule, and the detail moved to the references (toolchain pinning, govulncheck and CI workflow notes to the toolchain reference).
- golangci-lint v2.16.0 salts its cache with `GOOS`, `GOARCH` and `CGO_ENABLED` (#6918); one cache per target is still the rule.
- `.golangci.yml` belongs next to the `go.mod` the gates run from, not always at the repo root.
- "Save caches only from `main`" now states its cost (cold PR runs) and when to let PRs save.
- Container template pins `golang` and distroless by digest and lives under `ops/docker/` with its own `Dockerfile.dockerignore`.

### Fixed
- `-trimpath` shares compiled packages across worktrees, but not the results of tests that open files: the test cache hashes each opened file's absolute path. Tests reading a file younger than two seconds are never cached.
- The revive template disabled only `confusing-results`; under `enable-all-rules` six threshold rules (`add-constant`, `cognitive-complexity`, `cyclomatic`, `function-length`, `line-length-limit`, `max-public-structs`) failed a hello-world project, and they are now disabled.
- golang-migrate's out-of-order quote is from `GETTING_STARTED.md`, not issue #179; the gofumpt master backlog is 91 commits.

### Added
- golangci-lint v2.16.0 upgrade notes: exhaustive 0.18 ignores a `//exhaustive:ignore` separated by a blank line; the new nil-case option's documented name is silently ignored; gosec G125 and wider G706; `problem-matchers` action input; container-aware `concurrency: 0`.
- err113's passing form (wrapped package sentinels); fixing gosec G115 in code; golangci-lint exit 5 `no go files to analyze` as a sandbox cache error.
- lefthook: v2.3 output format, `root` path-boundary fix, NUL-separated file lists; pre-push jobs decide from the checked-out branch (#1612) and a per-ref `use_stdin` gate that skips tag pushes; `install` from a linked worktree; per-job `env` and `follow`; staged gitleaks scan as the first job.
- Toolchain: `go list -f '{{.DefaultGODEBUG}}'` diffs, `-buildvcs=false` for agent builds, `go run`/`go tool` executable caching, `GOCACHEPROG` limits, `//go:embed` limits, `go doc pkg@version`, PGO via `default.pgo`, macOS 13 floor for Go 1.27 darwin binaries, govulncheck `-show`, VEX and `-mode extract`.
- Testing: rerun the whole failed package before calling a flake; env-gated `t.Skip` behind a build tag instead; fix embedded-Postgres timeouts in the helper.
- just: judging a gate by its own exit status, mise's per-version `GOBIN`, the Windows `shell` attribute, aliases, the `-` sigil, `.justcache`, the open jobserver proposal (golang/go#36868).

Verified against: go@1.27.5, golangci-lint@v2.16.0, lefthook@v2.3.2

## [0.10.0] - 2026-11-28

### Fixed
- Without `-trimpath` each worktree duplicates only the main module's packages and the test binaries linking them, not the whole dependency tree: dependencies build from the shared `GOMODCACHE`.

### Added
- Adding a build flag to a CI job needs an `actions/cache` key bump, or an exact-hit key never re-saves and the job compiles cold until `go.sum` changes.
- `go vet -trimpath` reuses cgo entries across worktrees and fails once the source worktree is removed (golang/go#81805).

## [0.9.0] - 2026-11-26

### Changed
- lefthook `v2.2.2` -> `v2.2.4`: `go install` and `go get -tool` need go1.27.4, and `go get -tool` raises the module's `go` line to `1.27.4`. New `LEFTHOOK_NO_AUTO_INSTALL`; SIGTERM/SIGHUP restore hidden changes; parallel `use_stdin` jobs each get full stdin. mockery `v3.9.1` -> `v3.9.2`.
- SKILL.md trimmed under 40 KB so one capped tool read holds it; Go 1.27 upgrade notes, setup-go cache tuning and linter-bump triage moved to references.
- One golangci-lint cache per build target is the rule, not a stopgap: main salts GOOS/GOARCH/CGO_ENABLED (#6918, unreleased), but upstream does not support cross-GOOS linting.

### Fixed
- golangci-lint reads a config from the working directory first, then from the first analyzed path upward.
- golang-migrate timestamps prevent filename collisions, not missed migrations: an older version merged after a newer one is never applied; a CI check now rejects it. `IF NOT EXISTS` removed from the up example.
- lefthook `root` skips jobs like `glob`; pre-push jobs without a file template skip pushes with no file changes; `stage_fixed` is pre-commit only.
- The `httptest.NewRequest` example failed the template's noctx; upload-artifact runs on `!cancelled()`; `-trimpath` breaks `runtime.Caller` testdata lookups.
- golangci-lint exit 2 under `FAIL_ON_WARNINGS=1`; `legacy` preset hides gosec G104/G301/G302/G307; v2.15.0's `.golangci.reference.yml` lists rejected exhaustive names; migrate #1468/#1458 order; just #3776 and the unreleased mise section; gofumpt generated-file handling; lefthook `LEFTHOOK_EXCLUDE`, `add --dirs`, a dead PR link.

### Added
- go1.27.4 rejects cgo static libraries with embedded LLVM bitcode (Rust staticlibs); mockgen `@main` fails on Go 1.27.3+.
- The test cache keeps only cacheable flags; macOS Unix-socket path limit; SIGPIPE in CLIs; strict JSON decoding vs rollbacks; stdlib `uuid`; musttag and gosec G703 fixes.
- CI: merge queue or up-to-date branches; `lefthook run --fail-on-changes`; `go build -o bin/ ./cmd/...`; tag-triggered releases restore main's caches; tags pushed with `GITHUB_TOKEN` start no workflow.

Verified against: lefthook@v2.2.4

## [0.8.0] - 2026-11-19

### Changed
- Go `1.27.3` -> `1.27.4`: 12 security fixes, so `toolchain go1.27.3` now fails govulncheck (GO-2026-6859 in `net/http`). govulncheck `v1.9.0` -> `v1.10.0`, testcontainers-go `v0.44.0` -> `v0.45.0`, mockery `v3.9.0` -> `v3.9.1`.
- **Breaking:** the `test` recipe takes arguments through `[positional-arguments]` and `"$@"`; `{{ args }}` re-split them in the shell, so `just test -run 'TestA|TestB'` piped into `TestB` (exit 127).
- **Breaking:** no recipe passes `-count=1` any more; Go's test cache already reruns the affected packages. `-count=1` is reserved for deliberate fresh runs.
- Slow packages get `t.Parallel()` inside them instead of `-run` shards in concurrent processes, which oversubscribe the host; CI matrix partitioning is a last resort.
- Test modes are chosen with `-short` (`go test -race -short` as the gate); build tags are kept for tests that need an environment.
- The CI `security` job blocks PRs but not pushes to `main`; cache keys carry the Go version; one aggregate required check.
- The toolchain is pinned once per repo (`export GOTOOLCHAIN` in the Justfile), and a Go bump moves every version site in one change.

### Fixed
- `urlstrictcolons` applies only to http/https: multi-host Postgres DSNs still parse.
- SQLite migrations must not contain `BEGIN`/`COMMIT` (the `sqlite` and `sqlite3` drivers wrap each migration) unless `x-no-tx-wrap=true`; `x-multi-statement` is not atomic.
- golang-migrate examples compared `err != migrate.ErrNoChange`, which the template's errorlint rejects; the embed example imported an unused `log`.
- lefthook v2.2.2 re-syncs hooks on the next run after a config change (`no_auto_install` opts out); `lefthook run` takes `--command`, not `--commands`.
- golangci-lint cache key: covers settings, build tags and the cwd `go.mod`, but not GOOS/GOARCH (#6917); one cache per target.
- govulncheck-action cannot pass `-test` or `-tags`; the action reads `version` from `go.mod` when unset; module plugins must be declared under `linters.settings.custom`; five more linters autofix; `common-false-positives` hides gosec G304.
- `Root.RemoveAll` needs Go 1.25; `go get -u` skips test dependencies without `-t`; `set dotenv-path` fails on a missing file; just 1.59.0 `--fmt` deletes trailing comments on attribute lines; golang-migrate #1458 is merged but unreleased.

### Added
- govulncheck misses advisories filed against the `toolchain` module (go1.27.4's cgo fixes); go1.27.4 rejects `#cgo CFLAGS: -target`; generic methods need go1.27.4 for staticcheck; findings cannot be silenced.
- Testing: making a package parallel, `-shuffle=on`, `-cpu` stress runs, excluding C-translated dependencies from `-race`, a stale test cache for files outside the module, Postgres per-test template databases and embedded-postgres, Ryuk cleanup, smoke tests in Go, structural rules as `go/parser` tests.
- golangci-lint: repo rules as `depguard`/`forbidigo` config with probe files and `text:`-narrowed exclusions, `warn-unused`, `--new` unsafe in CI, pre-v2.12 schema downloads in `config verify`, action `args` and annotation caveats, gosec vs CodeQL.
- Toolchain: tools added one at a time, `go get toolchain@patch`, `-tool ...@none`, the `ignore` directive, `go version -m`, `go -C`, `GOAUTH`, workspace `godebug` lines, vendoring trade-offs, build flags in the cache key, `GOTOOLCHAIN=local` container builds, one image per codebase, GoReleaser check and release ordering.
- just: `generate-check`, the mise `dotenv-command` setup, `just --yes`, the Justfile's scope, capping concurrent gates with `GOMAXPROCS`. lefthook: `fail_text`, `rc`, one config file only.
- Correctness: stdlib before hand-rolled guards (`http.CrossOriginProtection`, `ReverseProxy.Rewrite`); project structure without pass-through layers and for polyglot monorepos.

Verified against: go@1.27.4

## [0.7.0] - 2026-11-05

### Changed
- Go `1.27.1` -> `1.27.3`: go1.27.2 and go1.27.3 fix 16 stdlib and toolchain advisories, so `toolchain go1.27.1` now fails govulncheck (GO-2026-6809 and eight more). govulncheck `v1.8.0` -> `v1.9.0`.
- golangci-lint `v2.14.0` -> `v2.15.0`. v2.13.2 cannot load packages built by go1.27.3 ("export data version 5 is greater than maximum supported version 4"), so the floor for a current Go 1.27 toolchain is v2.14.0.
- lefthook `v2.1.17` -> `v2.2.2`: `go install` needs Go 1.27, and `go get -tool` raises the module's `go` line. The worktree backup collision (#1529) is fixed; a narrower stash race (#1619) is still open.
- just `1.58.0` -> `1.59.0` (paths that are not valid unicode now error); mockery `v3.8.0` -> `v3.9.0`; `migrate/migrate` Docker image pinned to `v4.20.1`.
- `vuln` recipe and CI job run `govulncheck -test -tags=integration`: govulncheck skips test files by default.

### Fixed
- Removed the revive `unhandled-error` override: golangci-lint loads revive in syntax mode and the rule reported nothing on v2.14.0 or v2.15.0.
- `nonamedreturns` and revive `confusing-results` (via `enable-all-rules`) left same-typed results with no passing form; the template disables `confusing-results`.
- The template's `nolintlint` now sets `require-explanation` and `require-specific`; both default to false, so "enforced by nolintlint" was not true.
- `exhaustive` 0.15.0 renamed its options; the old names fail `config verify` (exit 3).
- setup-go's default cache key hashes `go.mod`, not `go.sum`; it also ignores the `toolchain` line once `GOTOOLCHAIN=local` is set.
- The lefthook lint job split staged file names on whitespace; `glob_matcher: doublestar` makes `*.go` match only root-level files; `self-update` is absent from package-manager builds.
- `go tool golangci-lint` examples in the lefthook and Justfile references contradicted the skill's own advice; tool-directive dependency bleed applies to every tool.
- golangci-lint config discovery starts from the first analyzed path; `golangci-lint migrate` still writes the deprecated gofumpt `extra-rules`; gopls short-form key in the Helix example.

### Added
- `references/go-toolchain-reference.md`: `go.work` workspaces, build, module and test caches (including sandboxed agents), version stamping, cross-OS builds, private modules, container builds.
- `references/go-correctness-reference.md`: recurring review findings - filesystem confinement (`filepath.IsLocal`, `os.Root`), context lifetimes, child processes, timers and mutexes, string and encoding traps, CLI and HTTP pitfalls, database/sql and SQLite.
- Testing: proving a test is load-bearing, per-package test processes, keeping timing tests out of `-race`, `synctest` bubble rules, `go test -list` inventories, metadata-keyed test cache and `GODEBUG=gocachetest=1`, hermetic environments.
- Footgun for sandboxed and agent runs (`GOCACHE`, `httptest` bind errors, Justfile-only `GOFLAGS`); govulncheck binary/toolchain mismatch; `export data version` typecheck failures.
- `go fix -diff` / `go vet -diff` gates; GODEBUG defaults flipping with the `go` directive; triage after a linter bump (`--max-same-issues=0`, shifted `//nolint` lines); `internal/` rule by import path; lefthook JSON schema; golangci-lint v2.15.0 upgrade notes and exit codes 5 and 6.

Verified against: go@1.27.3, golangci-lint@v2.15.0, just@1.59.0, lefthook@v2.2.2

## [0.6.1] - 2026-11-05

### Removed

- Per-skill `LICENSE.txt`: ClawHub licenses every published skill MIT-0.

## [0.6.0] - 2026-10-06

### Changed
- lefthook pinned `v2.1.15` -> `v2.1.17`; the vulnerable x/mod and x/text note is resolved (fixed in v2.1.16).
- lefthook #1480 (bare `git checkout .` on a failed re-apply) fixed in v2.1.16; #1529 (shared backup across linked worktrees) still open and now covers two patch files. Source citations refreshed to v2.1.17.
- `{push_files}` without `@{push}` diffs against the merge base with the default branch since v2.1.17.

### Fixed
- The `toolchain` line is a floor under `GOTOOLCHAIN=auto`, not a pin: a newer local `go` wins. An exact pin needs `GOTOOLCHAIN=go1.27.1`.
- `goimports.local-prefixes` written as a string fails `config verify` (exit 3); the v2 schema requires a list.
- `[script('bash', '-euo', 'pipefail', '-c')]` fails with exit 126: just passes the script path as an argument, so `-c` runs the path as a command.
- Justfile templates failed `just --fmt --check`: `just --fmt` rewrites every boolean `set x := true` to bare `set x`.
- The unversioned golangci-lint JSON Schema tracks the latest release, not master; master is `golangci.next.jsonschema.json`.
- govulncheck-action ignores `go-version-file` unless `go-version-input: ''` is also set, and installs govulncheck `@latest`.
- `.golangci.yml` template now sets `run.build-tags: [integration]`, so files under the Justfile's integration tag are linted.
- `set minimum-version` exists only since just 1.55.0; a dead `gocyclo` test exclusion removed.

### Added
- Go 1.27: `go test` vet `printf` now flags `%w` wrapping a `*E` where `E` implements `error`; removed GODEBUG settings set to an old value fail the `go` command; gofmt column-alignment change produces a one-time whitespace diff.
- A clean `git merge` runs `pre-merge-commit`, not `pre-commit`; git hook env vars (`GIT_DIR`, `GIT_INDEX_FILE`) leak into tests run from hooks.
- golangci-lint exits 7 after printing "0 issues." when an error was logged, typically an unwritable cache dir.
- Editor formatting through `golangci-lint fmt --stdin`; Renovate for pin upkeep; eight linters added to the catalog.
- just `require()`; lefthook `only`, `fail_on_changes_diff`, `run --job/--tag/--file`; gotestsum env vars; migrate-once template DB for SQLite.

Verified against: lefthook@v2.1.17

## [0.5.0] - 2026-09-30

### Changed
- golangci-lint pinned `v2.13.2` -> `v2.14.0` (bundles gofumpt v0.12.0; fixes the cached-facts reload behind phantom nolintlint reports) and lefthook `v2.1.14` -> `v2.1.15`, across `metadata.upstream`, install lines, the CI `version:`, the schema URL and `min_version`.
- Two-formatter footgun reframed: resolved in v2.14.0, but it recurs whenever gofumpt releases ahead of golangci-lint.
- govulncheck footgun: it scans against the `go` on PATH, which is the `toolchain` line only under `GOTOOLCHAIN=auto`; setup-go exports `GOTOOLCHAIN=local`, so the lint and security jobs now use `go-version-file: go.mod`.
- Stale-cache footgun names its root cause (golangci-lint #6807) and replaces "clean the cache before every gate" with upgrading or moving the suppression into `exclusions.rules`.

### Fixed
- CI template ran a redundant `golangci-lint config verify` step; golangci-lint-action already verifies before linting whenever a config exists.
- testcontainers example: a single `wait.ForLog` races Postgres' post-init restart (`57P03`), and `Terminate(ctx)` in `t.Cleanup` ran with an already-cancelled `t.Context()`.
- golang-migrate timestamp names use `20060102150405`, not unix seconds; `docker/docker` is still an indirect dependency in v4.20.1.
- gotestsum `--raw-command`: stderr from the script is treated as an error, not a safe side channel.
- `t.ArtifactDir` is a temporary directory removed after the test unless `-artifacts` is set; there is no manifest.
- just: only `set lists` is unstable (not `guards`/`lazy`); user-defined functions landed in 1.49.0 and are unstable; `set indentation` affects `--fmt`/`--dump` only.
- golangci-lint reference still configured the deprecated `extra-rules: true`; bare `gofumpt -extra` also enables `balance_calls`; `@latest` installs in the references now pinned.

### Added
- setup-go restores exact cache keys only; `oldstable` matrix breaks once the `go` directive passes it; `pull-requests: read` for `only-new-issues`; action monorepo/`go.work` inputs, setup-just, govulncheck-action.
- Justfile `tidy-check` recipe (`go mod tidy -diff`), and why `check` leaves out `vuln`.
- Linter catalog: `depguard`, `gomoddirectives`, and others; `linters.default: all` breaks CI reproducibility on every bump.
- Go 1.27: JSON error-text changes and `GOEXPERIMENT=nojsonv2`, the `waitgroupgo` rename, `go mod tidy` require-block merge, `goroutineleak` profile GA; `//go:fix inline` directives.
- v2.14.0 upgrade notes: three new revive rules under `enable-all-rules`, gosec G407 re-enabled.
- lefthook: `skip` for merge/rebase, `setup`, `templates`, `exclude`, `core.hooksPath` dormancy, lefthook and hook tools via `go tool`, the vulnerable x/mod and x/text pins in v2.1.15, and a note on the cost of the `pre-push` race suite.
- testcontainers `BasicWaitStrategies`, `CleanupContainer`, `Snapshot`/`Restore` to migrate once, Ryuk on ephemeral CI; gotestsum `-args`; golang-migrate `pgx5`; just `set default-list`.
- When not to apply the skill: forks that regularly merge from upstream.

Verified against: golangci-lint@v2.14.0, lefthook@v2.1.15

## [0.4.1] - 2026-09-17

### Changed
- lefthook pins moved `v2.1.12` -> `v2.1.14` (released 2026-09-14) across `metadata.upstream`,
  the install command, and `min_version`.

### Fixed
- **`stage_fixed` re-stages the substituted file list, not the files the command touched** - a
  file the command created, or fixed while absent from that list, is left unstaged and the commit
  goes through without the fix.
- **The claim that lefthook hides all unstaged changes for a hook run was wrong.** Only
  *partially staged* files are hidden: if no file is dirty in both the index and the worktree,
  the hook runs with no stash, so a file carrying only unstaged edits is judged as it sits on
  disk. Verified live against 2.1.14.
- **`assert_lefthook_installed` is not a runtime guard** - it is baked into the generated hook
  script at `lefthook install` time and never read by `lefthook run`, so flipping it changes
  nothing until reinstall and does nothing for CI that calls `lefthook run` directly.

### Added
- `commands:` is a map that lefthook sorts before running (priority, then numeric name prefix,
  then alphabetical), so written order is not run order; `jobs:` is a list, preserves declaration
  order, and has no `priority` at all.
- Worktree hazard: the partial-stage backup patch and the `lefthook auto backup` stash both
  resolve through the *common* git dir, so linked worktrees contend for one patch file and one
  stash entry and concurrent commits can destroy each other's unstaged changes. Two open upstream
  issues, both unfixed in 2.1.14.

Verified against: lefthook@v2.1.14

## [0.4.0] - 2026-09-09

### Fixed
- lefthook `lint` job ran `golangci-lint run --fix {staged_files}`, which fails on any commit spanning two directories (`named files must all be in one directory`, exit 7) and reports phantom `undefined:` typecheck errors when one file of a multi-file package is staged. Now derives the packages from the staged files; both shapes verified against lefthook 2.1.12 and golangci-lint 2.13.2.
- The same hook fixed formatting with standalone `gofumpt -w` while the Justfile gated with `golangci-lint fmt` - the two-formatter mismatch the skill's own footgun warns about.
- `gofumpt: extra-rules: true` is deprecated in golangci-lint and is not a neutral shorthand: it calls `Extra.Set("true")`, which also enables `balance_calls`, the rule gofumpt demoted as controversial and disabled by default.
- `revive: enable-all-rules: true` made `fmt.Println` in a hello-world `main` a lint error. Under `enable-all-rules` a rule's `arguments` are silently ignored (the rule registers twice), so only `disabled: true` suppresses it; the template now does that and runs clean on a new project.
- `piped: true` annotated as "run sequentially"; lefthook runs sequentially by default and `piped` means fail-fast.
- `jobs:` attributed to lefthook v2 and described as superseding `commands:`; it landed in 1.10.0 and `commands:` is not deprecated.
- justfile-reference gated formatting with `gofumpt -d` while its own `fmt` recipe fixed with `golangci-lint fmt`.
- golangci-lint output formats described as "one of eight"; nine are listed.

### Changed
- Stack pinned to Go 1.27.1, golangci-lint v2.13.2, gofumpt v0.12.0, golang-migrate v4.20.1, lefthook v2.1.12; govulncheck CI pin to v1.8.0.
- **Breaking (upstream):** gofumpt v0.12.0 is based on Go 1.27's gofmt and requires Go 1.26 or later; it also changes import and blank-line layout in four cases, so upgrading reformats code.
- golang-migrate: pin v4.20.1, not v4.20.0 - a release-workflow bug kept v4.20.0 off Docker and the package registries.
- Quick Start installs golangci-lint as a binary instead of `go get -tool`; upstream warns the tools pattern "aren't guaranteed to work" and that tool dependencies can perturb the project's own graph. `-modfile` isolation documented as the fallback.
- `toolchain go1.27.0` bumped to go1.27.1, per the skill's own govulncheck footgun.
- Two-formatter footgun now cites a live instance: golangci-lint v2.13.2 vendors gofumpt v0.11.0 while a standalone install is v0.12.0.

### Added
- `references/lefthook-reference.md`: job filtering (including `glob` skipping whole-project jobs), monorepo `root`, ordering and `fail_on_changes`, `stage_fixed` semantics, sharing config via `extends`/`remotes`, the CLI, env vars, and the beta `ai:` agent hooks.
- `assert_lefthook_installed: true` - a one-line fix for the skill's own "lefthook is dormant until installed" footgun.
- Footgun: the golangci-lint run lock is a single file in the system temp dir, not per-`GOLANGCI_LINT_CACHE`, so concurrent runs wait five seconds and then fail with `parallel golangci-lint is running`. Documented `run.allow-parallel-runners` / `allow-serial-runners` and the `[parallel]` recipe hazard.
- Stale-cache footgun now names its costliest symptom - nolintlint reporting a load-bearing `//nolint` as unused - with `GL_DEBUG=nolint_filter` to prove which side is stale.
- CI: `cache-dependency-path` for modules outside the repo root, setup-go's `post-if: success()` cache-save deadlock, and `golangci-lint config verify` as an explicit step.
- Justfile traps: `go tool` resolves against the cwd module, version-manager shims as a fourth install path, and `GOFLAGS=-trimpath` to share one warm cache across worktrees.
- golangci-lint: `run.allow-parallel-runners`/`allow-serial-runners`/`issues-exit-code`/`modules-download-mode`/`enable-build-vcs`, `output.path-mode`/`path-prefix`, Go plugins, mise install, `completion`, langserver, other CI systems.
- just: its own agent skill, just-lsp/just-mcp, `[cache]`, `set dotenv-command` (incompatible with `dotenv-load`), `set default-script`, remote and markdown justfiles, and further attributes.
- golang-migrate v4.20.0 fixes: S3 `ListObjects` pagination past 1000 migrations, lazy index build, `moby/moby` security swap; plus `GracefulStop`, custom loggers, and migration reversibility.
- gotestsum: the `--raw-command` contract and running a pre-compiled test binary through `test2json`.
- Go 1.27 surface: generic methods, `encoding/json/v2`, `go test -json` `OutputType`, and the four new `go fix` modernizers.
- gofumpt: `-r` removal in favour of `gofmt -r`, govim editor integration.
- mockery pin refreshed to v3.8.0.

Verified against: go@1.27.1, golangci-lint@v2.13.2, gofumpt@v0.12.0, gotestsum@v1.13.0, golang-migrate@v4.20.1, just@1.58.0, lefthook@v2.1.12

## [0.3.1] - 2026-09-09

### Changed
- Description condensed to fit the repo's 250-character limit.

## [0.3.0] - 2026-08-26

### Fixed
- CI lint job pinned golangci-lint `v2.11`, which predates Go 1.27 support and fails against `go-version: stable`.
- `t.Context()` attributed to Go 1.21; it landed in Go 1.24.
- `gotestsum tool matrix` does not exist; the subcommand is `tool ci-matrix`, so the CI partitioning snippet was broken as written.
- `--jsonfile-timing-events` documented as a boolean; it takes a file path.
- Go test attributes attributed to Go 1.24; they landed in Go 1.25.
- Claim that `just` strictly enforces tab indentation; spaces work, and the skill's own templates use them.
- golangci-lint-action `version` input documented as required; `action.yml` declares it optional.
- Blanket "golang-migrate does not wrap migrations in transactions" corrected for Postgres multi-statement execution.
- `go get -tool` tracked tools while every recipe called bare binaries, with no note that `go tool <name>` or `go install tool` bridges the two.

### Changed
- Stack pinned to Go 1.27, golangci-lint v2.13.1, gofumpt v0.11.0, just 1.58.0, lefthook v2.1.11.
- **Breaking (upstream):** gofumpt `-extra` takes a comma-separated rule list since v0.10.0, no longer a boolean.
- GitHub Actions pins: `checkout` v6 to v7, `setup-go` v6 to v7, `upload-artifact` v4 to v7.
- CI and Quick Start install pinned tool versions instead of `@latest`.
- JSON Schema guidance now points at the versioned URL; the unversioned one tracks master and yields false positives.
- Maximum linter preset uses `exhaustruct_v5` and `wsl_v5` instead of their deprecated names.

### Added
- Footguns section: stale lint cache, config-file placement, formatter-gate mismatch, lefthook activation, version-floor mismatch.
- govulncheck stdlib advisories track the go.mod `toolchain` line and red-light CI on commits touching no Go code.
- Go 1.26/1.27 toolchain surface: `go fix` modernizers, default `stdversion` vet check, `go mod init` N-1 directive, `GOTOOLCHAIN` pinning.
- golangci-lint: ~18 catalog linters, `swaggo` formatter, eight output formats including SARIF, incremental-adoption flags, `path-except`, `.golangci.reference.yml`, module plugins via `golangci-lint custom`.
- gofumpt: redundant-parentheses default rule, `balance_calls` extra rule, `-e` flag, nested `extra.*` settings in golangci-lint.
- Testing: `t.Chdir`, `t.Attr`/`t.Output`, `synctest.Sleep`, `httptest.NewTestServer`, `-artifacts`/`-outputdir`, `b.Loop` inlining fix.
- Testing practice: `-count=1` defeats the test cache; goldens must not depend on `GOARCH`/`GOOS`.
- golang-migrate: `create -format`/`-tz`, `x-migrations-table-quoted`, and the `Up()` vs `Steps(1)` distinction.
- just: `[arg(...)]`, `[working-directory]`, `[env]`, `[parallel]`, `[script]`, `[timestamp]`, ten settings including `minimum-version`, `mod`, `just --fmt --check`, `--jobs`.
- lefthook: `jobs:` supersedes the `commands:`/`scripts:` split; `lefthook validate`/`dump`; `lefthook-local` override.
- Adjacent Tools table: `log/slog`, air/wgo, GoReleaser, sqlc.

### Deprecated
- `exhaustruct` replaced by `exhaustruct_v5`; `gomodguard` by `gomodguard_v2`; `wsl` by `wsl_v5`.
- mockgen reflect mode replaced by package mode; testcontainers `GenericContainer` replaced by `Run`.
- gofumpt `Options.ExtraRules` replaced by `Options.Extra`.

Verified against: go@1.27.0, golangci-lint@v2.13.1, gofumpt@v0.11.0, gotestsum@v1.13.0, golang-migrate@v4.19.1, just@1.58.0, lefthook@v2.1.11
