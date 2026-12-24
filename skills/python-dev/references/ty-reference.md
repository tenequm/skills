# ty Reference (1.x)

Astral's Python type checker - extremely fast, written in Rust.

**GitHub**: https://github.com/astral-sh/ty | **Status**: stable since 1.0.0 (2026-12-01); current line 1.5.x

> **Heads up**: patch releases only fix bugs, but minor releases may report new type errors, and they come often (1.0.0 to 1.5.0 took 16 days). Let `uv.lock` hold the version and review a ty bump as its own change. Coming from 0.0.x: `error-on-warning` has been on by default since 0.0.52, and several rules were renamed. An old rule name in config still works but raises a `renamed-rule` warning, which fails the build, and `--fix` does not rewrite the config. Common ones: `empty-body` -> `invalid-implicit-return-in-function-with-stub-body`, `unresolved-import` -> `import-not-found`, `unresolved-attribute` -> `missing-attribute`, `invalid-return-type` -> `invalid-explicit-return`. `ty explain rule <name>` shows any rule's default level.

## Installation

```bash
# As dev dependency (recommended)
uv add --dev ty
uv run ty check

# Quick run without installing
uvx ty check

# Global install
uv tool install ty@1.5.0

# Homebrew
brew install ty
```

## Basic Usage

```bash
ty check                    # Check current project
ty check src/ tests/        # Check specific paths
ty check --watch            # Watch mode (recheck on changes)
ty server                   # Start language server (LSP)
ty version                  # Print version
```

## Configuration in pyproject.toml

All config goes in `[tool.ty.*]` sections. Alternatively, use a standalone `ty.toml` file (omits `[tool.ty]` prefix).

### Environment Settings

```toml
[tool.ty.environment]
# Python version (default: requires-python minimum, else the environment's version, else 3.15)
python-version = "3.14"

# Target platform: win32, darwin, linux, android, ios, all
python-platform = "linux"

# Path to Python environment (auto-discovered via VIRTUAL_ENV from uv run)
python = ".venv"

# Additional module resolution paths
extra-paths = ["./shared/stubs"]

# First-party module roots (priority order)
root = ["./src", "./lib"]

# Custom typeshed
typeshed = "/path/to/typeshed"
```

### Source Selection

```toml
[tool.ty.src]
# Files/dirs to include
include = ["src", "tests"]

# Files/dirs to exclude (gitignore patterns)
exclude = [
    "generated",
    "*.proto",
    "tests/fixtures/**",
    "!tests/fixtures/important.py",  # negate to re-include
]

# Respect .gitignore (default: true)
respect-ignore-files = true
```

### Rule Configuration

```toml
[tool.ty.rules]
# These are off by default; turn them on one at a time
possibly-unresolved-reference = "warn"
possibly-missing-attribute = "error"
possibly-missing-import = "error"

# ty's suggested stricter set
missing-type-argument = "error"
unsound-return = "error"
dynamic-function-decorator-return = "error"

# `all = "error"` sets every rule, but ty's docs advise against it
```

### Analysis Settings

```toml
[tool.ty.analysis]
# Suppress import-not-found for specific modules
allowed-unresolved-imports = ["test.**", "!test.foo"]

# Replace a module's types with `Any` - the targeted fix for one dependency that
# produces false positives. You lose all checking of that module's API.
# Import diagnostics are unconditionally suppressed for matching modules.
replace-imports-with-any = ["noisy_lib.**"]

# Whether to respect `type: ignore` comments (default: true)
# Set false to only use `ty: ignore` comments
respect-type-ignore-comments = true
```

### Output Settings

```toml
[tool.ty.terminal]
# Output format: full, concise, github, gitlab, junit, sarif
output-format = "full"

# Exit code 1 on warnings. NOTE: the default is `true` since 0.0.52 -
# set this to false only if you deliberately want warnings to pass.
error-on-warning = false
```

### Per-File Overrides

```toml
[[tool.ty.overrides]]
include = ["tests/**", "**/test_*.py"]

[tool.ty.overrides.rules]
possibly-unresolved-reference = "ignore"
invalid-implicit-return-in-function-with-stub-body = "ignore"

[[tool.ty.overrides]]
include = ["generated/**"]

[tool.ty.overrides.rules]
all = "ignore"
```

## CLI Flags

