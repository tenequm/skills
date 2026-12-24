# ruff Reference

Extremely fast Python linter and formatter, written in Rust. Replaces flake8, black, isort, pyupgrade.

**Docs**: https://docs.astral.sh/ruff/ | **GitHub**: https://github.com/astral-sh/ruff | **Tracked line**: ruff 0.17.x

> **Heads up**: ruff **0.16** raised the default rule set from 59 to 413 rules, dropped 18 opinionated `E`/`F` rules from it, and made `ruff format` format Python blocks inside Markdown by default. A `select` list replaces the defaults, so widen with `extend-select` and narrow with `ignore`. **0.17** takes seven timezone rules (`DTZ001`, `DTZ005`, `DTZ006`, `DTZ007`, `DTZ011`, `DTZ012`, `DTZ901`) back out and adds `F406`, which leaves 407. The formatter, `I001` and `E501` now consistently ignore trailing pragma comments when measuring line length, so some lines and imports may reformat. Without `target-version` or `requires-python`, rules target Python 3.11. Formatter output depends on the ruff version as well as on `target-version`, so also pin ruff through `uv.lock` for reproducible output.

## Usage

```bash
# Lint
uv run ruff check .              # Check for errors
uv run ruff check --fix .        # Auto-fix
uv run ruff check --diff .       # Show what would change

# Format
uv run ruff format .             # Format code
uv run ruff format --check .     # Check without changing

# Combined (--fix-only exits 0 on what it cannot fix, so the formatter always runs)
uv run ruff check --fix-only && uv run ruff format && uv run ruff check

# Info
ruff rule E501                   # Explain a rule
ruff rule --all                  # Full docs of every rule (very long)
```

## pyproject.toml Configuration

### Core Settings

```toml
[tool.ruff]
required-version = ">=0.17.8"    # optional: any older ruff refuses to run
target-version = "py314"         # defaults to requires-python
line-length = 100
indent-width = 4

# Adds to the default excludes (.git, .venv, dist, node_modules, ...); a plain
# `exclude` REPLACES them. Files in .gitignore are skipped anyway.
extend-exclude = ["generated"]
```

### Lint Rules

```toml
[tool.ruff.lint]
# Ruff enables 407 rules by default. Writing a `select` list REPLACES that set, so
# `select = ["E","F","I","UP"]` (108 rules) is weaker than no config at all.
# Start from the defaults and narrow with `ignore`, or widen with `extend-select`.
# E501 (line too long) is off by default, so it needs no `ignore`.
ignore = [
    "UP007",  # allow Union[X, Y]
    "UP045",  # allow Optional[X] - more readable than X | None
]

# Allow auto-fix for all enabled rules
fixable = ["ALL"]
unfixable = []
```

### Extended Rule Sets (add when needed)

Use `extend-select`, not `select` - it adds to the default set instead of replacing it. `B`, `SIM`
and `RUF` are already mostly on by default (a mutable default argument raises `B006` with no
config at all). `S` and `PTH` have only two or three rules on, `T20` and `ERA` none.

```toml
[tool.ruff.lint]
extend-select = [
    "B",   # flake8-bugbear - common bugs and design problems
    "SIM", # flake8-simplify - simplification suggestions
    "RUF", # ruff-specific rules
    "S",   # flake8-bandit - security issues
    "PTH", # flake8-use-pathlib - prefer pathlib over os.path
    "T20", # flake8-print - no print()/pprint() in production code
    "ERA", # eradicate - commented-out code detection
]
```

### Per-File Ignores

```toml
[tool.ruff.lint.per-file-ignores]
"__init__.py" = ["F401"]          # Allow unused imports
"tests/*" = ["S101"]              # Allow assert statements
"scripts/*" = ["T20"]             # Allow print() in scripts
"conftest.py" = ["F401", "F811"]  # Allow unused imports and redefined names
```

### Import Sorting

```toml
[tool.ruff.lint.isort]
known-first-party = ["my_project"]
known-third-party = ["fastapi", "pydantic"]
force-single-line = false
lines-after-imports = 2
```

### Formatter Settings

```toml
[tool.ruff.format]
quote-style = "double"        # double (default) or single
indent-style = "space"        # space (default) or tab
line-ending = "lf"            # auto (default), lf, cr-lf, native
skip-magic-trailing-comma = false
docstring-code-format = true  # Format code in docstrings
```

