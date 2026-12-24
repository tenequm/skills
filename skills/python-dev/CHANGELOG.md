# Changelog

All notable changes to this skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/),
and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.0] - 2026-12-24

### Added

- `uv_build` section in the uv reference: how it finds the package, other names and layouts,
  license files, the version bound, and when to use another backend.
- `check-ci` in the just reference, for repos that split the gate into a staged-only and a
  whole-repo recipe.
- A private `default` recipe, so a bare `just` lists the recipes instead of running `check`.

### Changed

- **Breaking:** `just check` now fixes lint and formatting locally, then type-checks. Under
  `CI=true` it changes no files and fails on any problem. It still fails on what it cannot fix.
- The Justfile sets `UV_LOCKED` under `CI=true`, so a stale `uv.lock` fails the gate instead of being
  rewritten.
- **Breaking:** the template builds with uv's default `uv_build` instead of hatchling, with the
  version bound uv 0.14 generates.
- CI runs `just check` and `just test` instead of repeating the tool commands. Annotations come
  from `RUFF_OUTPUT_FORMAT` and `TY_OUTPUT_FORMAT`.
- Migration covers packages that are not at `src/<project name>/`, projects with no package, and when
  to keep the current build backend. The ruff and ty baselines moved after the first format: made
  earlier, their comments could end up unused or on the wrong line and fail the gate.

### Removed

- **Breaking:** the `fix` recipe. `just check` does its job.

## [0.4.0] - 2026-12-24

### Added

- Quick Start creates a first test. Without one pytest exits 5 and the `pre-push` hook blocks
  every push.
- `[tool.uv] required-version`, `pytest-cov` (the `test-cov` recipe never worked without it), a
  registered `slow` marker and `asyncio_default_fixture_loop_scope = "function"` in the template.
