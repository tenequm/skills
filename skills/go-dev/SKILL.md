---
name: go-dev
description: Opinionated Go setup with golangci-lint v2, gofumpt, gotestsum, golang-migrate, and just. Use when starting a Go project, configuring lint, format, test, coverage or CI, writing a Justfile, wiring migrations, or leaving a Makefile workflow.
metadata:
  version: "0.12.0"
  categories: "development"
  topics: "go, golangci-lint, gofumpt, testing, just"
  upstream: "go@1.27.5, golangci-lint@v2.16.0, gofumpt@v0.12.0, gotestsum@v1.13.0, golang-migrate@v4.20.1, just@1.60.0, lefthook@v2.3.3"
  openclaw:
    homepage: https://github.com/tenequm/skills/tree/main/skills/go-dev
    emoji: "🐹"
    envVars:
      - name: DATABASE_URL
        required: false
        description: Connection string used by the Justfile migration recipes (golang-migrate)
---

# Go Development Stack

Opinionated, modern Go development setup. One tool per concern, zero overlap, one gate command.

## When to Use

- Starting a new Go project, or adding lint, format, test or CI infrastructure to one
- Creating a Justfile to replace a Makefile, or wiring git hooks
- Adding database migration tooling
- Migrating from scattered gofmt/govet/staticcheck invocations to a unified setup

Not for a fork that regularly merges from upstream: replacing its Makefile and reformatting the tree with gofumpt conflicts on every merge. Keep upstream's tooling there, and only add checks.

## The Stack

| Tool | Version | Role | Replaces |
|------|---------|------|----------|
| **Go** | 1.27+ | Language, toolchain, `go mod`, `go fix` | - |
| **golangci-lint** | v2.16+ | Meta-linter (100+ linters + formatters) | gofmt, govet, staticcheck, errcheck run separately |
| **gofumpt** | v0.12+ | Strict formatter, run inside golangci-lint | gofmt |
| **gotestsum** | v1.13+ | Test runner with readable output, watch mode, JUnit XML | Raw `go test` |
| **just** | 1.60+ | Task runner | Makefile |
| **golang-migrate** | v4.20+ | DB migrations (CLI + library + `embed.FS`) | Manual SQL scripts |
| **lefthook** | v2.3+ | Git hooks (single binary) | pre-commit (Python) |

**Version floors are load-bearing.** golangci-lint "supports Go versions lower or equal to the Go version used to compile it", and a Go patch can move the floor: v2.13.2 fails from go1.27.2 on with `export data version 5 is greater than maximum supported version 4` as a `typecheck` issue on every stdlib import. v2.14.0 and v2.15.0 load that code, but their type-aware revive rules silently report nothing on it; use v2.16.0. gofumpt v0.12.0 "requires Go 1.26 or later"; lefthook's `go install` needs go1.27.4, and `go get -tool` of it raises your module's `go` line to `1.27.4`.

## Quick Start: New Project

```bash
# 1. Create module
mkdir myapp && cd myapp
go mod init github.com/yourorg/myapp
go mod edit -go=1.26.0 -toolchain=go1.27.5   # init writes `go 1.27.5`, which fails the oldstable CI leg

# 2. Scaffold directories
mkdir -p cmd/myapp internal migrations

# 3. Install golangci-lint as a binary, not as a module tool (see note below)
curl -sSfL https://golangci-lint.run/install.sh | sh -s -- -b $(go env GOPATH)/bin v2.16.0

# 4. Track the rest in go.mod (Go 1.24+ tool directive). Pin versions - never @latest
go get -tool mvdan.cc/gofumpt@v0.12.0
go get -tool gotest.tools/gotestsum@v1.13.0
go install tool   # put the tracked tools on PATH for the Justfile

# golang-migrate needs a build tag, so install it directly
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@v4.20.1

# 5. Create config files (templates below)
# 6. Run: just check
```

