# golangci-lint v2 Reference

Latest: **v2.16.0** (2026-12-09). Requires `version: "2"` in config.

**Go version floor:** "golangci-lint supports Go versions lower or equal to the Go version used to compile it." Go 1.27 support arrived in v2.13.0 ("🎉 go1.27 support"), so a Go 1.27 project needs v2.13 or newer - an older pin fails outright rather than degrading. The floor can move inside one Go minor: v2.13.2 handles go1.27.1 but fails from go1.27.2 on with `could not load export data: ... export data version 5 is greater than maximum supported version 4` as a `typecheck` issue on every import, while v2.14.0 and later load it. Loading is not enough: revive type-checks on its own through `go/importer`, and v2.14.0 and v2.15.0 were built with go1.27.0, which cannot read that newer export data either. From go1.27.2 on, their rules that need type information, such as `unhandled-error`, report nothing and log nothing (v2.15.0 on the same code: two findings under go1.27.0, none under go1.27.5). v2.16.0, built with go1.27.4, reports them - treat it as the floor. `go install` of v2.16.0 itself requires Go 1.26 (its `go.mod` says `go 1.26.0`).

## Installation

```bash
# Binary (recommended)
curl -sSfL https://golangci-lint.run/install.sh | sh -s -- -b $(go env GOPATH)/bin v2.16.0

# Homebrew - "Homebrew can use an unexpected version of Go to build the binary",
# and it cannot pin a version. Prefer the binary installer.
brew install golangci-lint

# Docker
docker run --rm -v $(pwd):/app -w /app golangci/golangci-lint:v2.16.0 golangci-lint run

# mise (uses the aqua backend, so it fetches the GitHub binary)
mise use -g golangci-lint@2.16.0

# go install (not recommended - dependency conflicts possible)
go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@v2.16.0
```

**Upstream recommends binary installation and warns against the tools pattern:** "Using `go install`/`go get`, \"tools pattern\", and `tool` command/directives installations aren't guaranteed to work. We recommend using binary installation." Seven reasons are listed, the load-bearing one for shared repos being that "the dependencies of a tool can modify the dependencies of another tool or your project". There is a blunt "We don't recommend using `go tool`" on top.

If you need it in `go.mod` anyway, isolate it behind a dedicated module file so it cannot perturb your project's graph - "the best approach is to use a dedicated module or module file to isolate golangci-lint from other tools or dependencies":

```bash
go mod init -modfile=golangci-lint.mod github.com/org/repo/golangci-lint
go get -tool -modfile=golangci-lint.mod github.com/golangci/golangci-lint/v2/cmd/golangci-lint@v2.16.0   # rerun with a new tag to update
go tool -modfile=golangci-lint.mod golangci-lint run
```

## Commands

```bash
golangci-lint run              # Lint (default: ./...)
golangci-lint run --fix        # Lint and apply autofixes
golangci-lint fmt              # Format code (v2 feature)
golangci-lint fmt --diff       # Show formatting diff
golangci-lint migrate          # Migrate v1 config to v2
golangci-lint linters          # List enabled linters
golangci-lint help linters     # List all available linters
golangci-lint formatters       # List enabled formatters
golangci-lint config path      # Show which config file is used
golangci-lint cache clean      # Clear analysis cache (fixes phantom issues from stale results)
golangci-lint cache status     # Show cache directory and size
golangci-lint custom           # Build a binary with module plugins (.custom-gcl.yml)
golangci-lint version          # Print version
golangci-lint run --fast-only  # Run fast linters only (for editors)
golangci-lint run --default=none --enable=govet  # Run specific linters
```

`run` also runs the enabled formatters and reports their issues, "but it does not format the code"; "To apply both linter fixes and formatting, use `golangci-lint run --fix`" (docs/content/docs/configuration/cli.md). So a separate `golangci-lint fmt --diff` gate duplicates the formatter check that `run` already fails on - harmless, and its diff is easier to read than a lint issue.

## Config File Structure

Config file: `.golangci.yml`, `.golangci.yaml`, `.golangci.toml` or `.golangci.json`. golangci-lint "looks for config files in the following paths from the current working directory" first, then "searches for config files in all directories from the directory of the first analyzed path up to the root", then the home directory (the search list starts with `./`, `pkg/config/base_loader.go:133`). So a root config beats `sub/.golangci.yml` when you run `golangci-lint run ./sub/...` from the root; run from `sub/` or pass `--config` to use the nested one, and check the winner with `golangci-lint config path`. Put the file next to the `go.mod` the gates run from: the repo root for a root module, `packages/<name>/` when every recipe, hook `root:` and CI `working-directory` runs there. Editor Go plugins auto-detect only a `.golangci.*` beside the module, so filing it under `.github/` costs in-IDE linting even with `--config`.

