# Lance v17 reference - file format (sections 1-4)

Part of the Lance v17 reference (`lance-format/lance@v17.0.0-beta.4`; stable pin `v15.0.0`).
Citations are `path:line` relative to the repo root; build a permalink as
`https://github.com/lance-format/lance/blob/v17.0.0-beta.4/<path>`. Line numbers drift between
tags - treat them as approximate. Cross-references written as "section N" use the original
16-section numbering; `lance-reference.md` maps every number to its file.

This is the Lance *format and engine*. LanceDB (`lancedb/lancedb`) is a separate database
product built on top of Lance and is out of scope - but Lance is what it stores into, so this
reference is still authoritative for the format underneath it.

## Contents

- [1. What Lance is](#1-what-lance-is)
- [2. The crate workspace](#2-the-crate-workspace)
  - [2.1 Module reorganization in v11 (PRs #8020-#8026)](#21-module-reorganization-in-v11-prs-8020-8026)
- [3. File format](#3-file-format)
  - [3.1 Versions](#31-versions)
  - [3.2 Container layout](#32-container-layout)
  - [3.3 Structural encoding (2.1)](#33-structural-encoding-21)
  - [3.4 Compression](#34-compression)
  - [3.5 Blob encoding](#35-blob-encoding)
  - [3.6 Exact file identity: `ConcreteFileVersion`](#36-exact-file-identity-concretefileversion-v10-relocated-in-v11)
- [4. Data types](#4-data-types)

Other files: `format-table.md` (5-10), `indexes.md` (11-12), `ops.md` (13, 15, 16),
`changelog-v7-v17.md` (14).

---

## 1. What Lance is

Lance is "a columnar data format that is 100x faster than Parquet for random access"
(`Cargo.toml:46`, workspace description). It is not a single format but a **stack of
interoperating specifications**, deliberately decoupled so each layer evolves independently
(`docs/src/format/index.md:3-19`):

- **File format** - stores column data in large random-access-friendly pages, no row groups.
  Only table readers/writers and index readers/writers need to know the on-disk layout.
- **Table format** - the dataset: manifests, fragments, deletion files, schema, transactions.
- **Index formats** - scalar, vector, full-text, geo, and system indexes. The file format
  deliberately keeps statistics and search structures *out* of the file so indexes evolve
  as independent specs (`docs/src/format/index.md:25`).
- **Catalog specs** - Directory Catalog and REST Catalog: how datasets are discovered.
- **Namespace client spec** - a unified client interface for engines to talk to any catalog,
  Lance-native or third-party, in any language.

Lance uses **Apache Arrow** as its in-memory type system and is consumed directly by DuckDB,
Polars, Ray, Spark, PyTorch, TensorFlow, and DataFusion, or by your own Rust/Python/Java
code. The format itself is the product - there is no server.

---

## 2. The crate workspace

30 crates: 29 directories under `rust/` plus `lance-protos` at `protos/` (same on v16; `v15.0.0`
has 28, without `lance-index-utils` and `lance-io-ffi`). `[workspace.package]`:
`version = "17.0.0-beta.4"`, `edition = "2024"`, `rust-version = "1.98.0"` (MSRV, raised from
`1.95.0` by #11488 in v16, so `v15.0.0` is `1.95.0`; `python/Cargo.toml:7` now matches; the pinned
build toolchain in `rust-toolchain.toml` is `1.98.1` on all three lines), `license = "Apache-2.0"`,
`resolver = "3"` (`Cargo.toml:36-60`). `exclude = ["python", "java/lance-jni"]`. Changes since the
v14 line: `lance-datafusion-exec` (#10251), `lance-protos` (#11137) and **`lance-table-runtime`**
(#11437) are new in `v15.0.0`, which also **merged `lance-arrow-scalar` and `lance-arrow-stats` into
`lance-arrow`** (#11294, breaking); `lance-index-utils` (#12350) and `lance-io-ffi` (#12442) are new
in v16. Module *layout inside* several crates changed substantially in v11 - see 2.1.

| Crate dir | Published name | Purpose |
|-----------|----------------|---------|
| `lance` | `lance` | **Public entry point.** `Dataset`, scanner, indexes, commits |
| `lance-table` | `lance-table` | Table format: `feature_flags`, manifest `format`, commit `io`, `rowids` |
| `lance-table-runtime` | `lance-table-runtime` | "Open, read, write, and commit Lance table snapshots" **without DataFusion or the index crates** (`Table`, `InsertBuilder`, `CommitBuilder`, take, blobs, compaction). New in `v15.0.0` (#11437-#11455); `lance` delegates to it, so many `rust/lance/src/dataset/*` internals now live here |
| `lance-file` | `lance-file` | File format: file reader/writer, `LanceEncodingsIo`, MAGIC bytes |
| `lance-encoding` | `lance-encoding` | Structural encodings, compression. Internal - not for external use |
| `lance-index` | `lance-index` | Secondary indexes: scalar, vector, FTS, system |
| `lance-index-core` | `lance-index-core` | Shared index primitives extracted from `lance-index`. New in v9 (PR #7713) so lighter consumers can depend on core index types without the full index crate |
| `lance-index-utils` | `lance-index-utils` | Helpers shared between index implementations; "not intended for external usage". New in v16 (#12350) |
| `lance-io-ffi` | `lance-io-ffi` | "Versioned C interface for object store providers built separately from Lance": experimental, ABI v1 is read-only (get, ranged get, head, paginated list). New in v16 (#12442) |
| `lance-io` | `lance-io` | Object store, I/O schedulers, local FS, FFI |
| `lance-core` | `lance-core` | Shared `Error`/`Result`, `cache`, `datatypes`, `traits`, `utils` |
| `lance-datafusion` | `lance-datafusion` | DataFusion glue: `exec`, `expr`, `planner`, `projection`, UDFs (incl. the `st_*` geo UDFs since #10251); re-exports the `lance-datafusion-exec` modules under their old paths |
| `lance-datafusion-exec` | `lance-datafusion-exec` | "DataFusion execution utilities for Lance that do not depend on the datafusion crate" (`rust/lance-datafusion-exec/Cargo.toml:9`): `OneShotExec`, batch-size execs, `LanceExecutionOptions`, `chunker`, the `contains_tokens` and JSON UDFs, built only on `datafusion-*` sub-crates. **New in v15** (#10251) so `lance-index` "compiles in parallel with the umbrella crate" (clean-build `lance` start 121.6 s -> 98.7 s in the PR). Breaking: `lance_index::scalar::expression::PlannerIndexExt` is removed - use the free fn `create_filter_plan(expr, index_info, use_scalar_index)` on an expression already run through `Planner::optimize_expr`; `lance_geo::register_functions` is gone (`lance_datafusion::udf::register_functions` still registers everything) |
| `lance-linalg` | `lance-linalg` | SIMD L2 / dot / cosine / hamming kernels |
| `lance-arrow` | `lance-arrow` | Arrow extensions (`RecordBatchExt`, `SchemaExt`). Considered never-stable. Since `v15.0.0` also holds `lance_arrow::scalar::ArrowScalar` (Arrow scalar with `Ord`/`Hash`/`Eq`) and `lance_arrow::stats::StatisticsAccumulator` (min, max, null_count, nan_count) (#11294) |
| `lance-jsonb` | `lance-jsonb` | JSONB encoder/decoder, text parser, `RawJsonb`, JSONPath. **New in v14** (#9534): vendored from `databendlabs/jsonb`, replacing the external `jsonb 0.5.3` dep, because "Semver-compatible releases of that crate have changed observable behavior (0.5.6 rewrote `to_i64` rounding)". "The persisted layout is unchanged" |
| `lance-select` | `lance-select` | Row-selection primitives: `RowAddrMask`/`NullableRowAddrMask`, `RowIdMask`, `IndexExprResult`. Extracted from `lance-core`/`lance-index` in v7.1.0-beta.2 (PR #6879) so benchmarks and filter consumers can depend on masks without pulling in either larger crate |
| `lance-tokenizer` | `lance-tokenizer` | FTS tokenizer stack: `TextAnalyzer`, jieba/lindera/ngram, filters |
| `lance-derive` | `lance-derive` | Proc-macro crate (`proc-macro = true`): `#[derive(DeepSizeOf)]` for Arrow-aware memory accounting. New in v8 (PR #6229), replacing the external `deepsize` crate, which double-counts Arrow buffers shared across `Arc` |
| `lance-geo` | `lance-geo` | Geospatial extension (`bbox`, `query`, `rtree`). Feature-gated `geo`; no DataFusion dependency since #10251 (its UDFs moved to `lance-datafusion`) |
| `lance-namespace` | `lance-namespace` | `LanceNamespace` trait + data models |
| `lance-namespace-impls` | `lance-namespace-impls` | `DirectoryNamespace`, `RestNamespace`, REST adapter, credential vendors |
| `lance-namespace-datafusion` | `lance-namespace-datafusion` | DataFusion catalog/schema provider bridge |
| `lance-tools` | `lance-tools` | `cli` / `meta` / `util`; ships a `lance-tools` binary |
| `lance-datagen` | `lance-datagen` | Random Arrow array/batch generation for tests/benchmarks |
| `lance-test-macros` | `lance-test-macros` | Test-only proc macros |
| `lance-testing` | `lance-testing` | Shared test helpers/fixtures |
| `compression/fsst` | `fsst` | FSST string compression |
| `compression/bitpacking` | `lance-bitpacking` | Vendored SIMD bit-packing (from spiraldb/fastlanes) |
| `protos/` | `lance-protos` | The `.proto` files packaged for downstream build scripts (`lance_protos::proto_dir()`), no dependencies. New in `v15.0.0` (#11137) |

`lance-arrow-scalar` / `lance-arrow-stats` stop at `58.0.0` on crates.io: they were pinned to the
Arrow major and left out of the publish job, so `lance` 8.x-14.0.3 from crates.io got "the stale May
`58.0.0` tarball" (#11294). Import from `lance_arrow` instead. `rust/examples` (`lance-examples`)
holds example binaries, and no workspace crate sets `publish = false` (only `python`,
`protos/codegen` and one `test_data` generator, all outside the workspace, do). `members` lists 30 paths (including `rust/examples` and `protos`);
`rust/lance-datafusion` is a path dependency rather than an explicit member.

**Bindings.** Python: package `pylance` (`python/pyproject.toml`), built with maturin, imported
as `lance`; the Rust extension crate is `pylance` (`[lib] name = "lance"`); supports Python
**3.11-3.14** (3.10 dropped in v16, #12428; `v15.0.0` is still 3.10-3.14); wheels use the
`abi3-py311` floor through the default `stable-abi` feature, and a `free-threaded` feature builds
the `cp315t` wheels (#12018, v16). Runtime deps are `pyarrow>=14` and `lance-namespace>=0.13.0,<0.14`;
**`numpy` is an optional extra since `v15.0.0`** (#11084; extra name `numpy`). PyO3 is
`0.29` (lockfile `0.29.3`) from `v15.0.0` on. Java: an SDK under `java/` (Maven `org.lance`), bridged to Rust by the `lance-jni`
crate (`java/lance-jni/`, excluded from the Rust workspace).

Notable workspace deps (`Cargo.toml`):

| Dep | `v17.0.0-beta.4` (same on `v16.0.0-rc.3`) | `v15.0.0` |
|-----|-------------------|----------------------|
| `arrow` | `59.2.0` (`:97`; lockfile `59.3.3`) | `59.2.0` (lockfile `59.3.2`) |
| `datafusion` | `55.0.0` (`:144`; lockfile `55.3.0`) | `55.0.0` (lockfile `55.2.0`) |
| `geodatafusion` | `0.6.0` (`:172`) | same |
| `object_store` | **`0.14.3`** (`:196`, #12544) | `0.14.2` |
| `opendal` / `object_store_opendal` | `0.59.2` / `0.60.2` (`:200,208`) | same |
| `reqwest` | `0.13`, no default features (`:236`) | same |
| `prost` | `0.14.1` (`:226`) | same |

Same on all three: `itertools 0.14` (`:182`), `lance-namespace-reqwest-client 0.13.0` (`:86`),
`blake3 1.8.5` (`:124`, backing the cache-key digest, section 9.4), and `jieba-rs`, now pinned
**`=0.10.3`** (`:185`) because "newer releases segment text differently, so queries against existing
full-text indexes would miss rows". Arrow 59 / DataFusion 55 arrived in the v15 line (#10397; v14 is
58 / 54): a crate that shares Arrow or DataFusion types with Lance must move with it. The
`lance-namespace`/`-impls` crates publish at the workspace version.

**The `lance-namespace` version is not a single number - quote a language-specific pin.**

| Language | Pin | `v13.0.0` | v14 through `v17.0.0-beta.4` |
|----------|-----|-----------|-------------------|
| Rust | `lance-namespace-reqwest-client` (`Cargo.toml:86`) | `0.13.0` (#9184; `0.12.0` at `v13.0.0-beta.4`, #8915) | `0.13.0` |
| Java | `lance-namespace-core` / `-apache-client` (`java/pom.xml:109-115`) | `0.12.0` | `0.12.0` |
| Python | `python/pyproject.toml:4` | `>=0.11.1,<0.12` | **`>=0.13.0,<0.14`** (#9822: "Align PyLance with Lance Namespace 0.13.x") |

So at `v13.0.0` the Python pin sits two minors behind the Rust client; from v14 Python and Rust
agree and Java alone lags.

**Default features are heavy.** `lance`'s `default = ["aws", "azure", "gcp", "oss",
"huggingface", "tencent", "tos", "goosefs", "geo"]` (`rust/lance/Cargo.toml:167`, unchanged since v14)
pulls eight object-store backends plus geo, each with its own SDK/opendal service tree, into
every default build. Depend with `default-features = false` and re-enable only the backends you
use; because features unify across the workspace graph, toggling one on a low crate
(`lance-io`) also rebuilds every crate above it.

**GooseFS and stemming.** The `goosefs` feature reaches the store through opendal
(`opendal/services-goosefs`) and turns on `opendal-service-goosefs`'s `metadata-cache` and
`page-cache-io-uring`, with a direct `goosefs-sdk 0.2.2` dependency (`Cargo.toml:211-216`,
`rust/lance-io/Cargo.toml:107-115`). `lance-tokenizer` swapped **`rust-stemmers` -> `frostem`** in v11
(`rust/lance-tokenizer/Cargo.toml:19`, PR #8183): the unmaintained crate's Greek implementation
"can retain stale UTF-8 byte offsets after shortening a word, then panic while slicing the
shortened string". Only the same 18 Snowball algorithms already exposed by the `Language` API are
enabled.

### 2.1 Module reorganization in v11 (PRs #8020-#8026)

If you depend on anything below the `lance` crate, this is the largest source-compatibility
event in the v9 -> v11 range. Six PRs moved the file-format reader/writer machinery out of
version-agnostic modules and into per-version ones, with **no re-exports left behind**:

| Was | Is (#8020-#8021 from `v10.0.0`, the rest from `v11.0.0`) |
|-----------|----------|
| `lance-encoding::version` (`LanceFileVersion`, `LEGACY_FORMAT_VERSION`, `V2_FORMAT_2_*`, `resolve`, `is_unstable`, ...) | `lance-file::version` - the module file is **deleted** from `lance-encoding` (#8026) |
| `lance-file::previous::*` | `lance-file::versions::v1::*` (#8020) |
| `lance_io::encodings` (`Encoder`, `Decoder`, `AsyncIndex`, `read_binary_array`, `read_fixed_stride_array`, `bytes_to_array`, ...) | **removed** (#8020) |
| `lance-encoding::previous` public encoder surface (`CoreFieldEncodingStrategy`, `BitpackedArrayEncoder`, `FixedSizeBinaryEncoder`, ...) | **removed**; per-version `lance-file::versions::v2_{1,2,3}::compression` (#8021). `ArrayEncoder`, `ArrayEncodingStrategy` and `EncodedArray` moved to `lance_encoding::encoder` |
| `struct FileWriter` with `try_new` / `new_lazy` / `create_file_with_batches` | `enum FileWriter { V2_0, V2_1, V2_2, V2_3 }` (`rust/lance-file/src/writer.rs:113`); construct via `versions::{create_writer, create_lazy_writer, encode_self_described_batch, encode_mini_batch}` (#8023) |
| `ReaderProjection::{from_field_ids, from_whole_schema, from_column_names}` | free fns `reader_projection_from_*` in `lance-file::versions` (`rust/lance-file/src/versions/mod.rs:151-186`) (#8024) |
| `FileReader::version() -> LanceFileVersion`; `FileReader::supports_projection` | `-> ConcreteFileVersion` (`rust/lance-file/src/reader.rs:3349`); `supports_projection` **removed** (#8024) |
| `WriteParams::storage_version_or_default() -> LanceFileVersion`; `open_writer`; public `do_write_fragments` | `-> ConcreteFileVersion` (now `rust/lance-table-runtime/src/write/params.rs:375`); `open_writer` **removed**; `do_write_fragments` no longer public (#8025) |

`FileWriterOptions` also lost `encoding_strategy` and `format_version`, and
`initialize_with_external_metadata` was renamed `initialize_with_external_columns`.
`CommitBuilder::with_storage_format(LanceFileVersion)` keeps its public signature (it now
`.into()`s), and `determine_file_version` stopped panicking on a failed `size()` call.
Physically, `lance-file/src/previous/` and `lance-encoding/src/previous/` (22 files) are gone,
replaced by `lance-file/src/versions/{v1,v2_0,v2_1,v2_2,v2_3}/` and
`lance-encoding/src/array_encoding/{logical,physical}/` plus a new `strategy.rs`.

Two more encoder-facing breaks rode along: `MiniBlockCompressor::compress` gained a
`MiniBlockCompressionContext` parameter (#8038, `v10.0.0` - "It intentionally changes no codec selection or
persisted bytes"), and `DataBlockBuilder::append` became fallible with `DataBlockBuilderImpl`
made private (#8172), so malformed variable-width offsets now return `Error::CorruptFile`
instead of panicking or yielding garbage - a file that previously "read" may now error.

**Published vs tagged.** crates.io carries finals only: `lance 15.0.0` (2026-11-30) is the newest,
after `14.0.3` (2026-11-15), and `lance-protos` and `lance-table-runtime` first appear there at
15.0.0. **`14.0.0` is not on crates.io** (its publish failed on a `[patch.crates-io]` git pin,
removed by #10364), so the Rust floor of the v14 line is `14.0.1` while PyPI starts at `14.0.0`.
**No beta or rc is published** to crates.io; those tags exist in git only (beta wheels go to
fury.io), so building against `v17.0.0-beta.4` means a git dependency, not a registry one.

**Building.** Since #10216 (in `v15.0.0`) **default Rust builds no longer invoke `protoc`**: the
generated protobuf modules are checked into their crates and regenerated by a standalone tool
(`cargo run --locked --manifest-path protos/codegen/Cargo.toml`, CI runs it with `--check`); only
`rust/lance-linalg/build.rs` remains. The `protoc` feature names survive for compatibility and now
only forward to the optional Substrait path (`protoc = ["lance-datafusion/protoc"]`,
`rust/lance/Cargo.toml:176`); the Python and Java bindings enable `substrait`, so building them still
needs `protoc`. **On the v14 line** six crates compile protobufs in `build.rs`, so a real `protoc`
must be reachable. A toolchain-manager `protoc` *shim* can fail there even when `protoc` works in
your shell: build scripts run from the dependency's source directory in the cargo registry, outside
your project's tool-version pin file. Point `PROTOC` at a real binary.

**`error[E0275]: overflow evaluating the requirement` (field-observed, v7-v12).** Embedding Lance
async futures (e.g. `add_columns`) inside larger futures can push `Send`-bound trait solving past
rustc's default recursion limit of 128 - reported on x86_64-linux CI but not aarch64-darwin
locally, so it can pass on a laptop and fail in CI. Fix with `#![recursion_limit = "256"]` at the
crate root, or erase the type by boxing the future (`Box::pin(...)`).

---

## 3. File format

### 3.1 Versions

The file format has one major.minor version: the major changes when the container changes,
the minor when only the encoding strategy changes (`docs/src/format/file/versioning.md:3-5`).
The footer stores `u16` major and `u16` minor (`protos/file2.proto:90-91`).

| Version | Min Lance | Status | Description (`docs/src/format/file/versioning.md:18-26`) |
|---------|-----------|--------|-------------|
| `0.1` (`legacy`) | any | deprecated; docs say "no longer writable", but the code still creates it with a warning (#9476) | Initial Lance format |
| `2.0` | 0.16.0 | stable | Removed row groups; null support for lists, fixed-size lists, primitives |
| `2.1` | 0.38.1 | previous default | Adaptive structural encodings; better integer/string compression; nulls in struct fields; better nested random access |
| `2.2` | - | **current default** (`stable`) | Map type, Blob v2, `VariablePackedStruct`, larger mini-blocks |
| `2.3` | - | **spec frozen in v16** (#12246), code still treats it as unstable (`next`) | Independent **planar layout** (structure plane plus value plane, own `encodings_v2_3.proto`; 3.3) with **sparse structure**, generic block codecs, ALP, Pcodec, AxisDelta, integer and shifted bitpacking, 128-bit bitpacking (3.4), `decimal:32`/`decimal:64`. **2.3 files written by `v15.0.0` or earlier are unreadable from v16** |

`stable` resolves to **2.2** as of `v12.0.0-beta.15` (#8657); `next` resolves to the latest
unstable version. The enum declaration order is
`Legacy, V2_0, V2_1, Stable, V2_2 (#[default]), Next, V2_3`, with `Stable => 2.2` and
`Next => 2.3` (`stable_file_version()` / `next_file_version()` at
`rust/lance-file/src/version.rs:44-51`, byte-identical at `v15.0.0`, `v16.0.0-rc.3` and this tag -
the module **moved out of `lance-encoding` in v11**, PR #8026, with no re-export). There is no 2.4
variant: `data_storage_version="2.4"` fails with "Unknown Lance storage version: 2.4".

**Creating a 0.1 dataset now warns** (#9476, `v15.0.0-beta.8`): "Creating a dataset with the
legacy storage version (0.1). This format is extremely old and does not achieve the same
performance as newer versions. Support for writing this version will be removed in an upcoming
release" (`rust/lance-file/src/version.rs:20-23`), logged only at creation, not on appends to an existing legacy
dataset. The docs table already says 0.1 "is no longer writable"
(`docs/src/format/file/versioning.md:20`) - the code disagrees, so a `legacy` write still
succeeds today.

`#[default]` moved from `V2_1` to `V2_2` in the same PR, and the default reaches new datasets
through `impl Default for DataStorageFormat { fn default() -> Self { Self::new(stable_file_version()) } }`
(`rust/lance-table/src/format/manifest.rs:905-908`). Upstream's framing was that the code lagged
the intent: "Lance 2.2 is the current stable file format, but the centralized release policy and
enum default still resolve new datasets to 2.1." `docs/src/format/file/versioning.md` still
describes `stable` only as an "Alias for the default version for new datasets in the Lance release
you are running", so read the code, not the table, for what `stable` means at a given tag.

Two consequences that surprise readers: (1) **`next` resolves to 2.3, not 2.2** - writing with
`next` produces a 2.3 file; (2) the code does **not** flag 2.2 as unstable, and now writes it by
default.

**2.3 is stable on paper, unstable in the code.** The format vote #12246 (v16) removed the
"unstable" markers from `encodings_v2_3.proto`, `encoding.md` and the version table and froze the
grammar. The code did not follow: `is_unstable()` is still `matches!(self, Self::V2_3)`
(`rust/lance-file/src/version.rs:192-194`), a 2.3 writer still logs "You have requested an unstable
format version. Files written with this format version may not be readable in the future!"
(`versions/v2_3/mod.rs:142-149`), and `guide/read_and_write.md:1912` still says "V2.3 is currently
unstable". The PR's plan is a follow-up that marks `V2_3` "as stable opt-in while keeping `V2_2` as
the default write version during the 3-month compatibility window"; it is not in this tag. Nothing
gates a write: `"2.3"` or `"next"` just works, with no env variable.

**Do not carry 2.3 files across the v15/v16 line, in either direction.** `v15.0.0` writes the
pre-freeze grammar; #11828 and #12246 then moved fields and tags on purpose. Checked with wheels: of
18 column shapes written as 2.3 by pylance 15.0.0, both 16.0.0rc3 and 17.0.0b4 fail on 14, including
plain ints, floats, strings, lists, structs, small vectors and Decimal128, and 15.0.0 fails on the
same 14 written by either. Always an error, never wrong values (`Planar chunk declares 0 value
buffers, codec requires 1`, `Chunked dictionary must contain at least one item`,
`OutOfLineBitpacking is missing its packed width`). 16.0.0rc3 and 17.0.0b4 read each other's 2.3
files; v16 betas before `rc.1` predate the freeze. Before upgrading, rewrite 2.3 data to 2.2 **with
the release that wrote it**: `compact_files(data_storage_version="2.2")` skips a lone fragment, so
check every `DataFile` version afterwards or rewrite the table. In the same test 2.0-2.2 files read
correctly both ways across all of these and 14.0.3.

`LanceFileVersion` and `ConcreteFileVersion` have no `PartialOrd`/`Ord` (dropped in #8027/#8028), so
never compare versions by order. **Sparse structure** represents flat or nested Arrow structure
directly as slot-domain mappings instead of dense repetition/definition events;
`structural-encoding` accepts `miniblock`, `fullzip`, or `sparse` (`sparse` requires 2.3).

**Sparse selection is a writer policy (auto since v10, PR #7756; planar since `v14.0.0-beta.22`).**
Sparse is not opt-in only. Under the planar layout the writer picks the structure and value
planes independently, and the spec now states the current policy: "The current writer uses
sparse structure for an explicit `sparse` request with nontrivial structure, dense
structural-budget overflow, complex constants, structural-only pages, and mostly-null wide
values. Trivial all-valid pages remain dense. Narrow sparse values use chunked storage; wide
values use zipped storage" - and "Codec selection is a writer policy, not a reader restriction"
(`encoding.md:410-414`). So an explicit `sparse` request no longer forces sparse on every page:
the field-metadata table now reads "Select a structural policy; `sparse` requires Lance 2.3 and
retains canonical dense all-valid pages" (`encoding.md:1527`; it read "Force a structural
encoding" before). Only the 2.3 writer can produce sparse structure; the 2.1 and 2.2 writers wire
`PrimitivePageEncoding::reject_sparse()`, which never auto-selects and errors on an explicit
`sparse` request (`rust/lance-file/src/versions/v2_1/mod.rs:131`, `v2_2/mod.rs:127`). Leaving
the key unset does not mean "never sparse".
The default storage version became 2.1 in Lance 5.0.0 (`docs/src/guide/migration.md`), and 2.2
as of `v12.0.0-beta.15` (#8657); 2.2 is required for the Map type and Blob v2. Selected
per-dataset via `data_storage_version` - which, **as of the `v12.0.0` final, is no longer fixed
at creation**. It is the write-time default, not a description of the dataset: "The dataset's
`data_storage_version` property is the default for writes that omit a target, not a summary of
its existing files. Create and overwrite establish this default; append, update, merge-insert,
and compaction do not change it." An existing V2 dataset accepts `"2.0"`, `"2.1"`, `"2.2"` or
`"2.3"` per operation "without rewriting the other files", so one dataset can carry several exact
V2 versions at once and "each DataFile's version is authoritative for decoding". **V1 and V2
still cannot be mixed.** The capability is gated on the paired
`FLAG_MIXED_DATA_FILE_VERSIONS` bits (section 7), which the commit sets automatically - "there is
no separate activation API" - and which never clear afterwards.

Compaction can retarget versions by copying rather than reencoding: "`try_binary_copy` falls back
to reencoding when inputs are ineligible; `force_binary_copy` rejects them", and a persistent
target can be set with the `lance.compaction.data_storage_version` table-config key. Before any
of this, upgrade every reader and writer: "Drain, restart, or fence writers that opened the
dataset using an older release" - the flags cannot fence an older writer retroactively.

**A FixedSizeList whose inner values are all null is a two-way compatibility fence** (#9130,
`v12.0.0`). Before the fix, `FSL<2> = [[NULL, NULL], [NULL, NULL]]` - each list non-null, every
*element* null - was stored with `bits_per_value=0`, and no reader of the time could open it. A
fixed reader opens such an old file, but **the lists come back null**, not as lists of nulls (seen
with 15.0.0 and 17.0.0b4 on files from 11.0.0), so rewrite from source if the difference matters.
The other way, files with this pattern from a fixed writer make old readers "panic rather than
returning an error". The docs date the fix to "Lance 11.1.0"
(`docs/src/format/file/versioning.md:36-56`), which was never released: read it as `v12.0.0`.

### 3.2 Container layout

A `.lance` file, top to bottom (`docs/src/format/file/index.md:123-161`, `protos/file2.proto`):

1. **Data pages** - sector-aligned data buffers.
2. **Column metadata** - one standalone protobuf `ColumnMetadata` per column. A subset of
   columns can be read without reading all metadata (column projection).
3. **Column metadata offset table** - position + size per column.
4. **Global buffers offset table** - position + size per global buffer (file schema, file
   indexes, column statistics).
5. **Footer** (fixed-size) - offsets to the above, column/buffer counts, `u16` major + `u16`
   minor version, magic `"LANC"`. All fields little-endian.

**No row groups.** "Unlike similar formats, there is no 'row group' concept, only pages. We
believe the concept of row groups to be fundamentally harmful to performance"
(`docs/src/format/file/index.md:55-56`). A disk page holds rows for a single column; each
column has its own page count. Default recommended page size is 8MB. A reader can split a
file at any row boundary via partial page reads with minimal read amplification - the unit of
parallelism is decoupled from physical layout.

Buffers are referenced by absolute offset, aligned to 64 bytes (SIMD) or 4096 (direct I/O).
The file container has **no type system** - columns are integer-indexed; the schema lives in
a global buffer and the file format is unaware of it. Encodings are extensions, designed to
be added/removed without recompiling the reader.

### 3.3 Structural encoding (2.1)

A structural encoding "breaks the data into smaller units which can be independently
decoded" and encodes structure (struct/list validity, list offsets) via **repetition and
definition levels** - one combined buffer instead of separate validity bitmaps and offset
arrays, to avoid multiple IOPS (`docs/src/format/file/encoding.md:47-70`). Note: Lance uses
**0 for the inner-most item** (Parquet uses 0 for the outer-most).

Data types and layouts are orthogonal. For **2.1 and 2.2** the top-level
`lance.encodings21.PageLayout` has four page types (`protos/encodings_v2_1.proto:213-225`), listed
below; since #9922 (`v14.0.0-beta.22`) that schema "contains only stable layouts and codecs. Sparse
planes, Range, and MonotonicDelta belong to 2.3" (`docs/src/format/file/encoding.md:58-61`), so the
old `sparse_layout = 5` arm is gone.

**2.3 uses a planar layout instead** (#9920, `lance.encodings23.PlanarLayout` in
`protos/encodings_v2_3.proto:11-41`, which does not import the 2.1 proto). Every primitive page
carries two required planes: a **structure** plane (`dense` rep/def layers, or `sparse` slot-domain
mappings) and a **values** plane (`chunked` mini-blocks with an optional dictionary, `zipped`
individually addressable values, `indexed` sparse slot indices into a zipped dictionary (binary/string leaves only, #9925),
`constant` one inline 1-32 byte scalar, or `none`). Sparse chunks may omit slots with no value
(#12629), and dense pages may pack the repetition index (#11860). Dense chunked and zipped values keep
the u32 mini-block and full-zip physical grammars; matching codec names across the two packages "do not
imply that their allowed compositions are interchangeable" (`encoding.md:347-414`). Blob v1
binary pages are not part of the 2.3 grammar; Blob v2 descriptors use ordinary planar pages.

The 2.1/2.2 page types:

- **Mini-block** - default for "smallish" types (integers, floats, booleans, small strings).
  Data split into mini-blocks of a power-of-two value count, each <32KiB compressed; reading
  any value reads the whole block, so blocks are kept small. Rep/def levels are sliced into
  the blocks. A random-access metadata buffer (2 bytes/block in 2.1, 4 in 2.2 and 2.3) is loaded
  into the search cache at init time. Default 4096 values/block (`LANCE_MINIBLOCK_MAX_VALUES`), **tunable up to
  32k** via that env var since v8 (PR #7356), or per field with `lance-encoding:minichunk-size` (3.4). 2.2 adds larger chunks (>=64KB) via
  `has_large_chunk`.
- **Full-zip** - for larger values (e.g. vector embeddings) above a 256-byte cutoff. Rep/def
  levels and compressed buffers are zipped into one buffer; a per-row repetition index gives
  random access. Requires *transparent* compression (individual values indexable after
  compression).
- **Constant** - all visible values in the page are the same scalar; also the all-null case.
  Generalizes the old `AllNullLayout` for file version >=2.2.
- **Blob** - large binary values stored out-of-line; the page stores `(position, size)`
  descriptions. See 3.5.

**Search cache.** Random access needs encoding + page-location info; this forms an LRU
"search cache" loaded during an initialization phase, amortized over the reader's lifetime.
Cold full scans can skip loading it.

Semi-structural transforms applied before structural encoding: **dictionary encoding**
(decided per leaf value page, so `List<u32>` can dictionary-encode its values), **struct
packing** (row-major struct storage - `PackedStruct` for fixed-width children in 2.1,
`VariablePackedStruct` for variable-width in 2.2), and **fixed-size-list flattening**.

### 3.4 Compression

Compression schemes and the contexts they apply in (`docs/src/format/file/encoding.md:866-1505`):

| Scheme | Notes |
|--------|-------|
| Flat | Uncompressed fixed-width; bits-per-value need not be a multiple of 8 |
| Variable | Uncompressed variable-width (values + offsets) |
| Constant | One scalar repeated for the container's cardinality, no payload (block context, 2.1; per zipped value in 2.3) |
| Range | **2.3, block context only.** Metadata-only `u32`/`u64` arithmetic sequence: first value + positive step, value `i` = `start + step * i` |
| MonotonicDelta | **2.3, block context only.** Called `Delta` through `v15.0.0`; renamed in v16 (#11571, same oneof tag 15). Non-decreasing `u32`/`u64` sequence as first value + `n - 1` differences in a child block codec; checked prefix sums on read |
| Dictionary (block) | **2.3, block context only.** `u32` indices child + dictionary-items child (1-4096 items), payload framed as two `u64` lengths then both payloads |
| Bitpacking | Drops unused high bits. `InlineBitpacking` (per-chunk width, opaque) and `OutOfLineBitpacking` (fixed width, transparent). Widths 8-64; **2.3 adds 128-bit** (#6858, v16), so `Decimal128` stops costing 16 bytes per value (50k six-digit values: 803 KB on 2.2, 127 KB on 2.3) |
| IntegerBitpacking | **2.3, mini-block only** (#11584/#11838, v16). Frame-of-reference or delta residuals, up to 1024 integer or temporal values per chunk; the writer picks it without a setting |
| ShiftedBitpacking | **2.3, FixedSizeList leaf only** (#12374/#12395, v16). Drops constant-zero low bits as well as high ones, for example `f16` values widened to `f32`, and keeps a constant row stride |
| FSST | "The primary compression algorithm for variable-width data" - fast and transparent. 2.3 can also use it for dictionary items (`dict-values-compression=fsst`, #12620, v16) |
| RLE | Runs of identical values; applied when `run_count/num_values` < threshold (default 0.5) |
| ByteStreamSplit | Splits multi-byte values into per-byte streams; only helps if general compression also runs. 32- and 64-bit values; 2.3 adds 16-bit (#12395, v16) |
| ALP | **2.3, mini-block only** (#10267, `v15.0.0-beta.2`). Lossless float codec: maps finite-decimal f32/f64 values to integers via a base-10 exponent, bit-packs FOR or Delta, stores non-round-tripping values as exceptions (NaN payloads, signed zeros kept); f64 also tries the **ALP-RD** left/right split. `lance-encoding:alp` = `off`/`on`/`auto`, **`auto` is the 2.3 default** behind a 4.6 bits/byte-position entropy pre-gate; a page that would not shrink falls back to flat, so "ALP never enlarges data" (`encoding.md:1285-1405,1633-1654`, `rust/lance-encoding/src/compression.rs:317-344`). Best on prices, rounded sensor readings |
| AxisDelta | **2.3, per-value positions only** (#10240/#10242, `v15.0.0-beta.2`). Integer tensors (FSL of 8-64-bit ints): subtract the element `inner_stride` positions back along one axis, modulo the bit width, then general compression. Auto-sampled when `lance-encoding:compression` is `lz4`/`zstd` on a 2.3 writer; override with `lance-encoding:axis-delta` = `auto:<axis>` / `on:<axis>` / `off`. A random read still decodes one whole tensor (`encoding.md:1452-1475,1656-1667`, `docs/src/guide/arrays.md`) |
| Pcodec | **2.3, mini-block only, opt-in** via `lance-encoding:compression=pcodec` (level 0-12, default 8). Reads and writes work since `v15.0.0` for f16/f32/f64 and FSLs of them (#10618); v16 adds integers, temporals and Decimal128/256 (#12619). One pco standalone file per chunk, so a random read decodes a chunk. Any other type is an error, and so is asking for it on 2.2. Behind the default-on `pcodec` cargo feature of `lance-encoding`; without it reads fail with `NotSupported` (`encoding.md:1410-1450`) |
| General | Opaque back-referencing compressors: LZ4 and Zstandard, nothing else (`snappy` is rejected). Auto-applied in full-zip for values >=32KiB (`encoding.md:1502-1503`), since v16 only when a sample shrinks by 15% or more (#12381); otherwise opt-in |

**Generic block codecs (2.3 only, v14).** The 10-PR "generic block v5" stack is fully merged:
the root refactor #8324 was already in `v13.0.0`, and #8325-#8333 all first ship in
`v14.0.0-beta.9` (none in `v13.0.0`). The spec scopes it: "Generic block compression (including
Range, MonotonicDelta, block dictionary compositions and generic mini-block offsets) was introduced
in **Lance 2.3**. It is not part of the 2.0, 2.1 or 2.2 contracts" (`encoding.md:868-869`). A *generic unsigned block* is a
`CompressiveEncoding` descriptor plus zero or one payload buffer; the container supplies width
and cardinality, and the decoder accepts one composite root at most - a leaf (`Flat`,
`Constant`, `Range`, `InlineBitpacking`, `OutOfLineBitpacking`), `MonotonicDelta(leaf)`,
`General(Flat)`, `Rle(...)` or `Dictionary(...)` (`encoding.md:983-1065`; `Range range = 14;
MonotonicDelta monotonic_delta = 15;` in `protos/encodings_v2_3.proto:697-698`). Two consumers use it: sparse structural sequences (3.1) and variable-width mini-block
offsets.

**Compressed v2.3 mini-block offsets (#8331, labeled breaking).** "Starting with Lance 2.3, a
mini-block writer may instead encode the offsets as an independently decodable generic block when that
produces fewer complete serialized bytes" (`encoding.md:956-957`); the writer serializes both
forms and keeps the generic one only when strictly smaller - "A tie preserves the legacy bytes"
- and a `Flat` `Variable.offsets` descriptor still signals the legacy interleaved form. #8331:
"Lance 2.0-2.2 writers and readers keep their existing bytes and selection behavior", but
"Stable readers reject the new descriptors, including generic offsets expressed with existing
codec tags". So a 2.3 file with string/binary columns written by `v14.0.0-beta.9`+ is
unreadable by `v13.0.0` - expected for `next`, but do not hand such files to a stable reader.

Configured via field metadata (`docs/src/format/file/encoding.md:1507-1527`): keys
`lance-encoding:compression` (`lz4`/`zstd`/`none`/`fsst`, plus `pcodec` on 2.3),
`:compression-level`, `:minichunk-size` (byte target), `:rle-threshold` (default 0.5), `:bss` (`off`/`on`/`auto`), `:general`
(`off`/`on`), `:alp` (2.3), `:axis-delta` (2.3), `:packed`, plus dictionary tuning
(`:dict-divisor`, `:dict-size-ratio`, `:dict-values-compression`). Compression sub-crates:
`fsst` (`rust/compression/fsst`) and `lance-bitpacking` (`rust/compression/bitpacking`, a
vendored copy of spiraldb/fastlanes). `lance-encoding` default features: `lz4`, `zstd`,
`bitpacking`, `pcodec` (`rust/lance-encoding/Cargo.toml:57`).

**`minichunk-size` is enforced since v16** (#11576). 2.2 and 2.3 honor it for fixed-width values up to
32,768 values per chunk. On **2.1 a fixed-width target above 8186 bytes is now an error**; `v15.0.0`
used its default chunking (and warned only from 32 KiB), so a schema carrying a 32 KiB hint stops writing.

**`lz4` on the per-value path silently becomes `zstd` on 2.1/2.2** (#10524, documented in
`v15.0.0-beta.9`). Pages containing a value larger than 32 KiB are compressed one value at a time (full-zip), and
"In the stable 2.1 and 2.2 formats that per-value path honors only `zstd`: an `lz4` request on
such a column falls back to the default `zstd`, because released readers cannot decode nullable
`lz4` full-zip pages, and the writer logs a warning. Lance 2.3 honors the requested scheme"
(`docs/src/guide/data_types.md:34-44`). The same guide measures level 1 compressing large
text/JSON as well as the default level 3 at roughly twice the speed.

**Dictionary pages are capped at 8 MiB** (#9939, `v14.0.0-beta.22`, so in `v14.0.0`): field
metadata `lance-encoding:dict-max-size` (`DICT_MAX_SIZE_META_KEY`,
`rust/lance-encoding/src/constants.rs:41`) bounds a variable-width dictionary; a page over budget
falls back to the regular structural encoding. The motivation was read amplification: a reader
loads a page's dictionary whole on first touch, and on a 2.1 table of ~50 KB JPEG thumbnails
"A single-row take that landed in one of them read 95 MB over 6 requests". The new key is not in
the encoding spec's config table yet (the PR left the docs row for a format-vote follow-up), and
existing oversized dictionary pages stay until the data is rewritten.

**More 2.2 pages become dictionaries after an upgrade**, in the unchanged 2.2 encoding: v16 retries
pages whose sample looked ambiguous within fixed bounds (#11626; `LANCE_ENCODING_BOUNDED_DICT=0` turns
it off), and v17 adds 32-bit fixed-width types (#12951). In a test, 50k prices went from 396 KB to
164 KB on 2.2 and 15.0.0 still read them.

**RLE-compressed mini-block dictionaries were unreadable** (#10145, `critical-fix` in the
`v14.0.0` release notes, `v14.0.0-beta.22`). The 2.2/2.3 block compressor can pick RLE for a
page's dictionary values (merged dictionary batches with repeated entries), and the write
succeeded, but "every subsequent scan of the resulting file failed with: `Invalid user input:
Unsupported mini-block dictionary encoding: Rle(...)`". The fix is **read-side only**: upgrade
the reader to `v14.0.0`+; the files are valid and need no rewrite.

**Two more read-side fixes where an old reader can return wrong values.** #10669 (`critical-fix`,
`v15.0.0`): writers before 13.0.0 could put a zero control byte before each value of a full-zip page;
older readers fail on variable-width columns and "fixed-width columns read shifted values". #12287
(v16): on 2.1+ files, `lance-encoding:packed` on a list, fixed-size-list or map field shifts the
reader's column mapping, so projecting a later column can return its neighbour's data.

The encoding strategy "tends to evolve more quickly than the file format itself"
(`encoding.md:3-4`); several layout details are explicitly marked as likely to change (the
FSST per-page symbol table, full-zip value-size encoding, constant-layout rep/def storage).
Only **1-dimensional random access** is currently supported.

### 3.5 Blob encoding

Blob page layout stores large binary values out-of-line (`docs/src/format/file/encoding.md:784-812`).
The disk page holds a struct array of `(position, size)` descriptions; actual bytes live in
external buffers. Validity is smuggled into the description: `size==0 && position==0` =
empty; `size==0 && position!=0` = null. Recommended only when one IOP per value is justified
(values >=1MiB).

**Blob v2** (`lance.blob.v2` extension type) is the path for file format >=2.2. Since #9459
(in `v13.0.0`) legacy `lance-encoding:blob` metadata is **no longer rejected** by the dataset
writer for >=2.2: "dataset writers also accept legacy blob-marked binary inputs and convert them
to Blob v2 before encoding" (`docs/src/guide/blob.md:150-152`; table `:154-157`). Only a lower-level
*file* writer handed legacy metadata still errors (`docs/src/guide/blob.md:896-898`). And a 2.0/2.1 table can
take Blob v2 **without a rewrite**: "Append with `data_storage_version="2.2"` to start writing
Blob v2 into an existing `2.0` or `2.1` dataset ... No separate upgrade operation or
historical-payload rewrite is required" (`blob.md:162-165`), riding the mixed-data-file capability
(3.1). The first v2 commit promotes the column's snapshot schema; descriptor scans then return
the v2 `kind, position, size, blob_id, blob_uri` struct for every fragment, with old payloads as
Inline descriptors (`blob.md:167-173`) - consumers that read descriptor fields by position must
adapt. The table's default file version does not change, so later v2 writes and compaction need
an explicit 2.2+ target (`blob.md:179-182`).

**The logical Arrow schema became documented contract in v12** (#8929, `v12.0.0-beta.12`).
"A blob v2 field is tagged with `ARROW:extension:name = "lance.blob.v2"`", and writers accept
two logical struct shapes - Minimal and Complete (`blob.md:396-402`). The row-level invariants are
now spelled out: "Every non-null row must set exactly one of `data` and `uri`. For the complete
shape, `position` and `size` must either both be set or both be null, a range requires `uri`, and
an explicit range must have `size > 0`" (`blob.md:404-406`).

The guarantee that matters for round-tripping is preservation: "Lance preserves an accepted
logical shape, including child fields, nullability, and metadata, across create, append, and
merge-insert writes; descriptor scans still return the compact stored descriptor shape"
(`blob.md:409-411`). So the shape you write is the shape you read back - except through a
descriptor scan, which always yields the compact stored form.

**Five read paths** (`docs/src/guide/blob.md:9-12,575-593`). `read_blobs` is the **primary** API -
"For data loaders and batch processing that need complete byte payloads, use `read_blobs`" - it
returns `List[Tuple[int, Optional[bytes]]]` (`(row_address, payload)`) and "plans and executes
batched blob reads through Lance's scheduler." `take_blobs` returns lazy `BlobFile` handles for
streaming/seeking/partial reads (`with blob as f: f.read()`) - "Do not wrap `take_blobs` in your
own thread pool just to call `read()` ... Use `read_blobs` instead." **`read_blob_ranges`**
(v10) returns `List[Tuple[int, int, Optional[bytes]]]` for "selected byte ranges from multiple
rows without materializing complete blobs" (`blob.md:582`) and "accepts the same selector kinds
through its required `selector` argument" (`blob.md:592-593`).
**`lance.read_blob_files` / `read_blob_file_ranges`** (`v15.0.0`, #10171) do the same for handles you
already hold, skipping the per-call descriptor lookup.
`scanner(..., blob_handling="all_binary")` reads blob columns as Arrow binary columns in a scan
/ `pyarrow.Table`; `LanceTableProvider::with_blob_handling` is the DataFusion-side equivalent
(v10). The selector-taking APIs take **exactly one** of `ids` (logical row-id), `indices`
(positional within a snapshot), or `addresses` (physical, debug). A blob v2 column can mix
inline bytes, an external URI, an external URI slice (`Blob.from_uri(uri, position=, size=)`),
and null - enabling many payloads packed into one container file referenced by
`(position, size)` slices.

**Blob v2 fields nest** (v11): "Blob v2 fields can be nested inside structs and variable-length
lists. Blob-aware scans preserve the surrounding nested layout" (`docs/src/guide/blob.md:464-465`); inside a
`Map` or `FixedSizeList` the write is rejected since `v15.0.0` (#10612).
v11 also taught `FileFragment::update_columns` to handle blob-v2 columns via their descriptor
representation (#8344), and added `BlobFile.read_ranges(ranges) -> list[bytes]` (#8319) for
vectored reads - "The underlying physical reads may be reordered, coalesced, or split for
efficiency."

**Null selections are preserved (v10, BREAKING, PR #7903).** This is the change that triggered
the major bump. "Blob selection APIs preserve logical result cardinality. `read_blobs()` and
`take_blobs()` return one element per selected row, and `read_blob_ranges()` returns one element
per request. A null blob is returned as `None`; a valid empty blob remains a non-null empty
payload or zero-length `BlobFile`" (`docs/src/guide/blob.md:633-636`). Previously null blobs were
**omitted**, so any caller zipping results positionally against its inputs was silently
misaligned whenever a null appeared. Signature changes:

| Surface | Before | After |
|---------|--------|-------|
| Rust `take_blobs` / `_by_addresses` / `_by_indices` | `Result<Vec<BlobFile>>` | `Result<Vec<Option<BlobFile>>>` (`rust/lance/src/dataset.rs:1888,1924,2018`) |
| Rust `ReadBlob::data`, `ReadBlobRange::data` | `Bytes` | `Option<Bytes>` (`rust/lance-table-runtime/src/blob/read.rs:77,139`) |
| Python `take_blobs` | `List[BlobFile]` | `List[Optional[BlobFile]]` |
| Python `read_blobs` | `List[Tuple[int, bytes]]` | `List[Tuple[int, Optional[bytes]]]` |
| Java `takeBlobs` | non-null elements | "null blob values are represented by null elements" |

Related v10 blob fixes: `merge_insert` no longer crashes with a `LargeBinary vs Struct schema
mismatch` when the source omits blob columns (PR #7615); storage-2.1 compaction no longer
surfaces a surviving null as a valid zero-length descriptor (PR #8070) and no longer classifies
an inline blob with `position=0/size=0` as null (PR #7965); blob selection by stable row ID no
longer drops deleted/unknown IDs or misattributes bytes to the wrong `request_index` (PR #8003).

**Auto-tiering.** Blob v2 tiers payloads by size: **64 KiB inline / 4 MiB dedicated**
(`rust/lance-table-runtime/src/blob/thresholds.rs:13-14`, `INLINE_MAX = 64 * 1024`,
`DEDICATED_THRESHOLD = 4 * 1024 * 1024`, unchanged since #5406 / #5413). The guide now agrees - "by
default it keeps payloads up to 64 KiB inline, packs payloads over 64 KiB and up to 4 MiB into
shared `.blob` sidecars, and gives payloads over 4 MiB their own dedicated `.blob` file"
(`docs/src/guide/blob.md:886`) - since #9538 (`v13.0.0-beta.14`, so in `v13.0.0`); earlier
docs said 16 KiB / 2 MiB, which never matched the code. The blob column avoids the
row-rewrite write amplification that inline binary incurs on compaction/update. The cutoffs are
**per-column configurable** (PR #7269): field metadata `lance-encoding:blob-inline-size-threshold`
/ `lance-encoding:blob-dedicated-size-threshold` (Python `inline_size_threshold` /
`dedicated_size_threshold`), plus `lance-encoding:blob-pack-file-size-threshold`
(`rust/lance-arrow/src/lib.rs:70`; Python `blob_pack_file_size_threshold` on `write_dataset`,
PR #7322) which caps how large a shared packed `.blob` file grows before a new one starts (default 1 GiB).
Appends that specify a different threshold than the existing column are **rejected**, not
silently ignored.

**Managed blobs are the default for new Blob v2 tables since v16** (#12694; not in `v15.0.0`).
Out-of-line payloads live in independently named `_blobs/<uuid>.blob` objects with descriptor
`kind = 4` (relative to the table base) or `kind = 5` (explicit registered base), so compaction moves
descriptors without copying bytes. Creating a 2.2 or 2.3 table with a Blob v2 column, or with legacy
blob-marked binary, now records schema metadata `lance.blob.managed = "true"` and sets the paired,
**sticky** `FLAG_MANAGED_BLOBS = 1 << 14` (`rust/lance-table/src/feature_flags.rs:112`,
`enable_managed_blobs_for_new_table` at `:907`). Consequences:

- **`v13.0.0` and earlier can never open such a table**: the flag survives later writes, restores,
  dropping the column and setting the key back to `"false"`. 14.0.3 and 15.0.0 read it.
- Code that inspects raw descriptor `kind` must accept 4 and 5 next to 0-3.
- To opt out, put `lance.blob.managed = "false"` in the schema metadata **when creating** the table;
  you get Inline/Packed/Dedicated as before.
- Existing tables without the key are untouched: appends, overwrites and compaction keep Packed and
  Dedicated sidecars until you commit `"true"` (`docs/src/guide/blob.md:184-242`). Upgrade every client
  that runs maintenance first: older clients, "including v11.0.0", can run cleanup through old handles
  or unflagged snapshots and "delete adopted sidecars that newer snapshots still reference".

`v14.0.0-beta.4` .. `beta.13` also activated it on any Blob v2 write (fixed by #9891); **do not pin
them**. Between `v14.0.0-beta.14` and `v15.0.0` it needs the explicit `"true"`, whatever the v14 docs
say. Deletes leave dead ranges in shared packs: `ds.optimize.evacuate_blob_packs()` repacks them, and
`force=True` purges at the current head only (v17, #12734, #13210).
From v16 a base nested inside the table root is rejected for managed payloads, and cleanup refuses to
run on a table that already uses one (#12710). For explicit sharing,
`LanceFileSession(uri).open_managed_blob_writer()` writes one payload for many rows (#10233,
`docs/src/guide/blob.md:298-388`). The Blob v2 contract is `docs/src/format/table/blob.md`.

### 3.6 Exact file identity: `ConcreteFileVersion` (v10; relocated in v11)

v10 split the file-version type in two (PR #7879). `LanceFileVersion` remains the user-facing
type carrying release *selectors* - `stable`, `next` - while `ConcreteFileVersion` is "the exact
persisted identity of a Lance file format ... this type cannot represent release selectors such
as `stable` or `next`. **Exact versions deliberately have no ordering because format
capabilities are not implied by release order.**" Variants: `V1, V2_0, V2_1, V2_2, V2_3`.

**In v11 both types live in `rust/lance-file/src/version.rs`** - `LanceFileVersion` at `:58`,
`ConcreteFileVersion` at `:158`. `lance-encoding::version` was deleted outright (PR #8026) with
no re-export, on the rationale that "`Stable` and `Next` are file-writing selectors, not
encoding mechanisms". A crate that reached `LanceFileVersion` through `lance-encoding` alone no
longer compiles and must add a `lance-file` dependency. Two methods were **removed** from
`LanceFileVersion` back in v10 (BREAKING): `try_from_major_minor` and `to_numbers`; their job
moved into `ConcreteFileVersion`'s persisted codecs.

`ConcreteFileVersion` also spread outward in v11: `FileReader::version()` and
`determine_file_version` now return it, `WriteParams::storage_version_or_default()` returns it, and
the whole reader/writer construction path is typed on it (2.1).

Manifest version strings reject aliases: "Public selector aliases such as `legacy`, `0.3`,
`stable`, and `next` are intentionally rejected because manifests only store canonical exact
versions" (`rust/lance-file/src/version.rs:198-199`).

The `DataFile` wire mapping is now a locked contract (`rust/lance-file/src/version.rs:222-248`). Encode is exact;
decode accepts a wider set for historical files:

| Version | Encodes to | Decodes from |
|---------|-----------|--------------|
| `V1` | `(0,2)` | `(0, 0..=2)` |
| `V2_0` | `(2,0)` | `(0,3)` or `(2,0)` |
| `V2_1` | `(2,1)` | `(2,1)` |
| `V2_2` | `(2,2)` | `(2,2)` |
| `V2_3` | `(2,3)` | `(2,3)` |

Note the dual representation of 2.0: the **standard footer** encodes it as `(0,3)` while the
**embedded / self-described footer** uses `(2,0)`, and both are now pinned by checked-in
byte-exact fixtures with SHA-256 locks - "The compatibility tests require each stable writer to
reproduce its fixture byte-for-byte and each reader to open and read the baseline file"
(`rust/lance-file/test_data/exact_versions/README.md`, PR #8019). 2.3 is still excluded
from the fixture set ("V2.3 is unstable"). Existing wire mappings, legacy empty-manifest recovery,
reader compatibility, and mixed-version rejection are otherwise unchanged.

A related policy note now lives in the repo's `AGENTS.md`: legacy is frozen - "Implement new
features in the current format and write paths. Do not extend legacy writers, retrofit new
capabilities into legacy readers, or reuse legacy implementations as the foundation for new
code" (PR #8039).

---

## 4. Data types

Lance supports the full Apache Arrow type system; Arrow types auto-map to Lance's internal
representation (`docs/src/guide/data_types.md`).

- **Primitive** - `Boolean`; `Int8/16/32/64`; `UInt8/16/32/64`; `Float16/32/64`;
  `Decimal128`, `Decimal256`; `Decimal32`, `Decimal64` (**file format 2.3+, v16**, below); `Date32`, `Date64`; `Time32`, `Time64`; `Timestamp` (with
  timezone); `Duration`.
- **`Decimal32` / `Decimal64`** (#11593/#11594, v16; `v15.0.0` errors "Unsupported data type") need a
  table created with `data_storage_version="2.3"`; on 2.2 the write is refused. The first such column
  sets the paired, sticky `FLAG_DECIMAL32_AND_DECIMAL64` (`1 << 23`), so older clients cannot open the
  table again even after the column is dropped (`docs/src/format/table/schema.md:70-94`). Java reads
  them widened to `Decimal128`.
- **String/binary** - `Utf8`, `LargeUtf8` (64-bit offsets), `Binary`, `LargeBinary`,
  `FixedSizeBinary(n)`.
- **Nested** - `Struct` (arbitrarily nestable; 2.1 added null support in struct fields),
  `List` / `LargeList` (variable-length), `Map(K,V)` (**requires file format 2.2+**).
- **FixedSizeList** - the recommended type for fixed-dimension vector embeddings; optimized
  for columnar storage, SIMD distance computation, and vector indexing. Best practice:
  dimensions divisible by 8.
- **JSON** (`lance.json` extension type) - stored internally as **JSONB** (binary JSON),
  read back as Arrow's JSON type. Query functions: `json_extract` (JSONPath), `json_get`
  (returns JSONB for chaining), `json_get_string/int/float/bool`, `json_exists`,
  `json_array_contains`, `json_array_length`. Indexable: a scalar index on a JSON path, or an
  inverted (FTS) index over JSON contents (`docs/src/guide/json.md`). **The accessor decides
  whether a scalar index is used**, and a miss is a silent full scan (section 11): the four typed
  `json_get_*` accessors match an index on the same path literal; `json_extract` equality and `IN` on
  a canonical JSON literal do since v16 (#11651), but not in v13-`v15.0.0`; `json_extract_string/int/
  float/bool` (typed JSONPath, new in v16, #11127) "do not use a JSON index".

  **The on-disk JSONB encoding has no merged spec.** #9194 added `docs/src/format/table/jsonb.md`
  (it was in the `v14.0.0-beta.14` mirror), but #9889 reverted it in `v14.0.0-beta.15`: "#9194 was
  auto-merged even though its `format-spec-vote` check had been vetoed by a PMC member, so it is
  being reverted first. The change will be resubmitted in a new PR so it can go through the
  format vote again." The resubmission, #9905, is still open (2026-12-24), and `format/table/schema.md` lost
  its "JSON Type" section with the revert - the type table now only says `json` is "JSON-encoded
  data stored as binary" (`docs/src/format/table/schema.md:209`). So the bytes are defined by the
  vendored `lance-jsonb` crate alone (section 2, #9534, still in the workspace); "The persisted
  layout is unchanged", the one behavior delta being that JSONPath arithmetic on
  decimal-encoded input "keeps a decimal result instead of converting it to `f64`".

  The Rust helpers live in **`lance_arrow::json`**, not `lance::arrow::json`: the `lance` facade
  has an unrelated same-named submodule for schema serialization, so the obvious import path
  compiles as a different thing or fails to resolve. `json_field`, `encode_json` (JSON text ->
  JSONB on the write side) and `decode_json` (read side, called by `to_logical_stream`) are at
  `rust/lance-arrow/src/json.rs:172,416,429`. Two Rust API breaks touch this path: since #9534
  (v14) `lance_arrow::json` exposes `lance_jsonb` types (`OwnedJsonb`, `JsonPath`) instead of
  `jsonb` types; and #9479 (`v13.0.0`, labeled breaking) replaced
  `lance_index::scalar::inverted::json::JsonTextStream::new` with "the fallible `try_new`, which
  rejects a column that does not hold JSON", and removed `jsonb_to_json` "in favor of
  `JsonValues::to_text`". #9479 also makes FTS tokenize Arrow JSON text (`arrow.json` over
  `Utf8`) as JSON, but "An FTS index records its tokenizer when it is created, so existing
  indices keep theirs."
  **JSON functions work in projections**, not only in filters: `to_table(columns={"age":
  "json_get_int(data, 'age')"})`. It already works in 14.0.3 and 15.0.0; the guide called them
  filter-only until v17 corrected it (#13013). `json_get_string` and friends and `json_extract_*`
  return native types, `json_extract` returns JSON text with the quotes, `json_get` raw JSONB
  (`docs/src/guide/json.md:445-491`).
- **Blob** (`lance.blob.v2` extension type) - large binary objects, lazy file-like loading
  (section 3.5). Blob v2 needs file format **2.2+**, which is the default (`stable`) for new
  datasets since `v12.0.0-beta.15`. An existing 2.0/2.1 table does **not** need a rewrite (#9459,
  `v13.0.0`): append with `data_storage_version="2.2"` and the column mixes legacy and v2 files
  (3.5). The "Rewrite to a New Blob v2 Dataset" procedure (`docs/src/guide/blob.md:839-844`) is
  now "optional for `2.0` / `2.1` tables"; only file format `0.1` tables "still require a rewrite
  to move into the `2.x` family". Troubleshooting is at `blob.md:888`.
- **Variant** (`arrow.parquet.variant`, Rust, `v15.0.0`, #10739) - writers accept canonical and already
  shredded Variant arrays and store the children as columns; there are no Variant SQL functions and no
  automatic shredding (`docs/src/guide/data_types.md:363-424`).
- **ML extension arrays** (`docs/src/guide/arrays.md`) - `BFloat16` (16-bit ML float,
  `lance.arrow.BFloat16Array`), `ImageURI`, `EncodedImage` (jpeg/png on disk),
  `FixedShapeImageTensor`.