- **golangci-lint stays a pinned binary.** Upstream: "Using `go install`/`go get`, \"tools pattern\", and `tool` command/directives installations aren't guaranteed to work. We recommend using binary installation." Every tool directive shares your module graph and can upgrade your dependencies, so keep the tool set small and add tools one at a time.
- **`go get -tool` tracks; `go tool` runs.** The directive puts nothing on PATH: call `go tool <name>`, or run `go install tool` once. `go tool` resolves against the current directory's module unless a `go.work` covers it.
- **`go mod init` writes the full local version** (`go 1.27.5`), the minimum for everyone who builds or imports the module. Set it deliberately: the previous minor by default, `1.27.0` once you use 1.27 language features (then drop `oldstable` from CI).
- **Pin the toolchain once per repo.** The `toolchain go1.27.5` line in `go.mod` is a floor, not a pin - a newer local `go` wins - so also `export GOTOOLCHAIN := "go1.27.5"` at the top of the Justfile. Keep it at the current patch: it decides which `go` govulncheck judges stdlib advisories against.
- **A Go bump moves every version site in one change:** each `go.mod`, the Dockerfile `FROM` tag and digest, CI's `go-version`, mise or `.tool-versions`, and the Justfile. Diff `go list -f '{{.DefaultGODEBUG}}' ./cmd/app` before and after to see which runtime defaults flip, then run `go fix -omitzero=false ./...` (on 1.27 the `omitzero` fixer deletes `omitempty` tags).

Details, including the Go 1.27 upgrade notes, are in the [Go Toolchain Reference](references/go-toolchain-reference.md).

## .golangci.yml

```yaml
version: "2"

run:
  timeout: 5m
  build-tags:
    - integration   # otherwise files behind the Justfile's integration tag are never linted

linters:
  default: standard
  enable:
    - bodyclose
    - copyloopvar
    - dupl
    - durationcheck
    - err113
    - errname
    - errorlint
    - exhaustive
    - exptostd
    - fatcontext
    - goconst
    - gocritic
    - gosec
    - intrange
    - misspell
    - modernize
    - musttag
    - nakedret
    - nestif
    - nilerr
    - noctx
    - nolintlint
    - nonamedreturns
    - perfsprint
    - prealloc
    - revive
    - sqlclosecheck
    - testifylint
    - thelper
    - unconvert
    - unparam
    - usestdlibvars
    - usetesting
    - wastedassign
    - whitespace
    - wrapcheck
  settings:
    govet:
      enable:
        - shadow
    gocritic:
      enabled-checks:
        - nestingReduce
    revive:
      enable-all-rules: true
      rules:
        # Wants same-typed results named, which nonamedreturns forbids - keep one.
        - name: confusing-results
          disabled: true
        # Threshold rules: enable-all-rules ignores their arguments, and the
        # defaults (80 columns, 5 public structs, complexity 7) fail plain code.
        - name: add-constant
          disabled: true
        - name: cognitive-complexity
          disabled: true
        - name: cyclomatic
          disabled: true
        - name: function-length
          disabled: true
        - name: line-length-limit
          disabled: true
        - name: max-public-structs
          disabled: true
        # Flags every fmt.Println; errcheck covers the errors that matter.
        - name: unhandled-error
          disabled: true
    modernize:
      disable:
        - omitzero   # changes JSON output, and passes under --fix while CI fails
    nolintlint:
      require-explanation: true   # both default to false
      require-specific: true
    errcheck:
      check-type-assertions: true
  exclusions:
    generated: strict
    presets:
      - comments
      - std-error-handling
      - common-false-positives   # also silences gosec G304 (file path from a variable)
    rules:
      - path: _test\.go
        linters:
          - errcheck
          - dupl
          - gosec
          - wrapcheck

formatters:
  enable:
    - gofumpt
    - goimports
  settings:
    gofumpt:
      # Select rules individually. `extra-rules: true` is deprecated, and it also
      # switches on `balance_calls`, which gofumpt itself demoted as controversial.
      extra:
        group-params: true
        clothe-returns: true
        balance-calls: false
  exclusions:
    generated: strict
    paths:
      - vendor/

output:
  formats:
    text:
      path: stdout
      print-linter-name: true
      colors: true
  sort-order:
    - linter
    - file
  show-stats: true
```