- lefthook: a pre-push job can be skipped (lefthook#1612), one hook config per repository, and
  `lefthook run pre-commit --all-files`.
- Migration: `ty check --add-ignore` and `ruff check --add-ignore` as baselines; `core.hooksPath`
  and leftover `.old` files; `uv init --bare` for projects with no `pyproject.toml`.
- References: ruff's own suppression comments and `required-version`; ty's stricter rule set,
  `sarif` output, `--exit-zero-on-warning` and `return-type-inference`; uv `exclude-newer`;
  pytest `--import-mode=importlib`, `caplog` and `subtests`.

### Changed

- ty is stable since 1.0, so the beta caveats are gone. Pydantic, attrs and Django have built-in
  support; `replace-imports-with-any` is no longer suggested for SQLAlchemy as a whole.
- The template targets Python 3.14; 3.13 now gets security fixes only.
- Type checking covers `tests/` as well as `src/`.
- `license = "MIT"` replaces the deprecated table form (PEP 639).
- Ruff's default rule set is 407 rules in 0.17, down from 413.
- CI uses `astral-sh/setup-uv@v10.4.2`, `uv sync --locked`, and GitHub annotations for ty and
  `ruff format`.
- Dev-dependency floors raised to the tracked versions. lefthook below 2.2.2 can lose unstaged
  edits when linked worktrees commit at the same time.

### Removed

- `uv python pin` from Quick Start: it fails when `uv init` picked a newer Python. `uv init
  --python` sets both values.
- `[tool.ruff.lint] exclude` from the template; it never matched files inside those directories.
- The `E501` ignore: the rule is off by default.

### Fixed

- Ruff: `Optional[X]` is covered by `UP045`, not `UP007`, so the template's ignore did not do what
  its comment said. Wrong default-target claim for 0.14, invalid `line-ending = "cr"`, an
  `exclude` that replaced the defaults, and inaccurate rule descriptions.
- Justfile: `test` passes quoted arguments through, and `fix` formats even when a violation
  cannot be fixed.
- lefthook: only partially staged files are hidden from hooks; `glob_matcher: doublestar` disables
  the template's ruff jobs unless their globs change; a fixer in `pre-push` lets the push through;
  `text/x-python` can miss ordinary modules; five pre-commit hooks are not replicated, not four;
  `assert_lefthook_installed` does nothing in a clone where `lefthook install` never ran.
- setup-uv: the `auto` cache is also off on tag pushes, and the action does not install Python;
  `uv sync` does.
- Migration: hooks are installed after `lefthook.yml` exists, the build system is copied too, and
  the packages behind the pytest config are added, and the code is formatted before the first
  `just check`.
- Quick Start and the migration steps add `.coverage` to `.gitignore`, and `just clean` removes it.
- `python -m my_project` failed on the generated project; the workflow uses `uv run my-project`.
- ty: `empty-body` was renamed and now fails the build, a mypy-coded `type: ignore[code]` does not
  silence ty, and the `Unknown` example was wrong for module variables.
- pytest: with pytest-asyncio installed, the reference config crashed 9.2 at startup; `--watch`
  does not exist; coverage's `exclude_lines` dropped the default exclusions; every async test runs
  once per loop factory.
- uv: `--python-pin`, `uv version`, `--bounds` on 0.x versions, the Linux link mode, the removed
  `--native-tls`, and what happens to scripts without a build system.
- just: two example blocks did not parse, and backticks do not run at parse time.

### Security

- uv: recommends 0.13.10 or newer (GHSA-hq85-5cpj-mr62, GHSA-2cv4-cqwr-gwf7, GHSA-vjvj-3m3f-fgmm).
- pytest: CVE-2025-71176 affects everything before 9.0.3, not only 9.0.0 to 9.0.2.
- The `private-key` and `merge-conflict` guards passed on file names starting with `-`.
- The `commit` recipe in the just reference executed `$(...)` found in the message.

Verified against: uv@0.14.0, ty@1.5.0, ruff@0.17.8, pytest@9.2.0, pytest-asyncio@1.5.0, lefthook@2.3.3

## [0.3.1] - 2026-11-05

### Removed

- Per-skill `LICENSE.txt`: ClawHub licenses every published skill MIT-0.

## [0.3.0] - 2026-09-09

### Changed

- **Breaking:** git hooks move from **pre-commit to lefthook**, matching `go-dev`. `lefthook`
  installs from PyPI as a platform wheel (`uv add --dev lefthook`), so the hook runs the
  project's own ruff from `uv.lock` instead of a second copy pinned separately by
  `.pre-commit-config.yaml` `rev:`. Existing projects: see the migration steps in SKILL.md.
- **Breaking:** the `[tool.ruff.lint]` template no longer sets `select`. Ruff 0.16 raised the
  default rule set from 59 to 413 rules, so `select = ["E","F","I","UP"]` now produces a
  *weaker* linter than no config at all. Narrow with `ignore`, widen with `extend-select`.
  `E741` left the ignore list with the `E` group it belonged to.
- `[tool.pytest.ini_options]` uses `strict = true` instead of passing `--strict-markers` /
  `--strict-config` through `addopts`. Verified on both 9.0.3 and 9.1.1.
- CI pins `astral-sh/setup-uv@v10.0.1` and `actions/checkout@v7`, and no longer sets
  `enable-cache: true`.
- `uv init` is documented as packaging by default with the `uv_build` backend (uv 0.12);
  the hatchling block is now labelled as a deliberate override.
- ty's beta caveat no longer blames Pydantic, and points at
  `[tool.ty.analysis] replace-imports-with-any` before recommending a wholesale pyright swap.
- Dev-dependency floors raised to the versions the guidance actually requires: `ruff>=0.16.6`,
  `ty>=0.0.79`, `pytest>=9.1.1`, `pytest-asyncio>=1.4.0`.
- `references/pytest-reference.md` replaces the deprecated `event_loop_policy` uvloop recipe
  with the `pytest_asyncio_loop_factories` hook.
- The non-mutating `check` contract is now consistent: three reference recipes still ran
  `ruff check --fix && ruff format`.

### Added

- `lefthook.yml` template with a parallel `guards` group (`private-key`, `merge-conflict`,
  `large-files`),
  ruff check/format with `stage_fixed`, and `ty` on `pre-commit`; `pytest` on `pre-push`.
- `--force-exclude` on both ruff hook jobs, with the reason: ruff ignores `[tool.ruff] exclude`
  for paths passed explicitly, which is exactly what `{staged_files}` does.
- `[tool.ruff.format] exclude = ["*.md"]`, because ruff 0.16 formats Markdown code fences by
  default and would otherwise fail `just check` on READMEs.
- `uv run lefthook validate` in CI; `uv run lefthook install` in the Justfile `install` recipe
  and the setup and migration steps.
- lefthook added to The Stack table; docs linked in Resources.

### Fixed

- The `ty` hook job carried `glob: "*.{py,pyi}"`, and lefthook applies a glob even to a job
  whose `run` never uses `{staged_files}`. A commit touching only `pyproject.toml` - where
  `[tool.ty]` and the dependency pins live - was recorded with **no type checking at all**.
  The glob is gone.
- `references/ruff-reference.md` prescribed the same `select` list SKILL.md now warns against,
  and its "Extended Rule Sets" block used `select` where it must use `extend-select`.
- `references/ty-reference.md` implied `error-on-warning` defaults to `false`; it has defaulted
  to `true` since 0.0.52. It also recommended `uv tool install ty@latest` while telling readers
  to pin.
- `references/uv-reference.md` CI block drifted from SKILL.md (bare `ruff check`, no
  `lefthook validate`, `actions/checkout@v4`).

Verified against: uv@0.12.11, ty@0.0.79, ruff@0.16.6, pytest@9.1.1, pytest-asyncio@1.4.0, lefthook@2.1.12

## [0.2.5] - 2026-08-21

### Changed

- Declared ClawHub browse categories (`development`) and topics in `metadata`, so the release pipeline publishes them instead of leaving the skill in the `other` category.

### Removed

- `skill-card.md`. The ClawHub CLI strips a root `skill-card.md` from every publish and the registry generates its own card, so the authored file never reached ClawHub.

## [0.2.4] - 2026-08-07

### Changed

- Trimmed the frontmatter description to what-plus-when; dropped the trailing 10-item trigger-keyword list.

### Fixed

- The Justfile `check` recipe ran `ruff check --fix && ruff format`, mutating files and duplicating `fix`. It is now non-mutating (`ruff check`, `ruff format --check`) and mirrors the CI block.
- CI example used `actions/checkout@v4`; bumped to `@v6`.

## [0.2.3] - 2026-07-22

### Added

- skill-card.md release record following NVIDIA's skill-card format
- metadata.openclaw block (emoji, homepage) for ClawHub display

## [0.2.2] - 2026-07-10

### Changed
- CHANGELOG preamble pinned to Keep a Changelog 2.0.0 (format unchanged; KaC 2.0.0 keeps existing changelogs valid).

## [0.2.0] - 2026-04-28

### Added
- `metadata.upstream` field tracking uv, ty, ruff, ruff-pre-commit, pytest, pytest-asyncio, pre-commit, pre-commit-hooks at concrete pinned versions.
- CHANGELOG.md (this file) seeded as the canonical "last verified" signal.
- "Note on ty" beta caveat in SKILL.md so users know to swap in pyright for type-heavy stacks.
- "CI (GitHub Actions)" section in SKILL.md mirroring `just check` + `just test`, using `astral-sh/setup-uv@v6` with caching.
- SKILL.md `[project.scripts]` template now annotated with the call path; Daily Workflow gains two `uv sync` lines clarifying default vs `--all-groups`.
- references/uv-reference.md: new "CLI Entry Points (`[project.scripts]`)" section covering build-system requirement, `module:callable` semantics, and editable-install behavior.
- references/uv-reference.md: "What `uv sync` installs" sub-table under Syncing Environment with a `default-groups` example.
- references/uv-reference.md: PEP 735 / extras trade-off note.
- references/ty-reference.md: `--fix` CLI flag (ty 0.0.31+).
- references/uv-reference.md: `uv lock --upgrade-group <name>` (uv 0.11.4+).

### Changed
- Pinned dev-group versions in SKILL.md template: ruff `>=0.15.0`, ty `>=0.0.30`, pytest `>=9.0.0`, pytest-asyncio `>=1.3.0`, pre-commit `>=4.0.0`.
- Pre-commit hooks: `pre-commit-hooks` rev v5.0.0 -> v6.0.0; `ruff-pre-commit` rev v0.8.4 -> v0.15.12.
- Stack table now lists "uv 0.11+" and labels ty as "(beta)".
- references/uv-reference.md: header bumped to 0.11.x with migration heads-up (`uv venv --clear` requirement, `--native-tls` deprecation, GHSA-pjjw-68hj-v9mw fix).
- references/pytest-reference.md: heads-up summarising 8 -> 9 changes (native `[tool.pytest]` TOML, dropped 3.9, stricter mode, CVE-2025-71176 fix).
- references/ruff-reference.md: heads-up summarising 0.14 (default target py3.14) and 0.15 (2026 style guide, block suppression comments).
- references/pytest-reference.md: pytest-asyncio note expanded to call out 1.3 dropping Python 3.9 and adding pytest 9 compatibility.

Verified against: uv@0.11.8, ty@0.0.33, ruff@0.15.12, ruff-pre-commit@0.15.12, pytest@9.0.3, pytest-asyncio@1.3.0, pre-commit@4.6.0, pre-commit-hooks@6.0.0

## [0.1.2] - 2026-04-09
- Initial CHANGELOG; tracking established.
