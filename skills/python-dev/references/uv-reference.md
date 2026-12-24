# uv Reference (0.14.x)

Complete guide to uv - the Python package manager, version manager, and project runner.

> **Heads up (0.12 -> 0.14)**: 0.13 made Python 3.15 the default download, so pass `--python` to `uv init`. 0.14 uses system certificates by default on macOS and Windows, removes `--native-tls` (use `--tls-ca-store system|bundled`), and refuses to lower the revision of a `uv.lock` written by a newer uv (`uv lock --refresh` forces it) - keep one uv version across the team and CI.
>
> **Earlier (0.11 -> 0.12)**: `uv init` packages by default (see below). The default pre-release mode is `if-necessary`; `if-necessary-or-explicit` is a deprecated alias that warns. `uv venv --clear` refuses to clear a directory that is not a virtualenv (use `--force`). `uv lock --upgrade-group <name>` errors if the group does not exist.
>
> **Security**: run uv 0.13.10 or newer. Before 0.13.4 its bundled CA list trusted a root whose intermediate CAs were compromised (GHSA-hq85-5cpj-mr62, high); 0.12.18 fixed a wheel path traversal on Windows (GHSA-2cv4-cqwr-gwf7) and 0.13.10 a ZIP obfuscation issue (GHSA-vjvj-3m3f-fgmm).

**Docs**: https://docs.astral.sh/uv/ | **GitHub**: https://github.com/astral-sh/uv

## Installation

```bash
# macOS/Linux (Homebrew)
brew install uv

# Or via pip
pip install uv

# Verify (`uv version` is the project's version, not uv's)
uv --version
```

## Project Initialization

### `uv init` Templates

As of uv 0.12.0 `uv init` **packages by default**: it writes a `[build-system]` using
`uv_build`, uses src layout, and adds a `[project.scripts]` entry. `--package` is now redundant;
`--no-package` gets the old flat, build-systemless layout.

```bash
# Packaged application (src layout, uv_build, entry point) - the default since 0.12
uv init my-project

# Flat application, no build system (the pre-0.12 default)
uv init --no-package my-app

# Library (src layout, py.typed marker)
uv init --lib my-lib

# Minimal (only pyproject.toml)
uv init --bare my-project

# With specific build backend (overriding the uv_build default)
uv init --build-backend hatch my-project

# Pin the Python version (sets .python-version and requires-python)
uv init --python 3.14 my-project
```

### Key `uv init` Flags

| Flag | Effect |
|------|--------|
| `--app` | Application template |
| `--package` | Packaged app with build system and src layout (default since 0.12) |
| `--no-package` | Flat layout with no build system (the pre-0.12 default) |
| `--lib` | Library (implies --package, adds py.typed) |
| `--bare` | Only pyproject.toml, no other files |
| `--build-backend <name>` | uv, hatch, flit, pdm, poetry, setuptools, maturin, scikit |
| `--python <ver>` | Set requires-python |
| `--author-from git` | Pull author from git config (packaged projects already do) |
| `--vcs git` | Init git repo |
| `--pin-python` | Write .python-version with `--bare` (other forms do it by default) |

### Generated Structure (default)

Outside an existing repo, `uv init` also runs `git init` and writes a `.gitignore`.

```
my-project/
  .python-version
  README.md
  pyproject.toml
  src/
    my_project/
      __init__.py
```

## Dependency Management

### Adding Dependencies

```bash
# Project dependencies
uv add httpx
uv add "httpx>=0.20"
uv add "httpx==0.27.0"

# Dev dependencies (goes to [dependency-groups] dev)
uv add --dev pytest ruff ty

# Named dependency group
uv add --group lint ruff
uv add --group test coverage

# Optional dependencies (extras)
uv add --optional network httpx

# From requirements file
uv add -r requirements.txt

# From git
uv add git+https://github.com/encode/httpx
uv add git+https://github.com/encode/httpx --tag 0.27.0
uv add git+https://github.com/encode/httpx --branch master

# From local path (editable)
uv add --editable ../packages/foo/

# With platform markers
uv add "jax; sys_platform == 'linux'"

# Control version bound style
uv add httpx --bounds exact     # ==x.y.z
uv add httpx --bounds minor     # >=x.y.z, <x.y+1.0
uv add httpx --bounds major     # >=x.y.z, <x+1.0.0
uv add httpx --bounds lower     # >=x.y.z (default)
# On 0.x versions both shift one place: 0.29.0 gives <0.29.1 (minor) and <0.30.0 (major)
```

### Removing Dependencies

```bash
uv remove httpx
uv remove --dev pytest
uv remove --group lint ruff
```

### Lockfile