- **The revive overrides are deliberate.** `confusing-results` and `nonamedreturns` together leave a same-typed result pair no passing form. The six threshold rules run at their defaults under `enable-all-rules`, so `os.Exit(1)` (add-constant), an 81-column line or a sixth exported struct would fail a new project; `gocritic`, `nestif` and `dupl` cover complexity. On go1.27.2 and later `unhandled-error` fires only from v2.16.0 on.
- **`err113`'s passing form** is a package-level sentinel wrapped with detail - `var errNotFound = errors.New("not found")`, returned as `fmt.Errorf("%w: %s", errNotFound, id)` - in tests too, since the `_test.go` rule does not exclude it.
- **List every build tag in `run.build-tags`**, and drop standalone `go vet` recipes: `govet` runs inside lint over the tagged files too.
- **Repo rules belong here**, as `depguard` and `forbidigo` settings, not shell checks.
- **Put the file next to the `go.mod` the gates run from:** the repo root, or `packages/<name>/` when every recipe and CI step runs there. golangci-lint reads the working directory first, then walks up from the first analyzed path.

Linter catalog, cache, lock and nolint details, and per-release upgrade notes are in the [golangci-lint Reference](references/golangci-lint-reference.md).

## Justfile

```just
set shell := ["bash", "-euo", "pipefail", "-c"]
set dotenv-load

binary := "myapp"

# Fix locally, verify only in CI
fix := if env('CI', '') == '' { '--fix' } else { '' }

[private]
default:
    @just --list --unsorted

# ── Code Quality ──────────────────────────────────────────

# Lint and format: applies fixes locally, only reports in CI
[group('quality')]
lint:
    golangci-lint run {{ fix }} ./...

# Run vulnerability check
[group('quality')]
vuln:
    govulncheck -test -tags=integration ./...

# ── Testing ───────────────────────────────────────────────

# Run all tests with race detection
[group('test')]
[positional-arguments]
test *args="./...":
    gotestsum --format testname -- -race "$@"

# Run tests with coverage
[group('test')]
test-cov:
    gotestsum --format testname -- -race -coverprofile=coverage.out -covermode=atomic ./...
    go tool cover -func=coverage.out

# Run tests that need an environment the machine may lack
[group('test')]
test-integration:
    gotestsum --format testname -- -race -tags=integration ./...

# Watch tests during development
[group('test')]
test-watch:
    gotestsum --watch --watch-clear --format testname

# ── Build ─────────────────────────────────────────────────

# Build the binary
[group('build')]
build:
    go build -o {{ binary }} ./cmd/{{ binary }}

# Build optimized release binary
[group('build')]
build-release:
    CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o {{ binary }} ./cmd/{{ binary }}

# ── Dependencies ──────────────────────────────────────────

# Tidy and verify modules
[group('deps')]
tidy:
    go mod tidy
    go mod verify

# Fail if go.mod/go.sum are untidy, without touching them (CI-safe)
[group('deps')]
tidy-check:
    go mod tidy -diff

# Run code generators
[group('deps')]
generate:
    go generate ./...

# ── Database ──────────────────────────────────────────────

# Apply all pending migrations
[group('db')]
migrate-up:
    migrate -path migrations -database "$DATABASE_URL" up

# Revert last migration
[group('db')]
migrate-down:
    migrate -path migrations -database "$DATABASE_URL" down 1

# Create a new migration
[group('db')]
migrate-create name:
    migrate create -ext sql -dir migrations -seq {{ name }}

# ── CI ────────────────────────────────────────────────────

# The one gate: pre-commit, agents and CI all run this
[group('ci')]
check: lint test
    @echo "All checks passed"

# Clean build artifacts
[group('ci')]
clean:
    go clean
    rm -f {{ binary }} coverage.out
```

