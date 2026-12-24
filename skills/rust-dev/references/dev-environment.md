# Development Environment

Setting up a fast edit-compile-test loop, and keeping it fast as the project grows. None of this is needed on day 1 - reach for it when builds start to feel slow.

## The fast inner loop

The commands, fastest to slowest:

- `cargo check` - type-checks without code generation. This is your inner loop; run it constantly.
- `cargo clippy` - `check` plus lints. Set your editor to run this on save.
- `cargo build` / `cargo run` - full code generation.
- `cargo test` - build plus run tests.

In your editor, point rust-analyzer's check command at clippy so you get lint feedback inline (in VS Code: `"rust-analyzer.check.command": "clippy"`). rust-analyzer itself does most type-checking as you type; `cargo check` is the fallback the editor runs to populate diagnostics.

Team flags belong in a repo-local `.cargo/config.toml`, as aliases everyone gets on checkout:

```toml
# .cargo/config.toml
[alias]
lint = "clippy --locked --all-targets"
```

Pick new names. `b`, `c`, `d`, `t`, `r`, and `rm` are aliases built into Cargo, and an alias of the same name silently redefines them for everyone in the repo - only real commands are protected ("Aliases are not allowed to redefine existing built-in commands"), so `c = "clippy"` quietly changes what `cargo c` means.

## Build speed

Two things make Rust builds slow: compiling code, and linking it. Caching compilation is the bigger win and is the same on every platform; the linker story is the part that differs.

### Build caching: use kache