```bash
uv lock                           # Create/update uv.lock
uv lock --check                   # Check if up-to-date (no changes)
uv lock --upgrade                 # Upgrade all to latest allowed
uv lock --upgrade-package httpx   # Upgrade specific package
uv lock --upgrade-group lint      # Upgrade everything in a dependency-group (uv 0.11.4+)
```

### Syncing Environment

```bash
uv sync                       # Exact sync (default - removes extraneous)
uv sync --inexact             # Don't remove extraneous packages
uv sync --no-dev              # Exclude dev group
uv sync --all-groups          # Include all groups
uv sync --group docs          # Include specific group
uv sync --all-extras          # Include all extras
uv sync --locked              # Error if lockfile outdated
uv sync --frozen              # Don't check lockfile
uv sync --no-install-project  # Skip installing the project itself
```

#### What `uv sync` installs

uv ships with `dev` in `default-groups`, so a bare `uv sync` already pulls dev deps. Other named groups only install when requested.

| Command | Installs |
|---|---|
| `uv sync` | main deps + `dev` |
| `uv sync --no-dev` | main deps only |
| `uv sync --group lint` | main deps + `dev` + `lint` |
| `uv sync --all-groups` | everything in `[dependency-groups]` |

To change the default set, declare it explicitly:

```toml
[tool.uv]
default-groups = ["dev", "test"]   # uv sync now includes both
```

### Exporting

```bash
uv export --format requirements.txt -o requirements.txt
uv export --format pylock.toml                    # PEP 751
uv export --format cyclonedx1.5                   # SBOM (experimental, warns)
```

## Running Code

### `uv run`

```bash
# Run Python files
uv run main.py
uv run python -c "import example"

# Run entry points
uv run my-cli-command

# Run with extra temporary dependencies
uv run --with httpx python -c "import httpx"

# Run with specific Python version (must satisfy requires-python; recreates .venv)
uv run --python 3.15 main.py

# Run without syncing
uv run --no-sync pytest

# Stdin
echo 'print("hello")' | uv run -
```

### Inline Script Metadata (PEP 723)

```python
# /// script
# requires-python = ">=3.12"
# dependencies = [
#   "requests<3",
#   "rich",
# ]
# ///

import requests
from rich.pretty import pprint
resp = requests.get("https://peps.python.org/api/peps.json")
pprint(resp.json())
```

Run with: `uv run script.py` - dependencies install automatically.

### `uvx` (Tool Runner)

```bash
uvx ruff check .              # Run tool without installing
uvx ruff@0.6.0 --version      # Specific version
uvx --with mkdocs-material mkdocs build

# Install persistently
uv tool install ruff
uv tool upgrade ruff
uv tool list
uv tool uninstall ruff
```

## Python Version Management

```bash
# Install
uv python install 3.14
uv python install 3.14 3.15    # Multiple
uv python install pypy          # Alternative implementation

# Pin (creates .python-version)
uv python pin 3.14              # errors if outside requires-python
uv python pin --global 3.14     # Global default

# List
uv python list
uv python list --only-installed

# Upgrade patch versions
uv python upgrade 3.14          # 3.14.x -> latest 3.14.y
uv python upgrade               # All installed

# Find
uv python find '>=3.12'

# Remove
uv python uninstall 3.12
```

## pyproject.toml Configuration

### `[tool.uv]` Settings

```toml
[tool.uv]
managed = true                    # uv manages this project
required-version = ">=0.14.0"     # Enforce minimum uv version; setup-uv reads it too
default-groups = ["dev"]          # Groups to sync by default

# Resolution
resolution = "highest"            # highest, lowest, lowest-direct
prerelease = "if-necessary"       # default; also disallow, allow, explicit
exclude-newer = "7 days"          # Cooldown: skip releases younger than this

# Performance
compile-bytecode = false
link-mode = "clone"               # default on macOS and Linux; hardlink on Windows
```

`exclude-newer` is a supply-chain safeguard, but it also hides brand-new releases: a floor such as
`ruff>=0.17.8` fails to resolve until that release is older than the cooldown.

### `[tool.uv.sources]` - Custom Dependency Sources

```toml
[tool.uv.sources]
# From specific index
torch = { index = "pytorch" }

# From git
httpx = { git = "https://github.com/encode/httpx", tag = "0.27.0" }

# Local editable
my-lib = { path = "../my-lib", editable = true }

# Workspace member
my-pkg = { workspace = true }
```

### `[[tool.uv.index]]` - Package Indexes

```toml
[[tool.uv.index]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cpu"
explicit = true    # Only used when referenced in sources

[[tool.uv.index]]
name = "private"
url = "https://private.example.com/simple/"
default = true     # Replaces PyPI
```

### `[dependency-groups]` (PEP 735)

```toml
[dependency-groups]
dev = [
    "ruff>=0.17.8",
    "ty>=1.5.0",
    "pytest>=9.2.0",
    {include-group = "lint"},
]
lint = ["ruff"]
test = ["pytest", "coverage"]
docs = ["sphinx", "furo"]
```