## Rule Categories Reference

| Code | Name | What It Catches |
|------|------|-----------------|
| E | pycodestyle | Import placement, comparisons, line length (most whitespace rules are preview-only) |
| W | pycodestyle warnings | Whitespace warnings |
| F | Pyflakes | Undefined names, unused imports, redefined names |
| I | isort | Import order and grouping |
| UP | pyupgrade | Outdated Python syntax (`Optional[X]`, `List[X]`, `%` and `.format()` strings) |
| B | flake8-bugbear | Common bugs (mutable default args, loop variables captured in closures) |
| SIM | flake8-simplify | Code simplification (if/else to ternary, dict.get) |
| S | flake8-bandit | Security issues (hardcoded passwords, SQL injection) |
| RUF | Ruff-specific | Ruff's own rules (unused noqa, mutable class default) |
| T20 | flake8-print | print() and pprint() calls (remove for production) |
| PTH | flake8-use-pathlib | os.path vs pathlib suggestions |
| ERA | eradicate | Commented-out code |
| N | pep8-naming | Naming conventions |
| D | pydocstyle | Docstring conventions |
| ANN | flake8-annotations | Type annotation enforcement |
| C4 | flake8-comprehensions | Unnecessary list/dict/set comprehension patterns |
| PIE | flake8-pie | Miscellaneous lints |
| RET | flake8-return | Return statement issues |

## Git Hook Integration

```yaml
# lefthook.yml
pre-commit:
  piped: true
  jobs:
    - name: ruff-check
      glob: "*.{py,pyi,ipynb}"
      run: uv run ruff check --force-exclude --fix {staged_files}
      stage_fixed: true
    - name: ruff-format
      glob: "*.{py,pyi,ipynb}"
      run: uv run ruff format --force-exclude {staged_files}
      stage_fixed: true
```

`--force-exclude` is required whenever paths are passed explicitly, or `[tool.ruff] exclude`
is ignored for them. Lint before format: `--fix` output may need reformatting.

On pre-commit instead, the current hook ids are `ruff-check` and `ruff-format` - bare `ruff`
is a legacy alias - and `rev` must be kept in step with the ruff pin in `pyproject.toml`:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.8
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
```

## CI/CD

```yaml
# GitHub Actions
- name: Lint
  run: uv run ruff check --output-format github .

- name: Format check
  run: uv run ruff format --check --output-format github .
```

The `--output-format github` flag produces annotations that show inline in PRs. Setting
`RUFF_OUTPUT_FORMAT: github` in the job's `env` covers both commands.

## Editor Integration

Ruff has first-party VS Code extension and LSP. With uv projects, the extension discovers ruff from the project's virtual environment automatically.

## Suppression Comments

```python
import json  # noqa: F401
import math  # ruff: ignore[F401]


# ruff: ignore[B006]
def add(item, items=[]):  # covers the next statement, here the def header
    return [*items, item]


# ruff: disable[B006]
def push(item, items=[]):
    return [*items, item]


# ruff: enable[B006]
```

`# ruff: file-ignore[F401]` on its own line suppresses a rule for the whole file.

Use rule codes: names such as `unused-import` work in these comments only in preview mode.

Unused suppressions are reported as `RUF100`, which is on by default; `ruff check --fix` removes
them. On an existing codebase, `ruff check --add-ignore` suppresses every current violation so you
can fix them over time.

## Migration from Other Tools

### From black
Ruff format is compatible with black as long as the line length matches. Remove black and carry
that setting over (both default to 88):
```toml
[tool.ruff]
line-length = 100         # whatever [tool.black] had
```

### From flake8
Map flake8 rules to ruff equivalents. Most common: `E`, `W`, `F` codes are identical.

### From isort
Ruff `I` rules replace isort. Config maps:
- `known_first_party` -> `[tool.ruff.lint.isort] known-first-party`
- `known_third_party` -> `[tool.ruff.lint.isort] known-third-party`

## Troubleshooting

```bash
ruff clean                        # Clear cache
ruff check --show-settings        # Show resolved config
ruff check --show-files           # Show files to be checked
ruff check --statistics           # Show rule violation counts
```