```bash
ty check [OPTIONS] [PATH]...

# Rule severity (repeatable, use 'all' for all rules)
--error <rule>              # Treat as error
--warn <rule>               # Treat as warning
--ignore <rule>             # Disable rule

# Environment
--python-version <ver>      # 3.7-3.15 accepted; 3.10 is the real support floor
--python-platform <plat>    # win32, darwin, linux, all
--python <path>             # Path to environment/interpreter
--extra-search-path <path>  # Additional module path
--typeshed <path>           # Custom typeshed

# Source
--exclude <pattern>         # Gitignore-style exclude
--force-exclude             # Enforce on direct paths too

# Config
-c <key=value>              # TOML override (e.g. 'environment.python-version="3.12"')
--config-file <path>        # Path to ty.toml
--project <dir>             # Project directory

# Output
--output-format <fmt>       # full, concise, github, gitlab, junit, sarif
--error-on-warning          # Exit 1 on warnings (already the default)
--exit-zero-on-warning      # Fail on errors only
--exit-zero                 # Always exit 0
-q / -v                     # Quiet / verbose

# Special
--watch, -W                 # Watch mode
--fix                       # Apply auto-fixes for diagnostics that support them (ty 0.0.31+)
--add-ignore                # Auto-add ty: ignore comments for all diagnostics
```

## Suppression Comments

```python
# Suppress specific rule
x: int = "hello"  # ty: ignore[invalid-assignment]

# Suppress all ty diagnostics on a line
x: int = "hello"  # ty: ignore

# Bare form is respected by default
x: int = "hello"  # type: ignore

# A mypy code alone does NOT silence ty; add a `ty:` code beside it
x: int = "hello"  # type: ignore[assignment, ty:invalid-assignment]
```

Moving from mypy, `ty check --add-ignore` writes a `ty: ignore[...]` for everything still reported.
ty's docs have a [mypy and pyright rule map](https://docs.astral.sh/ty/coming-from-mypy-or-pyright/).

To disable `type: ignore` support:
```toml
[tool.ty.analysis]
respect-type-ignore-comments = false
```

## Integration with uv

Run ty through uv, so you get the version in `uv.lock` and a synced environment:

```bash
uv run ty check
```

ty finds installed packages through `VIRTUAL_ENV`, which `uv run` sets, or a `.venv` in the project root.

### Update ty

```bash
uv lock --upgrade-package ty
```

## Key Type System Features

### Intersection Types

After isinstance checks, ty narrows to intersection types:

```python
class Serializable: ...
class Versioned: ...

def process(obj: Serializable):
    if isinstance(obj, Versioned):
        # ty: type is Serializable & Versioned
        reveal_type(obj)
```

### Gradual Types

For unannotated attributes, ty adds `Unknown` to the inferred type to avoid false positives:

```python
class Message:
    data = None          # ty infers: None | Unknown

Message().data = "hi"    # no error - Unknown allows this
```

### Redeclarations

ty allows reusing a symbol with a different type:

```python
from pathlib import Path

def split_paths(paths: str) -> list[Path]:
    paths: list[str] = paths.split(":")  # ty allows this
    return [Path(p) for p in paths]
```

## Known Limitations

1. **Minor releases can add errors** - see the heads-up above.
2. **Unannotated functions return `Unknown`** by default. `[tool.ty.analysis] return-type-inference = "always"` infers the return type instead.
3. **Third-party libraries** - Pydantic v2, attrs and Django have built-in support. Django needs `django-stubs>=6.1.3` installed; without it, model fields keep their field types. SQLAlchemy has no built-in support: 2.x `Mapped[...]` models check through SQLAlchemy's own annotations, while legacy `Column(...)` attributes give false positives.
4. **No plugin system** - unlike mypy, no plugin API for custom type inference.
5. **Some rules off by default** - `possibly-unresolved-reference`, `possibly-missing-attribute`, `possibly-missing-import`, `division-by-zero`.

## Recommended Setup

```toml
# Minimal, practical config
[tool.ty.environment]
python-version = "3.14"

[tool.ty.src]
include = ["src", "tests"]   # with only "src", type errors in tests pass

# Keep default rules - they catch real issues without noise
```

For the Justfile:

```just
# Fix locally, verify only in CI
fix := if env("CI", "") == "" { "--fix-only" } else { "--no-fix --no-fix-only" }
fmt := if env("CI", "") == "" { "" } else { "--check" }
export UV_LOCKED := if env("CI", "") == "" { "false" } else { "true" }   # else `uv run` rewrites a stale uv.lock

check:
    uv run ruff check {{ fix }}
    uv run ruff format {{ fmt }}
    uv run ruff check --no-fix-only
    uv run ty check
```