`[dependency-groups]` is PEP 735 and supported by uv (and pip 25.1+). For libraries published to PyPI that need broader tooling support, `[project.optional-dependencies]` (extras) remains the portable choice.

## CLI Entry Points (`[project.scripts]`)

Declare console scripts in `pyproject.toml`:

```toml
[project.scripts]
my-project = "my_project:main"
my-project-admin = "my_project.cli:admin"
```

Format is `<script-name> = "<module>:<callable>"`. Two requirements:

1. **A build system.** Editable installs (which `uv sync` performs for the current project) need `[build-system]`. Without it, `uv sync` succeeds but warns and skips the scripts, and `uv run my-project` then fails with "Failed to spawn".

   ```toml
   [build-system]
   requires = ["uv_build>=0.14.0,<0.15.0"]
   build-backend = "uv_build"
   ```

2. **A matching callable.** `my_project:main` resolves to the `main` attribute of `src/my_project/__init__.py`. `my_project.cli:admin` resolves to `admin` in `src/my_project/cli.py`.

   ```python
   # src/my_project/__init__.py
   def main() -> None:
       print("hello from my-project")
   ```

After `uv sync`, run with `uv run my-project`. uv installs the project editable, so edits under `src/` take effect on the next invocation - no reinstall.

## The `uv_build` Backend

The default from `uv init`. It builds pure Python only and expects one package at
`src/<name>/__init__.py`, where `<name>` is the project name lowercased with `-` and `.` turned
into `_` (`Foo-Bar` -> `src/foo_bar/`). Anything else fails with
`Expected a Python module at: src/...`, so tell it where the package is:

```toml
[tool.uv.build-backend]
module-name = "legacy"    # package directory differs from the project name
module-root = ""          # no src/ directory: legacy/__init__.py at the repo root
```

- **Only that one package is built.** A second directory under `src/` is left out without a
  warning. `module-name = ["foo", "bar"]` includes both, though uv recommends a workspace instead.
- **Namespace packages:** `module-name = "foo.bar"` for `src/foo/bar/__init__.py`, with no
  `__init__.py` in `foo/`.
- **The version bound moves with each uv minor release.** uv builds with its bundled copy only when
  that copy satisfies the bound; otherwise it downloads a matching `uv_build`. Raise the bound when
  you move to a new uv minor.
- **License file:** it ships only when listed: `license-files = ["LICENSE"]` under `[project]`. The
  build fails if the file does not exist.

Pick another backend when you need one: uv's docs point to hatchling for build scripts or a more
flexible layout, and extension modules need maturin or scikit-build-core. `uv_build` also rejects
`dynamic = ["version"]`, so a version taken from git tags needs a plugin backend such as hatchling
with hatch-vcs. Create such a project with `uv init --build-backend hatch`.

## Workspaces (Monorepos)

Root `pyproject.toml`:

```toml
[tool.uv.workspace]
members = ["packages/*"]
exclude = ["packages/experimental"]
```

```bash
uv workspace list       # List all members
uv workspace dir        # Show workspace root
uv run --package foo    # Run in specific member's context
```

Key: single `uv.lock` for entire workspace, single `requires-python` intersection.

## Build and Publish

```bash
# Build
uv build                     # sdist + wheel into dist/
uv build --wheel             # Wheel only
uv build --no-sources        # Ignore tool.uv.sources (before publishing)

# Version management
uv version                   # Read current
uv version 1.0.0             # Set exact
uv version --bump patch      # 1.2.3 -> 1.2.4
uv version --bump minor      # 1.2.3 -> 1.3.0
uv version --bump major      # 1.2.3 -> 2.0.0

# Publish
uv publish                   # To PyPI (GitHub Actions trusted publishing needs no token)
uv publish --token <TOKEN>
uv publish --index testpypi  # needs [[tool.uv.index]] with that name and a publish-url

# Prevent accidental PyPI publish
# Add to classifiers: "Private :: Do Not Upload"
```

## CI/CD (GitHub Actions)

```yaml
name: CI
on: [push, pull_request]

jobs:
  check:
    runs-on: ubuntu-latest
    env:
      RUFF_OUTPUT_FORMAT: github
      TY_OUTPUT_FORMAT: github
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v10.4.2   # full version: floating majors stop at v7
      - uses: extractions/setup-just@v4
      - run: uv sync --locked --all-groups
      - run: just check
      - run: just test
      - run: uv run lefthook validate
```

## Troubleshooting

```bash
uv cache clean               # Clear package cache
uv lock --upgrade             # Regenerate lockfile
rm -rf .venv && uv sync      # Reset environment
uv python list --only-installed  # Check Python installations
```