JSON Schema: use the **versioned** URL matching your binary, `https://golangci-lint.run/jsonschema/golangci.v2.<minor>.jsonschema.json` (for example `golangci.v2.16.jsonschema.json`; a new minor's file appears only after the release bot runs, so it can 404 on release day). The unversioned `golangci.jsonschema.json` follows the *latest release* - the release bot rewrites it after each tag ("docs: update documentation assets") - so it drifts ahead of an older pinned binary. Master is `golangci.next.jsonschema.json`, the file embedded in the binary for `config verify` (`jsonschema/jsonschema.go:12`). `golangci-lint config verify` against the installed binary is the authoritative check for names - but not for meaning: v2.16.0's schema and `.golangci.next.reference.yml` call exhaustive's new nil-case option `nil-case-required`, which passes `verify` and is silently ignored, because the code reads `case-nil-required` (`pkg/config/linters_settings.go:480`), which fails `verify` with exit 3. Leave that option unset until upstream reconciles the names.

`.golangci.reference.yml` in the repo lists every supported option with descriptions and defaults - "There is a `.golangci.reference.yml` file with all supported options, their descriptions, and default values." It is not schema-checked: at v2.15.0 and older it still shows the old `exhaustive` names (`ignore-enum-members`, `explicit-exhaustive-switch`) that v2.15.0's own `config verify` rejects (v2.16.0 lists the new ones), so trust `config verify` or the versioned schema over a copied snippet.

**Cache isolation:** golangci-lint honours `GOLANGCI_LINT_CACHE`. Give each git worktree its own value so a deleted branch's cached results cannot resurface as issues in files that no longer exist. The cache salt is the version string, `linters.settings`, `run.build-tags` and the full `go.mod` of the current directory, plus - since v2.16.0 ("fix: use GOOS/GOARCH as cache salt", [#6918](https://github.com/golangci/golangci-lint/pull/6918)) - `GOOS`, `GOARCH` and `CGO_ENABLED` (`pkg/commands/run.go:650`, `:734`). Any settings or `go.mod` edit therefore makes the next run cold - batch `.golangci.yml` edits (enabling several linters at once) before one run. Before v2.16.0 a shared cache reported `0 issues.` for both `GOOS=linux` and `GOOS=darwin` while a cold darwin run found the issue. The maintainer still does not support linting several targets from one cache - "if an element does not work as expected due to the manipulation of `GOOS/GOARCH`, I do not consider this a bug, as we have never claimed that this scenario is supported or working" ([#6917](https://github.com/golangci/golangci-lint/issues/6917)) - so keep one cache path per target. A sibling workspace module's `go.mod` stays outside the salt.

`GOLANGCI_LINT_CACHE` overrides the default `golangci-lint` dir under the user cache dir, and "the path must be absolute" (docs/content/docs/configuration/cli.md). `golangci-lint cache clean` deletes whatever `GOLANGCI_LINT_CACHE` resolves to in the shell that runs it (`cache.DefaultDir()`), so running it by hand outside a recipe that sets the var wipes the default dir and leaves the recipe's cache untouched. Clean from inside the same environment the lint runs in.

**Exit 7 after "0 issues." is a failure, not a pass.** Exit codes are `1` issues found, `2` a warning was logged while `FAIL_ON_WARNINGS=1` is set (`pkg/commands/run.go:472`), `3` failure, `4` timeout, `5` no Go files (in a sandbox usually an unwritable `GOCACHE` behind the misleading `no go files to analyze: running go mod tidy may solve the problem` - fix the cache, do not tidy), `6` no config file detected, `7` an error was logged (`pkg/exitcodes/exitcodes.go`) - e.g. a typecheck error the linter "couldn't parse and ... just logged" (`pkg/commands/run.go:479`). The common trigger is a cache that cannot be written - a sandboxed agent, read-only `HOME`, a locked-down CI runner - which logs `operation not permitted` under `go-build` and also drops analyzer facts on every run, the same root cause as the phantom-nolintlint footgun. Point both `GOCACHE` and `GOLANGCI_LINT_CACHE` at writable absolute paths, and read stderr before trusting the summary line.

**Exit 0 after `--fix` is not always a pass either.** When a linter's suggested fixes overlap, `run --fix` skips all of that linter's edits in the file with only a warning (`Changes related to "modernize" are skipped for the file ...: conflicting edits from modernize and modernize`), leaves the findings out of the report, unrelated ones included, prints `0 issues.` and exits 0, while a plain `run` on the same file exits 1. That turns a local fixing gate green on code CI rejects. When the warning appears, rerun without `--fix`.

**`typecheck` errors are compiler errors, not a linter.** They cannot be disabled, excluded or `//nolint`-ed, and "If there are `typecheck` errors, golangci-lint will not be able to produce other reports". Fix them first; the findings behind them appear only afterwards.

**Cache isolation does not buy you concurrency.** The run lock is a single file in the system temp dir - `filepath.Join(os.TempDir(), "golangci-lint.lock")` - so two runs collide no matter how their caches are separated. A second run retries for five seconds and then exits with `parallel golangci-lint is running`. Two knobs change this:

```yaml
run:
  allow-parallel-runners: true   # "Allow multiple parallel golangci-lint instances running." Drops the lock.
  allow-serial-runners: true     # "Allow multiple golangci-lint instances running, but serialize them around a lock." Waits instead of failing.
```

Reach for one of them before putting `golangci-lint fmt` and `golangci-lint run` in the same `just` recipe under `[parallel]`, or in concurrent CI steps - otherwise the failure lands on green code and looks like a lint bug. Once each worktree has its own `GOLANGCI_LINT_CACHE`, prefer `allow-parallel-runners`: serial runners queued a one-package pre-commit lint for 49.6 s behind other worktrees' runs, and it took 2.7 s after the switch.

**Debugging the nolint filter.** When nolintlint claims a live `//nolint` directive is unused, `GL_DEBUG=nolint_filter` prints what the filter actually received - the fastest way to tell a stale cache from a genuinely dead suppression before you delete a real one. Other useful keys: `GL_DEBUG=exec` (the lock file), `pkgcache`, `linters_context`, `enabled_linters`.

```yaml
version: "2"  # REQUIRED

run:
  timeout: 5m             # Default: 0 (disabled in v2)
  tests: true             # Include test files
  build-tags: []
  go: ""                  # Default: from go.mod
  concurrency: 0          # 0 = auto: the Linux container's CPU quota, else logical CPUs
  relative-path-mode: cfg # cfg | gomod | gitroot | wd
  issues-exit-code: 1     # Exit code when issues were found
  modules-download-mode: readonly  # mod | readonly | vendor
  allow-parallel-runners: false    # Drop the global run lock
  allow-serial-runners: false      # Queue on the lock instead of failing
  enable-build-vcs: false          # Default false, which implies `-buildvcs=false`

linters:
  default: standard       # standard | all | none | fast
  enable: [...]
  disable: [...]
  settings:
    # Per-linter config (was top-level linters-settings in v1)
    govet:
      enable: [shadow]
    revive:
      enable-all-rules: true
  exclusions:
    generated: strict      # strict | lax | disable
    warn-unused: true      # "Log a warning if an exclusion rule is unused" (default false) - prune dead rules
    presets:               # NOT enabled by default in v2
      - comments
      - std-error-handling
      - common-false-positives
    rules:
      - path: _test\.go
        linters: [errcheck, dupl, gosec]
    paths:
      - third_party$
      - vendor$

formatters:
  enable: [gofumpt, goimports]
  settings:
    gofumpt:
      extra:                 # not `extra-rules: true` - deprecated, and it also enables balance_calls
        group-params: true
        clothe-returns: true
        balance-calls: false
    gci:
      sections: [standard, default, "prefix(github.com/myorg/myrepo)"]
  exclusions:
    generated: strict

issues:
  max-issues-per-linter: 50   # 0 = unlimited
  max-same-issues: 3          # 0 = unlimited
  new: false                  # unsafe in CI: skips the patch if a script left unstaged files
  new-from-merge-base: ""     # e.g., "main"
  fix: false

output:
  formats:
    text:
      path: stdout
      print-linter-name: true
      colors: true
  sort-order: [linter, file]
  show-stats: true
  path-mode: ""           # "abs" shows absolute paths instead of relative ones
  path-prefix: ""         # Prepended to every reported path

severity:
  default: ""
  rules:
    - linters: [dupl]
      severity: info
```

## Default Linters (the "standard" set)

Enabled when `default: standard` (the default):

1. **errcheck** - unchecked errors
2. **govet** - suspicious constructs (like `go vet`)
3. **ineffassign** - unused assignments
4. **staticcheck** - comprehensive static analysis (includes gosimple + stylecheck in v2)
5. **unused** - unused code

## Linter Catalog by Category

### Bug Detection

| Linter | Description | Autofix |
|--------|-------------|---------|
| asasalint | `[]any` passed as a single `any` to a `...any` func | |
| bidichk | "Checks for dangerous unicode character sequences" (Trojan Source) | |
| bodyclose | HTTP response body not closed | |
| contextcheck | Non-inherited context usage | |
| durationcheck | Two durations multiplied together | |
| errcheck | Unchecked errors (default) | |
| errchkjson | Types passed to json encoding | |
| errorlint | Go 1.13+ error wrapping issues. Its autofix is semantic: `%v` -> `%w` and `err ==` -> `errors.Is` change error identity, so review `--fix` output | Yes |
| exhaustive | "Check that expression switches and type switches are exhaustive." v0.15.0 (golangci-lint v2.15.0) renamed options - `explicit-exhaustive-switch`/`-map` -> `explicit-exhaustive`, `check: [map]` -> `mapliteral`, `ignore-enum-members` -> `ignore-constants`, `ignore-enum-types` -> `ignore-types` - and the old names fail `config verify`. Report messages changed too, which breaks text-matching `exclusions.rules`. v0.18.0 (golangci-lint v2.16.0) binds `//exhaustive:ignore` only directly above the switch: one followed by a blank line, or placed after it, no longer suppresses anything. New options `disregard-constants-bitwise`, `only-iota-constants`; skip the nil-case option (see the schema note above) | |
| fatcontext | Nested contexts in loops | Yes |
| gosec | Security problems. Not a CodeQL substitute: even with the G701-G708 taint rules it caught none of CodeQL's five real alerts in one repo. G404 flags `math/rand` outside tests, so a seeded data generator needs a justified `//nolint:gosec`. G703 (taint) flags config-derived paths reaching `os.ReadFile`, `os.Rename` and friends: confine them with `os.Root` or `filepath.IsLocal` (see the [Go Correctness Reference](go-correctness-reference.md)), or narrow an exclusion with `text:`. G115 (integer overflow on conversion, `int` -> `uint32`, `rune` -> `byte`) is fixed in code, not with `//nolint`: keep the arithmetic in `int64`, or convert through a helper whose guard checks both `v < 0` and `v > math.MaxUint32` right next to the conversion. gosec 2.30.0 (golangci-lint v2.16.0) adds G125, unescaped elements in `url.JoinPath`, and extends G706 to more `log/slog` methods | |
| govet | Suspicious constructs (default) | Yes |
| makezero | Slices with non-zero initial length | |
| musttag | Field tags in marshaled structs. Fires on untagged structs passed to `json.Marshal`/`Unmarshal`, test fixtures included - add the tags, which also pins the wire names | |
| loggercheck | Odd key-value pairs in slog/zap/logr/klog calls | |
| nilerr | Returns nil when err is not nil | |
| nilnesserr | err != nil but returns different nil error | |
| noctx | Missing context.Context usage | |
| nosprintfhostport | `Sprintf` building `host:port` (breaks IPv6; use `net.JoinHostPort`) | |
| reassign | Package variables reassigned (e.g. `io.EOF = ...`) | |
| rowserrcheck | Rows.Err not checked | |
| sqlclosecheck | sql.Rows/Stmt not closed | |
| staticcheck | Comprehensive static analysis (default) | Yes |
| testifylint | Testify usage issues | Yes |

### Performance

| Linter | Description | Autofix |
|--------|-------------|---------|
| fatcontext | Context allocation in loops | Yes |
| perfsprint | Faster alternatives to fmt.Sprintf | Yes |
| prealloc | Slice pre-allocation opportunities | |

### Style & Code Quality

| Linter | Description | Autofix |
|--------|-------------|---------|
| copyloopvar | Loop variable copies | Yes |
| dupl | Duplicate code fragments | |
| dupword | Duplicate words in source | Yes |
| err113 | Error handling expressions. Passing form: package-level `var errX = errors.New(...)`, returned as `fmt.Errorf("%w: %s", errX, detail)` - test harnesses too, unless the `_test.go` exclusion lists err113 | Yes |
| errname | Sentinel error naming conventions | |
| exptostd | Replace x/exp with stdlib | Yes |
| goconst | Repeated strings that could be constants | |
| gocritic | Bugs, performance, style diagnostics | Yes |
| godot | Comments ending in period | Yes |
| intrange | Integer range in for loops | Yes |
| mirror | bytes/strings mirror patterns | Yes |
| misspell | Misspelled English words | Yes |
| modernize | Suggests modern Go language features; `run --fix` rewrites code through it. Disable its `omitzero` analyzer (`settings.modernize.disable: [omitzero]`): the fix it proposes for an `omitempty` struct field changes `encoding/json/v2` output ([golang/go#83236](https://github.com/golang/go/issues/83236)), and its two alternative fixes conflict, which hides the finding under `--fix`. Upstream removed it on main ([#6974](https://github.com/golangci/golangci-lint/pull/6974)), unreleased | Yes |
| nakedret | Naked returns | Yes |
| nestif | Deeply nested if statements | |
| nolintlint | Ill-formed nolint directives | Yes |
| nonamedreturns | Named returns | |
| predeclared | Shadowing predeclared identifiers | |
| revive | Fast, configurable meta-linter. Under `enable-all-rules` a rule's `arguments` are ignored, so threshold rules run at their defaults - `line-length-limit` 80, `max-public-structs` 5, `cognitive-complexity` 7, `cyclomatic` 10, `function-length` 50 statements / 75 lines - and `add-constant` flags `os.Exit(1)`; disable them by name, as the SKILL.md template does | Yes |
| sloglint | log/slog code style | Yes |
| thelper | Missing t.Helper() in test helpers | |
| unconvert | Unnecessary type conversions | |
| unparam | Unused function parameters | |
| usestdlibvars | Use stdlib variables/constants | Yes |
| usetesting | Use testing package replacements | Yes |
| wastedassign | Wasted assignments | |
| whitespace | Unnecessary newlines | Yes |
| wrapcheck | Error wrapping from external packages. Your own sibling packages (sqlc output included) count as external unless `ignore-package-globs` names the module path - and a module rename silently breaks those globs | |
| wsl_v5 | Whitespace/cuddling style (replaces `wsl`) | Yes |

### Also Available (not in the sets above)

| Linter | Description | Autofix |
|--------|-------------|---------|
| arangolint | ArangoDB query issues, incl. injection | |
| canonicalheader | Non-canonical HTTP header keys | Yes |
| clickhouselint | ClickHouse driver misuse (v2.12.0+) | |
| containedctx | "detects struct contained context.Context field" | |
| cyclop | "Checks function and package cyclomatic complexity" | |
| depguard | "checks if package imports are in a list of acceptable packages" - allow/deny rules that enforce package and architecture boundaries | |
| embeddedstructfieldcheck | Embedded-field placement in structs | |
| forbidigo | "Forbids identifiers" by regexp; default forbids `fmt.Print*`, `print`, `println` | |
| forcetypeassert | "Find forced type assertions" - `x.(T)` without the `, ok` form | |
| funcorder | Constructor/method ordering within a file | |
| gocheckcompilerdirectives | "Checks that go compiler directive comments (//go:) are valid" | |
| gochecksumtype | Exhaustiveness for sum types | |
| gocognit | "Computes and checks the cognitive complexity of functions" | |
| godoclint | Godoc comment conventions | |
| gomoddirectives | Validates go.mod directives: `toolchain-pattern`, `tool-forbidden`, `go-version-pattern`, `replace-*` - the enforcement side of pinning the toolchain | |
| gomodguard_v2 | Allow/blocklist direct module dependencies | |
| iface | Interface misuse, incl. unused methods | Yes |
| importas | "Enforces consistent import aliases" | Yes |
| iotamixing | Mixed iota and explicit values in a const block | |
| nilnil | Returning both a nil value and a nil error | |
| noinlineerr | Inline `if err := f(); err != nil` declarations | Yes |
| paralleltest | "Detects missing usage of t.Parallel() method in your Go test" | |
| protogetter | Direct proto field access instead of getters | Yes |
| recvcheck | Mixed pointer/value receivers on one type | |
| spancheck | OpenTelemetry/Census span mistakes | |
| tagalign | Struct tag alignment | Yes |
| testableexamples | Examples without an `// Output:` comment (compiled, never run) | |
| testpackage | Requires the external `_test` package | |
| tparallel | "detects inappropriate usage of t.Parallel() method in your Go test codes" | |
| unqueryvet | `SELECT *`, N+1 queries, SQL injection, tx leaks | |

### Deprecated Names

| Deprecated | Replacement | Since |
|-----------|-------------|-------|
| `wsl` | `wsl_v5` | v2.2.0 |
| `gomodguard` | `gomodguard_v2` | v2.12.0 |
| `exhaustruct` | `exhaustruct_v5` | v2.13.0 |

Deprecated names still resolve but will be removed; `golangci-lint help linters` marks them `[deprecated]`.

## Recommended Linter Sets

### Minimal (large existing codebases)

```yaml
linters:
  default: standard
  enable:
    - bodyclose
    - errorlint
    - gosec
    - noctx
    - sqlclosecheck
```

### Comprehensive (new projects - recommended)

```yaml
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
```

### Maximum (enable all, disable noisy ones)

Pin the golangci-lint version exactly when using `all` - upstream: "It's important to have reproducible CI: don't start to fail all builds at the same time. With golangci-lint this can happen if you use option `linters.default: all` and a new linter is added" (docs/content/docs/welcome/install/ci.md). `version: latest` in the Action or a `brew upgrade` pulls in new linters unannounced; a minor pin like `v2.16` still floats across patch releases. Upstream calls a patch release "intended to not break your lint build", but patches bump linter versions, so pin the full `v2.16.0` when the build must be reproducible ("or even without `linters.default: all` when one upstream linter is upgraded").

```yaml
linters:
  default: all
  disable:
    - exhaustruct_v5   # Too strict for most projects (v2.13.0+ name; was `exhaustruct`)
    - gochecknoglobals # Impractical for many codebases
    - gochecknoinits   # Too restrictive
    - ireturn          # Controversial
    - varnamelen       # Too opinionated
    - mnd              # Very noisy (magic numbers)
    - lll              # Line length is editor config territory
    - funlen           # Arbitrary length limits
    - godox            # FIXME/TODO are normal in active dev
    - wsl_v5           # Very opinionated whitespace rules
```

## Nolint Directive Syntax

```go
// Suppress specific linters on this line:
var bad int //nolint:revive,unused

// Suppress all linters:
var bad int //nolint:all

// Suppress for a function/block:
//nolint:gocyclo
func complexFunction() { ... }

// Suppress for entire file (before package):
//nolint:unparam
package pkg

// With justification (enforced by nolintlint only with `require-explanation: true`; default false):
var x int //nolint:revive // legacy code, scheduled for cleanup
```

**Syntax rules** - nolint is a Go directive, not a comment:
- NO space between `//` and `nolint`
- NO space between `nolint` and `:`
- NO space between `:` and linter names

Valid: `//nolint:xxx` | Invalid: `// nolint`, `//nolint :xxx`, `//nolint: xxx`

## Exclusion Presets

```yaml
linters:
  exclusions:
    presets:
      - comments              # Suppress exported-should-have-comment checks
      - std-error-handling    # errcheck on Close/Flush, os.Remove(All), print*, os.(Un)Setenv
      - common-false-positives # Exactly gosec G103, G204 and G304
      - legacy                # Legacy govet/staticcheck patterns, plus gosec G104 and G301/G302/G307 (file permissions)
```

Not enabled by default in v2 - you must opt in explicitly. Read what a preset hides before enabling it: `common-false-positives` drops G304 "Potential file inclusion via variable" everywhere, which is the finding the [Go Correctness Reference](go-correctness-reference.md)'s filesystem-confinement section is about (`pkg/result/processors/exclusion_presets.go:53-89`).

`path-except` / `paths-except` are the inverses, letting a linter run *only* on matching files - "Run some linter only for test files by excluding its issues for everything else. - path-except: `_test\.go`".

## Repo Rules as Lint Config

Express code invariants in `.golangci.yml`, not as shell checks (`go list -deps | grep`), CI scripts or checked-in baseline lists:

```yaml
linters:
  enable: [depguard, forbidigo]
  settings:
    depguard:
      rules:
        no-test-doubles-in-binaries:
          files: ["!$test"]
          deny:
            - pkg: github.com/yourorg/myapp/internal/testutil
              desc: test helpers must not link into cmd/ binaries
    forbidigo:
      analyze-types: true
      forbid:
        - pattern: ^sql\.DB\.(Query|Exec)(Context)?$
          msg: use the generated sqlc queries
  exclusions:
    rules:
      - path: internal/storage/legacy/
        linters: [forbidigo]
        text: "use the generated sqlc queries"   # narrow: only this rule's message
```

- **Prove each new rule fires.** Add a deliberate violation in a probe file, run lint, then delete the file: a rule whose pattern or path matches nothing passes silently.
- **A path-wide exclusion mutes new rules too.** An existing `path:` plus `linters: [forbidigo]` entry silences every forbidigo finding in those files, so a new pattern is muted exactly where the violations live. Narrow such rules with `text:`, a regexp over the finding message (for forbidigo it includes the configured `msg`).
- **Mark existing violations, don't baseline them.** `//nolint:forbidigo // legacy raw SQL` on each existing site lets nolintlint keep the list honest as it shrinks; `exclusions.warn-unused: true` reports rules that no longer suppress anything, and `FAIL_ON_WARNINGS=1` in the CI environment turns that warning into exit 2, so a dead rule fails the gate instead of scrolling past.
- When merging repos, keep a module's `errcheck` `exclude-functions` as path-scoped rules rather than global settings.
- When no stock linter can express the rule, write a Go test instead - see the [Go Testing Reference](go-testing-reference.md).

## Output Formats

`output.formats.text` is only one of nine. All can be written simultaneously, each to its own path:

```yaml
output:
  formats:
    text:
      path: stdout
      print-linter-name: true
      colors: true
    sarif:
      path: golangci-lint.sarif
    junit-xml:
      path: golangci-lint-report.xml
```

Available: `text`, `json`, `tab`, `html`, `checkstyle`, `code-climate`, `junit-xml`, `teamcity`, `sarif`.

`sarif` is the path into GitHub code scanning - upload the file with `github/codeql-action/upload-sarif` and findings appear as annotations in the Security tab. `junit-xml` and `checkstyle` cover most other CI systems. Keep `text` on stdout when you add them: golangci-lint-action's inline PR annotations need it - "For annotations to work, use the default format output (`text`) and either use `actions/setup-go` in the job or enable the internal problem matchers" - and the second half bites when the job installs Go another way, such as mise.

## Incremental Adoption

Beyond the Action's `only-new-issues`, the binary can restrict reporting to changed code:

```bash
golangci-lint run --new-from-merge-base=main   # only issues absent from the merge base
golangci-lint run --new-from-rev=HEAD~1        # only issues introduced since a revision
golangci-lint run --new-from-patch=changes.patch
golangci-lint run --whole-files                # report all issues in a changed file, not just changed lines
golangci-lint run --enable-only=errcheck       # run exactly one linter, ignoring config
```

The same knobs exist in config under `issues.new`, `issues.new-from-merge-base`, and `issues.new-from-rev`. Avoid `--new` / `issues.new` in CI: "For CI setups, prefer --new-from-rev=HEAD~, as --new can skip linting the current patch if any scripts generate unstaged files before golangci-lint runs."

## Module Plugins

Linters not bundled with golangci-lint can be compiled into a custom binary. Define the build in `.custom-gcl.yml`, then "Run the command `golangci-lint custom`" to produce it:

```yaml
# .custom-gcl.yml
version: v2.16.0
name: custom-golangci-lint
destination: ./bin
plugins:
  - module: github.com/example/my-linter
    version: v1.0.0
```

The resulting binary reads the same `.golangci.yml`, but a plugin's linters run only once declared and enabled there - "Define the plugin inside the `linters.settings.custom` section with the type `module`.":

```yaml
linters:
  enable: [my-linter]
  settings:
    custom:
      my-linter:
        type: module
        description: Repo-specific checks
```

golangci-lint-action builds the custom binary itself: "The action will automatically detect the custom build configuration file `.custom-gcl.yml`".

Module plugins are one of two plugin systems. **Go plugins** (`.so` files loaded at runtime, built with `go build -buildmode=plugin`) are the other; they avoid the rebuild step but are fragile across toolchain versions and unsupported on Windows. Prefer module plugins unless you specifically need runtime loading.

## Editor and Shell Integration

Beyond the editor settings below, two integrations are easy to miss:

- **`golangci-lint-langserver`** exposes the linter over LSP for NeoVim, Vim, and Emacs, so findings appear inline without a save-and-run cycle.
- **`golangci-lint completion`** generates shell completion: "Golangci-lint can generate Bash, fish, PowerShell, and Zsh completion files."

## Other CI Systems

The GitHub Action is the best-supported path, but upstream documents GitLab CI and Buildkite recipes as well. The portable shape is the install script plus a cached `$GOLANGCI_LINT_CACHE`; use the `junit-xml` or `checkstyle` output format to surface findings natively in those systems.

## Formatters Section (v2)

Formatters are separate from linters in v2. They have their own `enable`, `settings`, and `exclusions`.

Available formatters: `gci`, `gofmt`, `gofumpt`, `goimports`, `golines`, `swaggo` (added v2.2.0)

```yaml
formatters:
  enable:
    - gofumpt
    - goimports
  settings:
    gofumpt:
      # `extra.*` since v2.13.0. `extra-rules: true` is deprecated and also enables balance_calls.
      extra:
        group-params: true
        clothe-returns: true
        balance-calls: false
    goimports:
      local-prefixes:          # a list in v2 - a bare string fails `config verify`
        - github.com/myorg/myrepo
```

Run: `golangci-lint fmt`, `golangci-lint fmt --diff`, or `golangci-lint fmt --diff-colored`.

**On a large repo, swap `goimports` for `gci`.** `goimports` starts one `go env -json` process per file: `golangci-lint fmt` on 40 files made 41 `go` calls, against 2 with `gci`. `golangci-lint run` pays the same price whenever the lint cache is cold, which can dominate a CI lint. `gci` checks grouping in-process, but it does not add or remove imports:

```yaml
formatters:
  enable: [gofumpt, gci]
  settings:
    gci:
      sections: [standard, default, localmodule]
```

Do not pair `golangci-lint fmt` as the CI gate with a standalone `gofumpt -w` as the fixer - they can disagree on the same file, so the gate fails on code the fixer just formatted. Pick one for both roles.

## GitHub Actions

Official action: `golangci/golangci-lint-action@v9`. v10.0.0 (2026-12-19) mainly switches the bundle to ES modules - same `node24` runtime, inputs and defaults - and has no moving `v10` tag, so `@v10` does not resolve; pin `@v10.0.0` or stay on `@v9`.

```yaml
permissions:
  contents: read
  pull-requests: read   # only needed with only-new-issues

jobs:
  golangci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-go@v7
        with:
          go-version: stable
      - uses: golangci/golangci-lint-action@v9
        with:
          version: v2.16
          # only-new-issues: true  # For incremental adoption
```

Keep `version:` at or above the Go version `setup-go` resolves. With `go-version: stable` that is the newest Go release, so a pin left behind after a Go major bump breaks the job.

`pull-requests: read` is what `only-new-issues` needs - the README's permissions block: "Optional: allow read access to pull requests. Use with `only-new-issues` option." On `pull_request` and `push` the action fetches the diff from the GitHub API; on `merge_group` it uses `--new-from-rev` and needs `fetch-depth: 0` on checkout.

**Config verification is built in.** Before `run`, the action runs `golangci-lint config verify` itself whenever it finds a config file (`src/run.ts`, `runVerify`): "If the GitHub Action detects a configuration file, validation will be performed unless this option is set to `false`." A separate verify step in the workflow is redundant; `config verify` stays useful locally and in hooks. Before v2.12.0 ("Embed the JSON schema in the binary"), `config verify` downloaded the versioned schema from golangci-lint.run, so a slow site failed CI before lint started (`validate: compile schema: failing loading "https://golangci-lint.run/jsonschema/golangci.v2.11.jsonschema.json" ... context deadline exceeded`). Raise the pin rather than setting `verify: false` or wrapping the step in retries.

Key options:

| Option | Default | Description |
|--------|---------|-------------|
| `version` | *(optional)* | e.g. `v2.16`, `v2.16.0`, or `latest`. Omitted, the action reads `github.com/golangci/golangci-lint/v2 vX` from `go.mod` in `working-directory`, then `version-file`, then falls back to `latest` (`src/version.ts`). A pin kept in a separate `-modfile=golangci-lint.mod` is invisible to it, so set `version:` explicitly |
| `args` | - | Extra CLI flags. Write `--timeout=10m`, not `--timeout 10m`: "Adding a `=` between the flag name and its value is important because the action parses the arguments on spaces." |
| `version-file` | - | Read the version from `.golangci-lint-version` or `.tool-versions` |
| `install-mode` | `binary` | `binary`, `goinstall`, or `none` (use a golangci-lint already on `PATH`, e.g. from mise). "`goinstall` is not recommended" |
| `install-only` | false | Install the binary without running it |
| `working-directory` | repo root | "The golangci-lint working directory, useful for monorepos" |
| `only-new-issues` | false | Show only new issues on PRs (needs `pull-requests: read`). Leave `working-directory` unset for the root module: with `.` it reports `0 issues.` whatever the PR adds ([#1434](https://github.com/golangci/golangci-lint-action/issues/1434), open) |
| `verify` | true | Run `config verify` before `run` when a config file exists |
| `problem-matchers` | false | "Forces the usage of the embedded problem matchers" - inline annotations when the job installs Go without `actions/setup-go` (mise, a container) |
| `experimental` | - | Comma-separated: `automatic-module-directories`, `no-run-logs-group` |
| `cache-invalidation-interval` | 7 | Days before the cache key changes. The key is this interval plus a hash of `go.mod`, and an exact hit is never saved again, so within a window every run restores the first run's cache and re-lints everything changed since. On a busy repo set `skip-cache: true` and save `~/.cache/golangci-lint` yourself with an `actions/cache` key ending in `${{ github.sha }}` plus a `restore-keys` prefix |
| `skip-save-cache` | false | Restore but don't save cache |

**Monorepos and Go workspaces.** The README's pattern for a multi-module repo or a `go.work` workspace is one run per module. Its "Go Workspace Example" lists modules with `go list -m -json`, which returns every module in `go.work`, and fans out with a matrix:

```yaml
jobs:
  detect-modules:
    runs-on: ubuntu-latest
    outputs:
      modules: ${{ steps.set-modules.outputs.modules }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-go@v7
        with:
          go-version: stable
      - id: set-modules
        run: echo "modules=$(go list -m -json | jq -s '.' | jq -c '[.[].Dir]')" >> $GITHUB_OUTPUT

  golangci-lint:
    needs: detect-modules
    runs-on: ubuntu-latest
    strategy:
      matrix:
        modules: ${{ fromJSON(needs.detect-modules.outputs.modules) }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-go@v7
        with:
          go-version: stable
      - uses: golangci/golangci-lint-action@v9
        with:
          version: v2.16
          working-directory: ${{ matrix.modules }}
```

The single-job alternative is `experimental: "automatic-module-directories"`, which "will run golangci-lint in each module directory" under `working-directory` (or the root). Caveats from the README: all runs share one cache key, "The version detection will only work if the project has a single module", and a custom build file must sit in the root (or `working-directory`).

**A `go.work` workspace needs neither.** With every module in the workspace, one run from the root covers them all: `golangci-lint run $(go list -m -f '{{.Dir}}/...')`. A bare `./...` fails at a root that has no `go.mod` (`directory prefix . does not contain modules listed in go.work`), and under `go work vendor` the `work` package pattern also matches vendored third-party packages, so list the module directories explicitly.

### Other CI pieces

- **govulncheck:** `golang/govulncheck-action@v1` takes `go-version-file`, `cache-dependency-path`, `work-dir`, and `output-format` (`text`, `json`, `sarif`). Only `text` gates the job - "Specifying the output format 'json' or 'sarif' will return success even if there are some vulnerabilities detected." Use `sarif` for the Security tab, `text` for a failing check. **`go-version-file` alone is silently ignored:** `go-version-input` defaults to `'stable'` and setup-go prefers `go-version` ("Both go-version and go-version-file inputs are specified, only go-version will be used"), so stdlib advisories are judged against the newest Go, not yours. Pass `go-version-input: ''` with it (fixed on master, but not in the `v1` tag). The action also installs `govulncheck@latest`, and it cannot pass flags: its run line is fixed (`govulncheck -C "$WORK_DIR" -format "$OUTPUT_FORMAT" "$GO_PACKAGE"`, with the package input quoted as one argument), so `-test` ("analyze test files (only valid for source mode, default false)") and `-tags` never reach it, and test-only dependencies and tagged suites go unscanned. For a pinned scanner that sees them, use the plain `go install ...@v1.11.0` step from SKILL.md with `-test -tags=...`. Triage a finding with "'-show traces'" (full call stacks) or "'-show verbose'"; `-format openvex` emits Vulnerability EXchange statements for scanners that consume VEX; and `-mode extract` turns a binary into a small blob that can be scanned elsewhere with `-mode binary` (`cmd/govulncheck/doc.go` at v1.11.0).
- **Keeping pins current:** "Renovate can update both the action and the `golangci-lint` version it uses" (action README) through its github-actions manager, which beats bumping the `version:` input by hand.
- **just:** CI never runs the Justfile unless the job installs `just`. `extractions/setup-just@v4` (latest tag v4.0.0, input `just-version`) or `taiki-e/install-action@just`:

```yaml
- uses: extractions/setup-just@v4
  with:
    just-version: 1.60.0
- run: just check
```

## Editor Integration

**VS Code:**
```json
{
  "go.lintTool": "golangci-lint",
  "go.lintFlags": ["--path-mode=abs", "--fast-only"]
}
```

Format on save through golangci-lint itself, so the editor runs the same formatter set and settings as the `fmt --diff` gate (gopls' own `gofumpt` switch cannot select `extra.*` rules or run goimports):

```json
{
  "go.formatTool": "custom",
  "go.alternateTools": { "customFormatter": "golangci-lint" },
  "go.formatFlags": ["fmt", "--stdin"]
}
```

**GoLand:** Built-in support since 2025.1 for both v1 and v2.

## v2 Migration from v1

Key breaking changes in v2.0.0 (March 2025):

- `version: "2"` required in config
- `staticcheck`, `gosimple`, `stylecheck` merged into `staticcheck`
- `linters-settings:` moved under `linters.settings:`
- `issues.exclude-rules` moved to `linters.exclusions.rules`
- Formatters moved to `formatters:` section
- `disable-all: true` replaced by `default: none`
- No exclusions by default (must use `presets:`)
- Many deprecated linters removed (`deadcode`, `golint`, `varcheck`, etc.)

Run `golangci-lint migrate` to auto-convert v1 configs.

## Notable v2.x Additions

| Version | Key Additions |
|---------|--------------|
| v2.1.0 | `funcorder` linter, colored diff for `fmt` |
| v2.2.0 | `noinlineerr` linter, `wsl_v5` replaces deprecated `wsl` |
| v2.4.0 | Go 1.25 support |
| v2.5.0 | `godoclint`, `unqueryvet`, `iotamixing` linters |
| v2.6.0 | `modernize` analyzer suite |
| v2.9.0 | Go 1.26 support |
| v2.11.0 | New gosec rules, revive `package-naming` (⚠️ breaking: package checks moved out of `var-naming`) |
| v2.12.0 | `clickhouselint` linter, `gomodguard_v2` major bump, JSON schema embedded in the binary |
| v2.13.0 | **Go 1.27 support**; `exhaustruct` deprecated in favour of `exhaustruct_v5`; gofumpt 0.11.0 with granular `extra.*` options; `govet-modernize` 0.49.0 |
| v2.13.1 | Linter bug fixes |
| v2.13.2 | Cache-entropy fix; linter deps bumped (`staticcheck` 0.8.1, `iface` 1.5.1, `unparam`); `canonicalheader` moved to a temporary fork. No config-schema change |
| v2.14.0 | gofumpt 0.11.0 -> 0.12.0; "fix: cache of facts reloading" (#6810, fixes #6807); "fix: ignore TextEdits outside the analyzed file" (#6816); revive 1.15.0 -> 1.17.0 (new rules `marshal-receiver`, `multiline-if-init`, `use-slices-concat`); gosec 2.29.0 "re-enable G407"; bodyclose `//bodyclose:handled` directive; `exhaustruct_v5` option `allow-empty-blank-assignments`. No new linters |
| v2.15.0 | Linter bumps only, no new linters or formatters; still bundles gofumpt v0.12.0. `exhaustive` 0.13.0 -> 0.15.0 (renamed options, new messages, now a slow linter); errcheck 1.20.0 -> 1.30.0; wrapcheck 2.13.0; revive 1.17.1 (`add-constant` inspects more code); `govet-modernize` 0.52.0; gosec concurrency defaults to `GOMAXPROCS`; gofumpt deprecation warning now names both `extra.*` options (#6835) |
| v2.16.0 | No new linters. Cache salt adds `GOOS`/`GOARCH`/`CGO_ENABLED` (#6918) and splits the CompiledGoFiles/IgnoredFiles hash (#6919); dependency facts are no longer copied into each action (#6937, the v2.13 peak-memory regression #6822); removing an unused nolint no longer leaves an empty line. `exhaustive` 0.15.0 -> 0.18.0, gosec 2.29.0 -> 2.30.0, depguard 2.3.0, errchkjson 0.5.0, predeclared 0.4.0 (new report categories), `govet-modernize` 0.53.0. Current release |

## Upgrading the Pin

**Triage a bump with the caps off.** The default `max-same-issues: 3` prints at most three findings per rule, so the first run hides the size of the fallout - rerun with `--max-same-issues=0 --max-issues-per-linter=0` before deciding whether to fix or `disable` a new rule (one new revive rule produced 260 findings in one existing repo). An upgrade can also move the line an issue is reported on, so a working `//nolint` stops matching and nolintlint reports it unused - a different cause from the stale-cache footgun in SKILL.md.

**Upgrading to v2.14.0 surfaces new findings on unchanged code.** With `revive: enable-all-rules: true` the three new revive rules switch on automatically, and gosec re-enables G407, so budget a cleanup pass (or `disable` those rules) when bumping. #6816 fixes `--fix` corrupting code when an analyzer splits one fix's edits across files - #6671, where modernize `atomictypes` appended `b.go`'s edit onto the end of `a.go`; the fix drops the out-of-file edits rather than applying them ("Not the perfect fix, but good enough for now"), so such a fix now lands only in the reported file. Build after `--fix` and finish the other files by hand.

**Upgrading to v2.15.0 breaks configs, not just code.** A config that sets the old `exhaustive` option names fails `config verify` (exit 3: `additional properties 'explicit-exhaustive-switch' ... not allowed`) even though the changelog says "The replaced options still exists, and partially works, but they are deprecated." - the embedded schema dropped them, and golangci-lint-action verifies before every run. Rename them in the same commit as the pin bump. revive 1.17.1 warns that `add-constant` "now inspects nested call arguments and function literal signatures (#1843), so existing projects may see new findings after upgrading", and `enable-all-rules` turns it on.

**Upgrading to v2.16.0 surfaces findings on unchanged code.** exhaustive 0.18.0 stops honouring an `//exhaustive:ignore` separated from its switch by a blank line (verified: `0 issues.` on v2.15.0, `missing cases in expression switch` on v2.16.0) - move the directive to the line directly above. gosec 2.30.0 adds G125 and widens G706. On go1.27.2 and later revive's type-aware rules start reporting again (see the version floor above), so under `enable-all-rules` every `fmt.Println` fails `unhandled-error`; disable that rule, since errcheck covers the same ground and exempts `fmt.Print*`. No option was renamed, so existing configs still pass `config verify`.