- **One gate verb.** `check` is the only command a developer, a hook or an agent runs, so nobody guesses. `golangci-lint run` also runs the formatters, and `--fix` applies both, so one `lint` recipe replaces `fmt`, `fmt-check` and `lint-fix`. `fix` repairs what it can locally (still exiting 1 on the rest) and changes nothing under `CI=true`; a `--fix` run that warns `Changes related to ... are skipped` can still exit 0, so rerun it with `CI=true`. In CI, follow `just check` with `git diff --exit-code`. Large repos split it into a staged-only fixing `check` and a whole-repo, verify-only `check-ci`.
- **`check` leaves out `vuln`:** govulncheck calls the network, so an advisory database update could turn the gate red on an unrelated change. Run it as its own CI job.
- **`test` passes arguments through `[positional-arguments]` and `"$@"`.** With `{{ args }}`, `just test -run 'TestA|TestB' ./pkg` pipes into a command named `TestB` (exit 127).
- **No recipe passes `-count=1`:** the test cache already reruns exactly the affected packages. Keep `-count=1` for deliberate fresh runs.
- **Judge a gate by its own exit status.** `just check 2>&1 | tail` reports `tail`'s; write to a log and `echo rc=$?` first.

Recipe traps, the staged-only `check` variant, `-trimpath` cache sharing and `just` settings are in the [Justfile Reference](references/justfile-reference.md).

## Lefthook Config

```bash
go install github.com/evilmartians/lefthook/v2@v2.3.3   # needs go1.27.4+
lefthook install
```

```yaml
# lefthook.yml
# yaml-language-server: $schema=https://lefthook.dev/schema.json
assert_lefthook_installed: true   # fail loudly instead of skipping every rule

pre-commit:
  piped: true   # fail fast - stop at the first failing job
  commands:
    check:
      run: just check   # the same gate as CI; no glob, so it always runs
      stage_fixed: true
      skip: [merge, rebase]
    mod-tidy:
      glob: "*.{go,mod,sum}"
      run: go mod tidy
      skip: [merge, rebase]
```

