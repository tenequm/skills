# Lance changelog - v7 -> v17 (section 14)

Part of the Lance v17 reference (`lance-format/lance@v17.0.0-beta.4`; stable pin `v15.0.0`).
Citations are `path:line` relative to the repo root; build a permalink as
`https://github.com/lance-format/lance/blob/v17.0.0-beta.4/<path>`. Each delta section cites the
tag current when it was written; line numbers drift between tags - treat them as approximate. Cross-references written as "section N" use the original
16-section numbering; `lance-reference.md` maps every number to its file.

**Release-line shape.** The major is bumped by a bot, not a human: `ci/publish_beta.sh:66,81`
re-roots at `MAJOR+1` whenever any PR since the release root carries the GitHub
`breaking-change` label (`ci/check_breaking_changes.py:33`). The marker is the **label**, not a
conventional-commit `!` - of the 13 labeled PRs in the v11 window (#8024, #8025, #8026, #8027,
#8028, #8051, #8095, #8159, #8172, #8188, #8206, #8347, #8360) only two carry `!` in the
subject. It has now fired on two
consecutive lines: `9.1.0-beta.*` -> `10.0.0-beta.*` (2026-07-23), then `10.1.0-beta.*` ->
`11.0.0-beta.*` (2026-08-05, `649076df1 chore: bump to 11.0.0-beta.1 based on breaking change
detection`). So **neither `v9.1.0` nor `v10.1.0` was ever released**, and `v10.1.0-beta.2` is
the direct ancestor of `v11.0.0-beta.1`, one bump commit apart. The re-root renumbers in place:
`release-root/10.1.0-beta.N` and `release-root/11.0.0-beta.N` point at the same commit
(`ee0a60d0c`), both recording `Base: 10.0.0-rc.1`.

**`v10.0.0` final was tagged on 2026-08-08** - an annotated, PGP-signed tag ("Release version
10.0.0") on `release/v10.0`, one commit past `v10.0.0-rc.3` (2026-08-02). That branch forked at
`v10.0.0-beta.7` and took one substantive backport (`10d0c9f2e fix: backport encoding and FTS
fixes to release/v10.0`, #8146). It is **not** an ancestor of `main` - finals are cut on
`release/vX.Y` branches, so that is normal. `v10.0.0-beta.7` **is** an ancestor of
`v11.0.0-beta.16`, but `v10.0.0-rc.3` and `v10.0.0` are not.

**`v10.0.0` is the stable pin** (2026-08-08, superseding `v9.0.1`), and it is what GitHub
Releases marks `Latest`. `v9.0.1` (2026-08-06, superseding `v9.0.0`, 2026-07-24) shipped with
five sibling patch finals that day - `v8.0.1`, `v7.1.0`, `v6.1.0`, `v4.0.2`, `v3.0.2` - each on
its own `release/vX.Y` branch. `v5.0.0` still has no final despite `v5.0.0-rc.2`. crates.io
publishes **finals only** (`max_stable_version` = `10.0.0`; no 11.x, and the only pre-release
among ~186 versions is the ancient `0.0.1-alpha0`); PyPI `pylance` is likewise at `10.0.0`. So
any beta pin is a git dependency; beta artifacts publish to fury.io
(`.github/workflows/publish-beta.yml:112`) under the renamed org,
`https://pypi.fury.io/lance-format`.

**Current state (2026-10-13), superseding the two paragraphs above:** the bot has now fired on
five consecutive lines (9.1, 10.1, 11.1, 12.1, 13.1 - the last after `v13.1.0-beta.1/.2` had
already been tagged), the stable pin is **`v13.0.0`** (2026-10-07; crates.io `lance 13.0.0`, PyPI
`pylance 13.0.0`), and the tracked frontier is `v14.0.0-beta.14`. See the last two sections.

**Current state (2026-11-05), superseding the paragraph above:** the stable pin is **`v14.0.2`**
(2026-10-29; GitHub `Latest`, crates.io `lance 14.0.2`, PyPI `pylance 14.0.2`). `v14.0.3` exists
only as `v14.0.3-rc.1`. **`14.0.0` never reached crates.io** - its cargo publish failed on a
git-patched `object_store` - so the Rust floor of the line is `14.0.1`, while PyPI and Maven do
carry `14.0.0`. rc tags and patch finals are not new (rc tags date to `v1.0.0-rc.1`; `v8.0.1` and
`v9.0.1` were patches); v14 is the first line since v9 to ship a patch final. The 14.1 dev line
never got a tag before re-rooting to 15 - see the v15 section.

**Current state (2026-12-24), superseding the paragraphs above:** the stable pin is **`v15.0.0`**
(2026-11-30), v16 is at `v16.0.0-rc.3` and the tracked frontier is `v17.0.0-beta.4`. The bot has now fired
on **ten consecutive minor lines**, 7.2 through 16.1; 15.1 (two betas) and 16.1 (one) were tagged and
abandoned. `v14.0.3` is final. The last three sections cover these lines.

## Contents

- [The v7.1.0-beta.1 delta](#the-v710-beta1-delta)
- [The v7.1.0-beta.2 delta](#the-v710-beta2-delta)
- [The v7.1.0-beta.2 -> v7.2.0-beta.5 delta](#the-v710-beta2---v720-beta5-delta)
- [The v7.2.0-beta.5 -> v8.0.0-beta.9 delta (major-version boundary)](#the-v720-beta5---v800-beta9-delta-major-version-boundary)
- [The v8.0.0-beta.9 -> v8.0.0-beta.14 delta](#the-v800-beta9---v800-beta14-delta)
- [The v8.0.0-beta.14 -> v9.0.0-beta.10 delta (v8 -> v9 major boundary)](#the-v800-beta14---v900-beta10-delta-v8---v9-major-boundary)
- [The v9.0.0-beta.10 -> v9.0.0-beta.16 delta](#the-v900-beta10---v900-beta16-delta)
- [The v9.0.0-beta.16 -> v9.0.0-beta.18 delta](#the-v900-beta16---v900-beta18-delta)
- [The v9.0.0-beta.18 -> v9.1.0-beta.8 delta](#the-v900-beta18---v910-beta8-delta)
- [The v9.1.0-beta.8 -> v10.0.0-beta.7 delta](#the-v910-beta8---v1000-beta7-delta)
- [The v10.0.0-beta.7 -> v11.0.0-beta.2 delta](#the-v1000-beta7---v1100-beta2-delta)
- [The v11.0.0-beta.2 -> v11.0.0-beta.6 delta](#the-v1100-beta2---v1100-beta6-delta)
- [The v11.0.0-beta.6 -> v11.0.0-beta.16 delta (the v11 beta frontier)](#the-v1100-beta6---v1100-beta16-delta-the-v11-beta-frontier)
- [v11 silent-corruption and wrong-results fixes](#v11-silent-corruption-and-wrong-results-fixes)
- [v11.0.0 final (the beta.16 -> final delta)](#v1100-final-the-beta16---final-delta)
- [v12 (release-root/12.0.0-beta.N -> v12.0.0-beta.6)](#v12-release-root1200-betan---v1200-beta6)
- [The v12.0.0-beta.6 -> v12.0.0-beta.15 delta](#the-v1200-beta6---v1200-beta15-delta)
- [The v12.0.0-beta.15 -> v12.0.0 final delta](#the-v1200-beta15---v1200-final-delta)
- [The v13 line (release-root/13.0.0-beta.N -> v13.0.0-beta.4)](#the-v13-line-release-root1300-betan---v1300-beta4)
- [The v13.0.0-beta.4 -> v13.0.0 final delta](#the-v1300-beta4---v1300-final-delta)
- [The v14 line (release-root/14.0.0-beta.N -> v14.0.0-beta.14)](#the-v14-line-release-root1400-betan---v1400-beta14)
- [v14.0.0-beta.14 -> v14.0.0 final, and the v14.0.x patches](#v1400-beta14---v1400-final-and-the-v140x-patches)
- [The v15 line (release-root/15.0.0-beta.N -> v15.0.0-beta.10)](#the-v15-line-release-root1500-betan---v1500-beta10)
- [v15.0.0-beta.10 -> v15.0.0 final](#v1500-beta10---v1500-final)
- [The v16 line (release-root/16.0.0-beta.N -> v16.0.0-rc.3)](#the-v16-line-release-root1600-betan---v1600-rc3)
- [The v17 line (release-root/17.0.0-beta.N -> v17.0.0-beta.4)](#the-v17-line-release-root1700-betan---v1700-beta4)

Other files: `format-file.md` (1-4), `format-table.md` (5-10), `indexes.md` (11-12),
`ops.md` (13, 15, 16).

---

## 14. What changed (v7 -> v17)

The v7 tag line ran `v7.0.0-beta.1` through `v7.0.0-beta.17`, then `v7.0.0-rc.1` and
`v7.0.0`. The v7.1 line opened at `v7.1.0-beta.1`, continued through `v7.1.0-beta.4` and
`v7.1.0-rc.1`; the v7.2 line ran through `v7.2.0-beta.5`; the **v8 line** ran through
`v8.0.0-beta.19` to `v8.0.0` final (2026-07-01); the **v9 line opened** (auto-bumped from
a `breaking-change`-labeled PR) and ran through `v9.0.0-rc.2` to **`v9.0.0` final** (2026-07-24,
on the `release/v9.0` branch, later `v9.0.1` on 2026-08-06 - **the current stable pin**); the
**v9.1 line opened** at `9.1.0-beta.0` when `v9.0.0-rc.1` was cut and ran to `9.1.0-beta.8`; on
2026-07-23 that same dev line was **mechanically re-rooted as `10.0.0-beta.*`** by the
breaking-change detector, so `v9.1.0` was never tagged; the **v10 line** ran to
`v10.0.0-beta.7`, then stabilization forked to `release/v10.0`, reached `v10.0.0-rc.3` and
shipped **`v10.0.0` final on 2026-08-08 - the current stable pin** - while `main` opened
`10.1.0-beta.1/2`; and on 2026-08-05 **that** line was re-rooted in place as `11.0.0-beta.*`, so
`v10.1.0` was never tagged. This section keeps
the full v7 history below (still useful context), the **v7.2.0-beta.5 -> v8.0.0-beta.9 delta**
(the v7->v8 major boundary), the **v8.0.0-beta.9 -> v8.0.0-beta.14 delta**, the
**v8.0.0-beta.14 -> v9.0.0-beta.10 delta** (the v8->v9 major boundary), the
**v9.0.0-beta.10 -> v9.0.0-beta.16 delta**, the **v9.0.0-beta.16 -> v9.0.0-beta.18 delta**,
the **v9.0.0-beta.18 -> v9.1.0-beta.8 delta**, the **v9.1.0-beta.8 -> v10.0.0-beta.7 delta**,
the **v10.0.0-beta.7 -> v11.0.0-beta.2 delta**, the **v11.0.0-beta.2 -> v11.0.0-beta.6 delta**,
and finally the **v11.0.0-beta.6 -> v11.0.0-beta.16 delta** (most important
for a v11 reader) plus a consolidated list of v11's silent-corruption and wrong-results fixes
at the very end.

**The v6 -> v7 breaking change.** `feat!: make dataset object store access base-aware`
(PR #6647, commit `456198cd`), immediately followed by the automated bump to `7.0.0-beta.1`.
Object-store access is now scoped to a dataset *base* instead of a flat global path -
groundwork for multi-base storage (hot/cold tiering, multi-region, shallow clones). The
related `refactor!: vendor the tokenizer stack into lance` (PR #6512) is what created the
`lance-tokenizer` crate.

**MemWAL / LSM** is the dominant v7 theme: the WAL appender/tailer primitives (PR #6669), the
`shared-memory://` object-store scheme, `ShardWriter` manual-compaction APIs (#6766), a
builder-style MemWAL init API (#6815), append-only tables without primary keys (#6848), and
`ShardSpec` renamed to `ShardingSpec` (#6813). See section 10 - MemWAL is experimental.

**Lance-native in-memory HNSW** for the MemWAL shard writer (PR #6795).

**Indexes** - segmented btree indexes (#6605), zonemap index segments (#6593), incremental /
segmented FTS index merging (#6737, #6790), distributed bitmap index build (#6598), segmented
inverted index build and search (#6305), FTS exec internals exposed for distributed planning
(#6648). The geo / RTree index and the `lance-geo` crate; an RTree index-type parsing fix
(#6568).

**Branches and tags** - branch/tag metadata maps and tag timestamps (PR #6364); the `tree/`
and `_refs/branches/` layout (section 7).

**Commits** - manifest version hint for fast latest-version lookup (PR #6752); uncommitted
delete transactions exposed (#6781); the `Clone` transaction (shallow / deep).

**Spec restructuring** - the lakehouse spec was formally split into separate catalog /
namespace / table / index specifications (PR #6750x), reflected in `docs/src/format/`.

### The v7.1.0-beta.1 delta

The 19 commits in `v7.0.0-beta.16..v7.1.0-beta.1` are mostly bug fixes and internal
performance work (serializable BTree/Bitmap/LabelList index caches, deterministic HNSW
graph builds, roaring range-iterator speedups). The user-facing additions:

- **Materialized-view namespace API** (PR #6891) - `create_materialized_view` and
  `refresh_materialized_view` on the `LanceNamespace` trait. A materialized view is a
  query / UDTF / chunker backed by a stored spec, with an optional initial refresh. The
  `RestNamespace` implements both (`POST /v1/materialized_view/{id}/create` and
  `/refresh`); `DirectoryNamespace` and the default trait return `not_supported`.
- **Typed vector index details** (PR #6099) - the `VectorIndexDetails` and
  `HnswParameters` messages moved into `protos/index.proto` (section 11.1).
- **Multi-base `write_fragments`** (PR #6855) - multi-base storage config is now reachable
  from the Python and Java `write_fragments` API, not just Rust.
- **Granular tracing targets** (PR #6853) - `pylance` emits trace events under a
  `lance::events::` prefix so they filter separately from log records; new
  `lance::dataset_events` and `lance::object_store::throttle` targets. Example:
  `LANCE_LOG="warn,lance::events::object_store::throttle=info"`
  (`docs/src/guide/performance.md`).
- **MemWAL** - a sharding evaluator (PR #6854), L0 flushed-generation dataset caching
  (PR #6816), and exact primary-key dedup fixes for LSM point lookup and vector search
  (PR #6881).

### The v7.1.0-beta.2 delta

Seven commits in `v7.1.0-beta.1..v7.1.0-beta.2`, mostly MemWAL correctness work plus one
workspace refactor:

- **New `lance-select` crate** (PR #6879, commit `52c6ac34`) - mask code (`RowAddrMask`,
  `NullableRowAddrMask`, `RowIdMask`, set types, `bitmap_to_ranges`/`ranges_to_bitmap`) and
  scalar-index expression-result types (`IndexExprResult`, `NullableIndexExprResult` with
  their `Not`/`BitAnd`/`BitOr` boolean algebra) were extracted from `lance-core` and
  `lance-index` into `rust/lance-select/`. Downstream filtering code and the new
  `index_expr_result` / `row_addr_mask` benches can now depend on masks without pulling in
  either larger crate.
- **MemWAL: build secondary indexes when flushing the active memtable** (PR #6901, commit
  `cee7d32f`) - `MemTableFlushHandler` previously called `flush`, persisting the data file
  and bloom filter but **building no secondary indexes**, and never received the shard's
  `index_configs` in the first place. Over flushed generations this made flushed vector rows
  invisible to `fast_search()` (a correctness bug for KNN, not just perf), and point lookups
  fell back to a full scan instead of routing through a scalar index. The fix threads
  `index_configs` into the handler and calls `flush_with_indexes` when any index is
  configured, while keeping plain `flush` when none are so empty-index shards avoid an extra
  pass.
- **MemWAL: per-source PK-hash block-list post-filter** (PR #6899, commit `77db998a`)
  fixes a stale-read in LSM vector search. `LsmGlobalPkDedupExec` (introduced in #6881) is
  exact only over candidates each source surfaces; if a primary key's fresh row is pushed
  out of its source's top-k by closer rows, the dedup never sees it and a superseded copy
  from an older generation can win. The fix makes staleness a per-source PK-hash post-filter
  (`PkHashFilterExec`) applied to each source's KNN *before* the cross-source union, so a
  stale row never reaches the merge. Each generation's membership is an
  `Arc<HashSet<u64>>` of PK hashes (`compute_pk_hash`, the same hash the dedup nodes use).
- **Docs** - new integrations landing page at `docs/src/integrations/index.md` (PR #6915);
  Java doc URL updated from `com.lancedb` to `org.lance` (#6467).

Note: there is **no Tantivy-FTS-removal commit in the v7 range**. Lance FTS at this tag is
already its own native inverted-index implementation; the tokenizer vendoring (#6512)
predates `v7.0.0-beta.1`. Do not attribute a Tantivy removal to v7.

### The v7.1.0-beta.2 -> v7.2.0-beta.5 delta

66 commits, **no breaking change** (no `!:` commit, no `BREAKING CHANGE` footer), **no new
crate** (still 24), **no new transaction op** (still 15), no proto change. User-facing
additions:

- **ICU FTS tokenizer** (PR #6956) - `base_tokenizer="icu"`, ICU4X dictionary segmentation
  with bundled data, no external model. A PR making ICU the default (#6968) was reverted
  (#7006); the default base tokenizer stays `simple`. See section 11.3.
- **Scalar-index fast search** (PR #6784) - `fast_search` routes through scalar/BTREE-indexed
  fragments and skips unindexed ones (not on legacy file version). See section 11.2.
- **Batched vector queries** (PR #6828) - `Scanner::nearest` takes a batch of query vectors
  and exposes a synthetic 0-based `query_index` column. See section 11.1.
- **Streaming IVF k-means** (PR #6913) - `streaming_sample_rate` / `streaming_coreset_rate` /
  `streaming_refine_passes` for bounded-memory IVF training. See section 11.1.
- **Arrow view-type support** (PR #6985) - `Utf8View` / `BinaryView` now encode (fixes an
  encoder `todo!()` panic) and coerce correctly in filters.
- **HuggingFace `download_mode`** (PR #7022) - storage-option keys `hf_download_mode` /
  `download_mode` select the OpenDAL `http` (default) or `xet` backend on the existing
  `hf://` provider; not a new object-store scheme.
- **MemWAL LSM local-scoring FTS** (PR #6951) - `LsmScanner::full_text_search(column, query, k)`,
  contained entirely in the `mem_wal` module.
- Dependency bumps: pylance `lance-namespace>=0.8.0,<0.9` (PR #7031), `opendal 0.57`
  (PR #7018), `jieba-rs 0.10` (PR #6955).
- Doc clarification: RaBitQ (RQ) is documented 1-bit-only with multi-bit as future work, and
  the RQ metadata schema gained a `code_dim` field (`docs/src/format/index/vector/index.md`).

Unchanged and reverified at this tag: 15 transaction ops, the scalar/vector index-type set,
all `protos/*.proto`, file-format `version.rs`, `rust-version 1.91.0`, `resolver 3`, edition
2024, `CommitConfig num_retries=20`, MemWAL still experimental.

### The v7.2.0-beta.5 -> v8.0.0-beta.9 delta (major-version boundary)

86 commits. This is a **major version bump** whose unifying theme is moving *every* index
build onto one segment-based lifecycle. **Six breaking changes** (`!:` commits):

- **`feat!: migrate bitmap to index segment based`** (PR #6869) - the defining v8 change.
  Bitmap now flows through the segment workflow; the old public Python Bitmap shard path
  (`create_scalar_index(..., fragment_ids=)` + `merge_index_metadata(..., "BITMAP")`) "is no
  longer exposed; callers should use the segment workflow instead." `execute_uncommitted`
  writes canonical `bitmap_page_lookup.lance` segment roots
  (`rust/lance-index/src/scalar/bitmap.rs:59`).
- **`refactor!: remove index segment builder`** (PR #6997) - the `IndexSegmentBuilder` API
  was removed from Rust, Python, and Java; staged publishing routes through
  `create_index_uncommitted` / `execute_uncommitted` + `merge_existing_index_segments` +
  `commit_existing_index_segments`. `build_all()` and `target_segment_bytes` size-based
  grouping are gone with no direct replacement (`docs/src/guide/migration.md` "7.2.0").
- **`refactor(index)!: move distributed BTree build to segmented index framework`** (PR #7013)
  - distributed BTree now uses the same `create_index_uncommitted` / merge / commit path.
- **`feat!: return write summaries from file writers`** (PR #7096) - `finish()` changed from
  `Result<u64>` to `Result<FileWriteSummary>` (`{ num_rows: u64, size_bytes: u64 }`,
  `rust/lance-file/src/writer.rs:54-58,768`). Python `LanceFileWriter.finish` keeps its
  row-count return.
- **`fix(python)!: derive index type from details`** (PR #6903) - `describe_indices()` "now
  reports nested and special-character field names as full field paths (e.g. `meta.lang`)
  instead of just the leaf name"; `list_indices()` is a thin typed `IndexInformation` wrapper
  that no longer opens each index; the `load_indices()` Python binding was removed.
- **`perf!: avoid listing index files after writes`** (PR #7129) - `IndexFile` metadata is
  propagated from writer/builder APIs into manifest metadata instead of listing index
  directories after writes (a writer/builder trait-level break).

Net-new user-facing features:

- **`lance-derive` crate** (PR #6229) - `#[derive(DeepSizeOf)]` for Arrow-aware memory
  accounting, replacing the external `deepsize` crate. Crate workspace 24 -> 25. See section 2.
- **FM-Index scalar index** (`docs/src/format/index/scalar/fmindex.md`,
  `protos/index.proto` `FMIndexIndexDetails`) - BWT substring/prefix/regex search on raw
  bytes via the Segmented Index architecture (`num_segments`). See section 11.2.
- **Multi-bit IVF_RQ** (PR #7038) - RaBitQ `num_bits` 1..=9; ex-code bits in `__ex_codes`
  (+ `__add_factors_ex` / `__scale_factors_ex`). **Raw-query RQ search** (PR #7078) adds the
  `query_estimator` field and `__error_factors` lower-bound pruning. See section 11.1.
- **Independent per-worker vector index models** (PR #7148) for distributed builds; zone-map
  segments now mergeable via `merge_existing_index_segments` (PR #7128); HNSW segment merge
  (PR #7178); segmented BTree merge (PR #6889). See section 12.
- **Volcengine TOS** (`tos://`) and feature-gated **GooseFS** (`goosefs://`, PR #7034) object
  stores. See section 13.
- Smaller: `tracked_files` / `all_files` on `LanceDataset` (PR #6011); multi-segment FM-Index
  build config; `add_columns` UDFs no longer require pandas (PR #7131); FTS flat match now
  searches all unindexed fragments (PR #7188); AVX-512 distance tables compiled for the
  target CPU (PR #7121).
- Dependency facts: arrow 58, datafusion 53, opendal 0.57, jieba-rs 0.10,
  lance-namespace-reqwest-client 0.8.2; pylance `lance-namespace>=0.8.0,<0.9`.

Unchanged and reverified at `v8.0.0-beta.9`: **15 transaction ops** (`protos/transaction.proto`
diff empty); file-format `version.rs` (`Next => 2.3`, `#[default]` still `V2_1`, no 2.4 - so
section 3 holds unchanged); `CommitConfig num_retries = 20`
(`rust/lance-table/src/io/commit.rs:1530`); the feature-flag bits; the
`ConditionalPutCommitHandler` routing; `rust-version 1.91.0`, `resolver 3`, edition 2024;
MemWAL docs and system-index docs byte-identical; MemWAL still experimental.

### The v8.0.0-beta.9 -> v8.0.0-beta.14 delta

31 commits, **two breaking changes** - both vector/RaBitQ. No new crate (still 25), no new
transaction op (still 15), no file-format change.

- **`feat(vector)!: add approx mode for RaBitQ search`** (PR #7179) - a public
  `approx_mode` with values `fast` / `normal` / `accurate` for vector search "when the backing
  index supports it" (commit `e25620710`), threaded through the Rust scanner, Python query
  parsing, and ANN proto serialization. **Breaking proto change**: the ANN query proto now
  carries `VectorApproxMode approx_mode` (`protos/ann.proto:16,45`) - regenerate any consumer
  that matches the serialized ANN proto. See section 11.1.
- **`perf(vector)!: add dedicated SIMD kernels for RaBitQ ex-code reranking`** (PR #7205,
  `rust/lance-index/src/vector/bq/ex_dot.rs`).
- **IVF_RQ default `target_partition_size` is now 4096** (was the generic fallback, PR #7273).
- **Cleanup explain API** (PR #7147) - `Dataset::cleanup(policy)` splits into `explain()`
  (returns a `CleanupExplanation`, a dry run) and `execute()`. See section 7.
- **Object-store docs** (PR #7151) - the guide gained full Tencent COS and GooseFS config
  sections (`docs/src/guide/object_store.md:333,396`); GooseFS is no longer undocumented. See
  section 13.
- **Smaller adds**: Python zonemap segment builds exposed (PR #7177); per-query I/O metrics
  (`bytes_read` / `iops` / `requests`) on `ANNSubIndex` / `ANNIvfPartition` in EXPLAIN ANALYZE
  (PR #7204); branch-aware version ops in the Directory/REST namespaces (CreateTableBranch /
  ListTableBranches / DeleteTableBranch, PR #7166); enriched `IndexContent` fields in dir
  namespace `ListTableIndices` (PR #7109).
- **Fixes**: resolve Blob v2 external URIs and clean failed writes in `add_columns`
  (PR #7152); coerce filter literals for dictionary-encoded columns (PR #7003);
  composite-key `merge_insert` probes every indexed key column (PR #6878).
- **Removals**: `table_version_storage_enabled` and the `__manifest`-backed table-version path
  removed - version ops now use `_versions/` exclusively (PR #7222); brotli dropped from the
  dependency graph (PR #7270).
- **Dep pins**: `lance-namespace-reqwest-client` 0.8.2 -> 0.8.4; pylance `lance-namespace`
  `>=0.8.0,<0.9` -> `>=0.8.5,<0.9`. arrow 58 / datafusion 53 / opendal 0.57 / jieba-rs 0.10
  unchanged.

Unchanged and reverified at `v8.0.0-beta.14`: 25 crates; 15 transaction ops; file-format
`version.rs` (`Next => 2.3`, `#[default] V2_1`, no 2.4); `CommitConfig num_retries = 20`
(`rust/lance-table/src/io/commit.rs:1550`); `rust-version 1.91.0`, `resolver 3`, edition 2024;
feature-flag bits; `ConditionalPutCommitHandler` routing.

### The v8.0.0-beta.14 -> v9.0.0-beta.10 delta (v8 -> v9 major boundary)

129 commits. A **light major bump** - structurally v9 is nearly identical to v8. The major
version was auto-triggered by `ci/check_breaking_changes.py` (GitHub `breaking-change`-label
detection), fired by two PRs merged before the 2026-06-22 bump: the Python 3.9 drop (#7345)
and the `alter_columns` fail-fast cast (#7158). The FMIndex rename (#7397) carries the label
too but merged after the bump, so it rode the already-bumped 9.0.0 series rather than
triggering it. **Three breaking changes:**

- **`refactor!: rename FMIndexIndexDetails to FMIndexDetails`** (PR #7397) - proto message
  `protos/index.proto:251` `FMIndexDetails {}` (was `FMIndexIndexDetails`); Rust type
  `pb::FmIndexDetails`; the `get_plugin_name_from_details_name` `fmindex`->`fm` special-case
  was deleted. Author's note: "This change would be a breaking change to any existing FM
  indexes!" - also in `v8.0.0-rc.2`, so only FM indexes from earlier v8 pre-releases become
  unreadable. See section 11.2.
- **Drop Python 3.9** (PR #7345) - `python/pyproject.toml` `requires-python = ">=3.10"`; the
  `Python :: 3.9` classifier removed; PyO3 abi3 floor raised `abi3-py39` -> `abi3-py310`;
  release wheels no longer built for 3.9. See section 2.
- **`fix(dataset)!`: `alter_columns` cast fails fast with an attached index** (PR #7158) -
  previously a cast silently dropped/invalidated the index; now it errors and you must
  `drop_index()` first. See section 6.

**Removal (Rust API, not conventional-`!`):** `as_vector_index` removed from the public
`Index` trait (PR #7392) - callers downcast via `as_any()`. See section 11.1.

**Net-new features:**

- **Hamming clustering** (PR #7379) - SIMD near-duplicate detection over 64-bit binary
  hashes (`pairwise_hamming_distance`, `UnionFind`, `hamming_clustering_for_ivf_partition`).
  See section 11.1.
- **COUNT(*) pushdown on stable-row-id datasets** (PR #7360) - the fast path no longer falls
  back to a full scan when stable row IDs are enabled. See section 11.1.
- **Per-column blob size thresholds** (PR #7269) - `lance-encoding:blob-inline-size-threshold`
  / `...-dedicated-size-threshold`; appends with a different threshold are rejected. See
  section 3.5.
- **Tunable 32k miniblock chunks** via `LANCE_MINIBLOCK_MAX_VALUES` (PR #7356; default still
  4096). See section 3.3.
- **`icu/split` FTS tokenizer** (PR #7474) and **mixed-language stop words** (PR #7324). See
  section 11.3.
- **Distributed LabelList index builds** (PR #7223). See section 12.
- **ngram index accelerates regex + infix LIKE** (PR #7139). See section 11.2.
- `alter_columns` **Dict <-> value-type casts** (PR #7289, section 6); cleanup-explain
  exposed to **Python and Java** (PR #7248, section 7); Python **fragment-reuse remap +
  delete-by-offset** (PR #7438); v2 file writer/reader support **columns of unequal length**
  (PR #7406); a `SpillStore` trait with local-disk impl (PR #7311); a versioned cache-codec
  envelope (PR #7163).

**Notable fixes:** compaction rejects `defer_index_remap` with stable row IDs (#7468);
nested legacy blobs rejected in v2.2 and blob v2 supported in nested structs (#7278, #7281);
`merge_insert` no longer drops matches when a leading payload column is all-null (#7251); SQ
offset accounted for in dot distance (#7481); manifests >5 GB via size-aware copy (#7047);
double percent-encoding in object-store paths resolved (#6643/#6695).

**Dependency changes:** `lance-namespace-reqwest-client` 0.8.4 -> 0.8.6 (#7254); `itertools`
0.13 -> 0.14 (#7424). The pylance runtime pin `lance-namespace>=0.8.5,<0.9` is unchanged.

Unchanged and reverified at `v9.0.0-beta.10`: **25 crates**; **15 transaction ops**
(`protos/transaction.proto` unchanged); file-format `version.rs` (`Next => 2.3`,
`#[default] V2_1`, no 2.4); `CommitConfig num_retries = 20`
(`rust/lance-table/src/io/commit.rs:1550`); `rust-version 1.91.0`, `resolver 3`, edition 2024;
arrow 58 / datafusion 53 / opendal 0.57 / jieba-rs 0.10; feature-flag bits;
`ConditionalPutCommitHandler` routing; MemWAL still experimental.

### The v9.0.0-beta.10 -> v9.0.0-beta.16 delta

58 commits. **One breaking change**; no new crate (still 25), no new transaction op (still 15),
no file-format change, no dependency-pin change. **`v8.0.0` final also shipped** in this window
(tag `v8.0.0`, commit `15f2ff594`, 2026-07-01) - use it as the stable pin (section intro).

**Breaking change:**

- **`feat(fts)!: make v2 the default index format`** (PR #7512) - newly created FTS / inverted
  indexes default to on-disk **format v2**; `LANCE_FTS_FORMAT_VERSION` no longer controls new
  indexes; pass `format_version=1` for older-reader compatibility. Existing v1 indexes stay
  queryable and are maintained as v1. See section 11.3.

**Net-new features:**

- **Blob read-API rework** (PR #7530, #7558) - `read_blobs` is now the primary full-payload
  API, `take_blobs` is for streaming/seeking, `scanner(blob_handling="all_binary")` reads blobs
  as Arrow binary; documented auto-tiering defaults of 16 KiB inline / 2 MiB dedicated - **the
  docs were wrong**: the code has been 64 KiB / 4 MiB since #5413 (`INLINE_MAX`,
  `DEDICATED_THRESHOLD`, `rust/lance/src/dataset/blob.rs:58-59` at `v14.0.0-beta.14`) - and a new
  `lance-encoding:blob-pack-file-size-threshold` field key (PR #7322). `dataset.update()` now
  works on blob-encoded columns (PR #7579). See section 3.5.
- **Per-base `storage_options`** via `base_<id>.<key>` keys (PR #7608); **multi-base
  merge-insert** with target-base routing (`MergeInsertBuilder::target_bases`, round-robin new
  fragments, `DataFile.base_id` stamped; PR #7610). See sections 13 and 6.
- **ZoneMap `value_range`** min/max without a scan (PR #7463); **BTREE + ZONEMAP accept
  `LargeUtf8`** (PR #7525). See section 11.2.
- **Prefiltered LSM vector + FTS search** across base/flushed/in-memory sources (PR #7138). See
  section 10.
- **Schema evolution allows all-null `Map` columns** (PR #7462). See section 6.
- **DirectoryNamespace** now implements `update_table` / `delete_from_table` (PR #6923) and
  `alter_transaction` (PR #6974) - previously `not_supported`.
- Compaction `RowAddrRemap` structure to avoid remap HashMap OOM (PR #7237); single-flight
  scalar-index opens (PR #7464); session-cached manifest reuse on open (PR #7576).

**Notable fixes:** `DataReplacement` commits preserve `DataFile.base_id` on multi-base datasets
(#7609); blob descriptor views kept opaque - the reader no longer recurses into `position`/
`size` child fields (#7618); stable row-id index tolerates sparse/overlapping chunks (#7480);
ngram posting-list writes chunked by byte size to avoid i32 offset overflow (#7607); scheduler
deadlock on same-priority chunks fixed (#7588).

Unchanged and reverified at `v9.0.0-beta.18`: **25 crates**; **15 transaction ops**
(`protos/transaction.proto` unchanged); file-format `version.rs` (`Next => 2.3`,
`#[default] V2_1`, no 2.4); `CommitConfig num_retries = 20`; `rust-version 1.91.0`,
`resolver 3`, edition 2024; arrow 58 / datafusion 53 / opendal 0.57 / jieba-rs 0.10 /
itertools 0.14 / lance-namespace-reqwest-client 0.8.6; pylance `lance-namespace>=0.8.5,<0.9`;
feature-flag bits; `ConditionalPutCommitHandler` routing; MemWAL still experimental.

### The v9.0.0-beta.16 -> v9.0.0-beta.18 delta

36 commits. **No breaking changes**; no new crate (still 25), no new transaction op
(`rust/lance/src/dataset/transaction.rs` untouched), no file-format change. Mostly fixes
plus three additive features:

- **pylance prewarm gains segment selection** (#7677) - warm only chosen index segments.
- **Object-store metrics published via the `metrics` crate** (#7533).
- **RLE v2 run-length widths** (#7376), with width selection by encoded size (#7636).

**Docs:** the performance guide gained a **Fragment Sizing** section (#6606); cleanup and
automatic-cleanup documentation added to the read-and-write guide (#6546); a new
`guide/observability.md` page; MemWAL format spec updated (#7655). All reproduced in this
skill's `references/docs/` mirror.

**Notable fixes:** FTS list columns indexed as row documents (#7656); fuzzy
`max_expansions` enforced globally across index partitions instead of per-partition; FTS
tail-partition merge split by the worker memory budget and a `num_tokens`-only DocSet
cached on `LazyDocSet` (#7600); MemWAL writer fenced on WAL persistence failure (#7547)
and slice-aware memtable flush-threshold size estimate; Arrow-JSON -> Lance-JSON
conversion fixed across the merge/update, single-fragment-create, and merge-insert
full-fragment-rewrite paths (`take` now returns Arrow JSON, #7470/#7471);
`object_store::Error::NotFound` mapped to `Error::NotFound` instead of a generic IO
error; PQ `num_bits` respected for numpy codebooks (#7586); hang fixed in
`train_streaming_coreset_ivf_model` (#7676).

### The v9.0.0-beta.18 -> v9.1.0-beta.8 delta

127 commits straddling the tail of the 9.0.0 beta line (through `rc.2`) and the new 9.1.0 dev
line. The 9.1.0 minor bump is **automatic release-train cadence**, not a breaking change: when
`v9.0.0-rc.1` was cut, `main` advanced to `9.1.0-beta.0`. **One breaking-labeled PR** in the
window: FTS `block_size` (#7466, below). Structural changes reverified at `v9.1.0-beta.8`:
**26 crates** (new `lance-index-core`, #7713); **16 transaction ops** (new `DataOverlay`);
**datafusion 53 -> 54** (#7793), geodatafusion 0.4 -> 0.5, build toolchain 1.91 -> 1.97 (#7712,
MSRV `rust-version` unchanged at 1.91.0). Unchanged: arrow 58, opendal 0.57, jieba 0.10,
`lance-namespace-reqwest-client` 0.8.6, itertools 0.14, edition 2024, resolver 3,
`lance-arrow-scalar =58.0.0`; `CommitConfig num_retries = 20`; file-format `version.rs`
(`Next => 2.3`, `#[default] V2_1`); Python min 3.10 (3.14 added, #7728).

**Breaking (labeled):**
- **FTS configurable posting `block_size`** (#7466) - `InvertedIndexParams` gains `block_size`
  (128/256, default 128, 512 rejected). `block_size=256` and the code analyzer require FTS
  on-disk **format v3** (#7866). Sections 11.3.

**Additive features:**
- **Data Overlay Files** (#7535 write path, #7536 read path, #7540 Python commit op) - the new
  16th transaction op `DataOverlay`, feature flag 64, spec `data_overlay_file.md`. Cell-level
  `(offset, field)` updates without rewriting base data files; **unstable**, env-gated by
  `LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES` (release builds refuse overlay datasets).
  Compaction folds fragments over an overlay-count limit (#7772). Section 5.5.
- **Sparse structural pages** (#7889) - first real 2.3 encoding; `structural-encoding=sparse`.
  Section 3.1.
- **Exact `IS NULL`** for ZONEMAP and BLOOM_FILTER via a new `null_bitmap`. Section 11.2.
- **Nested-field FTS** (#7686) index leaf fields like `data.text`; code-analyzer tokenizer
  (#7681); impact-skip / bulk MAXSCORE top-k / bulk conjunction FTS paths (#7602/#7603/#7624);
  read inverted-index params without opening the segment (#7816). Section 11.3.
- **OpenTelemetry metrics for Python** (`instrument_lance_metrics`, `pylance[otel]`, #7537);
  zone-map seeds written into data-file footers during append (#7427).
- **AWS creds via `AssumeRoleWithWebIdentity`** to avoid role chaining (#7757); batch/list
  blob reads (#7864, #7664) and a bulk packed-blob writer (#7743); MemWAL flush-interval
  ticker (#7894) and Python/Java shard delete (#7649, #7688); wider hamming hashes and
  multi-segment hamming clustering (#7767, #7758); RLE child-buffer zstd compression (#7663);
  cached file-metadata APIs on `FileFragment` (#7820); `TableProvider` write inputs for
  `merge_insert`/`insert` (#7368); runtime SIMD dispatch for pre-Haswell x86_64 from-source
  builds (#6630).

**Other:** writes now reject system column names (#7797). The TensorFlow integration moved
from built-in to an external `lance-tensorflow` package, and the image array decoder/encoder
is now Pillow-only (not vendored in this skill's docs mirror - integrations mirror is
`datafusion.md` only).

### The v9.1.0-beta.8 -> v10.0.0-beta.7 delta

78 commits. The major bump is **mechanical**, not a redesign: `ci/publish_beta.sh` re-roots at
`MAJOR+1` on any `breaking-change`-labeled PR, and `fb88621f8 chore: bump to 10.0.0-beta.1 based
on breaking change detection` landed immediately after `3a72f8a61 fix(blob)!: preserve null
selections across blob APIs (#7903)`. Only one bump happens per series, so the two later `!`
commits rode the already-bumped line. Structural invariants **all reverified unchanged**:
26 crates (no crate added or removed), 16 transaction ops, `CommitConfig num_retries = 20`,
file-format `version.rs` (`Next => 2.3`, `#[default] V2_1`), feature-flag bits (newest still 64,
data overlay), MSRV 1.91.0, toolchain 1.97.0, edition 2024, resolver 3, arrow 58 /
datafusion 54 / opendal 0.57 / jieba 0.10 / itertools 0.14 /
`lance-namespace-reqwest-client` 0.8.6, Python 3.10-3.14.

**Breaking (four):**

- **`fix(blob)!: preserve null selections across blob APIs`** (#7903) - the bump trigger. Every
  selection API returns one result per request, nulls as `None` instead of omitted. Rust,
  Python, and Java signatures all change. Section 3.5.
- **`perf(cache)!: use fixed-size cache keys`** (#7878) - opaque 16-byte BLAKE3 keys
  (`CACHE_KEY_FORMAT = "blake3-128-v1"`); all warm/persisted caches cold-miss, no legacy
  fallback; prefix-invalidation and key-inventory APIs removed. Section 9.4.
- **`perf(compaction)!: skip building row-address maps when index remapping is not needed`**
  (#7778) - `IndexRemapperOptions::create_remapper` becomes async and returns
  `Result<Option<Box<dyn IndexRemapper>>>`; compaction skips the `_rowid` scan and
  RoaringTreemap entirely for FRI-only or system-index-only datasets.
- **MemWAL rename** (#7943, #7957) - flushed generation -> SSTable, merge -> compaction, across
  spec, Rust, Python, Java, and protos. Wire-compatible, symbol-breaking, no shims. Section 10.

**Additive:**

- **`ConcreteFileVersion`** (#7879) exact file identity, unordered by design; manifests reject
  selector aliases; `try_from_major_minor` / `to_numbers` removed; byte-exact writer fixtures
  with SHA-256 locks (#8019). Section 3.6.
- **Sparse structural pages auto-select** in the 2.3 writer (#7756). Section 3.1.
- **Segment-native BLOOMFILTER / RTREE / NGRAM / LABEL_LIST** (#7925, #7932, #7244, #7884);
  `IndexSegment::new` 4 -> 6 params; merged segments inherit the minimum source
  `dataset_version`; concurrent LIST on segment commit, ~8x faster remote (#7657). Section 12.
- **ACORN-1 prefiltered HNSW** (#7927), opt-in via `approx_mode="fast"`, with a documented
  recall regression on uniform-random masks. Section 11.1.
- **FTS**: `total_tokens` metadata key and `bm25_search` removal (#7863),
  `LANCE_FTS_SEARCH_CHUNK` (#7950), top-k row-id resolution 26x (#7897), deterministic tie
  order (#8073), segment-uuid-scoped exec nodes (#7976). Section 11.3.
- **Data-overlay/index correctness** (#7549, #7926, #7918) - index results exclude
  overlay-superseded rows. Sections 5.5 and 9.1.
- **quick_cache** as the default index and metadata cache backend (#7953, #8013), with a
  per-shard admission ceiling that silently refuses oversized entries. Section 9.4.
- Cross-store `deep_clone` via `CommitBuilder::with_source_store` (#7545); commit-retry backoff
  overflow capped at `MAX_SLOTS = 128` (#7883); external-manifest finalization always HEADs
  (superseded at beta.8 by #8499 - the ETag from that HEAD must not be persisted; see below)
  (#7964); `memory://` `DatasetNotFound` fix (#8068); tokio-shutdown panic becomes an I/O error
  (#7478); `LANCE_CPU_THREADS` / `LANCE_IO_CORE_RESERVATION` validated (#7856); dir namespace
  surfaces throttles instead of `TableNotFound` (#7931) and honors `structured_query` FTS
  (#7592); Java `CacheStats` + `Session.metadataCacheStats()` (#7885); vector index append
  across heterogeneous segment models (#8047).

**Fixes worth knowing:** `Dataset::filter_deleted_ids` was wrong on stable-row-id datasets,
breaking `optimize_indices` (#7704); filtered scans and `add_columns(AllNulls)` returned a valid
struct with null children instead of a null struct on storage 2.1 (#8049); `LIKE ... ESCAPE ''`
was treated as no-escape and `ESCAPE 'ab'` silently truncated - both now error (#7810);
`list_indices` no longer backtick-quotes ordinary column names (#7503).

**Security:** `quinn-proto` 0.11.14 -> 0.11.16 via Dependabot security alert, applied to the
root workspace, `/python`, and `/java/lance-jni` (#7983, #7984, #7982) - "proto: yield error on
too many gaps in assembler". Plus bulk Dependabot cargo-group bumps (38 root, 28 python,
27 java-jni).

### The v10.0.0-beta.7 -> v11.0.0-beta.2 delta

128 commits. The bump is again **mechanical** - nine PRs carried the `breaking-change` label
(#8024, #8025, #8026, #8051, #8095, #8159, #8172, #8188, #8206), of which only two carry `!` in
the subject, and the bot re-rooted `10.1.0-beta.2` as `11.0.0-beta.1` in place. Structural
invariants **all reverified unchanged**: **26 crates** (the `rust/` `Cargo.toml` inventory is
byte-identical across the two tags), **16 transaction ops** (`protos/transaction.proto` is
byte-identical), `CommitConfig.num_retries` **20**, file-format enum `next => 2.3` / default 2.1
with no 2.4, manifest feature flags 1-128 unchanged, MSRV 1.91.0 / toolchain 1.97.0, Python
3.10-3.14, arrow 58 / datafusion 54 / `object_store` 0.13.2 / jieba 0.10 / blake3 1.8.5, and the
`=58.0.0` pins on `lance-arrow-scalar` / `lance-arrow-stats`. The only proto change in the whole
range is `protos/index_old.proto` (+17 lines).

**Breaking (labeled):**

- **#8206** - fragment ids became a dataset-lifetime high-water mark; overwrite no longer
  restarts at 0, overwrite fragments with deletion files are rejected, duplicate ids block all
  commits. A format invariant, not just an API change. Section 5.3.
- **#8024 / #8025 / #8026** - the exact-version reader/writer composition: `ReaderProjection`
  constructors became free functions, `FileReader::version()` and
  `Dataset::storage_version_or_default()` return `ConcreteFileVersion`,
  `FileReader::supports_projection` and `open_writer` were removed, and
  `lance-encoding::version` was deleted with no re-export. Section 2.1.
- **#8051** - `force_seal_active` returns `SealFence`. **#8095** -
  `MemIndexConfig::detect_index_type` replaced by `is_maintainable_index_type` + `MemIndexKind`.
  Section 10.
- **#8159** - `CacheBackend::deep_size_of_entries`; reported cache sizes shrink. Section 9.4.
- **#8172** - `DataBlockBuilder::append` is fallible; corrupt variable-width offsets now error
  instead of panicking. **#8188** - HNSW `try_with_capacity`, `m >= 4` enforced, persisted level
  layout corrected; different graphs and recall. Sections 2.1 and 11.1.

**Breaking (unlabeled but source-breaking - the #7877 series):** #8020 removed
`lance_io::encodings` and moved `lance-file::previous` to `versions::v1`; #8021 deleted the
`lance-encoding::previous` public encoder surface; #8023 turned `FileWriter` into an enum and
removed all its constructors plus two `FileWriterOptions` fields; #8038 added a context parameter
to `MiniBlockCompressor::compress`. Also `#8141` removed `GraphBuilderStats`, and `#7788` added a
third parameter to `load_segments`. Section 2.1.

**Net-new:**

- **FTS document granularity** (#7788) - `DocumentGranularity` ROW/LIST_ELEMENT,
  `posting_format_version`, `_doc_index` column, and a third FTS-v3 trigger. Section 11.3.
- **Compound FTS scoring core** (#8092, #8093, #8094, #8131, #8299) - Boolean/Phrase/Boost
  composition, public `CompoundQueryExec`, cost-ordered conjunctions, `AND` as scoring `MUST`.
  Section 11.3.
- **Zone maps**: `has_null_bitmap` making `IS NOT NULL` scan-free (#8088) and all-type support
  including nested (#8017). Section 11.2.
- **Manifest transaction spilling** above 20 MiB (#7881, ~50% manifest shrink measured).
  Section 9.1. **Pluggable cache backends** with a `moka://` URI form (#7683). Section 9.4.
- **`aws_provider_scheme`** token/ecs/irsa (#8103); **`goosefs://` via
  `ConditionalPutCommitHandler`** (#8134) with a mixed-version overwrite hazard; multipart
  part-identity retry fix (#8174) and removal of `LANCE_CONN_RESET_RETRIES`. Section 13.
- **Encoding performance**: exact decode-buffer preallocation via `decoded_size_bytes` (#8091,
  index-cache weight down up to 74% on IVF_SQ, no on-disk change); a zero-copy typed view for
  inline bitpacking (#7696, 13-22% faster unchunk); `O(n*m)` fragment compares removed from
  `build_manifest` for Update/Delete (#8210); parallel doc-length preload on the cold deferred
  FTS search path (#8119).
- **Python**: pydantic auto-conversion in `write_dataset` plus
  `LanceDataset.from_pydantic_model(model_class, data, uri=None, **kwargs)` (#7383);
  `LanceFileWriteSummary` giving `LanceFileWriter` a `size_bytes` (#7876); `max_source_fragments`
  on `compact_files` for incremental compaction, also settable via the manifest config key
  `lance.compaction.max_source_fragments` (#8116); `blob_handling` on the SQL/DataFrame builder
  (#8087).
- **Java** got the biggest build-out of any binding: an OpenTelemetry metrics bridge
  (`org.lance.otel.LanceMetrics`, #8064 - the docs now say metrics are available "from the Rust,
  Python, and Java APIs"); scanner tuning via `ScanOptions` (`batchSizeBytes`, `ioBufferSize`,
  `fragmentReadahead`, `scanInOrder`) and a typed `MaterializationStyle` (#8288);
  `FragmentStatistics` (#8072); a typed `LanceException` replacing bare `RuntimeException`
  (#8184); and `IndexBuildProgress` callbacks (#8090).
- Minor: `QuantizationType` accepts `"RQ"` (#8214); HNSW greedy descent stops at level 1
  (#8035, +3.7% recall@10); `BlobV2Layout` classification helper (#8266); a
  `ConditionalPutCommitHandler` test matrix covering every routed scheme.

**Security / supply chain:** `rust-stemmers 1.2.0` -> **`frostem`** (#8183) - the unmaintained
crate's "Greek implementation can retain stale UTF-8 byte offsets after shortening a word, then
panic while slicing the shortened string." `frostem` is generated from current upstream Snowball
and exposes the same 18 algorithms. `strum` and the direct `goosefs-sdk` dependency were dropped;
`crc32c` left the lockfile and `opendal-http-transport-reqwest` entered it.

**It is not a drop-in for existing FTS indexes.** The two stemmers disagree on a small but
non-trivial slice of ordinary English. Measured over `/usr/share/dict/words`, **484 of 235,976
words (0.2%) stem differently** - most are the `-ogist` family (`anthropologist` ->
`anthropolog`), but the rest are everyday vocabulary: `internal` (old `intern`, new `internal`),
`added` (`ad` vs `add`), `emergency`, `evening`, `interfering`, `erring`. An index built with
`.stem(true)` under v10 and queried by a v11 binary therefore **silently misses those forms** -
the query stems to `internal` while the index holds `intern`. There is no error and no version
check. Two consequences for a rollout: a mixed v10/v11 fleet appending FTS segments to the same
store produces segments stemmed two ways, so the upgrade wants to be fleet-coordinated, and any
stemmed FTS index built before the swap needs one rebuild to become self-consistent.

---

### The v11.0.0-beta.2 -> v11.0.0-beta.6 delta

94 commits, 90 PRs, **four `breaking-change`-labeled**: #8027, #8028, #8347, #8360. At that tag
the full v11 delta from `v10.0.0-beta.7` stood at **222 commits and 13 breaking PRs** (#8024,
#8025, #8026, #8027, #8028, #8051, #8095, #8159, #8172, #8188, #8206, #8347, #8360).

**Breaking:**

- **`LanceFileVersion` lost its ordering** (#8028). `PartialOrd`/`Ord` are gone, so
  `v >= LanceFileVersion::Next` no longer compiles, and both `From` conversions between selector
  and concrete version were deleted. Index readers, writers, shufflers and distributed mergers
  now take an exact `ConcreteFileVersion`. Per the PR: "Remaining version decisions are
  exhaustive matches at declared boundaries rather than `>=`, `max`, or selector round-trips."
- **`LanceFileVersion::resolve` changed signature** (#8027):
  `pub fn resolve(&self) -> Self` became `pub const fn resolve(self) -> ConcreteFileVersion`.
  Deleted: `iter_non_legacy()`, `support_add_sub_column()`, `support_remove_sub_column(&Field)`.
  Added: `stable_file_version() -> ConcreteFileVersion` (V2_1), `next_file_version()` (V2_3),
  `ConcreteFileVersion::to_selector()` and `::is_unstable()`. #8027 also centralized dataset
  version policies.
- **`Operation::Project` / `Merge` gained `preserves_nullability: bool`** (#8347). See section
  9.2 - a nullability tightening must not set it, and setting it makes the operation conflict
  with concurrent value-writes in either commit order.
- **`is_maintainable_index_type(&str)` removed** (#8360), replaced by
  `validate_maintained_indexes(dataset, index_names) -> Result<()>`. Type-URL filtering was
  unsound: an IVF-PQ over `FixedSizeList<Float64>` passed the check and then made the table
  unwritable. The replacement is all-or-nothing - it "reports the first index it cannot maintain
  rather than returning a usable subset". Error text: "index '{}' has type {}, which the MemWAL
  cannot maintain. Supported: BTree, Inverted, Vector".

**Format-level:**

- **New manifest feature flag at bit 128** (#8263); `FLAG_UNKNOWN` moved 128 -> 256. Reader and
  writer must both hold it. **The flag added here did not survive the major.** It was
  `FLAG_MEM_WAL_INDEX_CATCHUP` from `beta.4` to `beta.17`, then #8680 retired it and #8535 gave
  the reclaimed bit to `FLAG_COVERED_INDEX_METADATA`, which is what `v11.0.0` shipped. The proto
  field `Transaction.UpdateMemWalState.require_index_catchup` was deleted with it, and MemWAL
  catch-up lost its flag gate: an absent `index_catchup` shard now unconditionally means
  *unknown*. Builds pinned inside `beta.4`..`beta.17` still treat bit 128 as supported and will
  open a covering dataset instead of refusing it. Section 7.
- **Transaction proto field 9 deprecated** (#7432): `updated_fragment_offsets` gives way to
  field 10 `updated_fragment_offset_bitmaps`, "Per-fragment matched offsets as portable
  RoaringBitmap bytes". Writers emit field 10 only; readers prefer 10, falling back to 9 for
  manifests written before the change.
- `MemWalIndexDetails.index_catchup` added as `table.proto` field 10.
- **`IndexCatchupAdvance` never shipped.** #8263 added the message and
  `CreateIndex.mem_wal_index_catchup_advances`; #8481 deleted both within the same beta window,
  replacing them with catch-up derived from the version the transaction read. Present at
  `v11.0.0-beta.5`, absent at `v11.0.0-beta.6`.

**Net-new:**

- MemWAL backpressure is observable: `MemTableStats.frozen_count` / `frozen_bytes` and
  `ShardWriter::backpressure_stats()` (#8241) - "Heap bytes still owed to flush".
- MemWAL splits logical from storage schema, widening non-PK top-level fields to nullable, so
  `ShardWriter::delete` no longer requires nullable base columns (#8352).
- `write_fragments(session=...)` / Java `WriteFragmentBuilder.session(...)` (#8034); a foreign
  session against a dataset-backed target is rejected.
- `analyze_plan` appends `tokenized_query=` to FTS leaves (#8414); `explain_plan` deliberately
  unchanged. Python `lance.tokenize(...)` / `lance.FtsToken(text, position)` preview tokenization
  with no dataset or index (#8415).
- `LanceFragment.validate()` (#8428) validates one fragment rather than the whole dataset;
  `Dataset::validate()` gained stable-row-id invariant checks (#8258, no-op when unused).
- `BlobFile.read_ranges(ranges) -> list[bytes]` (#8319) - "The underlying physical reads may be
  reordered, coalesced, or split for efficiency."
- `lance.fragment.RowIdSequence` (#8356); duplicate ids now rejected.
- `LanceOperation.Update` carries `updated_fragment_offsets` in Python (#8447) and
  `updatedFragmentOffsets` in Java (#6748).
- Java: `Session.Builder` selects registered native cache backends by URI or
  `CacheBackendConfig`, e.g. `moka://?capacity=1048576` (#8446); `Index.getSizeBytes()` and
  `IndexDescription.getSegments()` (#8355).
- Blob v2 supported in `FileFragment::update_columns` (#8344).

**Performance / build:**

- FTS same-column `MUST + SHOULD` scores optional clauses lazily (#8448); conjunction
  confirmations ordered by `match_cost`, measured **200 -> 120** two-phase `matches()` calls per
  query (#8354).
- Release JNI cdylib stripped: `liblance_jni.so` linux-x86-64 **278.35 MB -> 221.0 MB**
  (-20.6%), `.dynsym` preserved (#8314).
- x86_64-linux build baseline dropped `target-cpu=haswell` -> **`x86-64-v2`** (#8377), so
  binaries no longer trap on import on pre-AVX2 hosts.
- The `time = "=0.3.47"` pin was removed from `lance-namespace-impls` (#8296).
- `retain_versions=0` now errors instead of panicking (#8467); deleting a branch referenced by a
  tag is rejected (#8365).

---

### The v11.0.0-beta.6 -> v11.0.0-beta.16 delta (the v11 beta frontier)

91 commits, **one newly `breaking-change`-labeled**: #8235. This brings the full v11 delta from
`v10.0.0-beta.7` to **313 commits and 14 breaking PRs** (#8024, #8025, #8026, #8027, #8028,
#8051, #8095, #8159, #8172, #8188, #8206, #8235, #8347, #8360). Structural invariants all held
at beta.16: 26 crates, 16 transaction ops, `num_retries` 20, `next => 2.3` / default 2.1 (no
2.4), arrow 58, datafusion 54, MSRV 1.91.0, Edition 2024, Python 3.10+, manifest feature flags
unchanged (bit 128 allocated, `FLAG_UNKNOWN` 256).

The **final** added two more breaking PRs (#8407, #8535) for **357 commits and 16 breaking PRs**
to `v11.0.0`, and reallocated bit 128 to `FLAG_COVERED_INDEX_METADATA` as described above. Every
structural invariant above still holds at `v13.0.0-beta.4`.

**Breaking:**

- **Compaction gained row and byte budgets** (#8235) - `max_source_rows: Option<usize>` and
  `max_source_bytes: Option<u64>` join `max_source_fragments` on `CompactionOptions`
  (`rust/lance/src/dataset/optimize.rs:278,287`), each with a matching `lance.compaction.*`
  config key. The label is on the options struct changing shape; the feature itself is additive.

**Net-new:**

- **Lightweight version references** (#8523) - `Dataset::version_refs()` -> `Vec<VersionRef>`
  lists manifest locations without deserializing every manifest, unlike `versions()`. Section 7.
- **`Dataset::migrate_to_stable_row_ids`** (#8521) - one `Merge` commit converts an existing
  dataset to stable row IDs and flips the flag atomically; `with_max_retries(0)`, so quiesce
  writers first. Supersedes "stable row IDs cannot be turned on later". Section 8.
- **Per-fragment column writes** (#8313, renamed `write_columns` by #8622) - survive compaction.
- **Compaction fragment exclusion** (#8532) - `excluded_fragment_ids: Vec<u32>` (`optimize.rs:295`).
- **AMX-FP16 IVF acceleration** (#8540) - ships `LANCE_DISABLE_AMX` and `LANCE_AMX_FP16_CC`, the
  only new `LANCE_*` env vars in the whole v11 line, and makes partition assignment exact where
  it engages. See `performance.md`.
- **External manifest stores: object storage became authoritative** (#8499). Section 9.3.
- FTS: MAXSCORE for pure SHOULD queries and its metrics (#8474, #8475), exact posting load
  policies (#8667), chunked posting reads during segment merge (#8668). Java: manifest writer
  version and location metadata (#8450, #8451), efficient dataset version count (#8453).
- `perf(dataset)`: `get_fragment` binary-searches the manifest (#8636), with a fall-back to
  linear scan for legacy manifests that are unsorted (Lance <= 0.10) or hold duplicate fragment
  ids (Lance <= 0.16) - the same legacy shapes #8206 made uncommittable.

**Correctness fixes in this window, split by whether upgrading is enough.**

*Requires rewriting or repairing data already on disk - upgrading alone does not heal it:*

- #8382 - malformed variable-width Arrow offsets. Reachable in practice via `slice_arrays`
  page-splitting, so not theoretical.
- #8669 - JSON columns updated from string expressions hold raw text. Rows updated with an
  explicit `jsonb '...'` were always fine.
- #8509 - reordered sources in indexed merge insert; re-run the affected merges (the old
  statistics were misleading too).
- #7703, #8539 - invalid manifests already committed; validation is commit-time only, so
  existing bad manifests stay bad.
- #8459 - non-atomic tag creation. A clobbered tag is **unrecoverable and undetectable**;
  re-create it manually.
- #8378 - Windows UNC share roots. Data "written to a UNC URL" actually landed on the local drive.
- #8482 - FTS metadata not written when a distributed build had no partitions; re-run the build.

*Read-path only, heals on upgrade:* #7371, #7966, #8443, #8525, #8534, #8536, #8542, #8577,
#8587, #8588, #8591, #8592, #8593, #8594, #8595, #8596, #8597, #8598, #8599, #8600, #8602,
#8603, #8609, #8613, #8618, #8620, #8636, #8650, #8666, #8668, #8682, #8687, #8388, #8381.

Three worth calling out individually:

- **#7966** is not purely a type-support widening. ZoneMap zones over Decimal128/256 columns
  written by **Lance 8.0.0** carry typed-null extrema despite holding real values, and the old
  `zone_has_finite_min` guard skipped those zones - silently dropping matching rows. Reading
  heals on upgrade, but **pruning selectivity stays degraded until the index is rebuilt**
  (`rust/lance-index/src/scalar/zonemap.rs:203-205`).
- **#8542** - `multivec_distance` with a query length that is not a positive multiple of `dim`
  silently scored every row `1.0 - 0.0` instead of erroring (`rust/lance-linalg/src/distance.rs:411`).
- **#8499** is the special case: legacy external-store rows still carry `e_tag`, but new readers
  set `e_tag: None` and ignore them, so mixed-version rows converge with **no migration**. The
  stale-ETag race can still fire while legacy *finalizers* remain in the fleet.

**Security:** #8613 bumps `h2` to 0.4.16 for RUSTSEC-2026-0258.

---

### v11 silent-corruption and wrong-results fixes

Eleven fixes in the v11 line address failures that produced **no error** - wrong data, missing
rows, or a hang. Each names the condition that triggers it, so you can tell whether a dataset
written on an earlier v11 beta is affected. The `beta.6 -> beta.16` window added more; they are
listed in that delta above, split by whether upgrading is enough.

**Data-loss class:**

- **Cleanup irreversibly deleted live overlay data** (#8267). Six manifest/fragment walkers read
  only `Fragment::files` and missed overlay data files; `process_manifest` builds the cleanup
  keep set, "so an overlay old enough to be a deletion candidate is irreversibly deleted from the
  live dataset". Affects datasets using data overlay files (`FLAG_UNSTABLE_DATA_OVERLAY_FILES`).
- **A fragment-less manifest could be published** (#8438). `Operation::UpdateMemWalState` rebuilt
  its manifest without `final_fragments`, "so the commit publishes a manifest with **no
  fragments**. Every row in the table disappears." MemWAL tables only.
- **Stale row-id sequences after overwrite** (#8078). `RowIdSequenceKey` was keyed on
  `fragment_id` alone, so after `WriteMode::Overwrite` with a shared `Session`, reads got the
  previous generation's sequence: "row ids are reported for rows that no longer exist, row counts
  disagree with the manifest, compaction rechunks more ids than the fragments physically hold,
  and the same id can look live in two fragments at once." The cache key now includes
  `row_id_meta`.
- **Tencent COS double-commit** (#8369) - see section 9.3.
- **MemWAL compaction generation mixup** (#8262): progress kept the larger generation, so a late
  job's rows were written under another job's marker - "mutations under a generation it did not
  produce, and anything reading only the marker could then stop serving SSTables whose rows were
  never inserted."
- **Stale `index_section` offset** (#8308): a manifest reused after its last index was dropped
  kept the prior offset, which "would point at unrelated bytes in the new manifest file".
- **Dictionary index width mismatch** (#8220): nullable dictionary normalization could widen
  indices to UInt32 while the page stayed declared Int8.

**Wrong-results class** - these directly contradict "this index returns correct results":

- **A KNN row returned twice, one ranked by a stale vector** (#8342).
  `optimize_indices(num_indices_to_merge >= 1)` "can leave two copies of the same row in a vector
  index, and a KNN query then returns that row twice, one ranked by its pre-update vector."
- **BloomFilter matches silently disappeared** (#8223): after deferred-remap compaction the index
  "returned the original zone ranges without applying that mapping", so matches on moved rows
  vanished.
- **Every approximate cosine distance was shifted** (#8393): IVF_RQ's query-factor match "still
  grouped Cosine with Dot and subtracted `1.0`".
- **FTS could prune a competitive document** (#8473) - WAND score upper bounds were not
  conservative against f32 accumulation order. Separately, fragment-restricted FTS scans used
  only the first segment's coverage bitmap, so "matching rows in later segments could be filtered
  out" (#8211).
- **A query could hang indefinitely** (#8350): an IVF delta taking the no-more-probes early
  return never decremented the late-search barrier. "Every delta must reach the barrier, even if
  it has no partitions left to search, so that siblings waiting for the initial search can
  proceed."

### v11.0.0 final (the beta.16 -> final delta)

Two more `breaking-change`-labeled PRs landed after `beta.16`, plus net-new surface the beta
never carried. 44 commits.

**Breaking:**

- **Bit 128 reallocated** - `FLAG_MEM_WAL_INDEX_CATCHUP` retired (#8680), replaced by
  `FLAG_COVERED_INDEX_METADATA` (#8535). Covered above and in section 7.
- **DataFusion filter planning uses the caller's session** (#8407, labeled `breaking-change` /
  `A-python`).

**Net-new:**

- **Covering indexes** (#8535). `IndexMetadata.covering_fields` (proto field 11) is "the
  trailing subset of `fields` whose values the index carries but is not keyed on, letting a
  query that only projects those columns be answered without a fragment take." `fields` is
  redefined - `fields[0]` is always keyed, trailing entries may be merely carried. Index
  invalidation widens to any column in `fields`, keyed or carried. Additive on the wire, and
  "no index builder writes carried values yet, so today every declaration is ahead of its
  storage." Section 11. (Still the live contract at `v13.0.0` and `v14.0.0-beta.14`: without
  manifest bit 13 carried columns are the trailing suffix of `fields` - see the v13.0.0 final
  delta, #9159.)
- **`merge_insert` gained `write_mode`** (#8423): `Auto` (default), `RewriteRows`, or
  `RewriteColumns`. Under `RewriteColumns` an updates-only partial-schema merge "patches the
  source columns into the fragments that already hold the matched rows instead of rewriting
  whole rows", through a new `InPlaceMergeInsertExec`.
- **`Scanner::with_row_addr_prefilter(RowAddrMask)`** (#7288) - pass a precomputed row-address
  allow/block mask as a prefilter into vector and plain scans.
- **Deleted-row-id diff between two versions** (#8589) - `get_deleted_row_ids` returns "the ids
  live at the begin version and absent at the end version". Version 0 is the empty snapshot;
  reversed ranges and endpoints without stable row ids are rejected. Exposed in Python and Java.
- **Typed Python commit conflicts** (#8563) - `lance.commit.CommitConflictError` with a
  `retryable` attribute, on the standard `LanceDataset.commit` path and on `add_columns`,
  replacing "a bare `OSError` whose message clients must string-match". It subclasses `OSError`,
  so existing `except OSError` handlers keep working; switch them to the typed class to use
  `retryable`.

**Fixes needing action beyond upgrading:**

- **#8834 (first shipped in `v12.0.0`) - rebuild affected HNSW indexes.** "An insert landing mid-write can append itself to a
  node the writer already emitted, so the written index holds edges to ids it does not contain.
  Nothing catches it at write time." The reader now self-heals - `load` drops ids naming no node,
  no rewrite required - but the dropped edges are permanently lost recall until a rebuild. A bad
  `entry_point` is still refused outright: "one edge lost beats every query over the index lost".
  The same PR covers a MemWAL case where "the generation's index then covered fewer rows than its
  own SSTable, and SSTable vector search is index-only - no brute-force scan - so those rows
  stopped answering once the frozen memtable retired."
- **#8101 (first shipped in `v12.0.0`) - de-duplicate by hand.** With a **nullable primary key**, "a row holding a null in its
  key never matches its own earlier copy, so `merge_insert` inserts a second row rather than
  overwriting, and every repeat write adds another", and MemWAL compaction folds flushed data in
  by matching on the key, duplicating silently. The fix only blocks future manifests - it goes in
  `write_manifest_file`, rejecting a nullable PK with "Primary key column and all its ancestors
  must not be nullable". **Existing duplicates are not repaired.**
- **#8427 - recreate the index.** An index a newer Lance wrote was silently *deleted* by an older
  build: "For an index whose version this build cannot read, that turns 'ignore it' into 'delete
  it' on the next commit of any kind." Invisible in-process, since `commit_transaction` seeds the
  cache with the unfiltered list - "only a cold reader sees the loss."
- **#8511 - rebuild LabelList.** "A complete reordered source was misclassified as partial,
  causing an in-place column rewrite whose LabelList index still claimed coverage of the
  rewritten fragment."
- **#8513 - re-compact.** "Execution applied that target again as a hard `max_rows_per_file`, so
  each task above the target produced a full fragment followed by a small remainder that could
  become isolated."
- **#8839 - chmod existing files.** Data and index files were created rejecting `group` and
  `other` permissions, "which caused us trouble when using NFS"; the default is now 0o666. Files
  already written keep their old mode.
- **#8904 - restart long-lived sessions.** The index metadata cache was keyed by dataset
  URI/store identity and version, "but a recreated dataset starts its version history over, so a
  long-lived session could reuse index metadata from the previous incarnation." Now keyed on the
  manifest ETag.

**Heals on upgrade:**

- **#8512** - ZoneMap "retained physical row addresses from index creation. Deferred-remap
  compaction moved those rows and supplied a fragment-reuse remapper when the index was loaded,
  but ZoneMap search never applied it," silently dropping live rows. (Distinct from the
  stable-row-id path below.)
- **Address-domain indexes stopped falsely claiming compacted fragments.** On a stable-row-id
  dataset a rewrite used to advance every index's `fragment_bitmap` onto the new fragment ids.
  The Rewrite path now branches on `results_are_row_addrs()`: address-domain indexes get
  `drop_rewritten_fragments` instead, since "claiming coverage of the new fragments would make it
  answer queries with addresses that no longer resolve"
  (`rust/lance-table/src/transaction/manifest_build.rs:818-833`). New compactions are safe;
  an index damaged under v10 or earlier must be recreated. Section 11.5.
- **#8410** - Pylance 6.0.1 "cast each miniblock structural level count to `u16`", so list pages
  with a dense prefix and many trailing empty or null lists wrapped the header while the RLE
  payload kept every level. Restores read compatibility for files already written.
- **#8529** - unknown index detail types "were retained in the manifest but still entered the
  usable-index view and maintenance paths", so maintenance could try to open opaque metadata or
  rewrite fragments without preserving foreign index coverage.
- **#8671** - the row-id high-water mark was lost across restore.
- **#8708** - data files were not deleted when cleanup retained an older tag (storage leak;
  already-leaked files need a cleanup re-run).

### v12 (release-root/12.0.0-beta.N -> v12.0.0-beta.6)

81 commits, **exactly 3 `breaking-change`-labeled PRs** (#8606, #8640, #8903 - verified by
querying labels for all 74 PR numbers in the range). No new index types; the only format-spec
proto change in the whole range is the bit-8 reservation.

**Breaking:**

- **`WrappingObjectStore` implementors must add `wrap_paginated`** (#8606). "BREAKING CHANGE:
  `WrappingObjectStore` implementors must add `wrap_paginated`. There is no default, so the
  compiler points at every one of them." A wrapper returns `Some` to keep pushing listings down
  or `None` "to give the pushdown up and have them fall back through the wrapped `inner`", and
  one wrapper giving it up gives it up for the whole chain.
- **MemWAL `ShardManifestStore` renamed and narrowed** (#8640): `read_latest` -> `latest`,
  `read_latest_uncached` -> `refresh_latest`, `write` crate-private (reached via `commit_update`,
  `claim_epoch`, `initialize_shard`). "Downstream `commit_update` closures need no change:
  setting `version: current.version + 1` is exactly what the check expects."
- **`lance-namespace` 0.8.5 -> 0.11.1** in Python, 0.7.7 -> 0.11.1 in Java (#8903). Four
  `LanceNamespace` methods return response objects instead of bare values - `count_table_rows`,
  `query_table`, `namespace_exists`, `table_exists`. "Anyone implementing `LanceNamespace`
  themselves will need the same signature updates." Section 13.

**Format:**

- **Bit 8 reserved without being spent** (#8580). `FLAG_MIXED_DATA_FILE_VERSIONS = 1 << 8`,
  declared equal to `FLAG_UNKNOWN` and enforced by a compile-time assert, plus a
  `STICKY_PAIRED_FLAGS` carry mechanism. Spec text: implementations "that do not support the
  per-file exact-version contract must treat this bit as unknown." Only this reservation merged;
  #8581-#8585 (activation, per-op write targets, propagation, compaction targets, bindings) are
  **not in the tree**. Datasets with the bit set are still refused.
- Flag constants are now written as bit shifts rather than decimals (#8893) - "so the bit layout
  is visible at the declaration site without changing serialized values or compatibility
  behavior."

**Net-new:**

- **`ObjectStore::read_dir_page`** (#8606) - "one page of the immediate children of a prefix plus
  an opaque token that resumes after it." The trap: "One page is one request, so a page can hold
  fewer children than `limit` asked for and still be followed by more ... Callers walk until the
  returned token is `None`, not until a page comes back short."
- **Python `ObjectStoreProvider` registration** (#8522) - registers an out-of-tree provider at
  process runtime for transparent use by `lance.dataset(...)` / `lance.write_dataset(...)`. New
  surface: `_ObjectStoreRegistry()`, `registry.register_provider(scheme, provider)`,
  `Session(store_registry=...)`, `_ObjectStoreProvider.memory()`.
- **`BinaryView` accepted by the packed blob writer** (#8700) - "No changes to the on-disk format
  or persisted bytes. Existing `Binary` and `LargeBinary` inputs produce identical output."
- **Column slice stitching** (#8660) - stage immutable physical row slices during long fragment-
  local rewrites and publish only after "exact, gap-free coverage has been validated against the
  fragment snapshot". Compatible files are concatenated by relocating encoded pages; others fall
  back to decode/re-encode. "The public surface in this PR is intentionally Rust-only."
- **Two new `LANCE_*` env vars, and only these two in the whole range**:
  `LANCE_IO_SERVER_SIDE_COPY_ENABLED` and `LANCE_DEEP_CLONE_STREAM_CONCURRENCY`. Section 13.
- **Format-spec changes now require a PMC vote**, enforced by a `format-spec-vote` CI gate
  (#7399): "Keep a spec change in its own PR, together with the matching `protos/` change and
  only the library edits needed to compile."

**Fixes:**

- **#8679** - latest-version resolution no longer lists the whole `_versions/` prefix. On a
  ~340k-version table that was "~344 sequential `ListObjectsV2` pages: **~25s of pure I/O
  wait**", paid by every `open_table`/`describe`/`merge_insert`. Heals on upgrade.

**In flight, not landed** - do not treat as shipped behavior: generic block v5 sequence
compression (1 of 10 merged, #8324, which "introduces no protobuf variants or production
selector changes"; the other nine landed in `v14.0.0-beta.9`), and mixed data-file versions
(1 of 6, #8580; landed in `v12.0.0`). Several `xuanwo/*` remote
branches touch blob reuse indexes, stable field ids and sparse writers; none is merged into a
v12 beta.

---

### The v12.0.0-beta.6 -> v12.0.0-beta.15 delta

89 commits across nine beta tags (beta.7 .. beta.15), **exactly 2 `breaking-change`-labeled PRs**
(#8800, #8915 - verified by intersecting the 80 PR numbers in the range with every merged
`breaking-change` PR), taking the v12 line to **5**. The line has not re-rooted: no
`release-root/13.0.0-beta.N` exists and no `v12.0.0` final has been cut. No new index types, no
new crates.

**Every structural invariant still holds** at beta.15: 26 crate directories, 16 transaction ops,
`CommitConfig.num_retries = 20`, arrow 58.0.0, datafusion 54.0.0, MSRV 1.91.0, edition 2024,
`requires-python = ">=3.10"`, `FLAG_COVERED_INDEX_METADATA = 128`,
`FLAG_MIXED_DATA_FILE_VERSIONS == FLAG_UNKNOWN` (bit 8, still reserved and unspent, with the
`const _: () = assert!(...)` still pinning them together), and no new manifest feature flag.

**The label is a floor, not a ceiling.** The two largest behavior changes in the range carry a
conventional-commit `!` but **no** `breaking-change` label, so the release bot did not count them
and the major did not re-root on them.

- **`stable` now resolves to 2.2, and 2.2 is the default file version** (#8657, beta.15).
  `stable_file_version()` returns `ConcreteFileVersion::V2_2` and `#[default]` moved from `V2_1`
  to `V2_2` (`rust/lance-file/src/version.rs:18-45`). It reaches new datasets through
  `impl Default for DataStorageFormat` (`rust/lance-table/src/format/manifest.rs:677-680`), and
  Python's `write_dataset` inherits it because its default routes through `"stable"`
  (`python/python/lance/dataset.py:8059`). Upstream's framing: "Lance 2.2 is the current stable
  file format, but the centralized release policy and enum default still resolve new datasets to
  2.1. As a result, the `stable` selector and default writes lag behind the intended stable
  format." **The docs were not updated** - the `stable` row of the alias table in
  `docs/src/format/file/versioning.md` still reads only "Alias for the default version for new
  datasets in the Lance release you are running", unchanged through `v13.0.0-beta.4`, so the code
  remains the authority. (The *file* is no longer byte-identical: it gained a 29-line
  "Compatibility Caveats" section in the `v12.0.0` final - see the FSL note below.) `next` still resolves to 2.3, `is_unstable()` is still
  `matches!(self, Self::V2_3)`, and no 2.4 exists. Section 3.1.
- **IVF_RQ defaults to 5 bits per dimension, not 1** (#8936, beta.12).
  `RABIT_DEFAULT_NUM_BITS: u8 = 5` (`rust/lance-index/src/vector/bq.rs`) drives both
  `RQBuildParams::default` and `RabitBuildParams::default`; the Python `build_rq_model` stub
  default moved with it. Roughly a **4.4x index-size increase** at the default - upstream's
  100M x 768d example went from ~10.8 GiB to ~47.3 GiB. `Fast` search mode "uses only the 1-bit
  sign code even when the index stores additional bits", so it pays the storage without using it;
  set `num_bits=1` explicitly to opt out. Section 11.1.

**Breaking (labeled):**

- **Predecessor-conditioned publication for external manifest stores** (#8800, beta.12).
  `ExternalManifestStore::put_if_predecessor` "reserves a version only if the store's record for
  the predecessor still carries the identity the writer observed"; `CommitHandler::commit_after`
  publishes on that condition and "refuses with `PrerequisiteFailed`", "never a conflict". The new
  trait methods are default-implemented, so the hard compile break is the new
  `ManifestLocation.identity: Option<String>` field killing struct-literal construction - "A
  dataset recreated at the same version has a different one". No built-in store implements the
  contract; unconditioned commits are unaffected. Section 9.
- **Namespace merge-insert accepts multiple key columns** (#8915, beta.12).
  `MergeInsertIntoTableRequest.on` moves from `Option<String>` to `Option<Vec<String>>`; Rust
  callers wrap a single column in a list. The subtle part is arity-dependent NULL handling: "a
  single-column key treats NULL as equal to NULL, while a composite key uses standard SQL
  equality, under which a NULL key matches nothing - not even a byte-identical NULL." This also
  moved the **Rust** `lance-namespace-reqwest-client` to `0.12.0` while Java and Python stay on
  `0.11.1` on purpose: "The Java and Python `lance-namespace` pins stay on 0.11, so their
  generated models still send `on` as a bare string and rely on the promotion described above."

**Reverted - do not treat as shipped:**

- **Column slice stitching (#8660) was reverted at beta.9** (#8926). "The ColumnSlice lifecycle
  introduced in #8660 should not ship while the caller-managed replacement in #8923 is being
  developed." The revert removed `concat.rs`, encoded-file concatenation, and the stitching path,
  "restoring the previous binary-copy compaction implementation". `rust/lance-file/src/concat.rs`
  exists again at beta.15, but it holds #8923's caller-managed parts, not the reverted work.

**Proto changes:**

- **MemWAL `SsTable` gained three optional accounting fields** (#8981, beta.14 - the range's only
  `format-change`-labeled PR): `in_memory_bytes` (3), `physical_rows` (4), `primary_key_bytes` (5)
  (`protos/table.proto:781,786,797`). All optional; "a reader must not treat an absent value as
  zero". Downstream struct literals for `SsTable` need updating. Section 10.
- **`FilteredReadOptions` gained `materialization_readahead_bytes` (13) and `batch_size_bytes`
  (14)** (`protos/filtered_read.proto:71,76`; #8919, #8933). These are **not** format changes
  under a new governance rule in `protos/AGENTS.md`: execution-plan schemas ("`ann.proto`,
  `filtered_read.proto`, and `table_identifier.proto`") "are wire contracts, not persisted Lance
  formats. Changes to them belong with their implementation and do not require a format vote or a
  `docs/src/format/` change."
- `transaction.proto`, `ann.proto` and `index.proto` have **zero** field-number changes in the
  range. Proto comment style is now CI-enforced (#8991, `ci/check_proto_comments.py`), which
  accounts for a large but semantically empty proto diffstat.

**Net-new, non-breaking:**

- **Caller-managed data file parts** (#8923, beta.12) - `DataFileTarget`
  (`rust/lance/src/dataset/data_file.rs:49`), `DataFilePart` and `BlobTargetId`
  (`rust/lance-file/src/concat.rs:121,:46`). Explicitly format-neutral: "No new Lance file,
  manifest, transaction, target, or part format is introduced. The completed output is an ordinary
  DataFile committed through the existing transaction path; readers cannot distinguish it from a
  normally written file."
- **Cleanup of specific versions** (#8617, beta.7) - `versions: Option<HashSet<u64>>` on the
  cleanup params (`rust/lance/src/dataset/cleanup.rs:1351`), surfaced as
  `dataset.cleanup_old_versions(versions=[2])` and Java `CleanupPolicy.withVersions`. "The filter
  combines with existing cleanup filters; current and tagged versions remain protected."
- **`LanceDataset.slice(start, end, columns=None)`** (#8059, beta.12) - "equivalent to
  take(list(range(start, end))) but implemented as a thin wrapper over scanner(offset=start,
  limit=end-start), reusing the existing offset/limit scan pushdown instead of materializing an
  index list."
- **Six more scanner options on `LanceFragment.scanner`** (#8429, beta.7): `use_scalar_index`,
  `io_buffer_size`, `late_materialization`, `include_deleted_rows`, `batch_size_bytes`,
  `strict_batch_size`.
- **Python index retraining restored** (#8786, beta.7) - `optimize_indices(retrain=...)` had been
  silently unreachable from Python since #4726; #8047 restored the Rust path "but the PyLance
  binding, documentation, and test were not restored with it."
- **`MemTableVisibility`** (#8835, beta.7) lets a MemWAL writer read its own indexed prefix -
  "Sound only for a writer reading its own prefix under the lock that makes it the sole writer."
- **Blob materialization readahead budget** (#8919, beta.10) - a scanner-level byte budget that
  "admits a single oversized batch for forward progress" and preserves output order.
- **Namespace-managed clone removed** (#8964, beta.13): "That clone mode is no longer supported
  ... `with_source_dataset` remains as a deprecated compatibility shim because published v12 beta
  releases exposed it."
- **Env vars:** the only three new `LANCE_*` names in the range are bench-only and confined to
  `rust/lance-index/benches/two_file_shuffle_read.rs` - `LANCE_SHUFFLE_BENCH_DISTRIBUTION`,
  `LANCE_SHUFFLE_BENCH_FIXTURE_ROOT`, `LANCE_SHUFFLE_BENCH_IMPLEMENTATION`. None user-facing, none
  removed.

**Correctness fixes that need a rebuild, rewrite, or repair** (they do *not* heal on upgrade):

- **#8779** (beta.12) - NGRAM FTS defaults were not substring-safe. "Existing NGRAM indexes retain
  their persisted analyzer behavior and must be rebuilt to adopt the corrected defaults."
- **#8510** (beta.11) - compaction crossed logical columns. "Binary-copy eligibility only required
  source files to agree with one another ... so uniformly reordered source files crossed logical
  columns after compaction." Data already compacted from uniformly reordered fragments is wrong on
  disk and must be rewritten.
- **#8984** (beta.14) - index maintenance could resurrect a dropped index: "A drop is encoded with
  an empty `new_indices` list, so stale optimize or append operations could be rebased after it and
  publish index metadata again." Index metadata already republished must be re-dropped.
- **#8837** (beta.7) - a MemWAL shard whose rows average below ~2.7KB never sealed on the byte arm
  and then could not be reopened: "Replay hits the same wall while rebuilding the tail memtable's
  indexes, so the shard cannot be reopened either." A shard already in this state needs repair.
  "A 1024-dim f32 vector is safe; 512-dim or 128-dim is not."

**Correctness fixes that heal on upgrade** (read-path, query-time, or write-blocking):

- **#8842** (beta.15) - RaBitQ FastScan above 1024 rotated dimensions overflowed: "a distance
  becomes `true_sum % 65536` and the ranking collapses." Query-time, but recall measured on an
  affected index before the fix is invalid.
- **#8855** (beta.14) - FM indexes on stable-row-id datasets "dropped matches outside fragment 0"
  because `FMIndexScalarIndex` declared logical row IDs instead of row addresses.
- **#8351** (beta.7) - stale vector-segment rows displaced correct top-k: "Ownership was applied
  only after the sub-index local top-k."
- **#8832** (beta.12) - PyArrow/Substrait timestamp literals decoded as the wrong unit: a filter
  "matched 0 of 100 rows where 49 was correct ... the literal arrived a million times too large."
  Any result set computed through such a filter before the fix is suspect.
- **#6236** (beta.7) - float filters compared bit encodings, so `value < 0.0` returned `-0.0` and
  `value = 0.0` missed it.
- **#8441** (beta.11) - an index this build could not open "fails that commit and every one after
  it, leaving the dataset unwritable rather than merely unreadable". Stuck datasets become
  writable again on upgrade.
- **#8935** (beta.12) - rebasing against a read version a concurrent cleanup had removed unwrapped
  a `DatasetNotFound`; under `panic = "abort"` (common under FFI) "this aborts the entire host
  process".
- **#7740** (beta.12) - an undecodable inline transaction no longer fails `load_manifest`, so an
  older build can open a dataset whose transaction uses a newer op type.
- **#9020** (beta.14) - the 2.1+ writer could not re-write what it had just written: "`write(read(write(x)))`
  fails on data this writer had just accepted." Blocks the write; no bad data lands.
- **#9048** (beta.15) - a sliced boolean column "reads from `2 * offset` and runs off the end of
  its values buffer". Panic, not silent corruption.
- **#7962** (beta.15) - the scalar index cache served results from a rotated-away store.
- Also: #8827 / #8841 (out-of-range and empty all-null dictionary keys), #8379 (nested column
  casts during schema evolution), #8929 (blob v2 complete schema collapsing to minimal), #8934
  (1-bit booleans in the single-row full-zip fallback), #7494 (duplicate field when merging
  identical `List<Struct>`), #8612 (fully deleted batch with no row to copy), #8888 / #8737 (u8
  distance accumulator overflow, unchecked cosine length), #8922 (FTS v1 merge reads), #8845
  (`distance_range` dropped for the MemWAL fresh tier), #8626 (system columns missing from SQL
  queries), #8772 (`analyze_plan` profiling the wrong join side).

**Behavior change worth calling out separately:** **#8940** (beta.12) made wrong-case GooseFS
`storage_options` keys a hard error - "Uppercase or mixed-case spellings such as
`GOOSEFS_MASTER_ADDR` are rejected with an explicit error - they are not ignored, and they are not
treated as the matching environment variable." A config that appeared to work by accident now
fails loudly. Paired with **#8943**, which added `64MB`-style binary-unit suffix parsing to
`goosefs_block_size` / `goosefs_chunk_size`. Section 13.

**In flight, not landed** - unchanged from beta.6: generic block v5 compression is still **1 of 10
merged** (#8324; #8325-#8333 all open) and mixed data-file versions still **1 of 6** (#8580, the
reservation only). New to watch: **#8997**, "upgrade to arrow 59, DataFusion 55, and pyo3 0.29",
open at beta.15 - the next big dependency break, and the reason arrow 58 / datafusion 54 still hold.
(Later: generic block v5 completed in `v14.0.0-beta.9`; #8997 merged only as "prepare for arrow
59 and DataFusion 55", and the real upgrade is tracked by issue #9647 - see the v14 section.)

### The v12.0.0-beta.15 -> v12.0.0 final delta

**55 commits.** The v12 line closed at **225 commits** from `release-root/12.0.0-beta.N` with
**7 `breaking-change`-labeled PRs**, not the 5 visible at beta.15: #9072 and #9101 landed in the
run-up to the final. Tags in between: `beta.16`, `beta.17`, `beta.18`, `rc.1`, then `v12.0.0`
(2026-09-17, commit `cbeec97cb`), which is **not an ancestor of `main`** - the usual stabilization
branch, not a sign of an unofficial release. GitHub Releases marks it `Latest`, crates.io carries
`lance 12.0.0` and PyPI `pylance 12.0.0`.

**#9072 (labeled) removed the caller-provided Writer / `open_part` flow.** It "replaces the
high-level caller-provided Writer and `open_part` flow with serializable part descriptions.
Callers use `Dataset::concat_data_file_parts` and construct `DataReplacementGroup` themselves;
fragment row coverage and commit fencing remain their responsibility. No separate
`FileFragment::write_columns_from_parts` entry point is retained." This **supersedes the
caller-managed data file parts note from #8923**. The caller also owns staging lifecycle now:
"Callers explicitly invoke `target.finish(dataset)` after commit to remove staging parts, or
`target.cleanup(dataset)` after abandoning the target to remove staging parts, the final file,
and Blob payloads."

**#9101 (labeled) de-routed `json_extract` / `json_get` from JSON indices** - detailed in the v13
section below, because it is the same change that carries the `!`.

**Mixed data-file versions landed.** #8581 (validation), #8582 (per-operation V2 write targets),
#8583 (propagation across dataset operations) and #8584 (compaction targeting) are all in
`v12.0.0`; #8585 exposed it in the bindings in the v13 line. `FLAG_MIXED_DATA_FILE_VERSIONS`
became a supported capability and `FLAG_UNKNOWN` moved `1 << 8` -> `1 << 9` (section 7). The
proto redefinition matters for readers: `DataStorageFormat.version` is now "the default format
version used when writing data files", and "each DataFile's version is authoritative for
decoding" once the capability is set.

**#9180 flipped a default the release notes do not advertise:** `inline_optimization_enabled`
went `true` -> `false` for manifest-index maintenance, justified with "Index-free manifests retain
sub-100 ms median reads through one million entries while materially reducing write latency and
eliminating index maintenance" and a write-p50 table showing `| 1M | 2,749 ms | 1,414 ms | -49% |`.
It carried neither a `breaking-change` label nor a `!`.

**Dependency break:** `object_store` 0.13 -> **0.14** and OpenDAL -> **0.59** (#9123).

**Needing a rewrite or repair, not just an upgrade:**

- **#9130** - a `FixedSizeList` whose inner values are all null was written unreadable: "If we had
  a fixed-size-list array where each list was non-null but consisted only of null elements (e.g.
  `FSL<2> = [[NULL, NULL], [NULL, NULL], [NULL, NULL]]`) then we would store it with
  `bits_per_values=0` and the resulting file would be unreadable." Existing files must be
  rewritten. The fix also raises a **forward** fence - post-fix files "are **not readable by
  Lance < 11.1.0**. Old readers encounter the `Compression::Constant` inner encoding in the FSL
  descriptor and panic rather than returning an error." Note the doc bug: **11.1.0 was never
  released**; the fix shipped in `v12.0.0`.
- **#8507** - v2.0 silently discarded struct-level validity, because "the stable v2.0 struct
  encoding has no representation for struct-level validity" and "callers of the public v2.0
  encoding strategy bypassed" the only guard. Data already written has lost it. The fix is also a
  new hard error for writers that relied on the permissive path.
- **#9053** - parallel HNSW builds strand nodes: "A stranded node can never be returned by a graph
  traversal. It is only found by the sparse-prefilter flat scan. On the 100-point line dataset
  used by the test, roughly 0.7% of builds (14 of 2000, debug) strand a node, usually row 0." The
  fix is build-time only, so existing graphs stay damaged - a **second** HNSW-rebuild trigger
  alongside #8834.
- **#9084** - DataOverlay commits "never refreshed the target fragments row-level last-updated
  metadata. Incremental and time-travel reads therefore could not observe overlay value changes."
  Scope is limited to the env-gated overlay path.

**Heals on upgrade:** #9141 (a shallow clone's FRI `details.binpb` stays in the source's indices
directory and was never copied, so any FRI-loading path on the clone failed not-found).

### The v13 line (release-root/13.0.0-beta.N -> v13.0.0-beta.4)

**66 commits, 2 `breaking-change`-labeled PRs.** The line re-rooted from the same base commit the
never-tagged 12.1 line used (`c3c9632a2`): `main` took `chore: bump main to 12.1.0-beta.0`, and
four commits later the bot re-rooted to 13 on the strength of **#9192** alone - the only labeled
PR before the bump commit `cfbd1b8fd`. #7465 is the second labeled PR and landed later, at
`beta.3`.

**All three `!` commits in this window carry the label** (#7465, #9192, #9101), inverting the v12
pattern where the biggest changes carried `!` and no label. The floor-not-ceiling rule still
holds as a rule; this window just is not an example of it.

- **#9192 `feat!: expose file writer page options in dataset APIs`.** The declared break is
  narrow - "adds `file_writer_options` to the public Rust `WriteParams` struct"
  (`rust/lance/src/dataset/write.rs:702`) - so anything building `WriteParams` as a struct literal
  stops compiling. `FileWriterOptions { data_cache_bytes, max_page_bytes, keep_original_array }`
  lives at `rust/lance-file/src/writer.rs:37-49`, is plumbed through Python and Java, and now
  rejects "a zero `max_page_bytes` before constructing current-format encoders".
- **#7465 `perf(encoding)!: initialize only the page metadata a read will touch`.** The trait
  break: `StructuralFieldScheduler::initialize` gained `requested_ranges`, and the page-scheduler
  `initialize` "is split into `init_ranges()` (declare the byte ranges the page needs) and
  `init_from_buffers(buffers, io)` (finish initialization from those bytes)". The public
  `DecodeBatchScheduler::try_new` kept its signature; the range-aware path is the crate-private
  `try_new_with_ranges`. **The silent part is the cache**: "Page metadata is cached per page via
  `PageDataCacheKey { column_index, page_index, view_tag }` (replacing the per-column
  `FieldDataCacheKey`)", with `view_tag` retained so a column decoded under two shapes "can't
  collide on cached state". Every warm or persisted metadata cache cold-misses across this
  upgrade. Payoff: "a cold point/range read's metadata IO is invariant to the column's total page
  count."
- **#9101 `fix(index)!: do not route json_extract predicates to JSON indices`.** The code drops
  **both** `json_extract` and `json_get`; the allow-list is now exactly `json_get_int`,
  `json_get_float`, `json_get_bool`, `json_get_string`. Three real bugs motivated it:
  `json_extract(v, 'val') = '"click"'` "searched for a quoted key and matched nothing, where the
  unindexed scan matched"; a numeric path "took a `Utf8` literal into an `Int64` btree, whose page
  scan selects its comparator from the query's type on the stated invariant that the two always
  agree, and panicked"; and `json_extract(v, 'val') > '"m"'` "returned every row: quoting is not
  order-preserving (`ab` < `ab!` but `"ab"` > `"ab!"`), so a decoded-key btree cannot answer a
  text-ordered range, and its page min/max pruning is unsound for one". The cost: "This PR changes
  the index to decline these predicates so they fall back to a full scan" - silently.

**Format changes.** `covering_fields` was redefined (#8856) - no longer a suffix of `fields`, and
a keyed column may also be carried (**superseded at `v13.0.0` by #9159**: without manifest bit 13
the legacy contract applies - carried columns are the trailing suffix of `fields` in emission
order, and a column both keyed and carried appears twice, once as a key and once in the suffix;
the bit-13 independent contract is reserved and masked out - `protos/table.proto:297-302,372-375`
at `v13.0.0`); `VectorQueryProto.covering_projection` (field 15) reserves the
query-side tag. The FRI gained a versioned contract (#9136): field 1 renamed
`versions` -> `legacy_versions`, tagged `transitions` added at field 2, and an
`OrderedCompaction` / `StablePartition` oneof, where "Legacy groups can be read as
ordered-compaction transitions; mixed histories follow fragment lineage, not the order of records
or dataset version numbers." `FLAG_FRAGMENT_REUSE_INDEX = 1 << 10` is declared and **never read**
- see section 7 (supported from `v13.0.0` - see the final delta). Only `protos/table.proto` and `protos/ann.proto` changed; `transaction.proto`,
`index.proto`, `filtered_read.proto`, `file2.proto` and `rowids.proto` are untouched across the
whole 119-commit window.

**Needing a rebuild or repair:**

- **#9204** - "Direct maps contain mapped addresses but no fragment row counts. The previous fast
  path treated all mapped values being deleted as proof that every row in each mentioned fragment
  was deleted, so a partial public remap could incorrectly keep stale index files." Such an index
  must be re-created. Trigger: a caller-supplied row-address remap over partially-deleted
  fragments.
- **#8941** - "Reject null `__ivf_part_id` values instead of treating Arrow's dummy `0` as
  partition 0." Indexes built before the fix have rows mis-assigned into partition 0.
- **#9268** - "Writing a nullable struct inside a list can lose the repetition/definition slots
  reserved for null and empty lists." This is a write-path invariant violation; upstream does not
  state that already-written files are corrupt, so treat it as rewrite-suspect rather than
  confirmed data loss.
- **#8944** - cleanup "capped the data subtree listing at the earliest retained manifest
  timestamp. Abandoned writes are not owned by any manifest and can be newer than that timestamp",
  so they were never reclaimed. Heals by **re-running** cleanup after upgrading.

**Read-path only, heals on upgrade - the useful contrast case:** **#9254**. Severe in effect - the
decoder's threshold "lands above the level written for a null list, so it hands a leaf value to
items that were written as invisible and every later value shifts by one", which "silently
corrupts data, trips the structural validity check, or panics" - but "The bytes on disk are
correct, so this is a read-path fix: existing files decode correctly once the reader agrees with
the writer, with no rewrite." Trigger: `struct<x: list<int32>>` with both struct and list
nullable, full-zip layout.

**Behavior change without a rebuild:** **#8996** - f16/f64 vector columns used to panic streaming
IVF training and now cast instead, but "An f64 above `f32::MAX` saturates to an infinity rather
than failing the cast", and `drop_rows_that_saturated` "removes exactly the rows the narrowing
broke and logs how many". Rows disappear from the index with only a log line.

**Security:** **#9212** bumped rustls 0.23.40 -> 0.23.45 for **RUSTSEC-2026-0285**. Two PyO3
advisories remain outstanding - "its advisory check remains blocked by existing PyO3 0.28.3
advisories RUSTSEC-2026-0176 and RUSTSEC-2026-0177; the PyO3 upgrade is covered separately by
#8997" (still open at beta.4; still outstanding at `v14.0.0-beta.14`, where #8997 merged only as
a "prepare" PR and the upgrade moved to issue #9647).

**Net-new, non-breaking:** `Dataset::frag_reuse_index()` public (#9112); `FileFragment::write_overlay`
-> `OverlayWriter` (#8761), the first real writer for data overlay files, with typed
`WriteOverlayError`s; `hf://` reads with `hf_enable_resolve_cache` (#9236); `HybridCompoundQueryExec`
public (#9166) and `ANNIvfBatchExec` internals exposed (#9262) for downstream plan rewriters;
Python `base_paths()` (#9191); Java `DataStorageVersion` and `FileWriteOptions`;
`LANCE_COMMIT_RETRY_TIMEOUT_SECS` (#9177). IVF optimize gained one-pass split-and-join
rebalancing (#9051) and Auto probing became metric-aware (#9195), which "retains the original Auto
policy" for Dot.

**In flight, not landed:** generic block v5 compression is **still 1 of 10** (#8324; #8325-#8333
open). #8997 (arrow 59 / DataFusion 55 / pyo3 0.29) is **still open**, so arrow 58 / datafusion 54
hold at `v13.0.0-beta.4`. (Forward note: still 1 of 10 at `v13.0.0`; all 10 merged in
`v14.0.0-beta.9`. #8997 merged as preparation only; arrow 58 / datafusion 54 still hold at
`v14.0.0-beta.14`, with the bump tracked by #9647.)

### The v13.0.0-beta.4 -> v13.0.0 final delta

**161 commits** (159 plus `rc.1` and the release commit), through `beta.5` .. `beta.20` and `rc.1`.
`v13.0.0` (2026-10-07, `0923349ba`) sits on `release/v13.0` and is the usual non-ancestor of
`main`: it is `a7b7ffbc5` (#9184) plus the two release commits, and `a7b7ffbc5` is also
`release-root/13.1.0-beta.N` and `release-root/14.0.0-beta.N` (the tag objects differ - compare
with `^{commit}`). So **everything in `v13.0.0` is in every v14 beta**. The v13 line closed at
**227 commits** from `release-root/13.0.0-beta.N` with **7 `breaking-change`-labeled PRs**: #9192
and #7465 (above) plus #9479, #9551, #7905, #9547, #9159. crates.io `lance 13.0.0` and PyPI
`pylance 13.0.0` (`>=3.10`) make it the **new stable pin**.

Invariants held at `v13.0.0`: 26 crate directories, 16 transaction ops, `num_retries = 20`, arrow
58 / datafusion 54, MSRV 1.91.0 (pinned toolchain moved 1.97.0 -> 1.98.1, #9577), edition 2024,
and `rust/lance-file/src/version.rs` byte-identical (stable 2.2, next 2.3, no 2.4). The Rust
`lance-namespace-reqwest-client` moved 0.12.0 -> **0.13.0** (#9184); Java stays 0.12.0 and Python
`>=0.11.1,<0.12`.

**Breaking (labeled):**

- **#9479 (beta.10) - one JSON accessor.** "Breaking API changes:
  `lance_index::scalar::inverted::json::JsonTextStream::new` is replaced by the fallible `try_new`,
  which rejects a column that does not hold JSON, and `jsonb_to_json` is removed in favor of
  `JsonValues::to_text`." Behavior moves too: "`JsonArray::json_path` now returns every match of a
  multi-match path as one JSON array, the same as `json_extract`", and Arrow JSON text
  (`arrow.json` over `Utf8`) is now tokenized as JSON by FTS and accepted by the JSON scalar
  index. Existing FTS indexes are safe - "An FTS index records its tokenizer when it is created,
  so existing indices keep theirs." No format change.
- **#9551 (beta.14) - duplicate-pair output.** Breaks the API that #9493 added in this same
  window: "**Output order.** Pairs now come in tile order: partition, anchor batch, candidate
  batch, anchor row, candidate row. Before, each anchor's pairs were contiguous." Quantized cosine
  values "are now `1 - cos` of the reconstructions." Upstream: "The feature is new and has no
  users yet." Default `max_concurrency` is now the CPU pool size; Python `memory_limit` defaults
  to 256 MiB, and 0 forces spill.
- **#7905 (beta.16) - BM25F `combined_fields`.** "Adds a `combined_fields` full text query that
  scores several text columns as one virtual field." The label marks the API addition, not a
  consumer break. The first cut errored when a target column had not indexed a fragment; #9444
  (beta.19) replaced that with a flat scan over uncovered fragments. Bindings: Python
  `combined_fields_query` / `CombinedFieldsQuery` (#8550), Java (#8549). Scores are
  row-granular; `list_element` targets are rejected. Section 11.3.
- **#9547 (beta.19) - `merge_columns` field ids.** "BREAKING CHANGE: `FileFragment::merge_columns`
  no longer takes a `max_field_id` argument" (`rust/lance/src/dataset/fragment.rs:2312`). Rust
  only; Python `LanceFragment.merge` and Java `Fragment.mergeColumns` are unchanged. The bug it
  closes is silent - see the repair list.
- **#9159 (beta.19) - index keys separated from covering fields.** Spec and a reserved fence only:
  under the flag "`fields` contains key fields only and `covering_fields` is an independent
  declaration that may overlap it", and the dependency set is the union. The PR text says bit
  11; the code puts `FLAG_INDEPENDENT_COVERING_FIELDS` at **`1 << 13`** (bit 11 went to spilled
  lineage, bit 12 to the fragment tree) and masks it out of the supported set. Without the bit
  the legacy contract stays live: carried columns are the trailing suffix of `fields` in emission
  order, and a keyed-and-carried column appears twice (`protos/table.proto:297-302,372-375`).
  Section 11.

**Unlabeled behavior changes** (the label is still a floor):

- **IVF probing defaults** - #9184 (the commit `v13.0.0` is cut from): "Keep vector probe settings
  unset until explicitly configured so dataset and MemWAL queries inherit adaptive defaults", and
  "Preserve `nprobes(N)` as an exact minimum/maximum setting". #9467 (beta.10) recalibrated Dot
  Auto probing (k=1: margin 0.14, floor 56 / cap 112 partitions; k=2-10: 144 / 432; k=11-100:
  200 / 768); "Fixed nprobes, explicitly bounded Auto ... retain their behavior". Latency and
  recall at default settings move on dot-product indexes. Section 11.1.
- **DataFusion memory** - #9183 (beta.5): "`mem_pool_size()` now multiplies by the effective
  partition count" (was a flat 150 MB). #9408 (rc.1) gives each spilling execution its own pool,
  so "concurrent executions can consume multiples of `LANCE_MEM_POOL_SIZE` and
  `LANCE_MAX_TEMP_DIRECTORY_SIZE`" - limit concurrent index builds or size the per-execution
  budgets. See `performance.md`.
- **Conflict matrix** - #9361 (rc.1, `format-change`): `UpdateConfig` that touches schema or field
  metadata now conflicts with `Restore` - "a caller racing a restore now sees a conflict instead of
  a silently reinstated value". #9436 (beta.8): `Update` vs `Project` now conflicts (retryable) -
  "a column rewrite could commit over a projection that removed the very field it rewrote."
  Section 9.
- **#9555 (rc.1)** - a deep `Clone` committed directly (Python `LanceOperation.Clone`, Java
  `org.lance.operation.Clone`) is rejected (`OSError` / `IllegalArgumentException`); only
  `deep_clone` may commit one. Before: "The commit succeeds and `count_rows()` looks right, but the
  target has no `data/` directory and any scan fails".
- **#7180 (rc.1, `format-change`)** - branch name `main` is reserved: "The exact name `main` is a
  virtual name for the default branch"; names are case-sensitive. Section 7.
- **#8813 (beta.15)** - a JSON-path scalar index with an inverted target is a `NotSupported`
  error.
- **#9420 (beta.7)** - `FLAG_UNKNOWN` had collided with `FLAG_FRAGMENT_REUSE_INDEX` on bit 10
  after #9119 took bit 9; #9420 moved it up and pinned `FLAG_FRAGMENT_REUSE_INDEX < FLAG_UNKNOWN`
  with a compile-time assert. Later tagged-FRI commits dropped the explicit mask, so at `v13.0.0`
  **tagged FRI is supported**.

**Feature flags at `v13.0.0`** (`rust/lance-table/src/feature_flags.rs`). `FLAG_UNKNOWN` moved
`1 << 9` (beta.4) -> **`1 << 14`** (`:99`); five new bits sit below it:

- bit 9 `FLAG_FRAG_REUSE_WITH_STABLE_ROW_IDS` (`:61`, #9119/#9120) - "Understood only by debug
  builds until support is released"; "release builds refuse to publish the combination."
- bit 10 `FLAG_FRAGMENT_REUSE_INDEX` (`:65`) - **supported**, no longer the "declared, never read"
  bit. Tagged FRI (`index_version` 1) is written by the stable-partition rewrite path; untagged
  tables still write v0 ("Legacy-only FRI does not set this bit"), and compaction on a tagged
  table requires `defer_index_remap`. The spec's stable-row-ids-vs-tagged-history exclusion still
  holds. Section 11.5.
- bit 11 `FLAG_UNSTABLE_SPILLED_ROW_LINEAGE` (`:81`, #9253) - env opt-in
  `LANCE_ENABLE_UNSTABLE_SPILLED_ROW_LINEAGE`.
- bit 12 `FLAG_FRAGMENT_TREE` (`:85`, #9060) and bit 13 `FLAG_INDEPENDENT_COVERING_FIELDS`
  (`:97`, #9159) - reserved, masked out by `mark_supported(..., false)`.

The docs flag table in `format/table/versioning.md` now matches this layout, so the old bit-1024
docs-vs-code split is gone. Section 7.

**Format:**

- **Fragment metadata tree** (#9060, beta.17) - spec `format/table/fragment_metadata.md` plus
  `fragment_metadata_tree.svg`, "so fragment updates do not rewrite the full fragment list".
  `DataFragment`, `DataFile`, `DeletionFile` and `ExternalFile` moved out of `table.proto` into a
  new `protos/fragment_metadata.proto` (re-exported with `import public`), `Manifest.fragment_tree
  = 22`, and the layout gains `_bt/`. Reserved behind bit 12; nothing writes it.
- **`external_*` lineage fields retired** (#9253, beta.10) - `DataFragment` fields 6, 8, 10 are
  `reserved` (`protos/fragment_metadata.proto:79`): "no writer ever emitted them and the column
  arms replace that design." Rust `RowIdMeta::External` / `RowDatasetVersionMeta::External` are
  gone. The replacement is **spilled lineage**: `RowLineageColumn` arms 12/13/14 point at hidden
  columns under reserved field ids "`-3`, `-4`, `-5` ... `_rowid`, `_row_created_at_version` and
  `_row_last_updated_at_version`", tuned by `lance.row_lineage.spill` and
  `lance.row_lineage.inline_max_bytes` (default 200 KiB). Unstable, bit 11. Section 8.
- **Legacy blob conversion** (#9459, beta.10) - "Allow an existing 2.0/2.1 Blob column to accept
  2.2+ files without rewriting its historical payloads." "The first v2 file commit promotes the
  column's snapshot schema"; scans normalize old descriptors to v2 Inline. The table default
  version does not change, so v2 blob writes need an explicit 2.2+ target. This is about blob
  descriptors on top of mixed data-file versions - V1 and V2 *file formats* still cannot mix.
- **MinHash LSH** (spec #9076, beta.8; impl #9114, beta.10) - the window's only new index type,
  `IndexType::MinHashLsh = 12` (`rust/lance-index-core/src/lib.rs:73`), spec
  `format/index/scalar/minhash_lsh.md`. "This index is an experimental format feature. Its
  details message and its files may change incompatibly without a separate vote; after such a
  change the index must be rebuilt". Rust `Scanner::minhash_search`, Python `MinHashQuery` /
  `dataset.minhash_search`, Java `IndexType.MinHashLsh`. Section 11.
- Docs mirror: +`fragment_metadata.md`, +`fragment_metadata_tree.svg` (under `format/table/`),
  +`minhash_lsh.md`; `format/CLAUDE.md` deleted (#9450).

**MemWAL:** backpressure controller (#8994), blob prewrite (#9589), the PK-sidecar repair below
(#9595), and a heal for phrase queries on unindexed columns (#9386). Section 10.

**Net-new, non-breaking:** Python `find_duplicate_pairs` / `find_duplicate_pairs_in_partition`
(#9493), `BlobFile.read/read1/set_buffer_size`, `minhash_search`; Java add-columns-from-stream
(#9369); V2 `LIMIT`/`OFFSET` pruning by live row counts (#9344); a vector index on a too-small
table is now created "with its settings and no data file, covering no rows" (#9134); IVF_HNSW
remap keeps the HNSW graph (#9590); KNN node rebuild with a new k (#9334); storage options
`block_size` (#9380) and `tls.reload_interval_seconds` (#8456, default 300); GooseFS caches
(#9263) and `goosefs:///` with `site.properties` (#9364). **Env vars:** two user-facing -
`LANCE_ENABLE_UNSTABLE_SPILLED_ROW_LINEAGE` and `LANCE_SHUFFLE_MAX_PRELOADED_OFFSETS_BYTES`
(#9434, IVF shuffle offset preload budget, default 256 MiB); `LANCE_BTREE_BENCH_MANY_FRAG_ROWS`
and `LANCE_TEST_SHUFFLE_OFFSET_PRELOAD_CHILD` are test-only. CI now requires crates.io
dependencies to be at least 48 h old (#9312).

**Fixes needing a rebuild, rewrite or repair (not just an upgrade):**

*Rewrite data:*

- **#9018** (beta.5) - full-zip control words. Trigger: a full-zip page whose rep/def buffers are
  non-empty but all zero, "e.g. a page holding only valid rows of a nullable column after page
  splitting". The writer emitted a byte per item the decoder reads as zero-width: "The mismatch
  interleaves phantom bytes into the zipped value stream and corrupts every value that follows."
  Silent. Rewrite files from older writers that hit this shape.
- **#9239** (beta.5) - `add_columns` through `NewColumnTransform::Reader` / `Stream` on a file
  version that cannot store nulls for the type (e.g. integers on `Legacy`): "adding `[1, NULL, 3]`
  succeeded and read back as `[1, 0, 3]`." Now an error; values already written are wrong -
  recompute the column.
- **#9394** (beta.5) - Python `LanceFileWriter` with an `arrow.json` field at storage version 2.1
  wrote 32-bit offsets for a `LargeBinary` column, "producing a file the reader rejected as
  corrupt." Rewrite from source.
- **#9547** (beta.19) - when the caller's `max_field_id` differed from the manifest's, "the
  `Merge` commit succeeded but the new columns read back as `null` (or, with dropped columns,
  could alias stale data)." Re-run the merge.

*Rebuild indexes:*

- **#9421** (beta.13) - `merge_existing_index_segments` after a deferred-remap compaction retired
  the segments' fragments: each straddling segment resolved to nothing, "so every segment of the
  group resolves to nothing and the merge produces an empty index. This affected five of eight
  scalar families." Rebuild indexes merged that way. (Its remap is itself fixed again by #9524 in
  v14 - see below.)
- **#9352** (rc.1) - `LABEL_LIST` on a stable-row-id table kept an updated row's old label after
  `optimize_indices`; upstream flags "potential application-level authorization impact". "It does
  not automatically repair an index that already contains them" - recreate with
  `create_scalar_index(col, "LABEL_LIST", replace=True)`.
- **#9203** (beta.5) - a Direct compaction remap over a fully deleted rewrite group starting at
  fragment 0 "omitted its deletion mapping" for fragment 0 offset 0. Upstream does not spell out
  the index consequence; an index remapped through such a compaction can keep a stale entry for
  that row - rebuild if the shape applies.

*Repair or restore:*

- **#9218** (beta.5) - a rebased `Delete` racing a fragment-preserving op (DataOverlay, stable-row
  lineage updates) replaced the fragment with its stale post-image: "that replacement discarded
  state present only in the newer current manifest." The lost overlay or lineage must be
  re-applied.
- **#9219** (rc.1) - `Delete` / `Update` rebased over a concurrent `Project`: "stale post-images
  could restore the files during rebase", and `RewriteColumns` could restore a file for a removed
  column. Upstream names no repair path; inspect fragments committed in such races.
- **#9573** (rc.1) - Python delete / update / fragment scans with a PyArrow `Expression` holding
  escaped string literals: "a delete predicate could select extra rows." Undo by restoring the
  pre-delete version.
- **#9447** (rc.1) - `fix_schema` renumbering a nested field left children pointing at the old
  parent id. Trigger: "a writer committing duplicate field coverage across two data files in one
  fragment" on a struct column. "The commit succeeds and the table can never be read back" -
  older versions remain checkout-able; the bad manifest needs manual repair.
- **#9176** (beta.5) - chained shallow clone A -> B -> C restamped inherited index `base_id`s onto
  B: "Queries on C then fail to open the index." C's manifest stays wrong after upgrade -
  re-clone or recreate the index on C.
- **#9595** (beta.19) - after a WAL replay a MemWAL PK sidecar could be trained with a repeated
  row position, and "one bad generation makes every read of the table fail" (observed on lance
  9.0.0). The fix changes training only; an already-flushed bad generation stays bad.
- **#9555** (rc.1) - deep-clone targets committed without `deep_clone` have no `data/`; re-clone.
- **#9085** (beta.5) - a panic in the merge_insert splitter could end the stream silently and
  "commit a partial merge". Rare; re-run the merge.
- **#9245** (beta.5) - a `SortedArray` row-id segment with repeated values was accepted on read and
  could produce "a hole count large enough to drop live ids"; it is now a `CorruptFile` error, so
  affected tables now fail loudly and need repair.

*Optional rebuild:* **#9451** (beta.10) normalizes dot-metric k-means centroids. "Existing indexes
are not rewritten; observing the training change requires retraining/rebuilding the index."
Measured Recall@10 at IVF_RQ5, nprobes=64: Wiki-Cohere 35M +35.6 pp, DPR 21M -0.61 to +0.96 pp -
mixed, so rebuild only after measuring. IVF partition assignment differs between old and new
builds.

**Heals on upgrade (silent wrong results):** #9537 (4-bit IVF_PQ bulk scoring could select the
wrong top-1; "no index format change or index rebuild requirement"), #9452 (RaBitQ dot recall for
small-norm queries), #9469 (exact KNN order through late materialization), #9097 (a large `_rowid
NOT IN (...)` returned the complement), #9386 (MemWAL phrase query on an unindexed column).

**Release notes only** (no docs page in the mirror):

- Duplicate-pair enumeration (#9493, beta.11) - `find_duplicate_pairs*` returns
  `(row_id_a, row_id_b, distance)` over an existing vector index; output order changed by #9551.
- ANN stage timings (#9602, beta.19) - Python `ScanStatistics.all_times`; stages overlap and "must
  not be added to reconstruct query latency."
- Object-store metrics label mode (#9350, beta.5) - `LANCE_OBJECT_STORE_METRICS_LABEL=dataset`
  adds a per-dataset `dataset` label to every object-store metric.

**Security:** PyO3 RUSTSEC-2026-0176 / RUSTSEC-2026-0177 are still outstanding at `v13.0.0` (pyo3
0.28, lock 0.28.3). No new RUSTSEC bump in the window beyond #9212 (rustls, RUSTSEC-2026-0285,
above).

### The v14 line (release-root/14.0.0-beta.N -> v14.0.0-beta.14)

**137 commits** on top of `a7b7ffbc5`, through `v14.0.0-beta.14` (2026-10-12). The 13.1 line was
the fifth consecutive dev line to re-root, and the first to have tagged betas first: `main` took
`13.1.0-beta.0`, `v13.1.0-beta.1` (2026-09-30) and `v13.1.0-beta.2` (2026-10-02) were tagged and
published to fury (`pylance 13.1.0b1/b2`), then `ae2903729 chore: bump to 14.0.0-beta.1 based on
breaking change detection` (2026-10-05) re-rooted on **#9518**. Both 13.1 betas are ancestors of
`v14.0.0-beta.1`; there is no `v13.1.0` final. Fury carries `14.0.0b1..b14`; GitHub marks them
pre-release. **3 labeled PRs** (#9518, #9534, #8331), plus an unlabeled format break (#9482).

**Invariants at beta.14:** **27** crate directories (+`lance-jsonb`), **17** transaction ops
(+`Unknown`), `num_retries = 20` (but see #9631), arrow 58 / datafusion 54, **MSRV 1.94.0**
(python crate `1.94`; set by #8997, which merged only as "prepare for arrow 59 and DataFusion
55"), toolchain 1.98.1, edition 2024, `>=3.10`, file versions unchanged (2.3 still the only
unstable one, no 2.4). lance-namespace pins: Rust **0.13.0**, Java **0.12.0**, Python
**`>=0.13.0,<0.14`** (#9822, beta.10, which also passes `nprobes` / `minimum_nprobes` /
`maximum_nprobes` independently, with `maximum_nprobes = 0` as the unbounded sentinel). The
external `jsonb` crate is gone.

**Breaking (labeled):**

- **#9518 (beta.1) - `ScalarIndexPlugin::load_index` gains `index_version: u32`**
  (`rust/lance-index/src/scalar/registry.rs:169-176`). "This is technically a minor breaking
  change since a public trait (the index trait) is being modified". Only out-of-tree scalar index
  plugins are affected.
- **#9534 (beta.9) - `jsonb` vendored as the 27th crate, `lance-jsonb`.** "`lance_arrow::json`
  functions now expose `lance_jsonb` types (`OwnedJsonb`, `JsonPath`) instead of `jsonb` types."
  "The persisted layout is unchanged." Why: "Semver-compatible releases of that crate have changed
  observable behavior (0.5.6 rewrote `to_i64` rounding)". One observable difference: decimal
  arithmetic keeps a decimal result, but "Lance does not write decimal payloads". Paired spec
  `format/table/jsonb.md` (#9194, beta.14). Section 2.
- **#8331 (beta.9) - v2.3 mini-block offsets compressed.** With it, all of #8325-#8333 merged in
  beta.9, so **generic block v5 compression is complete, 10 of 10**. "The new generic block
  grammar is part of **unstable Lance file format 2.3**. It does not extend the stable 2.0, 2.1,
  or 2.2 formats." "Stable readers reject the new descriptors": 2.3 files written from beta.9 on
  are unreadable by `v13.0.0` - expected for `next`, fatal if you pinned 2.3 anyway.
  `encodings_v2_1.proto` gains `Range range = 14; Delta delta = 15;`, and
  `format/file/encoding.md` was rewritten. Section 3.

**Unlabeled format break - #9482 (beta.2, `format-change`, no `breaking-change` label).** The
inline transaction moves from manifest field 21 to **23** (`protos/table.proto:202,211`:
`transaction_section_deprecated = 21`, `transaction_section = 23`), because "Lance v1.0 through
v11.0 decode the inline transaction (manifest field 21) while opening a version, and fail if it
contains an operation they don't know." The body has its own "Breaking changes" section:
"`Operation` has a new `Unknown` variant, so exhaustive matches need an arm for it. The variant is
`#[non_exhaustive]`, so it can only be matched (`Operation::Unknown { .. }`), not constructed,
outside `lance-table`", and "`From<&Transaction>` for `pb::Transaction` and
`format::Transaction` are now `TryFrom`". An unknown op "conflicts with every concurrent
transaction". Section 9.

**Managed blobs - do-not-pin window `v14.0.0-beta.4` .. `beta.13`.** #9293 (beta.4) added
`FLAG_MANAGED_BLOBS = 1 << 14`, a sticky paired flag, and ordinary Blob v2 writes set it. #9891
(beta.14, label `bug`): "Ordinary Blob V2 writes currently activate `FLAG_MANAGED_BLOBS` and
require newer readers, even when callers never requested managed storage." Managed storage now
needs explicit schema metadata `lance.blob.managed=true`. "Managed blobs first shipped in
`v14.0.0-beta.4`; no stable Lance release contains them" and "Existing beta-written flagged
datasets retain their fence." So **any Blob v2 write under beta.4 - beta.13 makes the table
permanently unopenable by `v13.0.0` and earlier**, restore included - the same shape as the v11
beta.4 - beta.17 window. The docs lag the fix: `format/table/versioning.md:47` and
`guide/blob.md:91-96` still describe automatic activation. Section 7.

**Non-reusable field ids** (#8658, beta.9) - `FLAG_NON_REUSABLE_FIELD_IDS = 1 << 15` (writer-only:
"It does not change how readers interpret the schema or data files"), `Manifest.max_allocated_field_id
= 24`, Rust-only `migrate_to_non_reusable_field_ids`. "Activation is one-way. Restore to a
pre-activation version is rejected because the same ID may refer to a different field in that
version." "Overwrite replaces all fields, including nested fields, and assigns every field a new
ID even when names and types are unchanged." **`FLAG_UNKNOWN` is now `1 << 16`**
(`feature_flags.rs:113`); new `STICKY_WRITER_FLAGS = STICKY_PAIRED_FLAGS |
FLAG_NON_REUSABLE_FIELD_IDS`. The docs flag table lists bits 0-15 and calls 16+ unknown. Section 6.

**Unlabeled behavior changes:**

- **`search_effort`** (#9798, beta.12) - "`search_effort` ranges from 0 to 1 and defaults to
  `None`, resolved internally to 0.5 (Auto). Explicit effort takes precedence over fixed
  `nprobes`; explicit minimum/maximum bounds remain effective." "Auto IVF probing previously
  stopped using calibrated profiles above k=100", now through k=100000. `ann.proto` gains
  `search_effort = 16`; Python's `DEFAULT_NPROBES = 1` is gone. Third default-probing change in
  two releases (#9184, #9467). Section 11.1.
- **Commit retry clock** (#9631, beta.1) - "`retry_timeout` bounds the conflict-retry phase rather
  than how far behind the writer started." Section 9.
- **Cloud option precedence** (#9719, beta.11) - "Explicit cloud storage options such as `region`
  could lose to `AWS_REGION`"; aliases now resolve "exact canonical spelling first, canonical case
  variants second, then lexical order of the original keys." Section 13.
- **`fast_search()` schema** (#9699, beta.5) - FTS and vector queries selecting only `id` no
  longer return an extra `_rowid`; callers that read it break.
- **JSON index inference** (#9727, beta.2) rejects array/object values with `InvalidInput`;
  `JSON_TARGET_DATA_TYPE_LARGE_BINARY = 5` deprecated. #9303 (beta.8) adds
  `JsonIndexDetails.target_data_type` and spec `format/index/scalar/json.md`.
- **MemWAL Rust API** (#9803, #9804, #9805, beta.11): `MemIndexKind`, `MemIndexConfig`,
  `BTreeIndexConfig`, `HnswIndexConfig`, `FtsIndexConfig`, `validate_index_configs`,
  `IndexStore::from_configs` removed for `MemIndexSpec` (`btree` / `hnsw` / `fts` constructors),
  `validate_index_specs`, `IndexStore::from_specs`; `ScalarPredicate` and `BTreeIndexExec` removed
  ("`ScalarMemIndexExec` answers a filter from any filter index"); `ShardWriterConfig` gains
  `index_overrides`. Format: `maintain_all_indexes = 12` (#9335, from 13.1 beta.1) - "A set that
  names nothing is stored as `maintain_all_indexes` and re-resolved whenever a MemTable is built";
  the live writer follows schema changes (#9712, beta.5). Section 10.
- Smaller: Java `DataFile` / `DeletionFile.equals` compares `baseId` (#9686); Python
  `create_index(index_cache_size=...)` warns (#9384); cascaded cleanup shares one delete-rate limit
  (#9782); `filtered_read.proto` `physical_row_addr_allowlist = 15`, which "older executors may
  silently ignore".
- **Spilled lineage stays unstable.** #9800 (beta.12) stabilized it in the docs and #9885
  (beta.13) reverted that: "merged before the required format vote completed".

**Net-new:** Python `current_version` (#9594), `BlobDescriptorArrayBuilder.append_managed`
(#9880), `search_effort`; Rust `Scanner::project_with_schema` public (#9735); namespace
`insert_into_table` returns `num_inserted_rows` and `version` (#9229); Java batch vector search
(#9475), open at branch/tag (#9703), fragment physical row slices (#8951), Maven Central + R2
dual-publish (#9757); Apache Ozone configuration guide (#9601, docs only). **No new `LANCE_*` env
vars** between `v13.0.0` and beta.14, and no new object-store providers.

**Docs:** #9709 (beta.2) rewrote the Logging paragraph of `guide/performance.md` - "Lance emits log
messages through the `log` crate and structured events through the `tracing` crate ... the Rust
library does not install either globally." Lines from 8 on shift by one. Mirror adds
`format/table/jsonb.md` and `format/index/scalar/json.md`.

**Fixes needing a rebuild, rewrite or repair (not just an upgrade).** None of these is in
`v13.0.0`, so the stable pin still carries the bugs:

- **#9760** (beta.11, `critical-fix`) - a null-free nested FSL written through full-zip got width
  `outer * outer` instead of `outer * inner`: "Depending on which layer is wider, the write panics,
  or it commits a page that is missing data and reads back as an error or as the next column's
  bytes." Rewrite affected files.
- **#9524** (beta.8) - #9421's coverage remap carried merged-segment coverage through compactions
  even when the indexed column had changed (an overlay a compaction folded in, a data
  replacement, an in-place update), and stamped the index current: "on `main` a query for the new
  `age` returns nothing." Window: builds with #9421 (`v13.0.0-beta.13` .. `v14.0.0-beta.7`,
  including `v13.0.0`). Rebuild indexes produced by segment merges across such compactions.
  Merged RTree segments also lost all coverage (flat scan, slow not wrong).
- **#9620** (beta.2) - deferred compaction racing cleanup, index remapping or segment merging lost
  FRI mappings, "causing indexed queries to miss rows." Upstream names no repair; lost mappings
  cannot be re-derived, so rebuild indexes that miss rows.
- **#7706** (beta.2) - committing staged `write_fragments` output through a `Merge` op "silently
  committed duplicate fragment ids on non-stable datasets" (stable-row-id datasets rejected it),
  and a staged id-0 fragment could prune fragment 0's index entries. Manifests with duplicate ids
  need repair; reindex fragment 0.
- **#9857** (beta.13) - a regression **only in beta.9 - beta.12** (from #8658): MemWAL generations
  flushed after a column drop were renumbered from 0, "so after a column drop the ids stop lining
  up and values land in the wrong column", and "reads and compaction lose `info`'s values".
  Upstream gives no repair; do not compact such generations into the base table.
- Coverage-only (slower, not wrong): #9765 (partial-schema merge-insert pruned join-key index
  coverage; `optimize_indices` restores it), #9731 (mixed rewrite groups shrank coverage; reindex),
  #9314 (dropped-column overlays never reclaimed).

**Heals on upgrade:** silent wrong results - #9789 (NOT plus a zone-map filter dropped candidate
rows), #9698 (`regexp_match IS [NOT] NULL` inverted), #9753 (`MultiMatchQuery` JSON serde turned
`AND` into `OR`; client and server must both upgrade), #9796 / #9689 (memtable B-tree nulls, HNSW
dot ranking). Loud ones that start working: #9580 (FSL of Null type - "files that released versions
have already written become readable"), #9622 (bitmap / label-list keys over 2 GiB; the cache codec
moves to v2 and "older builds treat version-2 entries as unsupported and miss"). Heal after one
more maintenance run: #9728 (re-run remap to release FRI history - every segment is now
remapped), #9747 (next cleanup reclaims abandoned `.tmp*`). #9828 fixes the index cache
under-counting `index_details`, so a cache holds fewer entries per byte cap after upgrade.

**Release notes only:** cache tier probes and selective entry reads (#9829, beta.11) - backend tier
and residency probes and caller-controlled promotion for layered RaBitQ readers; "No new
performance measurement is claimed."

**Security:** PyO3 RUSTSEC-2026-0176 / RUSTSEC-2026-0177 are **still outstanding** (pyo3 0.28.3).
The fix is gated on issue **#9647** (arrow 59 / DataFusion 55, OPEN), itself blocked on a
geodatafusion release for DataFusion 55 and datafusion-python 55 on PyPI. Security-group bumps in
range name no RUSTSEC ids: `aws-smithy-json` 0.62.4 -> 0.62.5 (#9723), Java `jackson-databind`
2.15.2 -> 2.18.10 (#9596), rustls 0.23.39 -> 0.23.45 in a test fixture (#9751), all beta.11. The
`deny.toml` ignore list is unchanged.

**In flight, not landed:** the arrow 59 / DataFusion 55 / pyo3 0.29 upgrade (#9647); spilled row
lineage (bit 11, env-gated); fragment tree (bit 12) and independent covering fields (bit 13),
both reserved and refused; FRI with stable row ids (bit 9, debug builds only).

### v14.0.0-beta.14 -> v14.0.0 final, and the v14.0.x patches

**145 commits** from `v14.0.0-beta.14` to `v14.0.0` (2026-10-26), then **4** to `v14.0.1`
(2026-10-28), **4** to `v14.0.2` (2026-10-29, the stable pin) and **6** to `v14.0.3-rc.1`
(2026-11-02, not yet a final). **5 `breaking-change` PRs** (#10086, #9774, #9717, #9526, #9481),
**14 `format-change` PRs** (#9481, #9564, #9740, #9878, #9886, #9889, #9920-#9925, #9967, #10155)
and one `!` commit (#10086). Citations below are at `v14.0.0` unless a tag is named.

**Release-branch shape.** `v14.0.0` is `main`@`69f902d02` (#10191, 2026-10-21) - the commit both
`release-root/14.1.0-beta.N` and `release-root/15.0.0-beta.N` point at ("Base: 14.0.0-rc.1") - plus
four commits on `release/v14.0`: `rc.1`, the #10247 backport, `rc.2`, the release. Every later v14
tag lives only on `origin/release/v14.0`, in the documented progression `rc.1` -> `rc.2` -> stable ->
`beta.0` -> `rc.1` for patches (`release_process.md:105`): after each final the branch bumps to
`14.0.N-beta.0`, which means "Unreleased version (exists on branch but not published)" (`:59`),
takes cherry-picks, cuts an rc, and after the vote (`approve-rc.yml`) the final. All of
`create-release-branch.yml`, `create-rc.yml`, `approve-rc.yml` and their `ci/*.sh` predate the range.
Consequences for pinning:

- **Backports are renumbered**: #10363 -> #10364 (14.0.1), #10413 -> #10412 (14.0.2), #10149 ->
  #10247 (rc.2), #10454 + #10586 -> #10596 (14.0.3-rc.1). Match a fix by title, not PR number.
  Pending: #10756 (open) brings #10447, #10489, #10505 plus #10327 and #10737 (branch cleanup and
  creation).
- **Channels**: Rust finals go to crates.io, rcs and betas are "Not published (use git tag)"
  (`release_process.md:69`); Python rcs and betas go to fury.io (`pylance-14.0.0rc1` ..
  `14.0.3rc1`), Java rcs and betas to Maven Central. Maven's `maven-metadata.xml` reports
  `<release>15.0.0-beta.8` for `org.lance:lance-core` - Maven's "release" field counts betas, so
  it is no stable signal.
- **`14.0.0` is missing from crates.io.** The release-triggered cargo publish failed; #10364
  explains: "The v14.0.0 Rust release failed when `cargo publish` verified `lance-io` against
  crates.io `object_store 0.14.2`. The crate used `PutMultipartOptions::mode` from an unmerged
  `object_store` commit pinned through `[patch.crates-io]`; published crates cannot carry that
  patch" (`Cargo.toml:291` at `v14.0.0`). crates.io goes `13.0.0 -> 14.0.1 -> 14.0.2` for every
  crate; `lance-jsonb` first appears at 14.0.1; `lance-arrow-scalar` / `lance-arrow-stats` are
  excluded from the workspace publish and versioned after Arrow (`58.0.0`). The 14.0.0 wheel and
  14.0.1+ differ in object-store copy code (below).

**Invariants:** still **27** crate dirs, MSRV `1.94.0` (python / jni `1.94`), toolchain 1.98.1,
arrow `58.0.0`, datafusion `54.0.0`, pyo3 `0.28` (lock `0.28.3`), opendal `0.59.2`, geodatafusion
`0.5.0`, through `v14.0.3-rc.1`. Moved: **`object_store` 0.14.1 -> 0.14.2**, **`reqwest` 0.12 ->
0.13** with aws-lc-rs instead of ring (#10028: "This bumps the workspace to reqwest 0.13 and uses
its `rustls` feature (aws-lc-rs)"; ring stays in the graph through
`lance-namespace-reqwest-client`), rustls 0.23.46. lance-namespace pins unchanged: Rust `0.13.0`,
Java `0.12.0`, Python `>=0.13.0,<0.14`. File versions unchanged: `stable_file_version() -> V2_2`,
`next_file_version() -> V2_3`, `#[default] V2_2` (`rust/lance-file/src/version.rs:19-27,43-45`);
`WriteParams::default` and `CommitConfig::default` unchanged. Protos 13 -> **15**
(`clustering.proto`, `encodings_v2_3.proto`).

**Breaking (labeled):**

- **#10086 (rc.1, `!`)** - "BREAKING CHANGE: `lance_linalg::distance::{l2_distance_batch,
  dot_distance_batch}` and the `L2::l2_batch` / `Dot::dot_batch` trait methods are removed. Use
  `l2_distance_batch_into` / `dot_distance_batch_into` ... No deprecation period: #10083 treats
  lance-linalg as internal." `lance_index::vector::kmeans::compute_partition` takes a `&mut [f32]`
  scratch.
- **#9481 (beta.16, also `format-change`) - BTree moves to the row-address domain.**
  `BTREE_INDEX_VERSION` 0 -> 1; on stable-row-id tables `ids` stores `_rowaddr`, while other tables
  keep writing version 0, so "a user who never turns on stable row ids" sees no change
  (`rust/lance-index/src/scalar/btree.rs:105-122`). External builders: "they will need to change
  the column name and ensure they are reading row addrs and not row ids." A `v13.0.0` reader skips a
  version-1 segment with a warning and scans. **Older writers are the hazard**: they still extend a
  v1 segment's coverage as if it held row ids, so "An update to another column can then suppress
  fallback scans for moved rows and silently lose matches" (#10352, which fences them with the
  writer-only `FLAG_ROW_ADDR_INDICES`, bit 18 - only from `v15.0.0-beta.7`, not in any v14 tag).
  Keep pre-v14 writers off stable-row-id tables that carry a v1 BTree; "Such an index must be
  rebuilt."
- **#9774 (beta.16)** - cleanup gains `delete_concurrency` (Python / Rust / Java) and table config
  `lance.auto_cleanup.delete_concurrency`; "Concurrency defaults to the initiating store's I/O
  parallelism".
- **#9717** (MemWAL Blob v2 write / promotion stack; S3 promotion became "backend-gated,
  client-streamed conditional promotion") and **#9526** (MemWAL FTS fuzzy matches inside `AND`;
  `max_extensions` applies per tier).

**Format and feature flags:**

- **Bit 11 is stable and supported in every build** (#9802, beta.16; spec #9886). Renamed
  `FLAG_SPILLED_ROW_LINEAGE`, the old name a `#[deprecated(since = "14.0.0")]` alias, and
  `LANCE_ENABLE_UNSTABLE_SPILLED_ROW_LINEAGE` is gone: "Supported in every build. Table
  configuration controls whether a writer spills sequences" (`feature_flags.rs:71-88`). Spilling
  stays opt-in (`lance.row_lineage.spill=true`); `v13.0.0` and pre-beta.16 release builds still
  refuse a spilled table unless the old env var is set.
- **Bits 16 and 17 reserved, `FLAG_UNKNOWN` `1 << 16` -> `1 << 18`** (`feature_flags.rs:119-131`):
  `FLAG_ZONE_WRITE_SEEDS` (paired, added to `STICKY_PAIRED_FLAGS`, #9564, beta.19) and
  `FLAG_OBJECT_METADATA` (writer-only, #9878, beta.22), both masked by `supported_flags_when`
  (`:347-348`). Bits 9 (debug builds only, `:313-315`), 12 and 13 (masked, `:345-346`) are
  unchanged.
- **2.3 got a new grammar; earlier 2.3 files are unreadable** (#9920-#9922, beta.22): "Earlier
  unstable 2.3 metadata is not supported" (`docs/src/format/file/encoding.md:333-334`); #9921:
  "Earlier unstable 2.3 files have no compatibility path." Any `next` / 2.3 file written before
  `v14.0.0-beta.22` must be rewritten from a source that can still read it. Stable 2.1 / 2.2 field
  numbers are unchanged.
- **Spec only, no runtime:** zone write seeds v1 (#9564; variable-length zones #10155), clustering
  metadata (#9878: "This PR defines the persisted format"), experimental PCA pre-transform (#9967,
  `lance:pca`, model version 1). New pages `format/index/scalar/zone_write_seeds.md` and
  `format/table/clustering.md`.
- **`format/table/jsonb.md` deleted** (#9889, beta.15, a revert); `lance-jsonb` stays.

**Defaults and behavior:**

- **AIMD ceiling 5000 -> 10000 req/s** per read / write / delete / list controller (#10153,
  beta.22; `rust/lance-core/src/utils/aimd.rs:49`), initial 2000, "about 27 seconds" to the
  ceiling. Deletes now spend the budget too: #9707 (beta.15) - "`AimdThrottledStore::delete_stream`
  previously forwarded deletes without acquiring delete tokens" - charges one token per request
  attempt.
- **`lance-encoding:dict-max-size`**, default 8 MiB (`rust/lance-encoding/src/constants.rs:34`,
  `primitive.rs:63-64`; #9939): a variable-width dictionary over budget falls back to the regular
  encoding. Not yet in `encoding.md`.
- **S3 `aws_copy_if_not_exists` defaults to `multipart`** from 14.0.1: "Published object_store
  requires an explicit mechanism for conditional S3 copies"
  (`rust/lance-io/src/object_store/providers/aws.rs:117-123` at `v14.0.1`), replacing the
  git-patched streamed conditional copy that 14.0.0 shipped.
- #10008 (beta.22): `download_retry_count` now reaches ranged reads, invalid AIMD backoff ranges
  fail at store build, OpenDAL S3 rejects an explicit `aws_credentials`.
- **REST namespace wire changes** (beta.22): `count_rows`, `tags/list` and `stats` use POST and
  `count_rows` returns a bare integer - "Compatibility: a client from an earlier release gets 405
  from a new adapter on `list_table_tags`" (#9993); #10190 aligns client and adapter with the spec
  (identity as `x-api-key` / `Authorization`, branch propagation); #10192 adds
  `batch_create_table_versions`, `batch_commit_tables`, `update_field_metadata` (default not
  supported). #9998 (DirectoryNamespace): "`drop_namespace` on a table's id deleted the table's
  manifest entry and left its data on disk."
- **FTS stop-word lists rewritten - rebuild FTS indexes.** #10045 (14 Latin-script languages,
  including English), #10046 (Chinese, Japanese, beta.19), #10048-#10052 (Korean, Arabic, Greek,
  Russian, Tamil), all in the final. "Existing FTS indices must be rebuilt to align stored terms
  with the updated tokenizer" (#10045); #10046 adds "Built-in word-list versions are not persisted,
  so query tokenization for older indices can disagree with their stored terms." Trigger: any
  inverted index built with `remove_stop_words` on (the default, `tokenizer.rs:644`) using the
  built-in lists; the Korean list also dropped every single digit from the ICU union, "even in
  non-Korean documents".
- Net-new: SQL `IS [NOT] DISTINCT FROM` (#9331), IVF training from supplied samples (#10188),
  distributed optimize_indices (#9871), Python / Java MinHash LSH (#9965, #9966), Python
  `fragment_ids` (#9592).

**Fixes needing a rebuild, rewrite or repair:**

- **Legacy blob columns in 2.2 files - fixed only in `v14.0.3-rc.1`.** Trigger: a binary column with
  `lance-encoding:blob` written at 2.2 through `LanceFragment.create` / `write_fragments` / Java
  `Fragment.write()`, or `add_columns` / `merge` / `update_columns` / the merge_insert partial path;
  the next commit (13.0.0 on) promotes the column to Blob v2 and reads fail with "should contain 5
  child data array(s), had 2". "Tables that the 12.0.0 fragment writer produced this way break on
  their first commit under 13.0.0 or later" (#10454). #10454 is read-side (no rewrite once on a
  fixed reader); #10586 stops the writers producing such files.
- **#10412 (14.0.2)** - "Nullable struct merges can panic on a sliced Boolean child or return
  incorrect nulls when a parent bitmap is sliced" (LanceDB #4260). Upstream names no repair.
- **#10145 (beta.22, `critical-fix`)** - 2.2 / 2.3 pages whose mini-block dictionary the writer
  RLE-compressed: "The write succeeded; every subsequent scan of the resulting file failed." Read
  side only: upgrade readers, no rewrite; `release/v13.0` got no patch.
- **#9865 (beta.22, `critical-fix`)** - indexed merge_insert on a data-overlay table whose join key
  changed after indexing missed the match, "causing a duplicate insert". Dedupe affected tables.
- **#10109 (beta.20)** - deferred-remap compaction folding an overlay on an indexed field left the
  index covering pre-overlay values ("`val = <old value>` kept matching"). Rebuild the index.
- **#10003 (beta.17)** - ZoneMap seeds read from a file that no longer served the column, after a
  full-column replacement then another single-column replacement: "A matching query then
  returned 0 rows instead of 10". Rebuild ZoneMap indexes maintained under that pattern (#9868
  makes column-update writers emit seeds).
- **#10004 (beta.18)** - legacy row-id and new row-address BTree segments under one name (staged
  commits) "silently losing matches on stable-row-ID tables"; now rejected. Rebuild mixed indexes.
- **#10041 (beta.22)** - eager compaction on stable-row-id tables never remapped address-domain
  (BTree v1) indexes, "silently losing index acceleration on every compaction" - slow, not wrong.
- **#9768 (beta.15)** - a shallow clone or branch of an emptied stable-row-id table lost
  `FLAG_STABLE_ROW_IDS`, so appended rows got no stable row ids. Re-clone; deep clones were fine.
- **#9954 (beta.20)** - "Adding a child to a struct nested inside a list item (`item.in.b`) left the
  dataset unreadable"; heals on upgrade.
- **#9900 (beta.15)** - a vector index remap stored default details, so "later optimizes split and
  joined partitions at the default size". Upstream names no repair.
- Heal on upgrade: #9819 (beta.16, "ordered scans of more than 8,192 rows came back shuffled"),
  #9691 (unordered-listing retry could pick an older manifest), #9913 (multipart complete retried
  after its part ids were drained), #9953 (MemWAL shard manifests safe to prune), #9906 / #9909 /
  #9910 (read-path errors), #10191 (MergeStream deadlock with small `io_buffer_size`), #10247
  (Blob v2 descriptor subfield queries, rc.2).

**Not backported.** `critical-fix` PRs merged on `main` after the root and in no v14 tag (first
tag in brackets): #9092, #9094, #9503, #9785, #9872, #9958, #9963, #9977, #9995, #9996, #10080,
#10139, #10228, #7238 (`v15.0.0-beta.2`); #9638 (beta.6); #10352 (beta.7); #9999, #10327, #10331,
#10341, #10376, #10377, #10380, #10408 (beta.8); #9576, #10559 (beta.9); #10736, #10737 (untagged).
For v14 users the stale-row pair stands out: #9785 "segmented scalar index returns stale rows under
stable row ids" and #9872 the same for full-text. See the v15 section.

**Managed-blob docs split persists in every v14 tag.** The code still requires
`lance.blob.managed=true` (`feature_flags.rs:290-301`), but `v14.0.0` through `v14.0.3-rc.1` keep
"Publishing a new data file containing a Blob v2 field activates the Managed Blob capability,
including files containing only inline values" (`docs/src/format/table/versioning.md:49`) and
"Updating an existing table with Blob data files can activate it" (`guide/blob.md:94-95`). #9193
fixed the text on `main` (`v15.0.0-beta.2`), not on the branch. Trust the code.

**Security:** PyO3 RUSTSEC-2026-0176 (out-of-bounds read in list / tuple iterator `nth`) and
RUSTSEC-2026-0177 (missing `Sync` bound on `PyCFunction::new_closure`), both "patched = [">=
0.29.0"]", stay **unfixed in every v14 tag** (pyo3 0.28.3); #9647 closed via #10397 on the v15 line
(`v15.0.0-beta.5`, pyo3 0.29.3). `deny.toml` ignores added: RUSTSEC-2024-0449 (`serde_yaml` via
datafusion-substrait), RUSTSEC-2026-0381 / 0382 (`webpki-roots`, `rustls-webpki`, "under 48 hours
old"), and in 14.0.1 RUSTSEC-2026-0403 (`zstd-safe`, "expires 2026-11-03 ... ignore until an Arrow
60 and DataFusion upgrade", `deny.toml:91` at `v14.0.2`); the RUSTSEC-2026-0002 (`lru`) ignore was
dropped.

### The v15 line (release-root/15.0.0-beta.N -> v15.0.0-beta.10)

**532 commits** to `v15.0.0-beta.10` (2026-11-04; `origin/main` is 23 commits further). Citations
are at `v15.0.0-beta.10`. **23 `breaking-change` PRs**, **8 `!` commits** (#9168, #10251, #10154,
#9618, #10088, #10418, #8469, #9102), **19 `format-change` PRs** (#8124, #9168, #9193, #9705, #9721,
#9814, #9898, #9968, #9986, #10150, #10164, #10240, #10267, #10278, #10287, #10299, #10356, #10432,
#10617) and **27 `critical-fix` PRs**. The v15 betas are on fury (`pylance-15.0.0b1` .. `b10`) and
GitHub pre-releases; nothing v15 is on crates.io or PyPI.

**Why 14.1 became 15.** `release-root/14.1.0-beta.N` (2026-10-21) and `release-root/15.0.0-beta.N`
(2026-10-22, "Base: 14.0.0-rc.1 Release root for 15.0.0-beta.N series (same base as
14.1.0-beta.N)") tag the same commit, `69f902d02` (#10191). Sixteen PRs later the first beta publish
ran `46a7cfe1f chore: bump to 15.0.0-beta.1 based on breaking change detection`, triggered by
**#10102** alone (zone write seeds V1, the only labeled PR in that range): "this PR automatically
activates new reader and writer feature flags on tables with seed-enabled indices. Clients that do
not support `FLAG_ZONE_WRITE_SEEDS` can no longer read or write the resulting snapshots. This can
happen with default ZoneMap options, not just an explicit `use_seeds: true`." No `v14.1.*` tag
exists and fury has no `pylance-14.1*`. The detector is unchanged (`ci/check_breaking_changes.py:30`,
`ci/publish_beta.sh:84-106`).

**The re-root streak is eight lines, not five.** Every minor line after `v7.1.0` (the last minor
final ever) re-rooted: 7.2 -> 8, 8.1 -> 9, 9.1 -> 10, 10.1 -> 11, 11.1 -> 12, 12.1 -> 13, 13.1 -> 14,
14.1 -> 15 - seven consecutive `.1` lines. `release-root/8.1.0-beta.N` exists with **zero** `v8.1*`
tags ("Release root for 9.0.0-beta.N series (same base as 8.1.0-beta.N)"). Tagged and then
abandoned: 7.2 (beta.1-5), 9.1 (beta.1-8), 10.1 (beta.1-2), 13.1 (beta.1-2); never tagged: 8.1,
11.1, 12.1, 14.1. So the "five consecutive lines" count in the 2026-10-13 state paragraph above
undercounts. Four more labeled PRs already sit on `main` after beta.10 (#10755,
#10736, #10522, #10471).

**Invariants at beta.10:** **28** crate directories, the new one **`lance-datafusion-exec`**
(#10251, beta.2) - DataFusion execution helpers built only on the sub-crates: "Crates such as
`lance-index` depend on this crate instead of `lance-datafusion` so they can compile without
waiting for the `datafusion` umbrella crate" (`rust/lance-datafusion-exec/src/lib.rs:4-9`);
`lance-datafusion` re-exports the moved paths. **17** transaction ops (16 wire + `Unknown`), no
new wire op. **Arrow 59.2.0 / DataFusion 55 / pyo3 0.29 / MSRV 1.95.0** (`Cargo.toml:58,90,138`,
`python/Cargo.toml:71`; the python crate still says `rust-version = "1.94"`), all from **#10397**
(beta.5, `breaking-change`), which "Closes #9647" - #9647 is the tracking issue, not a PR.
`geodatafusion` 0.5.0 -> 0.6.0, and the `[patch.crates-io]` object_store git pin is gone (#10363).
File versions: no 2.4, 2.3 still the only unstable one (`is_unstable` is `matches!(self, Self::V2_3)`),
`stable` and the default still 2.2 (`rust/lance-file/src/version.rs:44-51,67-68,192-193`).
lance-namespace pins unchanged: Rust client `0.13.0`, Python `>=0.13.0,<0.14`, Java `0.12.0`.
Python `>=3.10`, abi3-py310 wheels.

**Feature flags: four new bits, `FLAG_UNKNOWN` = `1 << 20`** (`rust/lance-table/src/feature_flags.rs:122-140`;
details in section 7):

- **Bit 16 `FLAG_ZONE_WRITE_SEEDS`** - supported from beta.1 (#10102; `mark_supported(..., true)`,
  `:488`), paired and sticky. **Default-option ZoneMaps set it** (beta.1 to beta.32 only; #11433 made it
  opt-in in the final): `use_seeds: None` auto-enables
  seeds for string, binary, decimal, FixedSizeBinary wider than 8 bytes and nested columns
  (`rust/lance-index/src/scalar/zonemap.rs:2058-2073`), and every `v14.x` release masks the bit -
  so one default ZoneMap index on such a column, built by a v15 writer, makes the table
  unreadable by the stable pin, permanently. Pass `use_seeds: false` while v14 clients remain.
- **Bit 17 `FLAG_OBJECT_METADATA`** - writer-only, supported from beta.6 (#10383): clustering
  definitions, `max_clustering_id`, fragment / index-segment `clustering_id` and `metadata` maps.
- **Bit 18 `FLAG_ROW_ADDR_INDICES`** - writer-only, beta.7 (#10352, `critical-fix`), fencing older
  writers off stable-row-ID tables with row-address B-tree / Bitmap / LabelList segments.
- **Bit 19 `FLAG_INLINE_DELETIONS`** - both words, beta.8 (#10164).
- Sticky sets unchanged from the v14 final; masked bits are now only 64, 512, 4096, 8192.
  **Docs lag code:** `format/table/versioning.md:49` still says "Bits 16 and 17 are reserved but
  remain unsupported" - the reverse of the usual direction, and the one that locks clients out.

**Format and proto changes:**

- `DataFile.file_metadata_size_bytes = 8` and `IndexFile.file_metadata_size_bytes = 3` (#9168,
  `feat(format)!`, beta.2): "This advisory hint lets a reader fetch the last
  `file_metadata_size_bytes` bytes of the file before decoding the footer. The footer stays
  authoritative" (`protos/fragment_metadata.proto:197-210`).
- `DeletionFile.inline = 8` (#10164, beta.8): Roaring bitmap in the manifest, opt-in via
  `lance.deletions.inline_max_bytes` (`rust/lance/src/dataset/deletions.rs:25`), migration
  `ds.optimize.inline_deletions()`. "The migration is one way ... every reader that can open the
  table must be upgraded before migration."
- MemWAL incarnations (#10432, beta.6): `MemWalIndexDetails.dir_id = 13`, storage under
  `_{dir_id}_mem_wal/`, `UpdateMemWalState.dir_id = 2`, `Update.mem_wal_dir_id = 11`,
  `ShardManifest.sealed_by = 16` + `SealedBy`, `fence_shard`, new `Error::StaleMemWal`. No flag
  guards it and `mem_wal.md` still documents only `_mem_wal/` (section 10).
- `DataReplacement.data_change = 2` (#9705; "Absent means true"); JSON index
  `target_index_version = 4` (#9721); new `fts.proto` (global BM25 statistics, #8938) and
  `cache_diagnostics.proto` (#9781); `encodings_v2_3.proto` adds per-tensor axis delta (#10240)
  and a pcodec definition (#10617, spec only).
- New tables may keep input field IDs (`lance:field_id`, #9898, beta.2; `schema.md:207-216`).
- Index format versions: **ZoneMap V1** is written by default (#10217, beta.4; adds
  `negative_nan_count`, NaN-free min/max; V0 still read); **Bitmap 0 -> 1 and LabelList 1 -> 2**
  store row addresses on stable-row-ID tables only (#9814, beta.2). #10299 specs the same
  migration for JSON, inverted, vector, ngram, RTree and MinHash - "**No implementation changes
  are included**", so those spec pages run ahead of the code.
- 2.3-only encodings: ALP / ALP-RD miniblock with "`alp=auto` default" (#10267, beta.2) and
  automatic axis delta for compressed integer tensors (#10242). v2.1/v2.2 writers untouched.
- Legacy 0.1 storage now warns at creation: "Support for writing this version will be removed in
  an upcoming release" (#9476, beta.8; `rust/lance-file/src/version.rs:20-23`).

**Rust / Python API breaks (with migrations):**

- #10251 - "`lance_index::scalar::expression::PlannerIndexExt` is removed. Use the free function
  `create_filter_plan(expr, index_info, use_scalar_index)`"; `lance_geo::register_functions` is
  gone (`lance_datafusion::udf::register_functions` still registers everything).
- #10088 - "`lance_linalg::distance::cosine_distance_batch` and `Cosine::cosine_batch` are
  removed. Use `cosine_distance_batch_into` / `Cosine::cosine_batch_into`" (l2/dot went in the v14
  final, #10086).
- #10418 - "`OldIndexDataFilter` gains `RowAddresses`; downstream exhaustive matches need another
  arm." #10400 - `NamespaceError::Throttling` gains `retry_after`: "pass `retry_after: None` in
  explicit constructors". #9438 - `ManifestLocation.last_modified` and #9102 -
  `Version.manifest_size` break struct literals. #9190 - the RaBitQ raw query context became
  `#[non_exhaustive]` with a private `dist_table`; use `RabitRawQueryContext::new(...)`.
- Module moves (labeled breaking): #10600 (`rust/lance/src/index.rs` split), #10605 (MemWAL write
  path), and in Python #10602 - "No compatibility aliases
  or forwarding wrappers are retained" and "Old pickle module paths are not compatibility targets".
  `Tag`, `Branch`, `ExecuteResult`, `IndexFile`, `FieldStatistics`, `DataStatistics`,
  `DatasetStats`, `SqlQuery` and `VectorIndexReader` are no longer importable from `lance.dataset`
  (they live in `lance._dataset.*`).
- Build: "Normal `cargo build -p lance` no longer invokes `protoc`" (#10216, beta.10) - generated
  `src/pb/*.rs` are checked in, `protos/codegen` regenerates; Python and Java still need protoc for
  Substrait.

**Silent behavior and default changes (no `breaking-change` label unless noted):**

- **HNSW default `ef` floored at 256** (#9073, beta.2): `ef = max(1.5 * k * refine_factor, 256)`
  (`rust/lance-index/src/vector/hnsw/builder.rs:1488,1509`), previously `1.5 * k` = 15 at k=10.
  PR measurements at one partition: GIST1M recall@10 0.567 -> 0.925, SIFT1M 0.828 -> 0.980, p50
  1.0 -> 3.5 ms and 0.8 -> 1.7 ms. Explicit `ef` still wins.
- **IVF built from `num_partitions`** now records `ceil(vectors indexed / partitions trained)` as
  `target_partition_size`, so `optimize_indices` stops joining small partitions down to one
  (#10154, `fix(index)!`, beta.4).
- **Unrecognized URL schemes** get `ConditionalPutCommitHandler` instead of `UnsafeCommitHandler`
  (#8773, beta.8; `rust/lance-table/src/io/commit.rs:1339-1347`).
- **Automatic cleanup keeps old tagged versions** instead of failing every run (#10541, beta.8);
  **cleanup rejects a detached checkout** (#10331); **row-change readers require stable row IDs**
  instead of returning empty sets (#10521).
- **New retryable conflicts** where commits used to rebase silently: stale `Project` vs schema /
  field-metadata updates (#10512), `Append` vs a concurrent column replacement (#10502),
  `CreateIndex` vs `DataReplacement` of a packed parent (#10341), `Restore` vs table-metadata
  updates (#10629). Section 9.2.
- Namespace `multi_vector` runs every query vector; both vector fields or a positive `offset` are
  rejected (#9618, `!`). Non-backslash `LIKE ... ESCAPE` loses index acceleration (#10228).
  Narrow-key dictionary columns roll to a new data file instead of failing (#10368).
- **Reverts:** compaction row-order preservation #8400 (beta.4) was reverted in beta.6 by #10440 -
  "Under steady ingestion, compaction can then keep retrying and never land" - and #9769 re-landed
  as #10441 (beta.8); the scan-scheduler byte-budget deadlock fix #9576 was reverted by #10636
  (beta.9).
- New constants (none of the existing `*_DEFAULT_*` changed): `DEFAULT_MIN_EF = 256`, MemWAL HNSW
  `DEFAULT_SEARCH_EF = 64`, update-join `DEFAULT_MAX_HASH_ROWS = 250_000` / `DEFAULT_MAX_HASH_BYTES
  = 1 GiB` (`rust/lance/src/dataset/update_join_options.rs:8-9`) / external pool 256 MiB per
  partition, `DEFAULT_MAX_TUPLE_SEEKS = 8192`, object-store registry `DEFAULT_MIN_PRUNE_THRESHOLD =
  64`, FTS `DEFAULT_FTS_SEARCH_CHUNK = 16` and `DEFAULT_POSTING_GROUP_BYTES = 32 KiB`.

**Net-new features:**

- Indexes: external scalar index plugins, `lance::index::register_scalar_index_plugin::<D, P>()`,
  an unstable interface (#10111, #10224, #10232, beta.1); native RaBitQ primitives, runtime scan
  strategy, lazy mode through fragment reuse (#9834-#9844, #9940, #10609, #10624, #10683, #10689);
  `OptimizeOptions::consolidate(max_rows)` merges bounded vector segments "and never trains"
  (#10335); opt-in `quantized_refine_factor` for IVF_RQ (#8741); prefilter skips provably empty
  ANN / FTS segments (#10485); per-scan `ignored_scalar_indices` (#9034); `ScalarIndex::lookup`
  (#9875) and the tuple-predicate planner for composite B-trees (#10347); distributed
  optimize-indices plan / execute / merge / commit in Python and Java (#10328, #10332); FM index in
  Python and Java (#10196, #10199); disk cache codecs for ngram / MinHash / RTree (#10423-#10425).
- Table: version retention rules `CleanupPolicy` / `KeepOne` / `RemoveAll` (#10306),
  `expire_versions` (#9438), `restore_from(expected_latest_version)` (#10556), expected-version
  field-metadata commits (#10655), clustering metadata at runtime plus clustering-aware and
  explicit-group compaction (#10383, #10409, #10445), byte-aware consolidation (#10635),
  `column_layout_stats` (#9605), spillable sort-merge join for large updates (#9129, new guide
  `guide/update_join.md`). Section 7.
- Blob: `ManagedBlobWriter` (#10233), Blob v2 in `UpdateBuilder` (#10388),
  `Dataset::scan_blobs_as_logical` (#10356).
- Namespace: directory-manifest table renames (#6975), create / drop `mode` honored and parent
  namespace required (#9867), Retry-After on throttling (#10400).
- Tools: `lance-tools table manifest --source <manifest>` (#7970). Upstream now ships its own agent
  skill, `skills/lance-table-maintenance/` (#9610, beta.9).
- Docs: 12 new pages (`format/table/blob.md`, `format/table/table_config.md` - a registry of every
  `lance.*` config key (#8673) - six new user guides and four quickstarts).

**Fixes needing a rebuild, rewrite or repair (not just an upgrade).** None is in any v14 tag
unless noted:

- **#10352** (beta.7) - the row-address fence "does not modify historical snapshots or repair index
  coverage already corrupted by an older writer. Such an index must be rebuilt." Trigger: a
  stable-row-ID table with a B-tree from `v14.0.0-beta.16`+ (#9481) or a Bitmap / LabelList from
  `v15.0.0-beta.2`+ (#9814), then an older writer updates another column. **Unfenced window:**
  `v14.0.0-beta.16` through every `v14.0.x` (not in `v14.0.3-rc.1`) and `v15.0.0-beta.2` - `beta.6`.
- **#9785 / #9872** (beta.2) - with stable row IDs, a multi-segment scalar or FTS index returned
  rows that no longer match after an update plus an append-only `optimize_indices`; for FTS,
  merging "carries the stale posting into the merged segment, where it can no longer be filtered
  out". Rebuild FTS indexes merged under those conditions. Same shape for shared-scan batch IVF
  (#9638, beta.6) and the FM index after deferred compaction (#10559, beta.9; reindex).
- **#10080** (beta.2) - constant-first spatial predicates were inverted: "`delete(\"NOT
  ST_Contains(<region>, geom)\")` deletes every row, including the ones inside the region".
  Restore affected deletes from an earlier version.
- **#10494** (beta.8) - indexed `merge_insert` "silently dropping source rows whose keys were
  entirely NULL". Re-run affected merges.
- **#10327 / #10392 / #10447 / #10488 / #10489** (beta.8) - cleanup deleted files that branches
  still read (legacy 2.x branches, aliased URIs, nested names, retained branch sources). Deleted
  files are gone; restore from backup. #10736 / #10737 (deleted-branch writes, orphaned versions)
  are on `main` only.
- **#9995** (beta.2) - replaying a published compaction whose fragment-id reservation failed
  deleted live files: "Deleting them makes the dataset unreadable". Restore.
- **#9958 / #9963** (beta.2) - writers persisted files readers reject (dictionary key widening) or
  "a Boolean child writes a column whose values were never stored" (packed struct). Rewrite.
- **#9755** (beta.2) - accelerated (torch) cosine IVF_PQ "built indices with much lower recall than
  the CPU build (for example 0.387 vs 1.000 on 500k x 2048-d embeddings with CUDA)". Rebuild. Related:
  #10380 (beta.8).
- **#10408** (beta.8) - classic OR WAND "could omit documents scoring above the returned top-k
  boundary"; also #10572, #10476 (ngram AND). Heals on upgrade.
- **#10228** (beta.2) - `LIKE` prefix extraction misread escapes: a B-tree answered `LIKE 'a\b%'`
  with the wrong rows and a ZoneMap pruned matching fragments. Heals on upgrade; re-run any delete
  or update that used such a predicate.
- **#10102** (beta.1) - ZoneMap V0 NaN pruning was wrong ("Only negative NaNs | `x < 0` | Could
  discard the zone"); the evaluation fix covers existing index files, rebuilding gets V1 stats.
- Read-path fixes that heal on upgrade: #9911, #10286, #10338, #10219, #9999, #10637, #10376.
  Legacy blob columns written into 2.2 files by fragment / column writers (#10454, #10586) are also
  in `v14.0.3-rc.1` as #10596.

**fury wheels.** `pylance-15.0.0b1` .. `b10`, all `cp310-abi3`. `b1`-`b3` and `b10` have all six
platform wheels; **`b5` - `b9` have no `macosx_11_0_arm64` wheel** (restored by #10594, "merge macOS
arm64 startup code into text") and **`b4` has no `manylinux_2_28_x86_64`**. Pin `b10` or `b3` on
Apple silicon.

**On `main` after beta.10 (untagged):** IVF_HNSW_RQ (`feat(index)!`, #10522), B-tree ordered search
(#10346), recall-target calibration by metric and k (#10695), Python SQL parameter binding (#10439),
caller-supplied HTTP connector for native cloud stores (#10471, `breaking-change`), Java bounded
vector consolidation (#10755, `!`), and the branch fixes #10735-#10737.

### v15.0.0-beta.10 -> v15.0.0 final

**454 commits** to `v15.0.0` (2026-11-30, the stable pin: GitHub `Latest`, crates.io `lance 15.0.0`, PyPI
`pylance 15.0.0`). The final is `main` at `cb8c25692` (#11420) plus two release commits, `rc.1`
(2026-11-25) and the release, with no backport. 36 `breaking-change`, 8 `format-change` and 19
`critical-fix` PRs. `v14.0.3` went final in between (2026-11-15) with nothing beyond its `rc.1`.

**File format, encodings, crates**

- **2.3 files written by `v15.0.0` are a dead end**: the 2.3 grammar changed again in v16 (below).
  `v15.0.0` writes the same 2.3 schema as `v15.0.0-beta.10`.
- **Breaking:** `lance-arrow-scalar` and `lance-arrow-stats` merged into `lance-arrow` as
  `lance_arrow::scalar` and `lance_arrow::stats`; the binary scalar codec is gone (#11294). Their
  last crates.io release is `58.0.0`.
- New crates: `lance-table-runtime`, a DataFusion-free table open/read/write/commit layer that
  `lance` delegates to (#11437-#11455), and `lance-protos`, the packaged `.proto` files (#11137).
- `numpy` is an optional extra of `pylance`, no longer a required dependency (#11084).
- Pcodec works for f16/f32/f64 and fixed-size lists of them on 2.3 (#10618); the beta.9 decoder only
  returned `NotSupported`.
- **Critical fix, read-side (#10669):** full-zip pages from writers before 13.0.0 that padded each
  value with a zero control byte failed on variable-width columns and returned shifted values on
  fixed-width ones. Upgrading the reader is enough.
- Damaged ALP pages return `CorruptFile` instead of panicking (#10691, `critical-fix`).
- `DataReplacement` files whose column types differ from the dataset are rejected instead of
  accepted (#11031).
- Blob v2 inside a `Map` or `FixedSizeList` is rejected at write with a clear `NotSupported`
  (#10612). `lance.read_blob_files` / `read_blob_file_ranges` read through `BlobFile` handles you
  already hold (#10171).
- Rust writers accept canonical `arrow.parquet.variant` arrays with nested view children (#10739).
  Empty variable packed structs no longer panic on read (#10830).
- `jieba-rs` is pinned to `=0.10.3` because newer releases segment text differently.

**Tables, schema, blobs, cleanup**

- **Zone write seeds no longer lock out v14 by default (#11433, `beta.33`).** `beta.1` through
  `beta.32` set sticky reader/writer bit 16 from a default-option ZoneMap on string, binary, decimal
  or nested columns (#10102). The final keeps version 0 seeds and sets the bit only when a commit
  writes `lance.zone_write_seeds.version = "1"`. Tables those betas already flagged stay flagged.
- `FLAG_UNKNOWN` is `1 << 23` in the final. New since `beta.10`: bit 20 local fragment aliases
  (reserved, #10780), bit 21 explicit deletion paths (#10914), bit 22 composite B-tree keys
  (reserved, #10358). Bit 13 independent covering fields is now supported (#10662).
- `DeletionFile.path` (field 5): a deletion file location that does not embed the fragment id, so a
  fragment can be renumbered at commit (#10914). Sets bit 21; the writer bit is sticky.
- Writes and checkouts through a handle to a deleted branch now fail instead of landing in an
  unlisted `tree/<branch>` directory (#10736, `critical-fix`, `breaking-change`). Java reports a
  missing branch as `RuntimeException`, not `IOException`.
- `create_branch` refuses a name whose directory still holds old manifests; clear it with
  `force_delete_branch` (#10737, `critical-fix`).
- Cleanup keeps the files of detached versions, which now never expire (#10611, `critical-fix`).
- `shallow_clone` honors the target store, so cross-store clones work; reopening one needs explicit
  source store parameters (#10942, `critical-fix`).
- Release builds refuse to commit data overlay files unless
  `LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES` is set (#10560). Datasets already written that way open
  again once it is set.
- `alter_columns` rejects lossy casts (timestamp truncation, decimal rounding, float overflow) that
  used to commit changed values (#11257), counts deleted rows when tightening nullability (#10557),
  rejects a second alteration of a column after a cast in one call instead of panicking (#11013),
  and keeps primary and clustering key markers on a cast (#10837).
- An empty row-id range no longer selects or excludes row 0 in a prefilter (#11005, `critical-fix`).
- Rust: `ManifestWriteConfig` is gone; use `lance_table::format::ManifestBuildConfig`, now with
  private fields and `with_*` methods (#11391).
- Spec text corrected: Arrow IPC deletion offsets are `UInt32`, and row-id bitmaps are
  least-significant-bit first (#11438). No bytes changed.

**Transactions, writes, MemWAL**

- **Transaction V2 wire format** (#7954, #8644, #8645, #8646, breaking + format-change): new `oneof
  operation` arm `CompositeOperation` (tag 116) and Rust variant `Operation::CompositeOperation`, so
  17 wire ops and 18 enum variants; exhaustive matches need the arm. Nothing writes it by default:
  `CommitBuilder::with_experimental_composite_operations(true)` is required per commit. Any version
  still opens the table; pre-v14 fails only when it decodes the transaction. The proto split into
  `protos/transaction/{transaction,actions,common}.proto`.
- **Retry deadline no longer cancels a started commit** (#11379): `delete` / `update` /
  `merge_insert` could report `TooMuchWriteContention` for a write that had landed, and retrying a
  non-idempotent update applied it twice.
- **Idempotent appends** (#11411): `CommitBuilder::with_append_idempotency_property`; a duplicate
  returns the winning version instead of committing again.
- `source_budget_mode=soft` lets compaction admit a first task larger than its `max_source_*` budget
  instead of planning nothing; `hard` stays the default (#8651, breaking).
- **Compaction skips byte-full files** (#10681, breaking): small-file selection excludes a fragment
  whose data file is at least `min_bytes_per_file`, default 95% of `max_bytes_per_file`. Before,
  output that hit the byte cap below the row target was recompacted forever.
- **Column repack in `compact_files`** (#9604, breaking): `max_data_files_per_fragment` (default
  off) merges a fragment's column files and commits a `DataReplacement { data_change: false }`,
  keeping fragment ids and index coverage. `scope` selects rewrites or repacks.
- **Deferred-remap compaction withdraws coverage** an index cannot follow through the fragment reuse
  index, in the compaction commit itself (#10833, breaking).
- **`merge_insert` rejects a partial `list<struct>` source** (#11329, breaking): it could commit
  inconsistent list structures that later panicked or read wrong values. Supply all item fields.
- **`merge_insert` sees concurrent `FixedSizeBinary` key inserts** (#10813); before, stale writers
  could commit duplicate keys.
- **An `update` that matches no rows commits nothing** (#10839). `delete("false")` still forces a
  new version.
- **Commits across cleaned-up history** (#11079): an operation that depends on its read version's
  schema is refused when the versions in between were removed.
- **MemWAL**: vector search scans the base table flat when it has no usable covering index, instead
  of dropping its rows (#10893, critical-fix, a query-time planner change); Python `ShardWriter.put`
  / `delete` cap buffered input at `max_bytes`, 256 MiB (#11228, breaking); ordered top-k on the
  Rust `LsmScanner` (#9214; Python `order_by` arrives in v17).

**Vector indexes and index lifecycle**

- **New index type `IVF_HNSW_RQ`** (#10522, breaking), `index_version` 3; 14.0.3 skips it with a
  warning and scans. #10910 (breaking) scores graph nodes with the full multi-bit codes by default;
  `rq_graph_scoring="one_bit_rerank"` is the faster per-query option.
- **Mixed vector segments under one index name are refused** at commit (#10761 `CreateIndex`, #11213
  Transaction V2; both `critical-fix`), and a search over an already mixed index now fails instead
  of ranking by the wrong metric. Replace such an index.
- **Merged segment coverage checks every contributing build version** (#10823, `critical-fix`):
  stale entries could answer after an in-place update or restore. Unknown provenance now goes to the
  scan path. The PR does not say whether already merged segments need a rebuild.
- **Optimize no longer panics on legacy IVF segments and uint8 IVF_HNSW_FLAT** (#11263,
  `critical-fix`). Legacy IVF_HNSW_PQ returns `NotSupported` until retrained.
- **Dot IVF_PQ low recall** in distributed builds (#11218) and `accelerator=` builds (#11199,
  #11173). The bad codebook or codes are stored in the index, so rebuild affected ones.
- Multivector optimize kept old entries of reshuffled rows after a partition split (#11107).
- **Bit 13, independent covering fields, is live** (#10662): a table that needs it is refused by
  earlier releases. No Lance builder sets it by default.
- `local_fragment_aliases` added to `IndexMetadata` behind bit 20 (#10780, breaking for Rust struct
  literals); `v15.0.0` refuses tables that use it.
- `IVF_HNSW_*` works under deferred index remap with deletions (#11141).
- IVF_HNSW_PQ indexes written by 0.17 to 0.24 are readable again; on 0.20 to 0.24 datasets search
  silently skipped them (#11442). Upgrade is enough.
- New surface: WARP multivector search, used automatically (#10927); `consolidate_selected`
  (#10698); Python `max_rows_to_consolidate` (#10762); Java consolidation, where
  `OptimizeIndices.commit` now requires the planning options (#10755, breaking);
  `LANCE_IVF_TRAINING_SAMPLE_BLOCK_ROWS` (#11270).
- `lance-linalg`: `hamming_distance_batch` replaced by `hamming_distance_batch_into` (#10112,
  breaking); the AVX-512 row-major dist-table C kernel and its extern symbol are gone (#10115,
  breaking).

**Scalar, FTS and JSON indexes**

- **Breaking:** NGram, RTree and MinHash LSH store row addresses at index version 1 (#9858); the
  JSON wrapper follows its target (#9856). NGram, RTree and JSON stay at v0 without stable row IDs;
  MinHash is always v1.
- **Breaking (Rust):** the R-tree moved to `lance_geo::rtree` / `lance_geo::query`, and the `geo`
  features of `lance-index` and `lance-geo` are gone (#10579). `lance` keeps `geo`. Nothing changed
  on disk.
- **Breaking (Rust):** scalar results on stable-row-ID tables stay in the row-address domain through
  the pipeline (#11012); `lance-arrow-scalar` and `lance-arrow-stats` merged into `lance-arrow`
  (#11294).
- **Silent result change:** `json_get_*(col, '$.a.b')` no longer uses an index whose path is
  `$.a.b`. The accessor takes one literal key, so the filter now matches nothing; 14.0.3 returned
  the nested row through the index. Rewrite to
  `json_extract(col, '$.a.b') = '"v"'` (the literal is serialized JSON, so strings keep their double
  quotes), which is indexed from v16. (No PR in the list names this; `path_matches_typed_accessor` is already in
  `v15.0.0-beta.10`.)
- JSON index accessors whose type differs from the indexed type fall back to a scan instead of
  dropping rows (#11132, #11175), and the legacy-format recheck no longer panics (#10746).
  Query-time.
- BloomFilter optimize kept stale null rows of rewritten fragments (#11054). **Recreate** an index
  that an earlier optimize merged this way.
- Multi-segment scalar indexes now restrict each segment to its own fragments (#11045). Query-time.
- `fts()` declares `_score`, so `COUNT(*)` and naming `_score` work; a dataset column named `_score`
  is rejected (#11108).
- Phrase queries are scored against the whole corpus, unindexed rows included, so scores move
  (#10547); tables with deleted rows get the shared scorer as well (#11139).
- `with_position=True` with the `ngram` tokenizer is refused at creation (#10575). Existing indexes
  load.
- `limit` no longer cuts candidates before an FTS filter or a vector and FTS combination (#10862,
  #10836).
- New: experimental `listelement` index for `any_element` filters (#10949, #10950). Composite BTree
  keys and writer bit 22 are specified only (#10358).

**Object stores, namespaces, language APIs**

- **Breaking, Python:** `create_table_version`, `describe_table_version` and
  `batch_delete_table_versions` always return `lance_namespace` response models; a dict request no
  longer gives a dict back. Use attributes or `model_dump()` (#11113).
- **Breaking, Python:** `LanceDataset.count_rows(fragments=...)` raises `TypeError`. It ignored the
  selection and returned the whole-dataset count before (#11347).
- **Breaking, namespace JSON schema:** timestamp and duration types carry unit and timezone; older
  readers reject the compound names (#11059).
- **Breaking, managed namespaces:** a version with no namespace record is `NotFound` (`ValueError`
  in Python) instead of `TableVersionNotFound`, and cleanup deletes the staging manifest no record
  points to (#10826).
- **Breaking, Java:** `OptimizeIndices.commit` requires the planning options (#10755).
- **Breaking, Rust execution wire:** `FilteredReadOptionsProto` gains `list_structure` and
  `has_fragment_ids`. Older executors ignore both; an old executor reads an explicit empty fragment
  selection as "no selection" and scans everything (#10766, #10863).
- Default change: unset `LANCE_IO_CORE_RESERVATION` is `min(cpus / 4, 2)`, a flat 2 before; machines with 2 to 7
  CPUs get more compute threads (#11425).
- Default change: AIMD read ceiling 10000 -> 11000 req/s on native general-purpose S3, and each
  operation class is tunable with `lance_aimd_<class>_<setting>` (#11364).
- Top-k late materialization could return rows from fragments outside the requested scope (#11097);
  `limit=0` with an ordering panicked (#10959). Query-time bugs, upgrading is enough.
- Revision-pinned `hf://` datasets could be read through another revision's store (#11310);
  transient HF 429s honor `Retry-After` (#11304).
- New: `ObjectStoreParams::http_connector` (#10471), `aws_profile` storage option for S3 and
  `s3+ddb://` (#11360), streaming downloads that resume within `download_retry_count` (#11255), SQL
  bind parameters (#10439), `take(io_parallelism=...)` (#11353), `LANCE_MEMORY_OBSERVE` (#10451,
  #10866).

**Performance**

- **Cleanup uses bulk deletes** (#10787): 1,000 paths per request once a batch holds 100; manifests
  stay single.
- **Paged version listing** (#11007, #10966): `versions(offset, limit, descending)`,
  `count_versions()`; `versions()` reads manifests concurrently.
- **Session cache resize** (#10657): `set_index_cache_capacity` / `set_metadata_cache_capacity`.
- **Compaction no longer converts `lance.json` columns** (#11458): stored bytes are copied as they
  are. Text wrongly written into such a column stays wrong; compaction does not repair it.

### The v16 line (release-root/16.0.0-beta.N -> v16.0.0-rc.3)

**Not final**: `rc.3` (2026-12-22) is `main` at `3142f3de7` (#12766, 2026-12-16) plus two backports,
#12911 (`rc.2`) and #13464 (`rc.3`). 1082 commits past `v15.0.0`; 45 `breaking-change`, 35 `format-change`
and 8 `critical-fix` PRs. It re-rooted from 15.1 after two betas (`v15.1.0-beta.1`, `.2`), triggered by
#11232, a public `disable_transaction_file` field.

**File format, encodings, crates**

- **2.3 format frozen, code not flipped (#12246, breaking).** The spec drops its "unstable" labels,
  but `is_unstable()` still matches `V2_3`, the writer still warns, `stable` is still 2.2 and `next`
  is 2.3. **2.3 files from `v15.0.0` or earlier do not read on v16/v17, nor the reverse** (hard errors on
  most column shapes, checked with wheels). Rewrite to 2.2 with the release that wrote
  them.
- 2.3 schema changes before the freeze: `Delta` renamed `MonotonicDelta` (#11571),
  `ChunkedDictionary` and explicit packed widths (#11828), packed dense repetition index (#11860),
  sparse chunks without empty slots (#12629).
- 2.3 codecs added: 128-bit bitpacking (#6858), IntegerBitpacking (#11838), ShiftedBitpacking and
  16-bit ByteStreamSplit (#12395), FSST dictionaries (#12620), Pcodec for integers, temporals and
  Decimal128/256 (#12619), per-value constants and fixed-width packed structs (#12132, #12224).
- **Breaking:** a base nested inside its own table root can no longer hold managed payloads, and
  cleanup aborts before deleting anything on tables with such or non-canonical references: "Rewrite
  the affected references into the canonical layout before retrying" (#12710).
- `Decimal32`/`Decimal64` on 2.3 tables only, with sticky paired bit 23 (#11593, #11594).
- **`lance-encoding:minichunk-size` is enforced (#11576):** 2.1 writes now fail for fixed-width
  targets above
  8186 bytes; `v15.0.0` used its default chunking, and warned only from 32 KiB.
- Values larger than 32 KiB are compressed by default only when a sample shrinks by at least 15%
  (#12381); more low-cardinality 2.2 pages are dictionary-encoded (#11626,
  `LANCE_ENCODING_BOUNDED_DICT=0` to disable); wide variable-width batches are split into pages of
  at most 32 MiB (#11769). No format change; existing files stay as written.
- **Python 3.10 dropped** (#12428), MSRV 1.98 (#11488), `object_store` 0.14.3 (#12544),
  free-threaded `cp315t` wheels (#12018).
- **Breaking (Rust):** `PageEncoding::Structural` and `Planar` payloads are boxed (#11742).
- New crates: `lance-index-utils` (internal, #12350) and `lance-io-ffi` (experimental read-only C
  ABI for object stores, #12442).
- **Wrong-column reads fixed (#12287):** on 2.1+ files, `lance-encoding:packed` on a list,
  fixed-size-list or map field shifted the column mapping, so projecting a later column could return
  its neighbour. Raw Blob v2 file reads of selected descriptor children returned the wrong child
  (#11633, "does not require rewriting existing files").
- Dropping one child of a packed struct is rejected; on 2.1/2.2 the survivor read from the wrong
  positions (#12700).
- `write_dataset(schema=...)` now applies to Arrow tables, readers, scanners and datasets, where it
  was silently ignored (#11875).
- `FixedSizeList<Struct>` on 2.0 is rejected at write; before, the file was written and could not be
  read back (#12164).

**Tables, schema, blobs, cleanup**

- **Managed blobs are on by default for newly created 2.2+ tables with a Blob v2 column (#12694).**
  This sets sticky reader/writer bit 14, so Lance v13 and earlier cannot open them; v14.0.x and
  v15.0.0 can if it is a 2.2 table; no 2.3 table crosses between v15 and v16. Raw descriptor scans
  return `kind` 4 or 5. Opt out at creation with schema metadata `lance.blob.managed = "false"`.
  Existing unflagged tables are unchanged.
- **Non-reusable field IDs can be turned on at creation (#11628), but stay off by default**:
  `enable_non_reusable_field_ids=True`. Python and Java gain `migrate_to_non_reusable_field_ids`
  (#11472). Allocating a first clustering definition activates them too.
- `FLAG_UNKNOWN` is `1 << 26`: bit 20 supported (#11280), bit 23 Decimal32/64 (needs file version
  2.3, #11594), bit 24 index feature flags (reserved, #11695), bit 25 index minor versions (opt-in,
  #11908). `ScalarIndexPlugin::current_minor_version` is a new required method.
- `get_frags_from_ordered_ids` resolves fragments correctly on unsorted legacy manifests (#12351).
  An index built over a fragment subset of a Lance 0.10-era table by an older release may cover the
  wrong fragments.
- Field-metadata updates that change how stored data decodes are rejected (#11331). Before, marking
  an existing list or struct `packed` made it read back as NULL.
- Casting a column keeps user field metadata (#11679).
- Branching or cloning from a detached version is rejected (#11326); it used to leave a copy that
  could not be opened.
- Tag updates are conditional and report a conflict on a concurrent change (#11543). `tags.observe`
  guards a promotion (#12373). `tags.create` and `create_branch` accept `metadata=` (#11544).
- Cleanup now protects versions whose tag record names branch `"main"` (#12283). For managed
  versioning, catalogs must implement `list_table_tags` or cleanup and expiry stop (#12421).
- Partial updates no longer stamp untouched rows with a newer version, which made updated-rows
  deltas return them (#12729). An update mixed with inserts no longer marks never-indexed rows as
  covered by an index (#12727).
- Deletion offsets past the end of a fragment are rejected at write (#11602). `add_bases` accepts
  more than one unnamed base path, as `initial_bases` already did (#12223).
- `lance.zone_write_seeds.enabled` collects seeds before any ZoneMap exists, without setting bit 16
  (#11373).

**Transactions, writes, MemWAL**

- **Transaction file names are per attempt** (#11657, critical-fix): resubmitting a committed
  transaction could delete the committed version's file. Read `Manifest.transaction_file`; the UUID
  in the name is no longer `Transaction.uuid`.
- **`disable_transaction_file` is public** (#11232, breaking for `WriteParams` literals): keeps the
  transaction inline only, per commit. Pre-v14 readers cannot rebase across such a version.
- **Transaction V2**: actions are built through constructors, fields are private (#11014, breaking);
  conflicts are checked against the state change since the read (#11241); append, config and
  schema-evolution action sets resolve against legacy operations instead of always conflicting, except
  `UpdateMemWalState` (#10473, #10474). Clustering and
  object-metadata arms are specified but refused until v17 (#11961).
- **A restore on a table with a MemWAL is refused** (#10140, format-change); the same PR credits
  index catch-up on a table emptied by deletes, whose SSTables were never trimmed before.
- **`drop_columns` refuses a primary-key column while a MemWAL is attached** (#11043).
- **`merge_insert` rejects nested join keys** (#11306): `meta.id` could match the unrelated
  top-level `id` and overwrite another row. Write-path fix; the PR describes no repair for rows
  already overwritten.
- **A stale delete now conflicts with a `DataOverlay`** covering its rows (#12292); it could delete
  rows that no longer matched.
- **Lost commits reclaim their files** (#11230, #11999, #12028): index directories, in-process
  compaction output, inserts.
- **Provider-declared commit handlers** (#8774): `ObjectStoreProvider::commit_handler()`.
- **Python**: `append_idempotency_property=` and `AppendAlreadyCommittedError` (#12519, Java too);
  `commit_message=` on delete, update, merge_insert, compaction, restore and schema evolution
  (#12347, #12686, #12716, #12743, #12757, #12767); a custom lock's `CommitConflictError` counts as
  a conflict and is retried (#11535); `commit()` keeps the source dataset's namespace and storage
  options (#12660, breaking).
- **Known bug in `v16.0.0-rc.3`: partial-schema `merge_insert` can swap struct children.** A source
  that omits columns and orders a struct's fields differently from the table stores each value under
  the other name, silently. Order the fields as in the table, or send every column. Rows already
  written stay wrong (#13360, fixed in v17 only).

**Vector indexes and index lifecycle**

- **Unrefined cosine `_distance` and `distance_range` use `1 - cos` on quantized indexes** (#12091
  IVF_RQ, #12295 IVF_PQ/IVF_SQ/IVF_HNSW_PQ/IVF_HNSW_SQ, #12635 XTR multivector; none labeled
  breaking). They were `2 * (1 - cos)` through `v15.0.0`; halve hard-coded thresholds. No rebuild.
- **Dot PQ codes written by `optimize_indices` were wrong** (#12320), also with a supplied codebook
  on the legacy writer and in `IndicesBuilder.transform_vectors` (#12284). 14.0.3 and 15.0.0 are
  affected. Upgrading does not repair stored codes; `retrain=True` does (checked).
- **Legacy 4-bit IVF_PQ files** (#11377, `critical-fix`): packed ones search again; unpacked or
  mis-remapped ones return `NotSupported` asking for a rebuild.
- **Rows claimed but not indexed:** accelerated builds under `torch.distributed` (#12277) and
  `load_shuffled_vectors` after an append (#12285). Rebuild affected indexes.
- float16 k-means centroid overflow (#11285): existing centroids are not rewritten.
- Prefiltered search returned null-vector rows (#12171) and rows outside `distance_range` (#11369)
  when the filter passes `k` rows or fewer. Upgrade is enough.
- **Compaction builds the index remap in `compact` form by default** (#9961, spec #10704).
  `lance.compaction.index_remap_mode=direct` still works.
- **Index minor versions** (#11907, #11908, both breaking): opt in with
  `start_tracking_index_minor_versions()`; sets never-cleared writer bit 25, which 14.0.3 and 15.0.0
  writers refuse even after the config key is removed. External `ScalarIndexPlugin`s must add
  `current_minor_version`. All built-in types are at 0. New `max_rows_to_upgrade`.
- `index_feature_flags` (field 15) and bit 24 reserved (#11695); no release accepts bit 24 yet.
- `local_fragment_aliases` read and maintained for scalar indexes (#11280, breaking for Rust struct
  literals).
- **HNSW graphs reused on optimize** (#11461, breaking); #12911 (from v16.0.0-rc.2) rebuilds
  partitions with pre-v11 level offsets, which otherwise made the merge fail. #11461 also brings
  `enable_partition_rebalancing` to Python and Java; #11702 allows it with `num_indices_to_merge=0`.
- e-means training, opt-in (#11459, breaking for Rust literals). IVF_PQ from partition artifacts
  (#11830, breaking for Rust literals).
- A column with no vectors yet gets a definition-only index instead of an error (#11899).
- Quantized refinement covers IVF_SQ and IVF_HNSW_SQ (#11126). HNSW `ef` floor is `min(256, graph
  nodes)` (#11612). Large-k Auto probing widened (#11615): higher recall and latency under filters
  or deletes.
- `merge_index_metadata` is deprecated and errors for every type (#12588). Rust
  `IndexSegmentBuilder` returns as a single-segment builder (#12676, breaking).
- Optimize can merge segments inherited by a shallow clone (#12586). Compaction leaves fragments
  covered by an unreadable index alone on stable-row-ID tables too (#11866).
- Vector row-address domain renumbered to version 4 and PCA to 5 (#11693, spec only). #13464
  (v16.0.0-rc.3) makes v16 writers treat v4 vector segments as address-domain.
- `IsIn` query values are Arrow arrays in Rust (#11774, breaking); serialized index results carry a
  `mask_domain` column, so upgrade readers before writers (#12488, breaking);
  `ANNIvfSubIndexExecProto.quantized_refine_factor` added (#12029, breaking for Rust literals).

**Scalar, FTS and JSON indexes**

- **Breaking, format:** FTS stores row addresses on stable-row-ID tables, index version 4 (#11018).
  14.0.3 and 15.0.0 ignore such an index: a query that names its column scans, a plain-string query
  errors. 14.0.3 refuses to write the table. **15.0.0 does write it, and its compaction leaves the
  index claiming fragments it has no rows for: searches return nothing until the index is
  recreated** (reproduced with 15.0.0, 16.0.0rc3 and 17.0.0b4; `optimize_indices` does not repair
  it).
- **Breaking:** legacy Bitmap `shard_id` builds (#10999) and shared-UUID FTS builds (#11483) are
  gone, and a caller's `index_uuid` is refused with `fragment_ids`. Rebuild unpublished Bitmap
  shards; committed indexes stay readable.
- **Breaking (Rust):** FTS exec nodes emit `_rowaddr` (#12184). Under a finite memory pool a search
  can return a retryable `ResourcesExhausted` (#12263).
- **Silent default change:** `fuzziness=None` (Python) and `Optional.empty()` (Java) now mean
  automatic fuzziness, not exact (#12384). Pass `0` for exact.
- **Rebuild FTS indexes** with `replace=True` and the original options: `icu` / `icu/split` with
  stop words (#11518); `code` with `split_identifiers=True` (#12317, #12575). `optimize_indices`
  keeps old postings.
- Fuzzy queries use the index tokenizer (#12390). "The change needs no index rebuild or format
  change."
- FTS maintenance keeps the posting format; it could record V2 for a V1 or V3 segment (#11284).
- Equal-scoring FTS hits are cut in a fixed order, so paging through ties is stable (#11995).
- An appended FTS segment no longer brings back old hits of a replaced fragment (#12600).
  Query-time.
- ZoneMap kept stale null positions after a column rewrite plus deferred compaction (#10945;
  completed by #13344 in v17). **Rebuild** affected indexes.
- `json_extract` equality and `IN` use a JSON index again, nested paths included (#11651). New typed
  extractors `json_extract_string` / `_int` / `_float` / `_bool` scan (#11127).
- JSON text stored in `lance.json` columns by some 15.0.0 writers is read correctly (#11952,
  #11991). **Rebuild** JSON indexes built over it.
- JSONB: text nested deeper than 127 is rejected on write (#11782); a value too large for the format
  errors instead of being corrupted (#11791); `TimestampTz` orders by UTC instant (#11815); a
  malformed header cannot request a huge allocation (#11787).
- LabelList no longer indexes labels hidden under a null list (#11283). The PR does not say whether
  existing indexes need a rebuild.
- FM-Index (#12099) and RTree (#11086) are remapped by compaction instead of losing coverage.
- `listelement` metadata gained its key fields (#11062): **rebuild** indexes built by v15.0.0, which
  v16 skips; v15.0.0 skips the new ones.
- New: FTS covering columns (#11661, #11662), which set bits 7 and 13 and lock out v14.0.3 and
  older; named FTS index (#11745); `MatchQuery(json_path=)` (#12298); ordered BTree reads for `ORDER
  BY ... LIMIT` (#11124, #12214, #12315, #12316); `indexed_rows=` in plans (#12312); seeds for
  unindexed columns (#11373); Python `ds.stats.column_value_range` (#10063).

**Object stores, namespaces, language APIs**

- **Breaking, reads:** a dataset only reads its own storage authority. Bases in another bucket,
  account or scheme need `base_store_params` on every open; unregistered external blobs
  (`base_id=0`) need `read_params={"allow_external_blob_outside_bases": True}`; a remote dataset
  never reads local bases. Same-bucket shallow clones are unaffected. No data rewrite is needed
  except for Java, which has no read opt-in: register bases and rewrite those blobs (#12429,
  replacing the stricter #12258 of the v16 betas).
- **Security, credential vending:** the cache keyed on the first 64 characters of the bearer token,
  so tokens with a shared prefix received each other's storage credentials (#11903).
  `DirectoryNamespace.create_table` returned the namespace's own static credentials (#12282).
  Directory-only table names such as `../x` escaped the namespace root (#12189). All three are
  present in `v15.0.0`.
- **Breaking:** Time32 / Time64 columns are reported as `time32:<unit>` / `time64:<unit>` (#11506).
- **Breaking, Python:** a pickled namespace dataset keeps its client, so a custom client must be
  picklable (#11947); `commit()` and `commit_batch()` keep the source's namespace and storage
  options (#12660). On v15 such a dataset restored in a worker commits past the namespace.
- **Breaking, Python:** Pydantic tuples with mixed element types raise `TypeError`; `(7, 0.875)` was
  stored as `[7, 0]`. Values already written that way are lost (#12515).
- Explicit `allow_http`, `client_max_retries` and `client_retry_timeout` finally beat their
  environment variables (#12725).
- `use_opendal=true` on GCS and Azure no longer doubles the path prefix. Tables written that way
  before sit under `<path>/<path>` and do not open at their old URI (#12724).
- Default change: AIMD reads go to 20000 req/s at +600/s on general-purpose S3 (#11622), and start
  at 5000 with +2000/s and burst 250 on S3 Express (#12300). Retry-exhausted 500s and timeouts no
  longer count as throttles (#12499).
- `LANCE_IO_THREADS=0` is an error instead of being clamped to 1; the variable is read when the
  store is built (#11714).
- Destructive cleanup is refused by default for REST and custom namespace clients, because it
  deleted manifests the catalog still advertised (#12713).
- Vended AWS, GCS and Azure credentials cover table paths with spaces or non-ASCII characters
  (#12162, #12281).
- `LanceFileReader.take_rows` rejects indexes above `u32::MAX`, which wrapped to another row
  (#11520).
- New: retry backoff settings (#11704), `ComputeConfig` and `io_parallelism` in Rust (#11714), SQL
  `hybrid(...)` (#11066, #12572), per-session read memory limit (#10802), size-bounded `plan_splits`
  (#12372), cursor pagination in Rust (#12128), `cosn://` and COS temporary credentials (#12309),
  `migrate_to_stable_row_ids` in Python and Java (#11150), Java `addBases` / `deepClone` (#11160),
  experimental read-only C interface for external stores (#12442).

**Performance**

- **Default scan I/O budget changed** (#11611): 2 GiB becomes 1/32 of the Linux cgroup limit (32
  MiB-2 GiB), else 256 MiB, per scheduler. Set `io_buffer_size` or `LANCE_DEFAULT_IO_BUFFER_SIZE` to
  pin the old value.
- **Wide projections return 16 MiB batches** (#11619) when no batch size is set, on V2.1+.
- **`ORDER BY col LIMIT n` can be served from a BTree** (#11124, #11846, #12214, #11925):
  `ordered_index` = `auto` (default), `required`, `off`.
- **Index cache budget is shared across shards** (#11609): large partitions can use the whole index
  cache.
- **IVF partition pages colocated** (#12147, #12396): new IVF_PQ/RQ/SQ/FLAT segments can be read
  with one GET per partition. Existing segments get it only when rebuilt or merged. No format
  change.
- **Per-session read memory limit** (#10802): `Session::with_read_memory_limit`, Rust only in v16.
- **Cleanup metrics** (#12669): `lance_cleanup_*`.
- **`take_row_ids`** (#11430) is public in Python; `_take_rows` stays as an alias.

### The v17 line (release-root/17.0.0-beta.N -> v17.0.0-beta.4)

**576 commits** past the v16 branch point to `v17.0.0-beta.4` (2026-12-22, the tracked tag); 5
`breaking-change`, 8 `format-change` and 2 `critical-fix` PRs. It re-rooted from 16.1 after one beta
(`v16.1.0-beta.1`), triggered by #11973 (object metadata in Transaction V2 actions).

**File format, encodings, crates**

- 2.1/2.2 files now store wide packed structs of fixed-width children that earlier releases refused
  at 256 bytes per row or more (#13368).
- 32-bit fixed-width columns can be dictionary-encoded (#12951); page compression fans out from 1
  MiB instead of 8 MiB with unchanged bytes (#13126).
- `evacuate_blob_packs` in Python and `evacuateBlobPacks` in Java (#13210).
- **Legacy 0.1 writer turned nulls into text (#13396):** updating a string column with `||` wrote
  the bytes under null slots, so nulls came back as values. The fix is in the v1 writer; the PR says
  nothing about rows already written.
- Constant pages under null fixed-size lists could be written but not read ("Found unmasked nulls
  for non-nullable StructArray field"); the fix is reader-only, so "files that are already written
  become readable" (#13377). Scans that split a fixed-size-list row across full-zip shards are
  fixed, on-disk format unchanged (#13141).
- Schema evolution on `FixedSizeList<Struct>` children no longer drops the child or leaves the
  column unreadable; "stored bytes remain intact" (#13211).
- Wildcard compression rules in `CompressionParams` are chosen by the most literal characters, not
  by hash order (#13140).
- File metadata cache entries are scoped by object store, so equal relative paths on two stores no
  longer share metadata (#12960).
- JSON functions are documented as usable in projections (#13013); this already worked in 14.0.3 and
  15.0.0.

**Tables, schema, blobs, cleanup**

- Persistent table UUID: opt in with `enable_table_uuid=True` at creation, read with `ds.uuid`
  (#12522, #12523). Writer-only bit 26: v12 to v16 clients can read the table but refuse to write
  it. `FLAG_UNKNOWN` is `1 << 27`.
- **Commits that omit a non-nullable subfield inside an existing container are rejected (#13201,
  breaking).** Before, `add_columns` with an all-null non-nullable subfield succeeded and every
  later scan of the container failed until the subfield was dropped or made nullable. #13336 adds
  the check for rewrites.
- `evacuate_blob_packs` repacks sparse managed blob objects; `force=True` purges deleted payloads
  from the current head only (#12734). `tracked_files()` lists blob files (#13018).
- Cleanup keeps `_blobs/` objects newer than five minutes, or possibly referenced by uncompacted
  MemWAL data, even with `delete_unverified=True` (#12904).
- Branch deletion and tag writes coordinate through `_refs/intents/` objects; an interrupted request
  can leave a record to clear by hand (#12885). `branches.deletion_blockers` lists what pins a
  branch (#13466). `TagSnapshot.publish` swaps a tag's version and metadata together (#13084).
- `alter_columns` that swaps the names of two nested siblings and casts both no longer exchanges
  their values (#13032).
- A 2.0 table with a field cast inside a list reads again after upgrading, with no rewrite (#13163).
- Unsupported-flag errors name the offending bits as `2^N` (#13194).
- `DatasetDelta.change_counts()` counts inserted, updated and deleted rows (#13417). Rust
  `Dataset::explain_deep_clone` previews a deep clone (#13477).

**Transactions, writes, MemWAL**

- **Deletes rebase more often**: overlapping deletes union their deletion vectors (#12742 spec,
  #12739), and a delete lands over a value-preserving column repack (#12566 spec, #12551).
  `num_deleted_rows` counts the rows this commit removed.
- **`num_retries` / `max_retries` means retries after the first attempt** (#12554). Through v16, n
  gave `max(n, 1)` attempts, so 1 meant no retry.
- **Config conflicts**: different metadata keys on one field no longer conflict (#12918); a stale
  whole-map config replace now does (#13234), where it silently cleared the winner's keys.
- **`drop_index` racing a compaction** that rewrote the segment is a retryable conflict (#13115);
  before, both succeeded and the index survived. The PR describes no repair for an index that
  survived a drop.
- **A stale delete-only `merge_insert` conflicts with an overlay** on its rows (#13401).
- **`merge_insert` rejects a null partial struct** on a matched row (#13137), which cleared the
  supplied child and kept the omitted one. Send the complete struct to clear it. Conditions treat
  fields of a null source struct as null (#13387). `v16.0.0-rc.3` alone swaps the values of struct
  children when a partial-schema source lists them in another order than the table (#13360, fixed in
  v17; `v14.0.3` and `v15.0.0` are right). These are write-path fixes and the PRs describe no repair
  for values already written.
- **Transaction V2 `AddClustering`** and object metadata on added fragments and segments (#11973,
  breaking + format-change). Builds before v17 refuse such actions.
- **MemWAL blobs are managed blobs** (#12640, format-change) under the base table's `_blobs/`;
  replay rejects legacy packed or dedicated descriptors. Cleanup protects them with an age
  watermark, using new `SsTable` fields `oldest_write_millis` and `blob_bytes` (#12904,
  format-change).
- **MemWAL writer defaults take effect** (#13026): table defaults were recorded but ignored on open.
  Defaults stored by older versions stay ignored unless opted in.
- **Branches and clones get their own MemWAL identity** (#13145); reusing a shard id could hide the
  first writes. It "does not repair existing tables".
- **Dropping a column a sharding spec uses is refused** (#13000).
- **MemWAL readers from a URI**: `mem_wal_shard_snapshots()` and `LsmScanner.latest(dataset)`
  (#12844), `ShardWriter.flush()` in Python and Java (#12875, #13171).

**Vector indexes and index lifecycle**

- **Opt-in row-address domain for vector indexes** (#11646, breaking; `index_version` 4, `_rowaddr`
  column; RQ spec #12971). Config `lance.vector_index.row_addr_domain="true"` is "test-only". v14 to
  v16 readers skip such segments and scan. A `v15.0.0` compaction or unrelated-column update
  silently loses KNN hits on v17 (both reproduced); rebuild the index.
- **Deferred index remap on stable-row-ID tables works in release builds** (#12749) if every index
  stores row addresses; the default vector index does not, so it blocks it (#13035 admits only
  version 4). Sets bit 9: 14.0.3, 15.0.0 and 16.0.0rc3 refuse to open the table.
- `refine_factor` plus an upper `distance_range` no longer drops in-range rows (#13394). Upgrade is
  enough.
- HNSW search continues from the entry point when the beam falls short (#12839). Upgrade is enough.
- Vector distances treat element-level nulls as zero for float and uint8 vectors (#13426).
- Lost coverage after merge plus deferred compaction now logs a warning with a rebuild suggestion
  (#13195).
- Vector compaction, optimize and consolidate planning no longer hold every segment open (#13402,
  #13418).
- KMeans rejects zero `k`, `max_iters` or `redos` (#12943). New Python options
  `merge_write_pipeline_depth` (#13050) and `sq_sample_rate` (#13191); `PartitionArtifactBuilder` in
  Python and Java (#13219).

**Scalar, FTS and JSON indexes**

- **Rebuild FTS indexes** with `replace=True` and the original options: `simple` or `code` over text
  with combining marks (#12775); `code` with `index_operators=True` (#12792); `code` with
  `split_identifiers=True` over non-ASCII identifiers (#12857).
- ZoneMap refresh after a partial column rewrite and deferred compaction returned non-null rows for
  `IS NULL` (#13344). "Already-affected ZoneMap indexes still need to be rebuilt."
- BM25 pruning could skip the true top hit (#13122). "Existing indexes work without a rebuild."
- A higher phrase `slop` could lose an exact match (#13127); flat BM25 could count a term twice at
  one position (#13129). Query-time.
- FM-Index queries no longer load whole partitions; transient memory is capped at 256 MiB per
  process (#13123). No format change.
- JSON indexes over a v1 BTree or Bitmap keep coverage through eager compaction (#13340), and an
  index built before any value existed adapts its type on optimize (#13273).
- New: `scalar_index_policy="require_full"` (#13054); a warning at one million uncovered rows
  (#13188); `MatchQuery(last_as_prefix=True)` (#12853); a prefilter option for `fts()` (#13183);
  `ds.stats.bitmap_value_counts` (#13263) and `zone_null_rows` (#13267).

**Object stores, namespaces, language APIs**

- **Breaking:** `RestNamespace` rejects an id part that is empty or contains the delimiter (default
  `$`), before any request. Earlier clients sent it, so `drop_table(["a$b"])` could drop `["a",
  "b"]`. Set another `delimiter` if names contain `$` (#13411).
- Base-scoped storage options override a shared option spelled differently (`base_1.access_key_id`
  over `aws_access_key_id`); before, base 1 silently used the shared key (#13296, #13469).
- Java `Dataset.updateConfig` keeps keys that are not in the call; earlier releases deleted them,
  auto-cleanup settings included. Re-set anything lost (#13305).
- Java `Merge` of two or more added columns after a dropped column stored values under the wrong
  columns; the commit succeeded. Upgrading does not repair committed tables (inferred: the PR
  changes only the write path) (#13302).
- `LanceDataset.sort_by` and `join_asof` raise `NotImplementedError`; they crash the interpreter on
  v15 and v16 (#12948).
- `remap_row_addrs` with a plain integer array raised a Rust `PanicException`, which `except
  Exception` does not catch (#13342).
- `DirectoryNamespace`: `table_exists` honors `version` (#12933), `create_table` honors `mode`
  without a manifest (#12932), `list_all_tables` includes child namespaces (#12926), and tables
  written straight into the root can be dropped and altered (#13361, #13362).
- New: opt-in persistent table UUID, `enable_table_uuid` and `ds.uuid` (#12522, #12523);
  `CancelToken` (#11722); Python cursor pagination `to_page` (#13185); distributed aggregates over
  scan splits (#12789, #12873, #12879); resumable `deep_clone` to local storage (#13101, #13294).

**Performance**

- **Top-k late materialization** (#13120): `order_by` + `limit` (up to 10,000) without a filter
  reads wide columns only for the returned rows.
- **`merge_insert` memory is bounded by the source** (#12489) and by `LANCE_MEM_POOL_SIZE`, which
  its session ignored before.
- **`overlap_data_manifest_write`** (#13004, #13233, Rust, default false) overlaps small data-file
  PUTs with the commit.
- **`Session(read_memory_limit=...)` in Python** (#12794).
- **Cleanup's 7-day unverified window is configurable** (#13049): `unverified_min_age`.
- **`get_table_stats.total_bytes` is physical file size** (#12817), so it reads higher than before.
- **`memory://` and `shared-memory://` use the lite scheduler** (#13372).
