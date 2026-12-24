---
name: python-dev
description: Opinionated Python development setup with uv, ty, ruff, pytest, lefthook, and just. Use when creating a new Python project, writing or fixing pyproject.toml, or configuring linting, formatting, type checking, testing, git hooks, or CI.
metadata:
  version: "0.5.0"
  categories: "development"
  topics: "python, uv, ruff, pytest, lefthook"
  upstream: "uv@0.14.0, ty@1.5.0, ruff@0.17.8, pytest@9.2.0, pytest-asyncio@1.5.0, lefthook@2.3.3"
  openclaw:
    homepage: https://github.com/tenequm/skills/tree/main/skills/python-dev
    emoji: "🐍"
---

# Python Development Setup

Opinionated, production-ready Python development stack. No choices to make - just use this.

## When to Use

- Starting a new Python project
- Modernizing an existing project (migrating from pip/poetry/mypy/black/flake8)
- Setting up linting, formatting, type checking, or testing
- Creating a Justfile for project commands
- Configuring pyproject.toml as the single source of truth

## The Stack

| Tool | Role | Replaces |
|------|------|----------|
| [uv](https://docs.astral.sh/uv/) 0.14+ | Package manager, Python versions, runner | pip, poetry, pyenv, virtualenv |
| [ty](https://docs.astral.sh/ty/) 1.x | Type checker (Astral, Rust) | mypy, pyright |
| [ruff](https://docs.astral.sh/ruff/) | Linter + formatter | flake8, black, isort, pyupgrade |
| [pytest](https://docs.pytest.org/) | Testing | unittest |
| [just](https://just.systems/) | Command runner | make |
| [lefthook](https://lefthook.dev/) 2.3+ | Git hooks (single binary, parallel) | pre-commit |

> **Note on ty**: ty has been stable since 1.0 (2026-12-01). Patch releases only fix bugs, but
> minor releases come often and may report new type errors, so let `uv.lock` hold the version and
> review a ty bump as its own change. Pydantic v2, attrs and Django have built-in support (Django
> needs `django-stubs>=6.1.3` as a dev dependency). SQLAlchemy is not on that list: 2.x
> `Mapped[...]` models check through SQLAlchemy's own annotations, while legacy `Column(...)`
> attributes give false positives. If one dependency misbehaves, silence just that one with
> `[tool.ty.analysis] replace-imports-with-any = ["noisy_lib.**"]` before you swap the checker.

## Quick Start: New Project

```bash
# 1. Create project with src layout (check `uv --version` first: before 0.12 this made a flat main.py)
#    --python sets both .python-version and requires-python; uv's own default is now 3.15
uv init --python 3.14 my-project
cd my-project

# 2. Add dev dependencies
uv add --dev ruff ty pytest pytest-asyncio pytest-cov lefthook
printf '.coverage\nhtmlcov/\n' >> .gitignore   # `just test-cov` output

# 3. Add a first test - with none, pytest exits 5 and the pre-push hook blocks every push
mkdir tests
cat > tests/test_main.py <<'EOF'
from my_project import main


def test_main(capsys):
    main()
    assert "my-project" in capsys.readouterr().out
EOF

# 4. Create Justfile and lefthook.yml (see templates below)
# 5. Configure pyproject.toml (see template below)
# 6. Install git hooks
uv run lefthook install

# 7. Run checks
just check
just test
```

## pyproject.toml Template

This is the single config file. Copy this and adjust `[project]` fields.

```toml
[project]
name = "my-project"
version = "0.1.0"
description = "Project description"
readme = "README.md"
requires-python = ">=3.14"
license = "MIT"   # SPDX string; the {text = ...} table is deprecated (PEP 639)
dependencies = []

[project.scripts]
my-project = "my_project:main"   # CLI: `uv run my-project` -> main() in src/my_project/__init__.py

[dependency-groups]
dev = [
    "ruff>=0.17.8",
    "ty>=1.5.0",             # minors can report new errors - uv.lock holds the exact version
    "pytest>=9.2.0",
    "pytest-asyncio>=1.5.0",
    "pytest-cov>=7.1.0",     # `just test-cov`
    "lefthook>=2.3.3",       # below 2.2.2, concurrent commits in linked worktrees can lose edits
]

# What uv 0.14 generates. The bound moves with each uv minor release: raise it by hand
# when you move to a new one. Packages src/<name>, with - and . in the name as _.
[build-system]
requires = ["uv_build>=0.14.0,<0.15.0"]
build-backend = "uv_build"

[tool.uv]
required-version = ">=0.14.0"   # setup-uv reads this in CI too

# =============================================================================
# RUFF - Loose, helpful rules only
# =============================================================================
[tool.ruff]
target-version = "py314"
line-length = 100

[tool.ruff.lint]
# Ruff enables 407 rules by default (59 before 0.16). Do NOT write a `select`
# list here unless you mean to shrink that - `select = ["E","F","I","UP"]` is
# 108 rules, weaker than no config. Narrow with `ignore`, widen with `extend-select`.
ignore = [
    "UP007",  # allow Union[X, Y]
    "UP045",  # allow Optional[X] - more readable than X | None
]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
line-ending = "lf"
# Ruff formats Python blocks inside Markdown by default. Drop this line
# only if you want README code fences reformatted too.
exclude = ["*.md"]

# =============================================================================
# TY - Type Checker
# =============================================================================
[tool.ty.environment]
python-version = "3.14"

[tool.ty.src]
include = ["src", "tests"]

# =============================================================================
# PYTEST
# =============================================================================
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
# pytest 9.0 silently ignored --strict-markers/--strict-config passed via
# addopts. Use the ini keys, which work on 9.0 and 9.1 alike. `strict = true`
# is the shorthand and also covers strict_xfail + strict_parametrization_ids.
strict = true
addopts = ["-ra"]
# With `strict`, a marker must be listed here before a test or `-m` can use it.
markers = ["slow: slow tests, skip with -m 'not slow'"]
```

`uv_build` needs no config for this layout, but it only builds pure Python. Use hatchling instead
when you need build scripts or a more flexible layout, and maturin or scikit-build-core for
extension modules. Other package names and layouts:
[uv reference](references/uv-reference.md#the-uv_build-backend).

Keep `asyncio_default_fixture_loop_scope` set. Unset, pytest-asyncio warns on every run, and with
`filterwarnings = ["error"]` pytest 9.2 turns that warning into an `INTERNALERROR` at startup.

## Justfile Template

```just
# Fix locally, verify only in CI
fix := if env("CI", "") == "" { "--fix-only" } else { "--no-fix --no-fix-only" }
fmt := if env("CI", "") == "" { "" } else { "--check" }
export UV_LOCKED := if env("CI", "") == "" { "false" } else { "true" }   # else `uv run` rewrites a stale uv.lock

[private]
default:
    @just --list --unsorted

# The one gate: fixes lint and formatting locally, changes nothing under CI=true
check:
    uv run ruff check {{ fix }}
    uv run ruff format {{ fmt }}
    uv run ruff check --no-fix-only
    uv run ty check

# Run tests ("$@" keeps quoting: just test -k "a or b")
[positional-arguments]
test *ARGS:
    uv run pytest "$@"

# Run tests with coverage
test-cov:
    uv run pytest --cov=src --cov-report=term-missing

# Install/sync all dependencies
install:
    uv sync --all-groups
    uv run lefthook install

# Update all dependencies
update:
    UV_LOCKED=false uv lock --upgrade
    uv sync --all-groups

# Clean build artifacts
clean:
    rm -rf dist/ build/ .pytest_cache/ .ruff_cache/ .coverage htmlcov/
    find . -type d -name __pycache__ -exec rm -rf {} + 2>/dev/null || true
```

**One gate verb.** Developers, agents and CI all run `just check`, so nobody has to guess and there
is no separate `fix` recipe. `--fix-only` exits 0 on what it cannot fix, so the formatter always
runs; the second `ruff check` then fails on what is left. GitHub Actions sets `CI=true` itself; run
`CI=true just check` for the read-only version anywhere else. Large repos can split it into a
staged-only `check` and a whole-repo, verify-only `check-ci`
([justfile reference](references/justfile-reference.md#one-gate-two-scopes)).

## Lefthook Config

Lefthook replaces pre-commit here for the same reason go-dev uses it: one binary, hooks in
parallel, and - the reason that matters most in Python - the hook runs **your** ruff from
`uv.lock` instead of a second copy pinned separately in a hook config. It installs from PyPI as
a platform wheel, so `uv add --dev lefthook` is the whole install; no Go toolchain.

```bash
uv run lefthook install     # writes .git/hooks/pre-commit and pre-push
```

```yaml
# lefthook.yml
assert_lefthook_installed: true

pre-commit:
  piped: true   # a failed job stops the rest; lint must fix before format runs
  jobs:
    - name: guards
      group:
        parallel: true
        jobs:
          - name: private-key
            run: "! grep -lE 'BEGIN [A-Z ]*PRIVATE KEY' -- {staged_files}"
          - name: merge-conflict
            run: "! grep -lE '^(<<<<<<<|>>>>>>>) ' -- {staged_files}"
          - name: large-files
            exclude: ["uv.lock"]
            run: "! find {staged_files} -type f -size +1000k | grep ."
    - name: ruff-check
      glob: "*.{py,pyi,ipynb}"
      run: uv run ruff check --force-exclude --fix {staged_files}
      stage_fixed: true
    - name: ruff-format
      glob: "*.{py,pyi,ipynb}"
      run: uv run ruff format --force-exclude {staged_files}
      stage_fixed: true
    - name: ty
      run: uv run ty check   # no glob - see the glob trap below

pre-push:
  jobs:
    - name: test
      run: uv run pytest
```

**`--force-exclude` is mandatory, not decoration.** Ruff ignores its own `exclude` config for
paths passed explicitly on the command line, and `{staged_files}` passes paths explicitly.
Without the flag a staged file under `[tool.ruff] exclude` gets linted anyway - verified: with
the flag `ruff check --force-exclude src/generated/gen.py` reports `All checks passed`, without
it the same call finds errors. pre-commit users never met this because `ruff-pre-commit` bakes
the flag into its hook entry; on lefthook it is yours to remember.

**`stage_fixed: true` is the ergonomic win over pre-commit.** pre-commit fails the commit when
a hook rewrites a file and makes you re-stage and re-run. lefthook re-runs `git add` on the
fixed files and the commit proceeds. Since 2.1.12 a failing `git add` fails the hook, so a fix
can never slip through unstaged.

**Ordering is why `piped: true` is set.** Ruff's own guidance is lint-with-fix before format,
because `--fix` emits code that then needs reformatting. Piped also means the guards run first
and a leaked key stops the commit before any tool burns time.

Notes worth knowing before editing this config:

- **A `glob` silently skips the whole job when nothing matches** - and that is a gate hole, not
  a convenience. A job with a `glob` but no `{staged_files}` in its `run` is still filtered by
  that glob, so `ty` with `glob: "*.{py,pyi}"` is skipped on a commit that changes only
  `pyproject.toml` - exactly where `[tool.ty]` and your dependency pins live. Verified: such a
  commit prints `ty · no matching staged files` and records with no type check at all.
  Any job that checks the *project* rather than the staged files must carry no glob. The ruff
  jobs above keep theirs because they act on `{staged_files}` and nothing else.
- **`**` matches one or more directories, not zero or more.** `glob: "src/**/*.py"` does *not*
  match `src/main.py`. `glob_matcher: doublestar` gives the usual behavior, but it applies to every
  glob in the file and makes `*.py` match the repo root only. If you switch, change the ruff globs
  to `**/*.{py,pyi,ipynb}`, or both jobs silently skip everything under `src/`.
- **Config location is load-bearing.** lefthook auto-discovers only the repo root or `.config/`
  (the latter since v1.11.12). Anywhere else and the commit goes through unchecked, with only a
  "No config files with names ..." line to tell you.
- **Never put a mutating job in `pre-push`.** A fixer that exits 0 there lets the push
  through: the unfixed commit reaches the remote and the fix stays uncommitted in your worktree. `--fix` belongs in `pre-commit`, where `stage_fixed`
  handles it; `pre-push` stays read-only, like the `pytest` job above. `just check` fixes files
  too, so in `pre-push` write it as `run: CI=true just check`.
- **The pre-commit hook does not call `just check`** on purpose: that would rewrite files that are
  not part of the commit. The ruff jobs above fix staged files only.
- **A pre-push job is not a guarantee.** lefthook looks at the checked-out branch, not the refs
  being pushed ([lefthook#1612](https://github.com/evilmartians/lefthook/issues/1612)), so the
  job is skipped when that branch has nothing to push, or when the push only deletes files. CI must run the tests too.
- **`file_types` is available** when a glob is too blunt - `text`, `binary`, `executable`,
  `symlink`, and MIME types. Do not swap the ruff glob for `text/x-python`: it is detected from
  content and can miss ordinary `.py` modules that have no shebang.
- **Deleted files drop out of `{staged_files}`** and the job is skipped with
  `no matching files`, so a deletion-only commit does not error.
- **Only partially staged files are hidden.** If a file has both staged and unstaged edits,
  lefthook hides the unstaged part and restores it after. Files that are wholly unstaged or
  untracked stay in place, so whole-project jobs (`ty`, `pytest`) still see them: a broken
  scratch file can block an unrelated commit, and an uncommitted fix can hide a broken one. CI on
  a clean checkout is the real gate.
- **lefthook is dormant until installed.** `assert_lefthook_installed: true` is written into the
  hook at install time: it fails when the binary goes missing later, but does nothing in a clone
  where `lefthook install` never ran. Make `lefthook install` part of onboarding.
- **In a larger repo, use the root's hooks.** Git runs one hook set per repository, so add the
  Python jobs to the existing root config instead of giving the subproject its own `lefthook.yml`.
- `lefthook validate` catches a malformed config in CI; `lefthook dump` prints the merged
  effective config. A gitignored `lefthook-local.yml` lets one developer add or skip jobs
  without imposing it on teammates. `lefthook run pre-commit --all-files` runs the hook on the
  whole repo.

**What you give up by leaving pre-commit.** The `pre-commit-hooks` library has no lefthook
equivalent. Three of its hooks were worth keeping and are hand-rolled in the `guards` group
above: `detect-private-key`, `check-merge-conflict` and `check-added-large-files`. Five are
**not** replicated - `check-yaml`, `check-toml`, `end-of-file-fixer`, `trailing-whitespace` and
`mixed-line-ending`. Ruff's formatter covers the last three for Python files only; Markdown, YAML
and TOML lose them. A `git diff --cached --check` job brings back the trailing-whitespace check. You also lose `pre-commit autoupdate` and hosted
`pre-commit.ci` - in exchange, `uv lock --upgrade` is now the one place tool versions move.

## Project Structure

Always use src layout:

```
my-project/
  src/
    my_project/
      __init__.py
      cli.py
      models.py
  tests/
    conftest.py
    test_models.py
  pyproject.toml
  Justfile
  uv.lock
  .python-version
  lefthook.yml
  .gitignore
```

## Daily Workflow

```bash
just check          # Fix lint + format, then type check
CI=true just check  # Same gate, but changes no files
just test           # Run tests
just test -x        # Stop on first failure
uv add httpx        # Add a dependency
uv add --dev hypothesis  # Add dev dependency
uv sync             # main deps + dev (dev is in default-groups)
uv sync --all-groups  # everything in [dependency-groups]
uv run my-project   # Run the [project.scripts] entry point
```

## CI (GitHub Actions)

CI runs the same two recipes, `just check` and `just test`. Drop this in `.github/workflows/ci.yml`:

```yaml
name: CI
on: [push, pull_request]

jobs:
  check:
    runs-on: ubuntu-latest
    env:   # inline PR annotations
      RUFF_OUTPUT_FORMAT: github
      TY_OUTPUT_FORMAT: github
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v10.4.2   # pin the full version - see below
      - uses: extractions/setup-just@v4
      - run: uv sync --locked --all-groups   # --locked: fail on a stale uv.lock
      - run: just check   # CI=true is set by GitHub, so this only verifies
      - run: just test
      - run: uv run lefthook validate
```

`astral-sh/setup-uv` installs uv and caches its package cache; `uv sync` then fetches the Python in `.python-version`. No separate `setup-python` step needed.

Two things about the setup-uv pin:

- **Pin the full version, not `@v10`.** From v8 setup-uv stopped publishing floating tags of
  both kinds - *"To increase security even more we will stop publishing minor tags. You won't be
  able to use `@v8` or `@v8.0` any longer."* Confirmed: the `v6` and `v7` refs resolve,
  `v8`/`v9`/`v10` 404. Only exact patch versions exist, so pin one or a commit SHA.
- **Do not set `enable-cache: true`.** The default is `auto`, which since v10 deliberately
  *disables* the cache on `pull_request_target`, `workflow_run`, `release` and tag pushes to block
  cache poisoning. Forcing it on turns that protection off.

## Existing Project Migration

```bash
# 1. Install uv if not present
brew install uv

# 2. Convert requirements.txt to pyproject.toml deps
uv init --bare                   # only if there is no pyproject.toml yet
uv add -r requirements.txt

# 3. Replace mypy with ty (`uv remove` fails on a package you don't have - leave it out)
uv remove --dev mypy
uv add --dev ty

# 4. Replace black/flake8/isort with ruff
uv remove --dev black flake8 isort
uv add --dev ruff

# 5. Replace pre-commit with lefthook
uv run pre-commit uninstall      # while it can still read its own config
uv remove --dev pre-commit
rm .pre-commit-config.yaml
uv add --dev lefthook pytest pytest-asyncio pytest-cov   # the template's pytest config needs these
printf '.coverage\nhtmlcov/\n' >> .gitignore

# 6. Copy the pyproject.toml template from [build-system] down. If your package is not at
#    src/<project name>/, add:
#      [tool.uv.build-backend]
#      module-name = "your_package"
#      module-root = ""   # only without a src/ directory; then also change "src" in
#                         # [tool.ty.src] and in the test-cov recipe
#    Keep your current [build-system] if it uses build scripts, plugins or a dynamic version, and
#    leave it out if there is no package at all, only scripts. In that case also drop
#    [tool.ty.src], so ty checks every file, add pythonpath = ["."] to the pytest table, and
#    name your modules instead of "src" in the test-cov recipe
# 7. Create Justfile and lefthook.yml from templates above, then install the hooks
#    (with no lefthook.yml yet, the install only writes an example config)
just install

# 8. Run the gate - the first run reformats the code. Fix what it still reports, or baseline it now
#    (not before formatting, which moves lines) and run it again:
#      uv run ruff check --add-ignore
#      uv run ty check --add-ignore   # ty does not honor mypy's `type: ignore[code]`
just check
just test
```

`lefthook install` does not clobber an existing hook - it renames it to
`.git/hooks/pre-commit.old` and tells you so. Running `pre-commit uninstall` first just saves
you deleting that leftover: if a `.old` file is already there, `lefthook install` fails until you
delete it or pass `--force`. It also refuses while `core.hooksPath` is set (a husky leftover):
clear it with `git config --local --unset core.hooksPath`. (`lefthook install --reset-hooks-path`
clears a global value as well.)

## Reference Docs

Detailed guides for each tool in `references/`:
- **uv-reference.md** - Project init, dependencies, lock/sync, Python versions, build/publish
- **ty-reference.md** - Configuration, rules, CLI flags, known limitations
- **ruff-reference.md** - Rule sets, formatter options, per-file ignores, CI integration
- **pytest-reference.md** - Plugins, fixtures, async testing, conftest patterns
- **justfile-reference.md** - Syntax, variables, parameters, shebang recipes, settings

## Resources

- [uv docs](https://docs.astral.sh/uv/) | [uv GitHub](https://github.com/astral-sh/uv)
- [ty docs](https://docs.astral.sh/ty/) | [ty GitHub](https://github.com/astral-sh/ty)
- [ruff docs](https://docs.astral.sh/ruff/) | [ruff GitHub](https://github.com/astral-sh/ruff)
- [pytest docs](https://docs.pytest.org/en/stable/)
- [just manual](https://just.systems/man/en/)
- [lefthook docs](https://lefthook.dev/) | [lefthook GitHub](https://github.com/evilmartians/lefthook)