- **The hook calls the recipe and never re-spells tool commands**, so hook, CI and agent cannot drift. `stage_fixed` re-stages fixes only in already-staged files.
- **`lefthook.yml` must sit at the repo root or in `.config/`,** and hooks stay dormant until `lefthook install` has run; `assert_lefthook_installed` makes a missing binary fail loudly. A leftover `core.hooksPath` (husky) also blocks install - `lefthook install --reset-hooks-path`.
- **A clean `git merge` runs `pre-merge-commit`, not `pre-commit`** - mirror the gates there.
- **A pre-push `run` job decides from the checked-out branch, not the pushed refs** ([lefthook#1612](https://github.com/evilmartians/lefthook/issues/1612)), so pushing another branch from an in-sync checkout runs nothing. Use the per-ref check in the reference.
- **Add a staged secret scan as the first job:** `gitleaks git --pre-commit --staged --redact` takes under a second.

Job filtering traps, `root:` for monorepos, worktree hazards and the CLI are in the [Lefthook Reference](references/lefthook-reference.md).

## Project Structure

```
myapp/
  cmd/
    myapp/
      main.go              # Wire deps, call Run(), nothing else
  internal/
    user/                  # Domain logic, one package per domain
      user.go
      user_test.go
      repository.go
    transport/             # HTTP/gRPC handlers
    storage/               # Database layer
  migrations/
    000001_create_users.up.sql
    000001_create_users.down.sql
  testdata/                # Test fixtures (ignored by go toolchain)
  ops/
    docker/
      Dockerfile
      Dockerfile.dockerignore  # BuildKit prefers it over a root .dockerignore
  .golangci.yml
  lefthook.yml
  Justfile
  go.mod
  go.sum
```

- `cmd/` - one directory per binary, `main.go` thin. A second binary is a second `cmd/<name>/`, not a second `go.mod`, which every `./...` gate would miss
- `internal/` - all business logic. The rule is by import path, not by module
- `pkg/` - only when another repo imports it today
- No pass-through layers: add a repository, service or DTO layer when it holds logic, not for symmetry
- `ops/` keeps the root to files tools must find there; build with `docker build -f ops/docker/Dockerfile .` and update every builder that assumed `./Dockerfile` in the same change
- A polyglot monorepo uses language-neutral top-level directories (`apps/`, `packages/`), one `go.mod` per Go module and a root `go.work`

## Footguns

- **A stale lint cache invents issues** - files that no longer exist, or nolintlint calling a load-bearing `//nolint` unused. Upgrade past v2.14.0 first, prove it with `GL_DEBUG=nolint_filter`, and give each worktree and each build target its own absolute `GOLANGCI_LINT_CACHE`.
- **Concurrent golangci-lint runs fail rather than queue** (`parallel golangci-lint is running`): the lock is one file in the system temp dir. Set `run.allow-parallel-runners: true` once caches are per worktree, or `allow-serial-runners: true` to queue runs in one checkout.
- **Two formatters on one gate disagree.** Standalone `gofumpt -w` and golangci-lint's bundled gofumpt drift whenever gofumpt releases first; fix and gate with `golangci-lint run`.
- **A pinned linter older than the toolchain fails outright**, often first as `additional properties ... not allowed` from `config verify`, or as `export data version` typecheck errors. Bump the CI pin and local install together.
- **Agent sandboxes fail in the build cache, not your code:** `[setup failed]` with `operation not permitted`, `httptest` bind errors, or golangci-lint exit 5 `no go files to analyze` - do not run `go mod tidy`. Point `GOCACHE` and `GOLANGCI_LINT_CACHE` at one persistent writable absolute directory.
- **`-trimpath` shares compiled packages across worktrees, not file-reading test results:** the test cache hashes each opened file's absolute path, so packages that read `testdata/` rerun in every directory.
- **govulncheck fails on stdlib advisories** whenever the toolchain lags a security release, on commits that touch no Go code. Bump the toolchain; findings cannot be silenced.

Each is expanded, with evidence, in the reference for its tool.

## CI/CD Pipeline (GitHub Actions)

```yaml
name: Go CI
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-go@v7
        with:
          go-version-file: go.mod   # honours the `toolchain` line
      - uses: golangci/golangci-lint-action@v9   # v10.0.0 has no moving `v10` tag
        with:
          version: v2.16

  test:
    runs-on: ubuntu-latest
    needs: lint
    strategy:
      matrix:
        go-version: [stable, oldstable]
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-go@v7
        with:
          go-version: ${{ matrix.go-version }}
      - run: go install gotest.tools/gotestsum@v1.13.0
      - name: Test
        run: gotestsum --format github-actions --junitfile unit-tests.xml -- -race -coverprofile=coverage.out -covermode=atomic ./...
      - uses: actions/upload-artifact@v7
        if: ${{ !cancelled() }}   # always() also runs when a newer push cancels the run
        with:
          name: test-results-${{ matrix.go-version }}
          path: unit-tests.xml

  security:
    runs-on: ubuntu-latest
    # Blocks PRs; on main it can only fail on an advisory published after the PR ran
    continue-on-error: ${{ github.event_name == 'push' }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-go@v7
        with:
          go-version-file: go.mod
      - run: go install golang.org/x/vuln/cmd/govulncheck@v1.11.0
      - run: govulncheck -test -tags=integration ./...
```

- **setup-go decides whether this is fast or pathologically slow.** Its cache hashes a repo-root `go.mod`, restores only the exact key and saves only on success, so a cold run that times out stays cold. Keep lint and test in separate jobs.
- **setup-go exports `GOTOOLCHAIN=local`**, so the `toolchain` line counts only through `go-version-file`; drop `oldstable` once the `go` directive passes it.
- **Require one aggregate `if: always()` check and up-to-date branches** (or a merge queue): green checks on a stale base still break `main`.
- **The lint action runs `config verify` itself**; no extra step.

Cache keys, the security-job rationale and release ordering are in the [Go Toolchain Reference](references/go-toolchain-reference.md); action inputs for monorepos are in the [golangci-lint Reference](references/golangci-lint-reference.md).

## Existing Project Migration

```bash
# 1. Install golangci-lint as a binary (see Quick Start)
curl -sSfL https://golangci-lint.run/install.sh | sh -s -- -b $(go env GOPATH)/bin v2.16.0

# 2. Migrate a v1 config, then replace the deprecated `gofumpt: extra-rules: true`
#    it carries over with the `extra:` map above
golangci-lint migrate

# 3. Land the reformat as its own commit, then fix what you can
golangci-lint run --fix ./...

# 4. Copy the Justfile and lefthook.yml templates above, then: just check
```

Start a large codebase on the reference's Minimal linter set: the template above is tuned for new code.

For incremental adoption use `only-new-issues: true` in the action, or `--new-from-merge-base=main` locally. After every toolchain or linter bump, triage with `--max-same-issues=0 --max-issues-per-linter=0` before fixing or disabling anything.

## Adjacent Tools

| Need | Tool | Why |
|------|------|-----|
| Structured logging | `log/slog` (stdlib) | Install a handler in `main` (`slog.SetDefault(slog.New(slog.NewJSONHandler(os.Stderr, nil)))`); `sloglint` enforces one call style |
| Hot reload for a running service | [air](https://github.com/air-verse/air) or [wgo](https://github.com/bokwoon95/wgo) | `just test-watch` covers tests, not servers |
| Release binaries + changelog | [GoReleaser](https://goreleaser.com/) | Cross-compile, checksum, sign and publish from one config |
| Type-safe SQL from schema | [sqlc](https://sqlc.dev/) | Generates Go from the SQL your migrations define |
| Secret scanning | [gitleaks](https://github.com/gitleaks/gitleaks) | Staged-diff scan as the first pre-commit job |

## Reference Docs

- [golangci-lint Reference](references/golangci-lint-reference.md) - v2 config, linter catalog, cache and lock, nolint syntax, action inputs, upgrade notes
- [gofumpt Reference](references/gofumpt-reference.md) - formatting rules, editor integration, golangci-lint integration
- [gotestsum Reference](references/gotestsum-reference.md) - output formats, watch mode, JUnit XML, reruns, CI recipes
- [Go Testing Reference](references/go-testing-reference.md) - table-driven tests, test modes, mocking, testcontainers, synctest, test cache, lessons from real suites
- [golang-migrate Reference](references/go-migrate-reference.md) - CLI, library, embed.FS, transactions, out-of-order merges
- [Justfile Reference](references/justfile-reference.md) - Go recipes, one-gate variants, tooling traps, settings
- [Lefthook Reference](references/lefthook-reference.md) - job filtering, per-ref pre-push, monorepo roots, worktrees, CLI, env vars
- [Go Toolchain Reference](references/go-toolchain-reference.md) - toolchain pinning, govulncheck, workspaces, tools, build and test caches, CI, Go bumps, stamping, containers, releases
- [Go Correctness Reference](references/go-correctness-reference.md) - recurring bugs in reviewed Go code: filesystem confinement, context lifetimes, processes, concurrency, SQLite

## Resources

- [Go Official Docs](https://go.dev/doc/) and [Go Release History](https://go.dev/doc/devel/release)
- [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
- [golangci-lint Docs](https://golangci-lint.run/)
- [gofumpt](https://github.com/mvdan/gofumpt), [gotestsum](https://github.com/gotestyourself/gotestsum), [golang-migrate](https://github.com/golang-migrate/migrate)
- [Lefthook](https://github.com/evilmartians/lefthook), [just](https://github.com/casey/just), [govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)