[kache](https://github.com/kunobi-ninja/kache) is a content-addressed `RUSTC_WRAPPER`. It gives you a persistent, global cache of compiled **dependencies** - shared across every project on the machine, surviving `cargo clean`, branch switches, and fresh worktrees or clones at a different path. Cache hits restore zero-copy where the filesystem allows it: a copy-on-write clone on APFS/btrfs/XFS-with-reflink, then a restricted hardlink fallback for immutable artifacts on Unix, and a plain copy for everything else. Since 0.23.0 build-script runs and `cargo clippy` units are cached too, with diagnostics replayed. An optional S3 remote shares artifacts across machines and CI. 2.0.0 also reaches into your own crates' edit loop: "compatible local worktrees can seed private incremental state automatically with supported rustc 1.98 or later" (`KACHE_SEED_INCREMENTAL=0` turns it off).

```sh
# Install (mise, or brew on macOS)
mise use -g github:kunobi-ninja/kache@latest
brew install kunobi-ninja/kunobi/kache

kache init --check   # preview the plan without changing anything
kache init           # wires RUSTC_WRAPPER into ~/.cargo/config.toml, installs + starts the daemon
kache doctor         # verify
kache doctor --probe # compile a throwaway crate and confirm a local cache hit
```

`kache init` is idempotent - re-run it any time to repair the setup. It does more than set the wrapper: on Unix it also sets `HOST_CC`/`HOST_CXX` when unset (so the C and C++ that build scripts compile are cached too), offers compiler shims plus a `PATH` line for your shell's startup file, installs shell completions, and offers a login service. `-y` accepts the plan non-interactively; `--no-shell` leaves shell setup alone ("no C/C++ shims on PATH, test runner, or completions") and `--no-service` skips the daemon service. To wire it by hand instead, set `rustc-wrapper = "kache"` under `[build]` in `$CARGO_HOME/config.toml`.

Since 2.0.0 kache is two binaries, `kache` and a matching `kache-engine`. Its upgrade notes: "Install matching `kache` and `kache-engine` binaries together. Custom archives, container images and installers must copy both." A Dockerfile that `COPY`s only `kache` breaks.

Sharing artifacts across machines needs a remote, in `~/.config/kache/config.toml`:

```toml
[cache.remote]
type = "s3"
bucket = "my-build-cache"
endpoint = "https://s3.example.com"   # omit for AWS S3; required for Ceph/MinIO/R2
profile = "my-aws-profile"            # an AWS profile, not env vars - see the quirks below
```

The remote `type` can also be `gcs`, `filesystem`, or (since 1.0.0) `oci`, which stores artifacts in a container-registry repository (`repository = "ghcr.io/my-org/kache-cache"`) using your Docker credential helpers.

**kache strips Cargo's incremental flags for the compiles it caches.** That is deliberate: artifact caching replaces that path (and it sidesteps APFS-related incremental corruption on macOS). It is no longer the whole story, though - `adaptive_incremental` defaults to `true`, and since 0.27.0 it "switches on in a normal edit loop": a build followed by an edit seeds incremental state, and in 2.0.0's wording "Kache skips the cache for up to eight builds of such a unit, each within 15 minutes of the last". You should not force incremental back on globally. Instead, time a one-line edit to your own crate with and without the wrapper before settling on it locally: `cache.incremental_crates` forces a known churner onto the incremental path, and `cache.bypass_crates` takes a crate out of kache entirely while its dependencies stay cached.

### kache quirks worth knowing before they cost you a day

| Quirk | Why it bites |
|---|---|
| `local_max_size` defaults to a **share of the disk**, not a fixed number | Since 0.17.0 the default is "5% of the volume that holds the store, rounded to the nearest GiB, then clamped to 5GiB..=100GiB", with 50GiB only as a fallback when the size probe fails. The budget therefore moves with the machine, and older advice quoting a flat 50GiB is stale. A dependency tree with heavy native or data crates (100-300 MB artifacts each) blows past a small share, GC starts evicting, and reuse you expected stops landing. This looks exactly like "cross-path reuse is broken" - it is not. Check what you actually got rather than assuming a number, then set it explicitly (`kache config set cache.local_max_size 50GiB`, or `KACHE_MAX_SIZE`). Automatic GC starts only when the store passes **110%** of the cap and evicts down to 90% (a manual `kache gc` evicts from 100%), so a healthy store routinely sits up to 10% *over* the size you configured. Bytes that live `target/` directories still hold do not count at all - `kache stats` lists them as "cloned into target/, which the limit leaves out" - and saved incremental state takes up to 8 GiB more, outside the limit. Budget the disk for all three. Since 0.12.0 eviction is **cost-aware** - it indexes each entry's `compile_time_ms` and weighs what an artifact costs to rebuild, not just how big it is - so the old "size-only LRU throws away your expensive artifacts first" failure mode is gone. |
| Count hit rate lies | Judge by **cost-weighted** hit rate (`kache stats`, or `kache stats --full` for the whole report). Cheap leaf crates hitting while the expensive spine misses every time still reads as a healthy-looking 60% by count. |
| `cache_executables` is on by default on Linux and macOS | Only Windows still defaults it to `false` (its `.pdb` path keeps debug info outside the binary). If you read older advice telling you to turn this on, it is already on. dylib/cdylib/proc-macro are always cached and unaffected by the flag either way. The GitHub action is the exception: its `cache-executables` input "defaults to `false`, independently of the CLI's Linux/macOS default". |
| `kache sync --push` filters to **workspace members** | Seeding an existing store to S3 from your project directory silently uploads almost nothing - the push filter is `cargo metadata --no-deps`. Run it from a directory with **no** `Cargo.toml` to push everything. Outside a project it also lists the full remote once, which is a real cost on a large bucket. Since 0.15.0 `kache sync` exits non-zero if any transfer fails; pass `--allow-partial` when best-effort really is what you want. |
| The daemon does not take its remote from your shell | An installed launchd/systemd service never sees "later shell exports", so credentials set in your shell profile are missing there. A daemon that a build starts keeps credentials but drops the `KACHE_S3_*` variables that select the remote. Put the remote in the watched `[cache.remote]` config block and use an AWS profile (`cache.remote.profile`) or `~/.aws/credentials`, or start the daemon yourself from the intended environment with `kache daemon run`. Since 1.1.0 "A selected AWS profile now fails explicitly if it cannot supply credentials", instead of falling through to another identity. |
| Set `endpoint` for any non-AWS object store | Ceph, MinIO, and R2 all need `cache.remote.endpoint` (or `KACHE_S3_ENDPOINT`) set explicitly; omit it only for AWS S3. kache always addresses path-style, so you do not need bucket-subdomain DNS to work. |
| Upgrading can leave the wrong daemon running | The installed service records an upgrade-safe path (Homebrew's `opt` link, a Nix profile). When there is none it records the binary's own path, and you have to rerun `kache daemon install` after each upgrade. Either way, finish an upgrade with `kache daemon restart` and `kache doctor --probe`. |
| Keys encode **toolchain identity**, not machine identity | The key hashes the `rustc --version --verbose` banner (commit hash plus host triple), plus the linker's `--version` for outputs that actually link. Machines can share one bucket prefix safely - objects cannot collide - but only *matching toolchains* ever hit each other. Think **prefix per toolchain**, not per machine. Absolute build and checkout paths are deliberately normalized out, which is what makes a different clone path still hit. 2.0.0 also keys the selected Linux linker, Apple deployment-target variables, and Windows resource inputs; 2.6.0 adds the host CPU for `target-cpu=native` builds. |
| `key_salt` covers what the key cannot see | The key covers version banners and, for native Linux links, the libc version, startup objects and the linker's contents. A toolchain part it does not observe (a sysroot, a Nix closure) can still change compiled output without moving the key, and a stale artifact is restored. Set `cache.key_salt` to something that changes with it (a closure hash, a store-path digest). |
| Macro-read files are invisible to the key | sqlx's `query!` reads `.sqlx/*.json`, migration macros read `migrations/` - rustc never reports them, so editing one does not re-key the crate and you get a **stale hit**. Declare them in a per-crate `kache.toml` (`extra_inputs = [".sqlx/**/*.json", "migrations/**/*.sql"]`), or workspace-wide with a `[[workspace.extra_inputs]]` block. Note this is `kache.toml`, distinct from the project config `.kache.toml`. (Environment variables a proc macro reads during expansion *are* keyed as of 0.13.0, so that adjacent stale-hit class is closed.) sqlx in *online* mode is not cached at all since 2.6.0: with `DATABASE_URL` set, in the environment or a `.env` file, crates that depend on sqlx "compile uncached", because kache cannot see schema changes. Export `SQLX_OFFLINE=true` to cache them; setting it in `.env` does not count. |
| `[cache.volumes]` keeps a shard next to the checkout | Added in 0.17.0: a store on the same volume as your source tree, which the wrapper consults first while the daemon imports remote hits into it. This is what makes reflink restores possible when your checkout and your main store live on different volumes - without it, a cross-volume restore silently degrades to a copy. |
| kache keeps untrusted CI read-only by itself | On GitHub Actions and GitLab CI only "a **push to a protected branch** can write to the remote cache. Other jobs are read-only by default. `KACHE_REMOTE_READONLY=0` still respects this policy." That closes the supply-chain hole of a fork PR seeding a poisoned artifact every later build restores, but it also means PR runs never warm the shared cache. Scheduled and merge-queue jobs can opt in (`KACHE_GITHUB_WRITES: "schedule,merge_group"`), and `pull_request_prefix` gives PRs a separate prefix to write - on S3-style remotes only: "OCI pull requests stay read-only even with `pull_request_prefix`", because registry permissions cover the whole repository. Other CI systems get no such protection: set `KACHE_REMOTE_READONLY=1` on their PR jobs. |
| S3 permission failures read as misses | Since 0.27.0 readers need only `s3:GetObject`, and a refused read counts as a miss - "a policy that denies the prefix or an expired token on an existence check, also looks like a miss: the build compiles instead of failing". A remote that never hits is a credentials question first: run `kache doctor`. `kache sync` still needs `s3:ListBucket`. |
| The daemon now deletes and copies target directories | Since 0.27.0 it removes target directories of deleted workspaces, prunes build units unused for 30 days, and seeds a new checkout's `target/` from the most recent one built by the same `rustc`. That is what makes a fresh worktree start warm, and it also means kache deletes things you never asked it to. 1.0.0 adds a third default: with `cache.auto_share_target_files` on, the daemon replaces large `target/` files that are byte-for-byte copies of stored artifacts with clones of them, keeping path and mtime. `kache clean --dry-run` shows what it tracks and would remove; `cache.auto_clean_orphaned_targets = false`, `cache.seed_new_targets = false`, and `cache.auto_share_target_files = false` turn the three behaviors off. Since 2.5.0 the daemon also removes a dependency's old units once a build succeeds against a new `Cargo.lock`, so switching one checkout between branches with different lockfiles keeps discarding units: "Give long-lived branches their own worktree to keep both", or set `cache.auto_clean_outdated_units = false`. Since 1.2.0 the daemon also records the `target/` directories in "every Git worktree of the repositories you build, and in the other repositories next to them", including ones never built through kache. Disk-pressure recovery is **on** by default since 1.2.0: below 10 GiB free (`cache.auto_recover_min_free_bytes`, `0` in CI) builds evict cache entries. Removing idle target directories on top of that stays opt-in (`cache.auto_recover_targets = true`). |
| A different kache on `PATH` misses everything | `rustc-wrapper = "kache"` resolves through `PATH`, so a project dev shell (Nix, mise) that carries its own kache silently replaces yours. Two versions on different key schemas never serve each other's entries, so every crate misses. Point `rustc-wrapper` at an absolute path when that can happen. |
| Do not bind-mount the cache directory into a container | kache's SQLite index needs single-machine file locking. Shared across an OS boundary it cannot open, and kache silently builds **uncached** (the build still succeeds). Give the container its own `KACHE_CACHE_DIR`, and to reuse the host's store mount it `:ro` and point `KACHE_READONLY_STORE` at it. The same warning applies to NFS/SMB. |

Diagnosing a cache that is not paying off: `kache stats` for the weighted hit rate, `kache list --sort size` (large entries showing `hits: 0` mean eviction thrash, not a keying problem), `kache explain <crate>` for a specific crate (1.0.0 renamed it from `why-miss`, which still works as an alias), `explain_miss = true` under `[cache]` to record the dependency detail that the monitor's Why tab groups by cause (0.18.0 - it only explains builds recorded *after* you turn it on), and `KACHE_LOG=warn cargo build` to run the path-leak detector, which flags any key field retaining a machine-local absolute path. For the full picture of what went into a key, `KACHE_LOG=trace` prints every component hashed - prefer that over any hand-kept list, which drifts as the keying logic evolves. `kache explain` also explains a miss *across* checkouts (0.24.0), provided both builds had `explain_miss` on.

**Any `RUSTC_WRAPPER` puts your build cache in the failure path.** Once a wrapper is wired in, a broken, misconfigured, or sandboxed cache surfaces as a *compile failure* - and it will not look like a cache problem, it will look like a baffling Rust error. Before you spend an hour on a compile error that makes no sense, take the wrapper out of the picture and confirm the failure is real: `KACHE_DISABLED=1 cargo build` (kache's own bypass - note it still strips incremental flags unless you also set `KACHE_PRESERVE_INCREMENTAL=1`), or `RUSTC_WRAPPER= cargo build` for any wrapper. This applies equally to sccache.

Upgrading kache never requires wiping the cache, but it can cost a fully cold build. A key-schema bump invalidates every entry, and it does not wait for a major version: 2.0.0 moved to schema 33, 2.1.1 to 34, and 2.2.0 to 35. 2.6.0 stayed on 35 and still warns "Expect more compiles in the first build", because it stopped trusting some old entries. Upgrade CI runners and developer machines together - two versions on different schemas sharing one remote hold two sets of entries that never serve each other - and drop the old local entries with `kache gc --stale-schema`.

Crossing 2.6.0 also has a security step. Earlier releases stored the value of every variable read with `env!` in the cache, and those entries "keep it until they are evicted, so replace any secret that went through `env!` with a shared cache".

### sccache: the conservative alternative

[sccache](https://github.com/mozilla/sccache) is the older, more widely deployed compilation cache, and it is a reasonable choice if you want the most boring option:

```toml
# ~/.cargo/config.toml
[build]
rustc-wrapper = "sccache"
```

It caches dependencies but cannot cache linker-invoking crates - its docs are explicit that "Crates that invoke the system linker cannot be cached. This includes `bin`, `dylib`, `cdylib`, and `proc-macro` crates" (`SCCACHE_CACHE_PROC_MACROS=1` opts proc macros in). It also does not touch your incremental setting, but that is not the win it sounds like: "Incrementally compiled crates are not cached by default", and sccache exits with an error if `CARGO_INCREMENTAL=1` is set, which is why the CI advice below sets `CARGO_INCREMENTAL=0` when using sccache. The trade-off against kache: sccache does not restore zero-copy, and it has no cross-machine story as direct as kache's S3 sync. The two can also be chained - set `KACHE_FALLBACK=sccache` and kache hands the compiles it declines to cache over to sccache.

### Linkers

Independent of which cache you use.

On **macOS**, do nothing. Apple's bundled linker is already fast, and the third-party ones are not ready there: mold 3.1.0 (December 2026) is its first release that links macOS programs, and its README calls that "still in beta"; wild (at `wild-linker/wild`, published as the `wild-linker` crate) still lists Mach-O under what it does not yet support.

What macOS does cost you is XProtect: it malware-scans every freshly linked binary on its first launch, single-threaded, and every build script, test binary, and `cargo run` is a fresh binary. Registering your terminal as a developer tool exempts what it launches - `sudo spctl developer-mode enable-terminal`, then enable the terminal under System Settings > Privacy & Security > Developer Tools. A multiplexer (tmux, zellij) is not a child of the terminal app, so add it too. Nicholas Nethercote measured rustc's own UI test suite dropping from 9m42s to 3m33s ([Faster Rust builds on Mac](https://nnethercote.github.io/2025/09/04/faster-rust-builds-on-mac.html)). It is a real security trade-off: malware scanning is off for everything run from those apps.

On **Linux**, you have the win for free: since Rust 1.90, `x86_64-unknown-linux-gnu` uses the bundled `rust-lld` linker by default (around 7x faster incremental linking than GNU `ld`, no setup). `mold` is faster still if you want to go further - its own August 2026 benchmarks claim it "links 4.9x faster than [LLVM lld](https://lld.llvm.org) and 1.9x faster than [wild](https://github.com/wild-linker/wild) at the median". Wire it up via `.cargo/config.toml`:

```toml
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=mold"]
```

Profile before assuming linking is your bottleneck - often it is not.

### CI

A minimal, reproducible GitHub Actions gate is three commands behind one toolchain action:

```yaml
name: ci
on: [push, pull_request]
permissions:
  contents: read          # least-privilege GITHUB_TOKEN
jobs:
  check:
    strategy:
      fail-fast: false     # one OS failing still shows the other
      matrix:
        os: [ubuntu-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions-rust-lang/setup-rust-toolchain@v2
      - run: cargo fmt --check
      - run: cargo clippy --locked --all-targets
      - run: cargo test --locked
```

`actions-rust-lang/setup-rust-toolchain` reads `rust-toolchain.toml` for the channel and components and bundles `Swatinem/rust-cache` - toolchain install and build cache in one step, no separate cache action. `--locked` fails CI if `Cargo.lock` is stale. `--all-targets` matters more than it looks: with no target flags, clippy lints only the library and binaries, so `tests/`, `benches/`, and `examples/` are never linted and a green gate says nothing about them.

Note the **v2** pin. v2.0.0 (September 2026) stopped exporting `RUSTFLAGS="-D warnings"` and sets cargo's own `build.warnings` config instead, via a `build-warnings` input that already defaults to `deny`. That is why the clippy step above carries no `-- -D warnings`: the action is doing it, for every cargo command rather than only the one you remembered to append flags to. The change exists because a `RUSTFLAGS` export silently overrides any `target.*.rustflags` and `.cargo/config.toml` flags your project set. If you are still on `@v1`, you need the explicit `cargo clippy --locked --all-targets -- -D warnings` form - and note the lint flags must come *after* `--`, since they are for the lint driver, not for cargo.

The setting the action reaches for is cargo's own, stabilized in 1.97, and you can own it yourself rather than delegating to CI. The 1.97 release notes say `build.warnings` "controls how lint warnings from local packages are treated" and describe it as "useful for enforcing a warning-free build in CI, replacing `-Dwarnings`". Committing it to `.cargo/config.toml` means local builds and CI enforce the same thing, with no action input to keep in sync:

```toml
# .cargo/config.toml
[build]
warnings = "deny"
```

Weigh that against the Cargo guide, which frames it the other way round: projects "want to be "warnings clean" on official branches while being lax for local development", and "CI can fail due to new toolchain versions because there are limited compatibility guarantees around warnings". Committing `deny` works when the toolchain is pinned to an exact version; with a floating one, any Rust release can break the build of a tree nobody touched.

A pin does not cover the linker, though. 1.97 made rustc "Warn on linker output by default" (the `linker_messages` lint), and exempted it from `-D warnings` but not from cargo's setting - in the PR's words, "I downgraded it for -Dwarnings but not for Cargo's `build.warnings = deny`". So a runner image that updates Xcode, or any linker that starts printing a new warning, fails a `build.warnings = "deny"` build with nothing you pinned changing ([cargo#17142](https://github.com/rust-lang/cargo/issues/17142), open). The same applies to `setup-rust-toolchain@v2`'s default. `[lints.rust] linker_messages = "allow"` restores the `-D warnings` behavior.

**Cargo's own lints count too.** Since 1.100 Cargo has a stable lint system (`[lints.cargo]` in `Cargo.toml`), and its warn-by-default lints fail a `build.warnings = "deny"` build like any other warning: an unused dependency, a workspace dependency no member uses, a member that forgot `[lints] workspace = true`. Expect a few of these on the bump from 1.99, and fix them or set the lint to `"allow"` there.

Rust 1.99 is a concrete case of a toolchain bump breaking such a build. Its new `semicolon_in_expressions_from_non_local_macros` warning fires at call sites of a *dependency's* macro that expands to a trailing semicolon, when the call is in expression position (a block's last line with no `;`). insta's serialized snapshot macros did until 1.49.0 (and `assert_binary_snapshot!` still does in 1.49.0, so end that line with `;`): a test ending in `insta::assert_json_snapshot!(v)` builds on 1.98, and on 1.99 with insta 1.48 fails with "warnings are denied by `build.warnings` configuration" - without a line of your code changing. The release notes ask you to "report it to the crate providing the macro so they can fix it; don't just silence it in your own crate"; upgrading the dependency is usually the fix. Clippy does the same with every release: 1.101 adds `try_from_instead_of_from_str` to `style`, one of the groups the skill's `Cargo.toml` denies, so an `impl TryFrom<&str>` that was clean on 1.100 is now an error. This is what bumping the pin deliberately, in its own PR, is for.

**Keep the toolchain current, not just pinned.** Cargo shipped fixes for CVE-2026-5222 and CVE-2026-5223 in Rust 1.96.0, and 1.96.1 patched CVE-2025-15661, CVE-2026-55199 and CVE-2026-55200 in its vendored libssh2. It is not only CVEs: 1.98.1 (September 2026) is a one-line point release, "fix miscompilation in generating vtables" - 1.98.0 could emit a vtable with a null pointer where a function pointer belonged, which is undefined behavior in code that compiled cleanly. 1.99.1 (October 2026) did it again: "rustc: fix miscompilation of FFI `bool` return values on x86_64". A `rust-toolchain.toml` pin is for reproducibility, not for freezing - bump it deliberately and regularly.

**Think twice before adding `--all-features` to a lint or test job.** It is common advice, and it breaks the moment any optional feature needs a toolchain the runner does not have - a `cuda` feature that makes a build script shell out to `nvcc`, a feature pulling a GPU or FFI SDK. Those features exist precisely so that people who lack the toolchain can skip them, and `--all-features` removes that choice, making the job unbuildable on an ordinary machine. Lint the feature combinations you actually ship.

**A cache a job writes is something it can leak into.** Whatever lands in `target/` travels with the cache, and the Rust project's guidance after Miri was found persisting environment variables there is blunt: "Cargo/Miri/Rust does not guarantee that environment variables will be safe from being copied into `target/`." Keep secrets (publish tokens, cloud credentials) out of any job that writes a shared or public cache ([Rust blog, 2026-09-21](https://blog.rust-lang.org/2026/09/21/github-actions-leaking-secrets-when-miri-output-is-cached/)).

**Pick one cache, not two.** Stacking a compiler cache on top of the bundled `rust-cache` competes for the same Actions cache budget and usually makes things worse. When you outgrow `rust-cache` - typically once the dependency tree is big enough that restoring `target/` is itself slow, or you want runners and laptops to share compiled artifacts - swap it for [`kache-action`](https://github.com/kunobi-ninja/kache-action), which is a one-liner:

```yaml
- uses: kunobi-ninja/kache-action@v1
  with:
    version: "2.6.0"     # the input defaults to "latest"
```

Pin `version`. The action otherwise installs the newest kache on every run, so CI moves to a new release - and possibly a new key recipe - while laptops sharing the same remote stay behind and stop hitting each other's entries. That is not hypothetical: 2.1.1 and 2.2.0 each changed the key schema, so any unpinned CI picked that up on its next run. Also note the action's cache-saving post step is declared `post-if: "success() || failure()"`, so a run cancelled by `concurrency: cancel-in-progress` saves nothing; do not cancel in-progress runs on the branch that warms the cache. That uses the Actions cache by default; pass `s3-bucket` plus credentials to back it with S3, which is what makes reuse work across runners and across machines. Remember that cross-machine hits only land where the toolchain matches exactly, so a CI runner and a laptop on different host triples will never share artifacts no matter how the bucket is configured. If you use `sccache` in CI instead, set `CARGO_INCREMENTAL=0` so it can cache every compilation (kache handles this itself by disabling incremental). From Rust 1.99 (2026-10-01) Cargo does it on its own - "Incremental compilation is now disabled by default when running in CI", detected via the `CI` variable - and `setup-rust-toolchain` already exports `CARGO_INCREMENTAL=0`, so the explicit setting only matters on older toolchains or unusual runners.

## Dependency hygiene

Cheap checks that go beyond clippy's own lints. The unused-dependency lint is on from day 1; add the rest once the dependency tree is real.

- **`cargo audit`** checks `Cargo.lock` against the [RustSec advisory database](https://rustsec.org) - "Audit your dependencies for crates with security vulnerabilities reported to the [RustSec Advisory Database]." This is the one to add first; it is a single command. Advisories reach you through crates you never named: rustls 0.23.46 (October 2026) fixed four at once (RUSTSEC-2026-0346 to -0349), and rustls is reqwest 0.13's default TLS backend, so an ordinary HTTP-client binary carried them. Releases get pulled too: tokio 1.54.0 was yanked over a race in `tokio::time::Interval` (RUSTSEC-2026-0384, fixed in 1.54.1). `cargo audit` only warns about *unmaintained* crates, such as `chrono` (RUSTSEC-2026-0543); `cargo deny` fails on those when you depend on them directly.
- **`cargo deny check`** is the broader gate: licenses, banned crates, advisories, and allowed sources in one pass. **Its generated template does not work out of the box** - `cargo deny init` writes a `deny.toml` whose license allow-list is empty, which rejects every dependency and fails the check immediately. That is not a bug report waiting to happen, it is a file you are expected to fill in. Decide your license policy before wiring it into CI.
- **Unused dependencies** are Cargo's own job since 1.100: `cargo check` warns through the `unused_dependencies` lint (`[lints.cargo] unused_dependencies = "deny"` makes it an error). It never checks `[dev-dependencies]`, it skips `[dependencies]` when you select a single target (`--bin foo`), and "There can be false positives when depending on a transitive dependency to activate a feature." For dev-dependencies or an older toolchain, `cargo machete` scans for `use` statements - fast and deliberately imprecise, so verify each hit against the source before deleting it.
- **A cooldown on new releases.** It gives a compromised or broken release time to be caught before you build it. Since 1.100, Cargo's resolver can ignore versions younger than an age you set, "unless they are already in `Cargo.lock`":

  ```toml
  # .cargo/config.toml
  [registry]
  global-min-publish-age = "7 days"
  ```

  When you need a fresh release now - a security fix - override it once: `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update <crate> --precise <version>`. For a security fix, raise the requirement in `Cargo.toml` too: until the release is old enough, a plain `cargo update` silently downgrades the lock entry again, and with the raised requirement it stops with an error instead. `cargo install` ignores the setting.
- **Steering one dependency.** `cargo update -p <crate> --precise <version>` moves exactly that entry - the standard response to a bad release or an advisory - where a bare `cargo update -p <crate>` can re-resolve unrelated edges too. `cargo tree --duplicates` lists crates compiled at two versions, usually a direct dependency waiting for a bump. And `cargo metadata --locked --format-version 1 >/dev/null` is a sub-second pre-push check that fails exactly when `Cargo.lock` would need to change, without typing `--locked` on every local command.

## Finding out where build time actually goes

Before installing a cache, measure. `cargo build --timings` (stable since Cargo 1.60) writes an HTML report showing how long each crate took and how much of the build was actually parallel. It is free, it needs no setup, and it regularly shows that the problem is one pathological dependency or a serialized critical path rather than anything a cache would fix.

When the question is why something was rebuilt at all, ask Cargo: `cargo build -v` prints a `Dirty` line with the reason for each unit that has gone stale, such as "the file `src/main.rs` has changed" or "the environment variable FOO changed".

When the report shows minutes going to crates you never chose - a geospatial stack, a second TLS implementation, a cloud SDK - they almost always arrive through a dependency's **default features**. `cargo remove` cannot touch a transitive crate; the lever is the direct dependency that enables it. `cargo tree -e features -i <heavy-crate>` shows which feature path pulls it in, and then `some-dep = { version = "...", default-features = false, features = ["the-one-backend-you-use"] }` cuts the branch. On a large tree this is routinely the biggest cold-build saving available, bigger than any linker or cache change.

Two more commands worth knowing in the same breath: `cargo fix --edition` applies the mechanical changes for an edition migration, and `cargo clippy --fix` applies the lint suggestions that clippy marks as machine-applicable. Both operate on a clean git tree by default, which is exactly the safety you want.

## Keeping `target/` in check

Cargo never garbage-collects `target/`. Every lockfile, feature set, and profile you have built leaves hashed artifacts behind (under `target/debug/build` since 1.100, `target/debug/deps` before), and nothing removes the stale ones, so a long-lived checkout can grow to tens or hundreds of GiB. `cargo clean` is the blunt fix, and `cargo clean --profile dev` spares release artifacts. `cargo-sweep`, the usual tool for removing artifacts by age, has no release that supports the 1.100 layout yet ([cargo-sweep#150](https://github.com/holmgr/cargo-sweep/pull/150), open).

Sharing one target directory trades the other way. Pointing several checkouts or worktrees at one `CARGO_TARGET_DIR` saves disk, but a build locks it, so parallel builds serialize: the waiting one prints `Blocking waiting for file lock on build directory` and then looks hung, with no `rustc` running. For parallel work, give each checkout its own `target/` and let a compiler cache (above) supply the sharing.

Check and build do not share either. `cargo check` and `cargo clippy` compile dependencies "without performing the final step of code generation" and save only metadata, so Cargo treats them as different units from what `cargo build` and `cargo test` produce: alternating the two rebuilds every dependency in the other mode, and a lint job and a test job on one `target/` also wait on each other's lock. Give a lint job its own `CARGO_TARGET_DIR`. kache 2.0's Cargo shim does this for you, giving check and clippy "their own `target/check` directory by default" (`cache.separate_check_targets = false` opts out). `build.build-dir` (stable since 1.91) splits the two halves: intermediate artifacts go to a directory of your choosing, templated per workspace with `{workspace-path-hash}`, while final binaries stay in `target/`.

## Optimizing dependencies in dev builds

Debug builds are slow at runtime because nothing is optimized. If a dependency does heavy computation (image processing, crypto, compression) and that dominates your dev-run time, optimize just the dependencies while keeping your own crates unoptimized for fast compiles:

```toml
[profile.dev.package."*"]
opt-level = 1            # much cheaper to compile than 3, usually fast enough

[profile.dev.package.sha2]   # replace with the one dependency that dominates
opt-level = 3
```

Your crates still compile fast; the dependencies, compiled once, then run fast. `opt-level = 3` on `"*"` is the common recipe and the slowest to compile; `1` for the long tail plus `3` for the few genuinely hot crates usually gets most of the runtime for a fraction of the cold build.

To speed up your own crate's debug rebuilds, cut the debug info you are not reading. Measure it on your own project - the gain ranges from a few percent to a lot, depending on how much of the rebuild is codegen. Cargo's own guide now ships this recipe, which goes a step further than the usual one-liner - dependencies get no debug info at all, and a separate opt-in profile exists for the days you actually need a debugger:

```toml
[profile.dev]
debug = "line-tables-only"      # keep file/line for panics and backtraces

[profile.dev.package."*"]
debug = false                   # you almost never step into a dependency

[profile.debugging]
inherits = "dev"
debug = true                    # cargo build --profile debugging
```

That recipe comes from the Cargo Book's [Optimizing Build Performance](https://doc.rust-lang.org/stable/cargo/guide/build-performance.html) chapter, added in Rust 1.92 - it is the canonical, first-party version of most of this page and worth reading straight through before you install anything. Rust 1.99 adds a built-in `debug` profile for the same job (`cargo build --profile debug`, inheriting `dev`, and what `cargo install --debug` now uses) as "a preparation for transitioning the `dev` profile away from debugging". For now "there is no difference between `dev` and `debug` profiles" - so with the recipe above, `--profile debug` inherits the line-tables-only setting and gives you no more debug info than `dev`. Until upstream changes the default, either keep the custom profile or set `[profile.debug] debug = true` yourself (which also needs an MSRV of 1.99). Since 1.101, `build.profile = "debug"` in your own `.cargo/config.toml` makes that profile the default for plain `cargo build`.

## File watchers

`bacon` runs `check`/`clippy`/`test` in a loop, re-running on save, with a compact summary view. Install with `cargo install --locked bacon` and run `bacon` in the project. Optional, but a nice background companion to the editor.
