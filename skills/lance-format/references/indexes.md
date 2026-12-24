# Lance v17 reference - indexes and distributed builds (sections 11-12)

Part of the Lance v17 reference (`lance-format/lance@v17.0.0-beta.4`; stable pin `v15.0.0`).
Citations are `path:line` relative to the repo root; build a permalink as
`https://github.com/lance-format/lance/blob/v17.0.0-beta.4/<path>`. Line numbers drift between
tags - treat them as approximate. Cross-references written as "section N" use the original
16-section numbering; `lance-reference.md` maps every number to its file.

## Contents

- [11. Indexes](#11-indexes)
  - [11.1 Vector indexes](#111-vector-indexes)
  - [11.2 Scalar indexes](#112-scalar-indexes)
  - [11.3 Full-text search](#113-full-text-search)
  - [11.4 Geo / RTree](#114-geo--rtree)
  - [11.5 Index updates and reindexing](#115-index-updates-and-reindexing)
- [12. Distributed write and indexing](#12-distributed-write-and-indexing)

Other files: `format-file.md` (1-4), `format-table.md` (5-10), `ops.md` (13, 15, 16),
`changelog-v7-v17.md` (14).

---

## 11. Indexes

Lance treats indexes as **independent, redundant structures layered on top of row
identifiers** - the file format has no built-in search structures, so index formats evolve
independently (`docs/src/format/index/index.md`). Three categories: scalar, vector, system.

Index design: loaded on demand (a dataset opens without loading any index), loaded
progressively, immutable once written. An index is composed of **segments**, each with a
UUID, each covering a disjoint subset of fragments recorded in a `fragment_bitmap`. **Segments
need not cover all fragments** - an index can lag; engines split queries into indexed and
unindexed subplans and merge results. When a column has **no index at all**, both vector
search and full-text search transparently fall back to a flat scan rather than erroring
(from v16 a vector
scan estimated above 1 GiB logs a warning, #11699). Index content lives at `_indices/{UUID}`.
`IndexMetadata` carries `uuid`, `name`, `fields`, `fragment_bitmap`, `index_details` (a typed
`Any`), `version`, `covering_fields` (proto field 11, v11), `local_fragment_aliases` (14),
`index_feature_flags` (15) and `minor_version` (16); the last three are described in 11.5.

**Covering indexes / carried columns** (v11, PR #8535; reworded at v13 by #8856, then
**re-specified by #9159**, labeled breaking, in `v13.0.0`; manifest flag
`FLAG_COVERED_INDEX_METADATA = 128`, section 7). `covering_fields` names the columns an index
carries values for, letting a query that only projects those columns be answered without a
fragment take.

**Which contract applies is decided by a second manifest bit, and both are live from `v15.0.0`**
(#10662). The beta-era "subset of `fields`, no id repeats" wording is gone. Without bit 13
(`FLAG_INDEPENDENT_COVERING_FIELDS = 1 << 13`), "the legacy contract applies: the carried columns
form the trailing suffix of `fields` in emission order. A column the index is both keyed on and
carries appears twice, once as a key and once in the carried suffix" (`protos/table.proto:462-465`).
With bit 13, `fields` "contains only key fields" (`:384-386`) and `covering_fields` "is independent
of `fields` and has no positional relationship to it", may overlap it, and the dependency set is the
union of both (`:455-460`). Releases before
`v15.0.0` refuse a table that sets bit 13. A commit sets it only while some index needs the
keys-only layout, and then "normalize[s] every entry of the index section in that same manifest to
the key prefix"; bits 7 and 13 clear together when the last covering index goes. In memory
`keyed_fields()` reads the shape: a covering list that is a shorter tail of `fields` is the suffix
layout, anything else is keys-only (`rust/lance-table/src/format/index.rs:562`). Transaction files
always store the suffix layout. "Every id in `covering_fields` names a
top-level field. Covering a struct column carries the whole struct, its children included, as one
column" (`index.md:295-296`). The declaration is "not authoritative for what the segment can serve":
the segment's storage schema is, and an engine falls back to a base-table take for any declared
column it cannot verify (`index.md:252-272`). A reader without bit 7 would select an index by plain
membership of `fields` and answer a query on a merely-carried column with an index keyed on a
different one - wrong neighbours, no error - which is why both reader and writer must refuse a
covering dataset without the bit.

**Carried values have a specified storage, per segment.** The v11-era "no index builder writes
carried values yet" is gone from the spec. V3 IVF auxiliary files can hold them, and "a reader
discovers carried columns by exclusion, not by position: any column in the auxiliary file's
schema that is not one of the quantizer's internal columns is a carried column", bound to source
fields by a `covering_field_ids` schema-metadata key. A merge "must not combine shards whose
carried columns disagree on these ids, even when those columns match by name and type". Coverage
is therefore a per-segment property: "one logical index may hold values for some of its segments
and not others", depending on "the index type, on the writer that produced the segment, and on
what later maintenance did to it".

Query-side, `VectorQueryProto.covering_projection` (field 15) reserves the narrowing tag as a
message rather than a bare list, because empty is meaningful: "absent: no narrowing computed;
materialize every covering column declared. present and empty: materialize nothing, though the
index does declare covering. present and non-empty: materialize exactly these."

**The fence is deliberately not permanent, which is why the flag costs nothing today.** Bit 128
is set only while some index actually carries values:

```rust
if indices.iter().any(|index| !index.covering_fields.is_empty()) {
    manifest.reader_feature_flags |= FLAG_COVERED_INDEX_METADATA;
    manifest.writer_feature_flags |= FLAG_COVERED_INDEX_METADATA;
}
```

(`rust/lance-table/src/transaction/manifest_build.rs:2558-2564`.) Upstream un-sets it rather than
inheriting it, so the fence lifts when the last covering index is dropped: "Inheriting it from the
previous manifest instead would make the fence permanent." **From v16 one builder does set it**:
`create_scalar_index(col, "FTS", covering_columns=[...])` (#11662, opt-in, absent from `v15.0.0`)
stores the named top-level columns in the FTS segment and declares them. No vector or other scalar
builder writes a covering declaration, so tables without such an FTS index stay free of bit 7.

### 11.1 Vector indexes

Every vector index has **three orthogonal parts: clustering, sub-index, quantization**, named
`{clustering}_{sub_index}_{quantization}` (`docs/src/format/index/vector/index.md`).

- **Clustering** - only **IVF** (Inverted File): k-means partitioning; search examines only
  the most relevant clusters.
- **Sub-index** - `FLAT` (exact, scans all vectors) or `HNSW` (approximate graph search).
- **Quantization** - `FLAT` (none, exact), `PQ` (Product Quantization), `SQ` (Scalar
  Quantization), `RQ` (RaBitQ - random rotation + binary quantization).

The eight builder combinations: `IVF_FLAT`, `IVF_PQ`, `IVF_SQ`, `IVF_RQ`,
`IVF_HNSW_FLAT`, `IVF_HNSW_SQ`, `IVF_HNSW_PQ`, and **`IVF_HNSW_RQ`** (new in `v15.0.0`, #10522).
The Python `index_type` strings are these names; Rust uses `IndexType::IvfFlat` ... `IvfHnswRq`
(`= 108`, `rust/lance-index-core/src/lib.rs:113`).

**Segment versions** (`IndexMetadata.index_version`): 1 for all types except IVF_RQ (2) and
IVF_HNSW_RQ (3); 4 marks the opt-in row-address domain (v17, section 11.5) and 5 is reserved for PCA.
A reader skips a version above its maximum with a warning and scans instead: `v14` reads up to 2,
`v15.0.0` and v16 up to 3, v17 up to 4. So an IVF_HNSW_RQ index is invisible to v14 readers.

**`IVF_HNSW_RQ` graph scoring is a query option** (#10910, `v15.0.0`): `rq_graph_scoring` =
`"multi_bit"` (default, every visited node scored with the full codes) or `"one_bit_rerank"`
(1-bit walk, then the `ef` finalists are rescored; "faster but can lower recall at a given `ef`").
Other index types ignore it.

`protos/index.proto:117` also carries a **`DiskAnn`** stage message. It is part of the persisted
wire format rather than one of the eight builder combinations - expect to encounter
it when reading index protos, not when choosing an index type.

**Distance metrics** (`VectorMetricType`): `L2` (0), `Cosine` (1), `Dot` (2), `Hamming` (3).
SIMD kernels in `lance-linalg`; the `fp16kernels` feature compiles C SIMD kernels for fp16.

**Compression** (bytes per vector vs float32):

| Quantization | Storage | Ratio |
|--------------|---------|-------|
| FLAT | `dimension * 4` | 1x (exact) |
| SQ (8-bit) | `dimension` | ~4x |
| PQ | `num_sub_vectors` (one uint8 code per sub-vector) | ~`(dimension*4)/m` |
| RQ (RaBitQ, `num_bits` bits/dim) | `ceil(dimension * num_bits / 8)` + correction factors | ~32x at 1 bit; ~6.4x at the 5-bit default |

**IVF_RQ requires the vector dimension to be divisible by 8** - enforced with the error
"vector dimension must be divisible by 8 for IVF_RQ" (`rust/lance-index/src/vector/bq/builder.rs`).
**RaBitQ is now multi-bit** (new in v8, PR #7038): `num_bits` is "in the range 1..=9"
(`docs/src/format/index/vector/index.md:359`). IVF_RQ always stores the 1-bit binary sign
code in `_rabit_codes`; for `num_bits > 1`, the remaining `num_bits - 1` ex-code bits are stored
in a separate column instead of widening the binary code path, alongside `__add_factors_ex` /
`__scale_factors_ex` correction columns.

**The ex-code column was renamed in v8** (#7205; the spec caught up in v11, #8215). Writers emit **`__blocked_ex_codes`**,
sized `next_multiple_of(code_dim, 64) * (num_bits - 1) / 8`. The old column is still readable:
"Indexes written before the blocked ex-code layout store the same bits in `__ex_codes`, sized
`ceil(dimension * (num_bits - 1) / 8)`. Readers still accept that column and repack it at load
time; writers no longer emit it" (`docs/src/format/index/vector/index.md:294-297`). Two sibling
sizing corrections landed with it: `__pq_code` is
`list<uint8>[num_sub_vectors * num_bits / 8]` (not `[m]`), and `_rabit_codes` is
`ceil(code_dim / 8)` (not `dimension / 8`). Every vector-index storage column is also now
declared **nullable**, and the RQ rows gained a separate "Present when" column.
A new `query_estimator` metadata field selects the distance-estimator layout: "`residual_query`
or `raw_query`. Missing values are read as `residual_query` for compatibility with released
1-bit IVF_RQ indexes" (`docs/src/format/index/vector/index.md:362`); raw-query search (PR #7078) adds an `__error_factors`
column "for raw-query lower-bound pruning" (`docs/src/format/index/vector/index.md:289`). The metadata schema also carries
`code_dim` (u32, the rotated-vector dimension).

**`num_bits` now defaults to 5, not 1** (#8936, `v12.0.0-beta.12`) - the PR carries a
conventional-commit `!` but no `breaking-change` label, so the release bot did not count it.
`RABIT_DEFAULT_NUM_BITS: u8 = 5` (`rust/lance-index/src/vector/bq.rs`) drives both
`RQBuildParams::default` and `RabitBuildParams::default`, and the Python `build_rq_model` stub
default moved with it. Per-row storage (`docs/src/guide/performance.md:753-760`):

- 1-bit: `dimension / 8 + 20` bytes
- Multi-bit: `dimension / 8 + round_up(dimension, 64) * (num_bits - 1) / 8 + 28` bytes

"Every bit width stores a 1-bit sign code plus three 4-byte correction factors." Multi-bit adds
the `__blocked_ex_codes` and ex-factor columns on top of the sign code.

**Budget for a ~4.4x jump if you relied on the default**: upstream's 100M x 768d example moved from
~10.8 GiB to ~47.3 GiB. `Fast` search mode "uses only the 1-bit sign code even when the index stores
additional bits", so it pays the storage and gains nothing; set `num_bits=1` explicitly to minimize
index size, at the price of the multi-bit distance estimate and some recall.

**RaBitQ FastScan overflow fixes** are query-time, but recall measured on an affected build is invalid:
above 1024 rotated dimensions the accumulator wrapped (#8842, v12), and the ex-code path could still
overflow at very high dimensions until #11928 (v16; upstream's case is 5-bit at 65,536 dims).

**bfloat16 is not usable for vector indexes**, despite the docs recommending it as an embedding
type directly above an IVF_RQ `create_index` example (`docs/src/guide/data_types.md:480-489`). The
`lance.bfloat16` extension stores as `FixedSizeBinary(2)`, and the accepted element types are
only `Float16 | Float32 | Float64 | UInt8 | Int8`
(`rust/lance/src/index/vector/utils.rs:492-496`). The rejection fires on **both** the index-build
and the query path (checked with the 15.0.0 and 17.0.0b4 wheels), so it is not a build-time-only limit. The
in-tree error message is itself stale - it omits `Int8` from the list it actually accepts.

**Approx mode** (new in `v8.0.0-beta.10`, PR #7179). Vector search takes a public
`approx_mode` with three values - "`fast`, `normal`, and `accurate`" - to pick the
speed/accuracy tradeoff "when the backing index supports it" (RaBitQ today). "The public API
avoids exposing RaBitQ/HACC terminology" (commit `e25620710`). It threads through the Rust
scanner, the ANN proto, and Python query parsing; serialized as `VectorApproxMode approx_mode`
(`protos/ann.proto:19,107`) - a **breaking ANN-proto change**, so any consumer matching Lance's
serialized ANN query proto must regenerate. Multi-bit RaBitQ ex-code reranking also got
dedicated SIMD kernels (PR #7205, `rust/lance-index/src/vector/bq/ex_dot.rs`). **IVF_RQ now
defaults `target_partition_size` to 4096** (was the generic fallback, PR #7273).

**Query-time knobs: `nprobes` and `refine_factor`.** Distinct from the build-time parameters
above, and the two the docs put front-and-center for tuning a live query: "The latency vs recall
is tunable via: **nprobes**: how many IVF partitions to search / **refine_factor**: determines
how many vectors are retrieved during re-ranking"
(`docs/src/quickstart/vector-search.md:107-109`). `nprobes` trades read volume for recall by
widening the partition sweep; `refine_factor` over-fetches quantized candidates and re-ranks
them against full-precision vectors, so it recovers accuracy lost to PQ/SQ/RQ compression at the
cost of extra `take`s. Reach for these before rebuilding an index with different parameters -
they need no reindex.

**Default probing moved twice without a breaking label - re-measure default-setting latency and
recall on upgrade.** `v13.0.0` (#9184, #9467) leaves probe settings
unset until configured, so queries inherit adaptive defaults, while `nprobes(N)` stays "an exact
minimum/maximum setting", and recalibrates dot-product Auto probing. `v14.0.0-beta.12` (#9798) extends the calibrated profiles
"through k=100000 across IVF index types" (previously Auto "stopped using calibrated profiles above
k=100") and adds **`search_effort`**, a value in [0, 1] whose unset default resolves to 0.5 (Auto):
"Setting any effort, including 0.5, ignores [`Self::nprobes`] regardless of setter order. Explicit
minimum and maximum bounds remain effective" (`rust/lance/src/dataset/scanner/builder.rs:1133-1135`; Python
`nearest={..., "search_effort": 0.75}` or `ScannerBuilder.nearest(..., search_effort=)`; proto
`search_effort = 16`, `protos/ann.proto:119`). It is "not a recall guarantee";
efforts 0.1, 0.25 and 0.5 "target 80%, 90% and 95% mean
partition-routing recall". The Python binding's
`DEFAULT_NPROBES = 1` constant (`python/src/dataset.rs:127` at `v13.0.0`) is gone at
`v14.0.0-beta.12`. Separately, `fast_search()` no longer adds `_rowid` to the output (#9699,
`v14.0.0-beta.5`): FTS and vector queries projecting only `id` used to get an extra `_rowid` column.
Code that relied on it must request row ids explicitly (`with_row_id`, or `_rowid` in the
projection).

**The v15 guide makes IVF_RQ the default recommendation**: "**Start with `IVF_RQ` for most
vector-search workloads.** It provides compact storage and multi-bit distance estimates without
requiring PQ sub-vector configuration. Use `IVF_PQ` when its smaller index footprint or
GPU-accelerated training is important" (`docs/src/guide/vector_search.md:98`); the guide's
examples switched from IVF_PQ to IVF_RQ. Nothing in the builder defaults changed with it -
`index_type` is still required.

**Unrefined cosine `_distance` halves from v16 for every quantized index** (#12091 IVF_RQ; #12295
IVF_PQ, IVF_SQ, IVF_HNSW_PQ, IVF_HNSW_SQ; no breaking label). Through `v15.0.0` a search without
`refine_factor` returns squared L2 of unit vectors, `2 * (1 - cos)`, and applies `distance_range` on
that scale; from v16 both use the public `1 - cos`. On `v15.0.0` the scale even flips to `1 - cos` as
soon as one fragment is unindexed, because the hits are then rescored exactly. Measured on the same
data, IVF_PQ top hit: 0.318 on 15.0.0, 0.159 on 17.0.0b4 and by exact scan (IVF_FLAT always used the
public scale).
Halve any hard-coded similarity threshold when upgrading; no index rebuild is involved.

**Stored-code fixes that need a rebuild or `retrain=True`:**

- **Dot IVF_PQ and IVF_HNSW_PQ after `optimize_indices`** (#12320, v16; **still wrong in `v15.0.0`**).
  Rows added by optimize were encoded with "the codeword of largest inner product" instead of the
  nearest one. On 15.0.0 all 2,000 of 2,000 re-appended identical vectors score differently from
  their originals; 17.0.0b4 keeps them wrong on open and after a merge, and `retrain=True` repairs
  them. On v15, use `retrain=True` rather than incremental optimize for dot PQ. #12284 (v16) fixes
  the same encoding for a supplied codebook with `index_file_version="legacy"` and for
  `IndicesBuilder.transform_vectors`.
- **Dot IVF_PQ built distributed** (#11218) **or with `accelerator=`** (#11173, #11199): wrong
  codebook training or encoding, fixed in `v15.0.0`; indexes built earlier keep the low recall.
- **float16 k-means overflow** (#11285, v16): centroid sums accumulated in f16 could become infinite
  or zero. Affects f16 columns trained on `v15.0.0` and earlier.
- **Accelerated IVF_PQ under `torch.distributed`** (#12277) and
  **`IndicesBuilder.load_shuffled_vectors`** (#12285), both v16: the index claimed fragments whose
  rows it did not hold, so those rows were neither found nor scanned.
- **Legacy (pre-V3) IVF_PQ with 4-bit codes** (#11377, `critical-fix`, v16): unpacked or
  mis-remapped files now fail with `NotSupported` asking for a rebuild; packed ones search again.

**Query-time wrong results still in `v15.0.0`, fixed by upgrading:** a prefilter that passes `k`
rows or fewer could return rows whose vector is null (#12171, v16) or rows outside
`distance_range` (#11369, v16); `refine_factor` with an upper `distance_range` dropped in-range rows,
even an exact copy of the query (#13394, v17); HNSW search could return fewer than `k` rows when the
beam landed in a cluster with no way out (#12839, v17).

**v15 vector-query and maintenance changes** (none in the v14 line unless noted):

- **HNSW search `ef` is floored at 256** (#9073, `v15.0.0-beta.2`, no breaking label). Unset
  `ef` was `1.5 * k`, i.e. 15 at k=10, and because `IVF_HNSW_*` defaults to `target_partition_size
  = 1 << 20` any table under roughly two million rows has one partition, so the graph is the only
  pruning. Now "A query that leaves it unset gets `1.5 * k * refine_factor`, floored at 256"
  (`DEFAULT_MIN_EF`, `rust/lance-index/src/vector/hnsw/builder.rs:1823`). Measured at k=10, one
  partition: GIST1M recall@10 0.567 -> 0.925 (p50 1.0 -> 3.5 ms), SIFT1M 0.828 -> 0.980 (0.8 ->
  1.7 ms), against 0.953 / 0.981 for an exhaustive scan of the same codes. Default-setting HNSW
  latency rises on upgrade; an explicit `ef` keeps precedence, and `Scanner::ef` now warns when
  called before `nearest` (it used to drop the value silently). From v16 the floor is
  `min(256, graph nodes)` except under `one_bit_rerank` (#11612).
- **`num_partitions` now records a target partition size** (#10154, `v15.0.0-beta.4`, labeled
  breaking). An IVF index built with `num_partitions` recorded none, so `optimize_indices` split
  and joined it against the type's default target: "Partitions built smaller than a quarter of
  that default (under 1,024 vectors for IVF_FLAT and IVF_RQ, 2,048 for IVF_PQ) are all joined, and
  an optimize with nothing new to index can leave the index with a single partition". Whole-table
  builds now record `ceil(vectors indexed / partitions trained)`. "Existing indexes are unchanged
  until they are rebuilt", so a v14-built small-partition index still collapses on optimize; the
  Rust break is a new public `num_vectors_shuffled` field on `VectorIndexBuildSummary`.
- **Quantized refinement** (#8741, `v15.0.0-beta.8`, opt-in): `quantized_refine_factor` (Python
  `nearest`, Rust `Scanner::quantized_refine`, Java `setQuantizedRefineFactor`) overfetches
  `factor * k` candidates with 1-bit RQ scores and reranks them with the index's accurate
  multi-bit RQ data, so indexed candidates "do not read their original vectors" - unlike
  `refine_factor`, it costs no `take` against remote storage. Flat IVF_RQ only in v15; combinable with
  exact refinement (`python/python/lance/_dataset/scanner.py:890-901`). v16 adds IVF_SQ and
  IVF_HNSW_SQ (#11126), where an explicit `ef` must cover `k * quantized_refine_factor *
  refine_factor`; IVF_HNSW_RQ and PQ are refused.
- **Prefilter skips provably empty segments** (#10485, `v15.0.0-beta.8`): ANN and FTS searches
  compare the prefilter mask with each segment's coverage and skip segments that cannot match.
  FTS "preserves the original scoring statistics and vocabulary". Query-time only.
- **Consolidating vector segments without retraining** (#10335, `v15.0.0-beta.2`):
  `OptimizeOptions::consolidate(max_rows)` (`rust/lance-index/src/optimize.rs:190`) folds a suffix
  of complete segments within a physical-row budget even when their centroids or quantizers
  differ, re-encoding only the selected coverage with the newest segment's model; it "never
  trains". Not supported for legacy formats or tagged fragment reuse, nor (before v16, #12586) for
  shallow-clone sources. Python: `optimize_indices(max_rows_to_consolidate=n)` (#10762, `v15.0.0`).
  `consolidate_selected(name, uuids)` (#10698, `v15.0.0`; Python `segments_to_consolidate`, v16)
  re-encodes named segments, drops their deleted rows, and trains a new model only when the
  selected segments disagree; with `max_rows_per_segment` it is the way to split an oversized one.
- **Multivector search uses WARP** (#10927, `v15.0.0`) when every segment is a current-format
  IVF_FLAT/PQ/SQ/RQ, probing 32 partitions per query token by default; HNSW sub-indexes and legacy
  IVF_PQ still use XTR.
- **e-means training** (#11459, v16, opt-in): `create_index(kmeans_algorithm="emeans")` trains IVF
  centroids and PQ codebooks with mini-batch k-means (3 epochs; ignores `max_iters` and
  `kmeans_redos`). L2 and cosine only, and for IVF only above 256 partitions. `v15.0.0` accepts and
  silently ignores the argument.
- **HNSW graphs are reused on optimize** (#11461, v16): a merge, split or join inserts new rows into
  the existing graph instead of rebuilding it, unless over 30% of rows are deleted, the deltas hold
  more live rows than the base, or a 1% random rebuild fires. IVF_HNSW_RQ, split pieces and retrains
  still rebuild. #12911 (backported to v16.0.0-rc.2) rebuilds partitions whose graph has the
  pre-v11 level offsets; without it the merge fails with "HNSW graph has N levels but no node on its
  top level".
- **PCA pre-transform for IVF_RQ** (experimental): model, training and query pre-transform in
  `lance-index` (#9967, `v14.0.0-beta.24`, so in `v14.0.0`), storage spec #9968
  (`v15.0.0-beta.6`, `docs/src/format/index/vector/index.md` "PCA Pre-transform"): L2 only, index
  metadata version 5 (4 until #11693 renumbered it) so non-PCA readers skip it, model in `index.idx` under `lance:pca`, "The
  stored model may change incompatibly without a separate vote". No `lance`, Python or Java
  index-creation option exposes it at this tag.

On-disk layout (format V3): each vector index is two Lance files - an **index file**
(`index.idx`, the search structure: IVF metadata, HNSW graph) and an **auxiliary file**
(`auxiliary.idx`, quantized vector storage). HNSW construction defaults: `max_level` 7, `m`
20, `ef_construction` 150. The PQ codebook and the RaBitQ rotation matrix are stored as
tensors in the auxiliary file's global buffer.

**HNSW construction changed in v11 (#8188, breaking; #8035).** Prefer the fallible
`OnlineHnswBuilder::try_with_capacity` (`with_capacity` is deprecated,
`rust/lance-index/src/vector/hnsw/online.rs:161,174`); **`m < 4` is rejected** ("must be at least
{MIN_HNSW_M} to avoid severely fragmented graphs", `hnsw/builder.rs:209`); the persisted level layout
is `max_level + 1` offsets, and greedy descent stops before level 0. The same inputs give different
graphs and recall than v10.

**"partition N is empty, skipping" is benign by design.** During an IVF build, an empty
partition emits `log::warn!("partition {} is empty, skipping", partition_id)`
(`rust/lance/src/index/vector/builder.rs:2041`), registers a zero-sized partition in both the
storage and index IVF models and continues. There is no `Result::Err` and no exception to catch, so
on a skewed or sparse dataset this floods logs without indicating a failure - suppress it with a
scoped tracing filter rather than hunting a bug.

**Typed index details.** A vector index records a typed `VectorIndexDetails` message in the
manifest's `index_details` field (`protos/index.proto:191`; moved out of `table.proto`
in `v7.0.0-beta.17`): `metric_type`, `target_partition_size` (0 = unset), an optional
`HnswParameters` (`max_connections` = M, `construction_ef`, `max_level`), a `compression`
oneof (`ProductQuantization` / `ScalarQuantization` / `RabitQuantization` with a `FAST` or
`MATRIX` rotation / `FlatCompression`), and a free-form `runtime_hints` string map. Hint
keys use reverse-DNS namespacing (e.g. `lance.ivf.max_iters`) and unrecognized keys must be
silently ignored by all runtimes.

**Too little data gives an untrained index, not an error.** A whole-table build on an empty
table, with `train=False`, or with fewer than `2^num_bits` rows for a PQ codebook (256 at the
default 8 bits) succeeds and commits a **definition-only** segment: `num_indexed_rows` is 0, queries
scan, and a later `optimize_indices` trains it once enough rows exist. So a successful
`create_index` does not prove rows are indexed; check `index_stats`. From v16 the same applies to a
column whose vectors are all null (#11899), which on `v15.0.0` fails with "KMeans cannot train 1
centroids with 0 vectors". The floor is counted in vectors, not rows. `num_partitions` above the row
count is lowered to it. Only fragment-scoped builds (`fragment_ids=`) still raise "Not enough rows to
train PQ" (`rust/lance-index/src/vector/pq/builder.rs:361`).

**Batched vector queries** (PR #6828). `Scanner::nearest` accepts a batch of query vectors on
a fixed-size-list column - there is no separate `nearest_batch` API. Batched results carry a
synthetic 0-based `query_index` discriminator column (`QUERY_INDEX_COL`) so each result row is
attributable to its source query (`rust/lance/src/io/exec/knn.rs`).

**Training defaults** (unchanged through v17): IVF `sample_rate` 256 per partition and `max_iters`
50; PQ 16 sub-vectors, 8 bits, `max_iters` 50, 1 redo, `sample_rate` 256; SQ 8 bits, `sample_rate`
256 (settable apart from IVF with `sq_sample_rate`, v17, #13191). `target_partition_size` by type:
4096 for IVF_FLAT and IVF_RQ, 8192 for IVF_PQ and IVF_SQ, `1 << 20` for every `IVF_HNSW_*`. On object
storage `LANCE_IVF_TRAINING_SAMPLE_BLOCK_ROWS=N` (`v15.0.0`, #11270) samples runs of N rows instead
of single rows, cutting requests.

**Streaming IVF k-means training** (PR #6913). For bounded-memory IVF training on large
datasets, the IVF builder exposes `streaming_sample_rate`, `streaming_coreset_rate`, and
`streaming_refine_passes` (exposed through Python). When set, training loads at most
`num_partitions * streaming_sample_rate` vectors and keeps the total sampled set bounded
(`rust/lance-index/src/vector/ivf/builder.rs:47-54`).

**ACORN-1 prefiltered HNSW traversal (v10, PR #7927).** A prefilter-aware graph traversal for
HNSW, **opt-in only**: it is gated on `ApproxMode::Fast` (Python `approx_mode="fast"`), with no
env var. "`Normal` (the default) and `Accurate` keep the existing traversal, so default behavior
is unchanged." Do not reach for it reflexively - upstream documents a real regression on
low-selectivity uniform-random masks: "uniform random masks at 2% selectivity drop recall (0.775
vs 0.975 on GIST1M), and at 50% random the waypoint bookkeeping makes it slower than the current
traversal (15.3 vs 4.1 ms)." It pays off on *clustered* prefilters, not random ones. Its
constants are not tunable: 16 mask-sampled seeds (`ACORN_SEED_COUNT`,
`rust/lance-index/src/vector/graph.rs:618`) and a `4 * ef` waypoint budget. Narrow API break: the
all-public `HnswQueryParams` gained a required `use_acorn: bool` field
(`rust/lance-index/src/vector/hnsw/builder.rs:1831`), so struct-literal construction no longer
compiles.

Two runtime escapes make `approx_mode="fast"` weaker than "ACORN is on": the mask passes all rows,
or a scan of the passing rows is cheaper. Through `v15.0.0` that second test is "under 10% of rows
survive"; from v16 (#11612) it is `passing <= ef + (levels - 1) * m` or `passing^2 <= ef * rows`, and
the 10% rule binds only the default traversal (`rust/lance-index/src/vector/hnsw/builder.rs:353-369`).
So a benchmark that sees no change from `fast` may simply never have entered the ACORN path.

**Vector index append across heterogeneous models (v10, PR #8047).** Appending to a vector index
whose segments were trained with different IVF/quantizer models previously failed. Append now
writes **one** new segment over the unindexed fragments, using the manifest-suffix segment's
model. Explicit `OptimizeOptions::retrain` remains the only operation that rebuilds from source
and unifies models.

**v9 vector changes.** `as_vector_index` was removed from the public `Index` trait (#7392); downcast
via `as_any()`. A **hamming clustering** utility (#7379, `rust/lance-linalg` + `rust/lance`) groups
near-duplicate 64-bit binary hashes: `pairwise_hamming_distance[_parallel]`, `UnionFind`, and
`hamming_clustering_for_ivf_partition` / `_for_sample` / `_for_range` / `_from_hashes`, returning a
`RecordBatchReader` of clusters. It is separate from the `Hamming` distance metric.

**Duplicate-pair enumeration from a vector index (v13, #9493).**
`lance.vector.find_duplicate_pairs(dataset, column, distance_threshold, *, memory_limit=None,
max_concurrency=None)` streams every unordered pair whose index-representation distance
is `<= distance_threshold` as a `RecordBatchReader` of `row_id_a`, `row_id_b`, `distance`
(`python/python/lance/vector.py:826`; per-partition variant `find_duplicate_pairs_in_partition`,
Rust `DuplicatePairsOptions`). It needs exactly one current-format vector index covering all
fragments, and pairs are found only **within** a partition. `memory_limit` defaults to 256 MiB of staged codes
(0 forces spill). Pairs come in tile order, not grouped per anchor, and quantized cosine distances are
`1 - cos` of the renormalized reconstructions (#9551).

**Dot-metric k-means centroids are normalized from `v13.0.0` (#9451).** Unconstrained centroid
means let "large-norm centers ... attract vectors even when their directions were a worse
match". Training changes only: "Existing indexes are not rewritten; observing the training change
requires retraining/rebuilding the index." Upstream measured "a large Wiki improvement and mixed
DPR results", so retraining a dot-metric IVF index is optional and worth benchmarking, not a
correctness repair.

### 11.2 Scalar indexes

`docs/src/format/index/scalar/`. Results are **exact** (BTREE, BITMAP, LABEL_LIST) or
**inexact / AtMost** (BLOOM_FILTER, NGRAM, ZONEMAP, RTREE) - except that ZONEMAP and
BLOOM_FILTER answer **`IS NULL` exactly** when they carry a null bitmap (below). FM_INDEX is exact
unless the pattern contains a space (rechecked) or a NUL (refused).

| Index | For | Structure |
|-------|-----|-----------|
| BTREE | Range queries, sorted access, high-cardinality columns | Two-level: in-memory page lookup + on-disk sorted leaves, default 4096 rows/page |
| BITMAP | Low-cardinality columns, fast set membership | One bitmap (serialized `RowAddrTreeMap`) per distinct value |
| LABEL_LIST | Multi-value / tag columns | Built on a bitmap index; supports `array_has`/`_all`/`_any` |
| NGRAM | Substring matching | Overlapping trigrams (ASCII-folded, lowercased); query `contains`. Since v8 also accelerates regex and infix `LIKE` (PR #7139) |
| ZONEMAP | Scan pruning / predicate pushdown | Per-zone min/max/null stats (default 8192 rows/zone); a *primary skipping structure* |
| BLOOM_FILTER | Probabilistic membership | Zone-based Split Block Bloom Filters (xxHash64; default 8192 items/zone, FPP 0.00057) |
| FM_INDEX | Substring search on raw bytes; only `contains` uses it (`LIKE`, `starts_with` and regex scan) | Compressed BWT index over raw byte arrays; built on the Segmented Index architecture (see 11.5). New in v8 |
| RTREE | 2D spatial pruning | See 11.4 |
| MINHASH_LSH | Near-duplicate text (estimated Jaccard) | MinHash signatures + LSH band buckets; **experimental**, new in v13 (see below) |
| LISTELEMENT | `any_element` filters on a `list<struct>` | A BTree over encoded key tuples, one entry per element; **experimental**, new in v15.0.0 (see below) |

**Python: pass scalar parameters through `IndexConfig`, not keywords.** With a string type
(`"BTREE"`, `"ZONEMAP"`, `"BLOOMFILTER"`, ...) keyword parameters are dropped without an error
(`params: None`, `python/src/dataset.rs:3232-3264`): `create_scalar_index(c, "ZONEMAP",
rows_per_zone=10)` builds 8192-row zones. Only `INVERTED`/`FTS` keywords and FM's `num_segments` are
read. `IndexConfig("zonemap", {"rows_per_zone": 10})` works; names are `zone_size` (BTree),
`rows_per_zone` / `use_seeds` / `store_null_bitmap` (ZoneMap), `number_of_items` / `probability`
(BloomFilter). A misspelled name is ignored for these three.

**`IndexMetadata.index_version` written per type**, without / with stable row IDs (built with the
15.0.0, 16.0.0rc3 and 17.0.0b4 wheels):

| Type | v15.0.0 | v16, v17 | Stores row addresses from |
|------|---------|----------|---------------------------|
| BTree, Bitmap | 0 / 1 | 0 / 1 | v1 |
| NGram, RTree | 0 / 1 | 0 / 1 | v1 (#9858, `v15.0.0`) |
| JSON over a BTree | 0 / 1 | 0 / 1 | v1, set only when the target stores addresses (#9856, `v15.0.0`) |
| LabelList | 1 / 2 | 1 / 2 | v2 |
| FTS (default formats) | 2 or 3 / 2 or 3 | 2 or 3 / **4** | v4 (#11018, v16) |
| MinHash LSH | 1 / 1 | 1 / 1 | v1 (#9858, `v15.0.0`) |
| ZoneMap | 1 / 1 | 1 / 1 | v0 |
| BloomFilter, ListElement | 0 / 0 | 0 / 0 | v0 |
| FM-Index | 10 / 10 | 10 / 10 | v0 |

(`rust/lance-table/src/format/index.rs:256-275`.) A build that meets a newer version logs "which is
not supported (<=N), ignoring it" and scans. All scalar types are therefore in the address domain in
code; the mirrored `fts.md:23` sentence that version 4 "is not yet implemented" is out of date.

**Do not let a v15.0.0 writer compact a table whose FTS index v16+ built.** On a stable-row-ID table that
index is v4. v15.0.0 supports the fence that guards address-domain indexes (writer bit 18), but still
classes every FTS version as following stable row IDs (`"invertedindexdetails") => true`, `v15.0.0`
`rust/lance-table/src/format/index.rs:266`), so its compaction keeps the coverage and leaves the old
addresses. Reproduced with the wheels: index built by 16.0.0rc3 or 17.0.0b4, `compact_files()` by
15.0.0, then both newer builds returned **0 of 400** matching rows with no error; `optimize_indices()`
did not repair it, recreating the index did. #12486 (v16) catches the variant where a v15 *update*
moved rows, not this one. 14.0.3 is safe: bit 18 makes it refuse to write. As readers, both old
builds scan for a `MatchQuery` with a column, but a plain-string query fails with "Cannot perform full text search unless an INVERTED index has been created".

**The JSON index is a wrapper with no files of its own** (spec page new in the v14 betas,
`references/docs/format/index/scalar/json.md`). It decodes the value at one path out of each
JSONB document into a single Arrow array and hands it to an ordinary *target* scalar index:
"Its files are exactly the files of its target index" (`json.md:59-60`). A reader decodes
`JsonIndexDetails` (`path`, `target_details` as an `Any`, `protos/index.proto:295-330`), selects
the target implementation from the `type_url` of `target_details`, then reads the target as a
standalone index at **`target_index_version`** (field 4, #9721, `v15.0.0-beta.6`): before it,
`load_index` passed the target plugin's current max version rather than the version the target
was persisted at - wrong for any target whose format version has moved (BTree v1 and Bitmap v1,
11.5). "If `target_index_version`
is absent on a JSON index then we assume that index was built before this field existed.
Readers should use version 1 for a label list index and version 0 for all other indexes"
(`json.md:37-39`). #9303 (`v14.0.0-beta.8`) added `JsonTargetDataType target_data_type = 3`
(`BOOLEAN`/`INT64`/`FLOAT64`/`UTF8`) so a rebuild "reproduces the original type instead of
re-inferring it from whatever rows the rebuild happens to see"; `UNSPECIFIED` marks an index
built before the field existed. Anything that rewrites the details without retraining "must
preserve a recorded type exactly", including values it does not recognize. Two creation-time
rejections narrow what can be built: an inverted (FTS) target is refused with `NotSupported`
(#8813, `v13.0.0`), and since `v14.0.0-beta.2` (#9727) a path whose values are arrays or
objects fails with `InvalidInput` (`JSON_TARGET_DATA_TYPE_LARGE_BINARY = 5` is deprecated: "No
query can be served by an index of this type").

**Which UDFs reach a JSON index depends on the version.** v12 (#9101) cut the routing to
`json_get_int`, `json_get_float`, `json_get_bool` and `json_get_string`, because `json_extract`
returns serialized text and the index "searched for a quoted key and matched nothing, where the
unindexed scan matched"; through `v15.0.0` a `json_extract` predicate silently full-scans.
**`v15.0.0` silently changes nested paths.** The typed accessors take one literal key, not a JSONPath,
but 14.0.3 still routed `json_get_int(d, '$.n.x')` to an index on `$.n.x` and found the row, while the
same filter without the index found none. v15.0.0 refuses that route
(`path_matches_typed_accessor`), so the filter now returns nothing and no predicate can use such an
index until v16. **v16 (#11651) routes `json_extract` equality and `IN` again**, for nested
keys and single array positions, when every literal is the canonical JSON text of a string, integer
or boolean: `json_extract(data, '$.user.name') = '"Alice"'`. Ranges ("serialized text order"),
negation, Float64 and JSON null still scan (`docs/src/guide/json.md`), as do the JSONPath extractors
new in v16, `json_extract_string` / `_int` / `_float` / `_bool` (#11127). In every version the path
literal must equal the indexed `path`: an index on `$.s` does not serve key `s`. Since `v15.0.0` an
accessor whose type differs from the recorded target type scans instead of dropping rows (#11132,
#11175). Once routed, exactness and supported query types are the target index's.

One more routing prerequisite, easy to miss and now doubly load-bearing: a DataFusion JSON
predicate only reaches the index if the UDF the planner parsed is the **same `ScalarUDF` object**
Lance registered. Register Lance's functions on the same `SessionContext` that owns the table
provider; otherwise the name matches, the object does not, and the predicate is evaluated
post-scan with no error. Since v9, **BTREE and ZONEMAP accept `large_string`
(`LargeUtf8`) columns** (PR #7525), not just `Utf8`. A ZoneMap index also gives a column's
global **min/max without a scan**: `dataset.statistics().column_value_range(column)` in Rust,
`ds.stats.column_value_range(column)` in Python since v16 (#10063). It returns `None` unless the
segments cover every live fragment, and for a column with NaNs.

Since v9, both **ZONEMAP and BLOOM_FILTER carry a `null_bitmap`** (a serialized
`RowAddrTreeMap` of null rows) that upgrades **`IS NULL` from inexact to Exact** - "since
finding NULLs is a common query pattern, the index also maintains a bitmap of null rows which
allows it to return exact results for IS NULL queries" (`docs/src/format/index/scalar/bloom_filter.md`,
`.../zonemap.md`). Other predicates on these indexes stay inexact/`AtMost`.

**For SBBF internals, read the spec page directly.** `references/docs/format/index/scalar/bloom_filter.md`
carries the block structure ("The SBBF divides the bit array into blocks of 256 bits, where each
block consists of 8 contiguous 32-bit words"), the 8 salt constants, and the binary-search sizing
algorithm behind the FPP figure. None of that is restated here - go to the mirror when you need to
reimplement or validate a filter rather than just use one.

**In v11 that capability became wire-explicit and grew a second half** (PR #8088). The zone-map
details proto gained `optional bool has_null_bitmap = 3` (`protos/index_old.proto:103`),
documented as: "Absent or false means legacy format: null positions are not tracked and IS NULL
searches fall back to approximate zone-level statistics. Present true means IS NULL is exact
**and IS NOT NULL can be answered without a full scan**" (`:97-102`; field 2 is `use_seeds`). The flag is set from
`builder.null_rows.is_some()`, so an index built before v11 keeps the legacy behaviour until
rebuilt - check the flag before assuming exactness.

**ZoneMap index version 1** (format #9986, runtime #10217, `v15.0.0-beta.4`). V0 "uses `max =
+NaN` to mark any zone containing NaNs, including negative NaNs. This hides the ordinary maximum
and does not tell the reader which NaN signs are present". V1 adds a non-null
`negative_nan_count` column, keeps `min`/`max` as NaN-free bounds in Arrow Rust ordering
(infinities included; null bounds mean unknown, not empty), and is what new segments are written
with (`ZoneMapIndexVersion::CURRENT = V1`, `rust/lance-index/src/scalar/zonemap.rs:110-141`); a
build that does not know the version errors instead of guessing. Old segments are read
conservatively and are not upgraded in place: "Do not relabel V0 files as V1: recovering missing
statistics can require scanning the column values" (`docs/src/format/index/scalar/zonemap.md:76-77`),
so rebuild to get tighter float pruning. **The null bitmap is now optional** (#10165,
`v15.0.0-beta.6`): ZoneMap creation can reuse the data files' zone write seeds (section 7, bit 16)
instead of scanning, and can omit the row-level bitmap for cheap coarse-grained zone maps - and
then "Null queries are exact only when an exact null bitmap is present" (`zonemap.md:107`); without
it `IS NULL` uses null counts and rechecks (`AtMost`). The exact-`IS NULL` claim at the top of
11.2 therefore holds only for segments with `has_null_bitmap = true`.

**Zone write seeds: v1 is opt-in, so a default ZoneMap no longer locks out v14** (#11433,
`v15.0.0-beta.33`, in the `v15.0.0` final). `use_seeds` still defaults to true for string, binary,
decimal, nested and other types wider than 8 bytes (`zonemap.rs:2483`), but writers emit v0 seeds and
normal commits leave bit 16 alone; checked by creating a string ZoneMap and appending with 15.0.0.
Earlier v15 betas set the sticky bit from any commit on such a table, and it stays set. To opt in,
write `lance.zone_write_seeds.version = "1"` through `update_config` once every client is v15+: that
commit sets the bit in both flag words, and going back to `"0"` stops v1 seeds but not the bit. v16
can also seed columns with no index yet (#11373): `lance.zone_write_seeds.enabled`, `.rows_per_zone`
(8192), `.store_null_bitmap` (true); none of them sets the bit, and v15.0.0 stores them unused. A
later index on a type of 8 bytes or less reuses them only with explicit `use_seeds=true`.

**Zone maps now cover every data type, including nested ones** (PR #8017): "We are using zonemap
as our 'statistics' and it is also important for recording nullability bitmaps. As a result, we
need it to support all types. For nested types we don't track the min/max but we still track the
nullability bitmap and the null count." For List, FixedSizeList, Struct, and Map columns, min and
max are stored as typed null values (`rust/lance-index/src/scalar/zonemap.rs`) - so a zone map on
a nested column buys null statistics and nothing range-related.

**Scalar-index pushdown is volume-independent.** The planner emits a `ScalarIndexQuery` whenever
an index exists for the column - `apply_scalar_indices` is driven purely by whether
`index_info.get_index(col)` answers (`rust/lance-index/src/scalar/expression.rs:3214`), with no
row-count, cardinality, or selectivity heuristic anywhere in the module. The plan for a 4-row
table and a 2000-row table is identical. Only two non-volume gates exist: `use_scalar_index` is
suppressed for a non-prefiltered vector search (`(self.prefilter || self.nearest.is_none())`,
`rust/lance/src/dataset/scanner/plan.rs:1310`; also for a scan that includes deleted rows), and
scalar indexes are skipped entirely when any fragment lacks `physical_rows` metadata
(`has_missing_row_counts`, `plan.rs:968,1013`) - that is metadata *presence*, not
magnitude. Practical consequence: "indexes only pay off at scale" is false here; a scalar index
on a small table is used, for better or worse.

**FM-Index** (new in v8, `docs/src/format/index/scalar/fmindex.md`,
`protos/index.proto:390` `FMIndexDetails` - **renamed from `FMIndexIndexDetails` in `v8.0.0-rc.2`**,
PR #7397, which makes FM indexes built by earlier v8 pre-releases unreadable; the rename also
dropped the `get_plugin_name_from_details_name` `fmindex`->`fm` special-case). The
Ferragina-Manzini index is "a compressed
substring index based on the Burrows-Wheeler Transform (BWT)" that "enables efficient
**arbitrary substring search**, **prefix match**, and **suffix/regular-expression search**
directly on raw bytes" (`fmindex.md:3`) - unlike the NGRAM index (fixed trigrams) or FTS
(distinct words). It indexes columns of strings or binary as raw byte arrays, so it is
**normalization-independent by design**: any case-folding / Unicode / stemming normalization
is the caller's job and must be applied identically to the column at build time and to the
query (`fmindex.md`). Two bytes are reserved as BWT sentinels (`\x00` terminator, `\xFF`
row separator) and any incoming `\x00`/`\xFF` are sanitized to space (`\x20`) at build time.
Because a BWT suffix array cannot be merged by concatenation, FM-Index is partitioned via
the Segmented Index architecture: a `num_segments` parameter (set at index creation) splits
fragments into disjoint subsets, each a self-contained FM-Index; appends build a new segment
over the unindexed fragments, and `merge_segments` re-reads the covered fragments' raw text
to rebuild a unified segment (`fmindex.md:53`). Queries (`contains(column, '...')`) are
exact unless the pattern contains a space. Since v16 compaction remaps it in place (#12099).

**Sizing and residency, field-measured - `num_segments` does not bound query memory.** An
FM-Index is roughly **1:1 on disk with the raw column** it covers (measured: a 2,793.8 MiB text
column produced a 2,617 MiB index, 0.937x), so it roughly doubles the footprint of the data it
indexes rather than compressing it, and peak build RSS exceeded the column size (~3.1 GB).
**Through v16 a query is heavier than the build suggests:** wavelet-tree blocks are heap-resident,
not mmap'd, prewarm loads every partition (`load_all`, `v16.0.0-rc.3`
`rust/lance-index/src/scalar/fmindex.rs:666,1130`), and one `contains` can pull the whole index
resident, or download it cold from object storage; `num_segments` lowers build RSS per segment, not
query RSS. #13123 (`v17.0.0-beta.3`) fixes this without a format change: blocks load on demand into
the index cache, and transient reads share a process-wide 256 MiB budget
(`FM_WORKING_SET_BUDGET_BYTES`, `fmindex.rs:91`). Before v17, index a narrow materialized column
rather than a wide blob.

**Choosing between NGRAM, FM-Index, and FTS for substring work.** These three are not
interchangeable, and two column-level constraints decide the choice before performance does:

- **NGRAM requires a real text column.** "A ngram index can only be created on a Utf8 or
  LargeUtf8 field" (`rust/lance-index/src/scalar/ngram.rs:2275`) - a `LargeBinary` column
  (a JSONB/`lance.json` column, for instance) is rejected outright. FM-Index *will* build on
  binary, but DataFusion's `contains` refuses to coerce `LargeBinary` to `Utf8`, so the query
  cannot reach it; a `CAST(... AS VARCHAR)` makes the plan legal but defeats index pushdown and
  falls back to a full scan. If you need substring search on a column, store it as text.
- **Both answer `contains` case-sensitively.** NGRAM builds its trigrams lowercased and
  ASCII-folded ("Currently we ALWAYS use trigrams with ascii folding and lower casing", `ngram.rs:146`),
  but that only widens the candidate set: its answer is `AtMost` and the engine rechecks the original
  predicate, so `contains(c, 'cafe')` does not match `Cafe` through either index (run on 14.0.3 to
  17.0.0b4). For case-insensitive search, index a normalized column. A needle under three characters
  yields no trigram; FM-Index serves it.
- **FTS answers a different question.** It matches whole tokens, so it is the wrong tool for
  identifier or mid-token lookup: a needle that appears inside larger tokens matches nothing
  under FTS while NGRAM/FM find it, and a needle that is also a common token can match orders of
  magnitude more rows than the exact substring occurrences.

**MinHash LSH - near-duplicate text search, experimental** (spec #9076, impl
#9114, both `v13.0.0`; `IndexType::MinHashLsh = 12`, `rust/lance-index-core/src/lib.rs:101`; row addresses since `v15.0.0`). It
answers "which rows are copies of this one" by **estimated Jaccard similarity** of token-shingle
sets - not term relevance (FTS) and not meaning (vectors). Each row gets a `num_hashes`-value
16-bit signature split into `num_bands` band keys; rows sharing a band key become candidates and
are ranked by signature agreement, so rows below the threshold `(1 / num_bands) ^ (num_bands /
num_hashes)` "are usually not found" (defaults 128 / 16, threshold ~0.71, 456 bytes per row;
`shingle_size` 3; stemming and stop words off by default). Per segment it writes
`signatures.lance` and `bands.lance`; unindexed fragments are signed on the fly at query time
unless `fast_search` is set. The warning is load-bearing: "Its details message and its files may
change incompatibly without a separate vote; after such a change the index must be rebuilt"
(`references/docs/format/index/scalar/minhash_lsh.md:5-7`). Creating it sets no feature flag, so
an older reader just ignores the index. Tokenizers that load deployment dictionaries (`jieba/*`,
`lindera/*`) are rejected; use `ngram` or `icu` for CJK. Python, as in upstream's test:

```python
from lance.indices import IndexConfig
from lance.query import MinHashQuery

ds.create_scalar_index(
    "text",
    IndexConfig(
        index_type="minhashlsh",
        parameters={"num_hashes": 128, "num_bands": 16, "shingle_size": 3},
    ),
)
# _distance = 1 - estimated Jaccard similarity, ascending
dups = ds.to_table(nearest=MinHashQuery("text of the row to match", "text"), limit=10)
```

**ListElement - filters on elements of a `list<struct>`, experimental** (spec #10949, impl #10950,
both `v15.0.0`; `references/docs/format/index/scalar/list_element.md`). It answers
`any_element(col, 'predicate')`, where every condition must hold on the *same* element. One entry per
element holds the chosen keys as an `arrow_row` byte string in a `Binary` BTree. The predicate must
fix the first key with `=`, `IN` or `IS NULL`, else the filter scans; further keys in order and one
range narrow the search, and other conditions are rechecked. Python takes only the `IndexConfig` form:

```python
ds.create_scalar_index(
    "detections",
    IndexConfig(index_type="listelement", parameters={"keys": ["label", "confidence"]}),
)
ds.to_table(filter="any_element(detections, 'label = ''car'' AND confidence > 0.9')")
```

**An index built by v15.0.0 is unusable from v16 on, and the reverse**: v16 (#11062) added the key
fields to `IndexMetadata.fields`, so each side skips the other's index and scans.
Rebuild after upgrading.

**v10 scalar-index changes.** BTREE + ZONEMAP `large_string` support (v9) is joined by
**LABEL_LIST accepting `LargeList`** (PR #7884) - previously a `LargeList` LABEL_LIST filter
silently fell back to a full scan because `ScalarValue::LargeList` was not accepted. Two
planner fixes: same-column range predicates with *differing* index fragment coverage were
merged unconditionally, claiming coverage they did not have - `index_type` is now part of the
merge key (PR #6782); and an index built from a stale handle and committed after a concurrent
`Operation::Update` no longer retains coverage over fragments whose indexed column changed -
"The fix applies to all index types" (PR #8011). A new optimizer rule drops an exact
`IS NOT NULL` when another exact same-index query is already null-intolerant (disabled under
`NOT`). Two new per-query metrics, `index_cache_hits` / `index_cache_misses`, surface in
EXPLAIN ANALYZE, `ExecutionSummaryCounts`, Python `ScanStatistics`, and Java `ScanStats`
(PR #7862) - with a caveat: "IVF v2 streaming scans and legacy v1 IVF partitions run
`load_partition` with `write_cache=false`. Those loads always execute the loader and never write
the result back, so they are reported as a miss on every call."

**Scalar-index fast search** (PR #6784). `fast_search` now routes through scalar/BTREE-indexed
fragments and skips unindexed ones, so a filtered query can return from the index without a
flat scan of recently appended (still-unindexed) fragments. If no index serves the filter, it scans. Not supported on the legacy file
version (`LanceFileVersion::Legacy`). This mirrors the long-standing vector `fast_search`
behavior - both return only what the index covers, trading completeness for latency until
`optimize_indices` folds the new fragments in.

**LABEL_LIST on stable-row-id datasets: rebuild indexes optimized before `v13.0.0`** (#9352).
`LabelListIndex::update` discarded `old_data_filter`, so after an `update` or `merge_insert`
changed a list value, `optimize_indices()` kept the old membership and `array_has_any` matched the
row on its *previous* label (upstream's repro: an ACL label revoked from one of 50 rows, count back
to 50 after `optimize`). Only stable-row-id datasets were affected. The fix "does not
automatically repair an index that already contains them"; recreate with
`create_scalar_index(col, "LABEL_LIST", replace=True)`.

**More scalar fixes that leave a damaged index damaged: recreate it.**

- **BloomFilter** (#11054, `v15.0.0`): `optimize_indices` ignored its old-data filter and kept null rows
  of rewritten fragments; "recreating the index repairs it".
- **ZoneMap** (#10945 in v16, then #13344 in `v17.0.0-beta.4`): refreshing after a partial column
  rewrite plus deferred compaction kept stale null positions, so `IS NULL` returned non-null rows (55
  instead of 6 in the regression). "Already-affected ZoneMap indexes still need to be rebuilt."
- **JSON index over text documents** (#11991, v16): some `lance.json` columns written through Lance
  15.0.0 hold JSON text, not JSONB, and older builds extracted wrong keys from it.

Fixed on the query side, so upgrading is enough: #11045 (`v15.0.0`: each segment of a multi-segment
scalar index now answers only for its own fragments), #12344 (v16: BTree null logic) and #11325 (v16:
a ZoneMap on a `Null`-typed column answered `IS NULL` with no rows).

**Scalar index plugins: `load_index` gained `index_version`** (#9518, labeled breaking - the PR
that re-rooted the line to 14, first in `v14.0.0-beta.1`). `ScalarIndexPlugin::load_index` and
`load_index_with_remapping` now take `index_version: u32` after `index_details`
(`rust/lance-index/src/scalar/registry.rs:403-475`): "this segment's own persisted format version
(its `IndexMetadata::index_version`), not [`Self::version`]", so a plugin whose on-disk format
changed can read an older segment correctly. Any out-of-tree implementation must add the
parameter; most can ignore its value.

**External plugins can now be registered with datasets** (#10111, `v15.0.0-beta.1`). Before it,
dataset operations used a fixed registry of builtin plugins; now
`lance::index::register_scalar_index_plugin::<MyIndexDetails, MyIndexPlugin>()?` - once per
process, before any default registry is built - lets statically linked Rust plugins use the
normal creation, segment-commit, reopen and cache paths. Duplicates, builtin collisions and late
registration error. It is "an unstable Rust interface tied to the application's Lance version",
and on stable-row-ID tables an unknown plugin's coverage of rewritten fragments is dropped after
compaction or row-rewrite updates, so "Those rows are scanned until the index is rebuilt" (11.5).

**Other scalar-index API changes since v15:**

- **`ScalarIndex::lookup(keys, metrics)`** (#9875, `v15.0.0-beta.2`) streams `(key_index, row)`
  batches for exact-match keys - the first step of an indexed `merge_insert` that joins sources
  against the index without reading target data. Nulls never match; rows are not filtered by
  deletions.
- **Ignore named scalar indexes per scan** (#9034, `v15.0.0-beta.8`): Rust
  `with_ignored_scalar_indices`, Python `ignored_scalar_indices`, Java `ignoredScalarIndices`. For
  external planners that already used the index on a driver and hand workers an explicit row or
  fragment selection; the filter is still evaluated.
- **FM-Index from Python** (#10196, `v15.0.0-beta.2`): `create_scalar_index(col, "FM")`
  (`python/python/lance/dataset.py:4561`).
- **`ORDER BY` + `LIMIT` from a BTree** (v16: #11124, #12214, #12315, #12316): the plan shows
  `OrderedIndexScan` instead of `SortExec: TopK`, also with filters and an unindexed tail
  (`rust/lance/src/dataset/scanner/ordered.rs`). v15.0.0 sorts.
- **Coverage is visible and enforceable**: v16 plans print `indexed_rows=<covered>/<total>` on
  `ScalarIndexQuery` (#12312); v17 betas warn at one million uncovered rows (#13188) and add
  `scalar_index_policy="require_full"`, which fails planning ("scalar indices cover 4 of 5 fragments in
  the scan") instead of scanning (#13054).
- **Uncommitted builds reject a caller's `index_uuid`** for Bitmap (#10999) and FTS (#11483) from v16,
  as BTree already did. Bitmap `shard_id` builds fail and unpublished shards must be rebuilt;
  committed indexes stay readable.
- **Composite BTree keys are not usable yet.** The spec (#10358, `v15.0.0`) defines `key_layout`,
  `index_version` 2 and writer bit 22 (`FLAG_BTREE_KEY_LAYOUT`). v16 has the codec as library code
  (#11780) but nothing trains or reads such an index, and v17.0.0-beta.4 still masks the bit
  (`rust/lance-table/src/feature_flags.rs:993`).

### 11.3 Full-text search

The FTS (inverted) index maps terms to documents with **BM25** scoring
(`docs/src/format/index/scalar/fts.md`). It is **Lance-native** - there is no Tantivy
dependency; the tokenizer stack lives in the `lance-tokenizer` crate (one tokenizer, the
ngram tokenizer, is noted as adapted from Tantivy, but the FTS engine is Lance's own).

Storage: `tokens.lance` (dictionary), `docs.lance` (doc metadata), `invert.lance`
(compressed posting lists, optional positions), `metadata.lance`. An FTS index may be
**partitioned** - every partition is searched at query time and results combined.

**On-disk posting format.** The default is **v2** for text with `block_size=128`, and v3 for the code
analyzer or `block_size=256` (`docs/src/guide/migration.md:122-139`; v9, #7512). Order of precedence:
the `format_version` parameter (`1`, `2`, `3` or `"v1"`..`"v3"`), then `LANCE_FTS_FORMAT_VERSION`,
then the default. Pass `format_version=1` for readers older than v2. A code index cannot use v1 or v2:
"when `LANCE_FTS_FORMAT_VERSION` is set to `1` or `2`, creating a code index fails unless
`format_version=3` is passed explicitly". There is no `format_version=4`: index version 4 is the
row-address layout of `docs.lance` (table in 11.2) and pairs with any posting format. Append, optimize
and MemWAL flush "preserve its format version"; before #11284 (v16) merge, update and remap could
record V2 in the manifest for a V1 or V3 segment.

**Configurable posting `block_size` (v9, breaking, PR #7466).** FTS index creation takes a
`block_size` param - documents per compressed posting block, "must be 128 or 256" (default
128; missing values in older indexes read as 128; unsupported values like 512 are rejected by
`validate_format_version_block_size`, `rust/lance-index/src/scalar/inverted/index/format.rs:315`).
"`256` is experimental and may introduce breaking changes." Both `block_size=256` and the new
**code analyzer** require FTS on-disk **format v3** (the capability gate moved to v3, PR #7866):
"The code analyzer and `block_size=256` require format v3, so readers must support v3 before an
index using either option is created" (`docs/src/guide/migration.md`). As of v11 there is a
**third** v3 trigger, independent of the other two: "`document_granularity=\"list_element\"`
requires v3 reader capability, independently of the posting format" (now its own "11.0.0" entry,
`docs/src/guide/migration.md:117-120`).

**Document granularity (v11, PR #7788).** FTS gained an explicit document-boundary axis. The
index details proto carries `DocumentGranularity document_granularity = 14` with values
`ROW = 0` / `LIST_ELEMENT = 1` - "The logical FTS document boundary. The protobuf default
preserves the legacy row-document behavior when this field is absent"
(`protos/index_old.proto:161-164`) - so existing indexes keep row-granularity semantics with no
migration. `LIST_ELEMENT` treats each element of a list column as its own document, which
changes what BM25 scores and what a phrase can span. A companion output column
`_doc_index` (`DOC_INDEX_COL`, storage prefix `_doc_index_`,
`rust/lance-index/src/scalar/inverted/index/format.rs:66-67`) identifies which element matched.
Exposed as `create_scalar_index(..., document_granularity=...)` plus `MatchQuery` / `PhraseQuery`
parameters in Python (`python/python/lance/query.py:244,330`), and
`InvertedIndexParams.Builder.documentGranularity(..)` with `FullTextQuery` overloads in Java.
Rust callers note: `load_segments` gained a third `document_granularity` parameter.

The same PR added **`posting_format_version = 15`**, deliberately separate from `index_version`:
"The posting-list payload format. This is separate from index_version, which identifies the
overall inverted-index layout" (`protos/index_old.proto:165-168`). Do not conflate the two when
reasoning about reader compatibility - the posting format tops out at V3, `index_version` at 4.

**Nested-field FTS (PR #7686).** FTS can now index leaf fields inside nested columns
(e.g. `data.text`), not just top-level string columns.

**v10 FTS changes** (readers must keep tolerating the retired `skip_merge` parameter written by
Lance 3.0.1):

- **Optional `total_tokens` metadata key** (PR #7863): "Partitioned `docs.lance` files may
  include the optional schema metadata key `total_tokens`. Its decimal `UInt64` value is the sum
  of `_num_tokens` in that file" (`docs/src/format/index/scalar/fts.md:40-41`); when absent,
  readers compute the sum. Back-compatible on-disk addition, no format bump.
- **`LANCE_FTS_SEARCH_CHUNK`** (PR #7950) - partitions searched per CPU-pool task, default
  **16** (`inverted/index/format.rs:31`); `=1` restores one task per partition.
- **Row-id resolution moved after the global top-k merge** (PR #7897) - at most `limit` lookups
  per query instead of per-partition resolution: 4.1 -> 107.7 qps (26x), 3.9 s -> 148 ms on a
  100M-doc benchmark. The cost is that each partition's ROW_ID column is now its own weighed
  index-cache entry (~8 bytes/doc per partition; ~800 MB for a 100M-doc index), and it now
  counts against `index_cache_size_bytes` - budget for it.
- **Deterministic tie ordering** - compound FTS ties are now ordered `_score DESC, _rowid ASC`
  (PR #8073), which also fixed nested `MultiMatchQuery` taking its fetch limit from the ambient
  scanner limit instead of the recursive FTS params (omitting the true top-k under
  MUST/SHOULD/BoostQuery). Which equal-scoring rows survived a `limit` still varied from run to run
  until #11995 (v16), so paging through ties could skip or repeat rows; since #12184 (v16) ties sort by
  row address, not row ID.

Tokenizer pipeline (`InvertedIndexParams`): a base tokenizer (`simple`, `whitespace`, `raw`,
`ngram`, `icu`, `icu/split`, `code` (the v9 code analyzer / `CodeLexTokenizer` +
`WordDelimiterFilter`, PR #7681 - splits identifiers like `getUserName`/`snake_case`),
`jieba/*` for Chinese, `lindera/*` for Japanese) followed by
token filters (`RemoveLong`, `LowerCase`, `Stemmer`, `StopWords`, `AsciiFolding`) - stop
words can now be **mixed-language** (PR #7324). The `icu` tokenizer
(PR #6956) does ICU4X dictionary-based Unicode word segmentation with **bundled segmenter
data** - unlike jieba/lindera it needs no external language model; the v9 **`icu/split`**
variant (PR #7474) applies ICU segmentation with simple-style delimiter splitting
(`rust/lance-index/src/scalar/inverted/tokenizer.rs:1331`, `docs/src/guide/tokenizer.md:1`). The
default base tokenizer remains **`simple`** (`tokenizer.rs:686-688`); a PR making ICU the default
(#6968) was reverted (#7006) because "ICU showed behavior differences that are too large for
the default path." Config keys:
`base_tokenizer`, `language`, `with_position` (store positions for phrase queries),
`lower_case`, `stem`, `remove_stop_words`, `ascii_folding`, ngram `min_ngram_length`/`max_ngram_length`/
`prefix_only`.

**The 18 stemming / stop-word languages**, in full: Arabic, Danish, Dutch, English, Finnish,
French, German, Greek, Hungarian, Italian, Norwegian, Portuguese, Romanian, Russian, Spanish,
Swedish, Tamil, Turkish (`docs/src/format/index/scalar/fts.md:275-277`). Anything outside that set
needs a base tokenizer that segments it (`icu`, `jieba/*`, `lindera/*`) rather than a stemmer.

**Rebuild FTS indexes that remove stop words when moving to v14.** Seven PRs rewrote the built-in
stop-word lists, all in `v14.0.0` (#10046 at `v14.0.0-beta.19`, the rest at `v14.0.0-rc.1`):
#10045 for the 14 Latin-script languages ("The ICU stop-word union removes English content such
as war, van, son and want because those strings are grammatical words in other languages"), and
#10046 (Chinese, Japanese), #10048 (Korean, whose list had put every ASCII and fullwidth single
digit into the ICU union, so isolated numbers were discarded in any language),
#10049 (Arabic), #10050 (Greek), #10051 (Russian), #10052 (Tamil). The lists are not versioned on
disk: "Built-in word-list versions are not persisted, so query tokenization for older indices
can disagree with their stored terms" (#10046). Any index built before `v14.0.0` with
`remove_stop_words` (or an ICU analyzer for these languages) can miss matches until rebuilt:
"Existing FTS indices must be rebuilt to align stored terms with the updated tokenizer. No
relevance or performance improvement was measured" (#10045).

**v16 and v17 change the tokenizers again: full rebuild, after all readers are upgraded.**
`optimize_indices()` keeps the old postings, and queries use the new terms at once, so older rows are
missed until `create_scalar_index(col, "INVERTED", name=..., replace=True, <original options>)`
(`docs/src/guide/migration.md`, "Unreleased"). Preview with `lance.tokenize`.

| Index | Change | First in |
|-------|--------|----------|
| `icu`, `icu/split` with stop words | `era`, `mine`, `dig`, `ad`, `os`, `io` and other content words are kept (#11518) | v16 |
| `code` + `split_identifiers=True` | `__init__` also yields `init` (#12317); `userIDs` and `parseURLs` keep plural acronyms (#12575) | v16 |
| `simple` or `code`, text with combining marks (Hindi, Tamil, NFD Latin) | marks stay in the word: `nai\u0308ve` was `nai`, `ve` (#12775) | v17 beta |
| `code` + `index_operators=True` | `>>`, `>=`, `<-` split at the bracket; `..=`, `?.`, `...` recognized (#12792) | v17 beta |
| `code` + `split_identifiers=True`, non-ASCII identifiers | uncased letters and Unicode digits split (#12857) | v17 beta |

**User dictionaries and custom language models.** The jieba and lindera tokenizers both accept
**user dictionaries** to override segmentation of domain terms, and the guide has a dedicated
"Create your own language model" procedure (`docs/src/guide/tokenizer.md:169,207,219`) for building
a model Lance can load from disk. This is the escape hatch when the bundled Chinese/Japanese
models split your vocabulary wrongly - reach for it before abandoning FTS for ngram.

**Two document types, two tokenization rules.** "Lance supports 2 kinds of documents: text and
json. Different document types have different tokenization rules, and parse tokens in different
format" (`docs/src/format/index/scalar/fts.md:281-282`). FTS over JSON documents breaks them
into `path,type,value` triplet tokens rather than plain terms, so a JSON-typed FTS index and a
text FTS index over the same bytes are not query-compatible. A query on a JSON column is a triplet
too: `MatchQuery("title,str,fox", "doc")`; plain text fails with "Invalid triple format". v16 adds
`MatchQuery("fox", "doc", json_path="title")` for a literal string match (#12298). The spec's
distributed-training section (`fts.md:381`, `skip_merge`, shared staging) describes a path that
#11483 (v16) removed.

Query types (all inexact): `contains_tokens`, `match` (AND/OR), `phrase` (requires
`with_position`), `boolean` (must/should/must_not), `multi_match`, `boost`, and since `v13.0.0`
`combined_fields`.

**BM25F cross-field search: `combined_fields` (v13, #7905, labeled breaking).** `multi_match`
is Elasticsearch `best_fields`: each column is scored against its own statistics and the best
column wins. `CombinedFieldsQuery` "treats the target columns as one virtual field and combines
their statistics into a single BM25F score", so a term rare in one column and common in another
scores consistently, and with `operator=AND` the terms may be spread across columns
(`references/docs/quickstart/full-text-search.md:246-311`). For Rust callers, `FtsQuery`
gained a `CombinedFields` variant (`rust/lance-index/src/scalar/inverted/query.rs:302`) and is not
`#[non_exhaustive]`, so exhaustive matches stop compiling. Constraints: every target column must
share one tokenizer and index configuration (mixing raises an error naming the columns), at
least one target column needs an FTS index, each `boosts` weight must be at least 1, and a column
indexed only with `document_granularity="list_element"` is rejected (row granularity only, no
`_doc_index`). The first cut errored on fragments a target column had not indexed; #9444 (also
`v13.0.0`) replaced that with a flat scan that shares corpus statistics with the indexed side.

```python
from lance.query import CombinedFieldsQuery, FullTextOperator

tbl = ds.to_table(
    full_text_query=CombinedFieldsQuery(
        "john smith",
        ["first_name", "last_name"],
        boosts=[1.0, 1.0],
        operator=FullTextOperator.AND,
    )
)
```

**Query-side changes since v15:**

- **`fuzziness=None` means automatic from v16** (#12384); it was exact on v15.0.0. Omitting it, or `0`,
  is exact in both. Java's `Optional.empty()` changed the same way. Fuzzy queries also analyzed with
  the wrong tokenizer, so `getUserName` with `fuzziness=1` found nothing on an identifier-splitting
  code index (#12390, v16; "needs no index rebuild").
- **Covering columns** (#11661, #11662, v16): `create_scalar_index("body", "FTS",
  covering_columns=["id", "category"])` stores top-level scalar columns in `docs.lance`, and a query
  that projects only those skips the take (`FtsCoveringExec`). It sets manifest bits 7 and 13 for
  readers and writers, so v14.0.3 and older "cannot open that snapshot, even for an ordinary table
  scan"; v15.0.0 opens it. Row granularity only.
- **Named index** (#11745, v16): `full_text_query={"query": q, "index_name": "body_idx"}` picks between
  FTS indexes on one column. Without it the first compatible index in metadata order wins.
- **Search-as-you-type** (#12853, `v17.0.0-beta.3`): `MatchQuery("lazy wal", "body",
  last_as_prefix=True)` expands the last term within `max_expansions`.
- **Memory** (#12263, v16, breaking): under a finite DataFusion memory pool a search can now return a
  retryable `ResourcesExhausted`.
- **Rust plans** (#12184, v16, breaking): FTS exec nodes emit `_rowaddr`, not `_rowid`.

**Compound scoring core (v11, PRs #8092-#8094, #8131, #8299).** Compound FTS queries moved onto
a posting-backed scoring core: an internal `ComposableScorer` protocol, a cross-partition
`TopKCollector`, incremental `WandCursor` support, and `CompoundQueryExec` integration
(`rust/lance-index/src/scalar/inverted/compound.rs`, new in v11). Semantics to know:

- **Boolean composition** - `SHOULD` clauses sum scores; `MUST` clauses intersect membership
  while preserving the existing first-`MUST` scoring contract; `MUST NOT` filters confirmed
  matches. Concretely, at the query level: "Every query combined with `AND` becomes a scoring
  `MUST` clause: all clauses must match, and every matching clause contributes to the final
  `_score`" (`docs/src/quickstart/full-text-search.md:169-170`) - so adding an `AND` term changes
  ranking, not just filtering.
- **Phrase leaves** use a two-phase `matches()` hook for positional confirmation, so
  **phrase-containing compound queries require an index built `with_position`**.
- **Boost** composes as a nested node inside same-column Boolean/Phrase scorer trees, with
  signed score bounds; match and boost multipliers "are rejected unless finite and non-negative".
- **`CompoundQueryExec` is now public** (`rust/lance/src/io/exec/fts/compound.rs:132-224`) with an
  injectable base scorer and `new_with_segments` / `new_with_segment_uuids` constructors, for
  distributed engines driving FTS themselves.

**When the posting-backed scorer bails out.** The planner keeps the materializing plan when
granularity is **`ListElement`**, the query contains `combined_fields`, a target column has a row-level
overlay, or the query spans **several columns without a `limit`** or with a posting format below v2
(`rust/lance/src/dataset/scanner/fts.rs:190,1474`). Cross-column trees with a limit are supported. An
**unindexed fragment** also forces the slower plan, except for a small tail in a single-column,
unfiltered, limited query without phrases, fuzzy terms or deletions; there "ranking is approximate until
the appended rows are incorporated into a persistent index". Benchmark compound FTS only after the
backlog is folded in.

#### Inspecting tokenization (v11)

`lance.tokenize(...)` previews the tokens a full-text query will produce **without creating a
dataset or index** (#8415): "Use `lance.tokenize` to inspect the tokens that a full-text query
will produce without creating a dataset or index" (`docs/src/guide/tokenizer.md:17-18`). It
returns `lance.FtsToken(text, position)`. On the query side, `analyze_plan` appends
`tokenized_query=` to FTS leaves (#8414); `explain_plan` is deliberately unchanged.

**`max_token_length` is the one tri-state option.** Every other analyzer option treats `None` as
"use the analyzer default"; this one does not: omitting it "keeps the default length limit of 40
UTF-8 bytes, while `max_token_length=None` disables the limit". The limit is **exclusive and in
bytes** (#10320, documentation only - "Runtime tokenization and index behavior are unchanged"):
"Tokens whose encoded length is at least the limit are removed. With the default of 40, `"x" *
39` is retained, but `"x" * 40` is removed. Multibyte characters reach the limit sooner"
(`tokenizer.md:55-58`): 20 two-byte characters are 40 bytes and are removed too. Set 41 to keep a
40-byte token; the boundary applies to the text and code analyzers alike.

**`InvertedIndexParams` is a closed set.** There is no hook for a custom token filter or for a
stemmer outside the 18 languages above. camelCase and snake_case splitting is built in
(`analyzer="code", split_identifiers=True`), and `custom_stop_words` replaces the stop list. For
anything else, pre-tokenize into your own column or use ngrams (`with_position` is refused with the
`ngram` tokenizer since `v15.0.0`, #10575).

**The `Fixed32` empty-segment merge failure is fixed since v11.** On v10 and older, a fold whose
batch had no tokens made `merge_segments` fail on `format_version=1` indexes, because an empty segment
fell back to the wrong tail codec. It now uses the segment's declared format
(`rust/lance-index/src/scalar/inverted/index/inverted_index.rs:244-253`).

**The `fts()` table function declares `_score` since `v15.0.0`** (#11108): the dataset's columns, then
`_score`, then `_rowid` / `_rowaddr` when requested (`rust/lance/src/dataset/udtf.rs:28-32`), so
`COUNT(*)` and naming `_score` work. On v14 and older they are rejected, because the
schema omits `_score`. A dataset with its own `_score` column is now refused. A `WHERE` filters after
the search; `v17.0.0-beta.3` adds a real prefilter through the options JSON, `{"filter": "visible"}`
(#13183), which older builds ignore.

### 11.4 Geo / RTree

New in v2. The **RTREE** index is a static immutable 2D spatial index on bounding boxes
(`docs/src/format/index/scalar/rtree.md`): a multi-level packed hierarchy, items sorted by
**Hilbert curve** value, leaf pages of `(bbox, rowid)`. Files: `page_data.lance` (all pages)
and `nulls.lance`. Accelerated queries return a candidate set (AtMost), with exact geometry
verification done by the engine: `Intersects`, `Contains`, `Within`, `Touches`, `Crosses`,
`Overlaps`, `Covers`, `CoveredBy`. Default page size 4096 (`rust/lance-geo/src/rtree.rs:65`). It
stores row addresses from version 1 (`v15.0.0`, #9858), and since v16 compaction remaps it in place
(#11086); on v15.0.0 the compacted fragments read as unindexed until `optimize_indices`.

Geospatial UDFs - measurement (`Area`, `Distance`, `Length`), relationships (`Contains`,
`Intersects`, `Within`, ...), and validation (`IsValid`) - come from `geodatafusion` and
`geoarrow`, gated behind the `geo` feature. Since #10251 (`v15.0.0-beta.2`) `lance-datafusion`
registers them itself and the `st_*` relate-predicate wrappers live in
`rust/lance-datafusion/src/udf/geo.rs`; `lance_geo::register_functions` is gone
(`lance_datafusion::udf::register_functions` registers everything). **#10579 (`v15.0.0`, breaking)
moved the index itself**: `lance_index::scalar::rtree` is now `lance_geo::rtree`, and `GeoQuery`,
`RelationQuery` and `GeoQueryParser` are in `lance_geo::query`. The `geo` features of `lance-index` and
`lance-geo` are gone (`lance` keeps its own, on by default), and
`IndexPluginRegistry::with_default_plugins()` no longer includes the R-tree. Nothing changed on disk.

### 11.5 Index updates and reindexing

There is no monolithic delta-index format - new data is folded in at the **segment** level. A
new index segment covers new fragments; engines query indexed and unindexed subplans and
merge. In-place updates to an indexed column remove the affected fragment IDs from the
covering segment's `fragment_bitmap`, flagging them for reindexing. **The rule keys off every
column the index depends on, not just the keyed one** (widened in v11, restated for #9159): the
engine "must remove the affected fragment IDs from the `fragment_bitmap` field of any index
segment whose `fields` or `covering_fields` include that column"
(`docs/src/format/index/index.md:122-126`), because "a carried column can be updated
while the keyed column is untouched" (`:450-451`). The same union governs overlay exclusion:
"only overlays covering a column in the union of the index's `fields` and `covering_fields`
matter" (`:459-460`).

After compaction, three strategies handle changed row addresses: do nothing (segment stops
covering those fragments), rewrite segments with remapped addresses, or use a **fragment reuse
index** (remap in memory at read time). **Stable row IDs no longer avoid that work.** The v15
guide says it outright: "Secondary indexes currently reference physical row addresses. Stable
row IDs preserve logical identity for applications, but they do not make index maintenance
unnecessary. Compaction still needs to remap or rebuild affected indexes"
(`docs/src/guide/row_ids.md:193`). That
sentence is ahead of the code for vectors: a vector segment on a stable-row-id table still
stores row ids by default and follows compaction without a remap. See "Row-address domain" below.

**Segment-level metadata added in v15 and v16:**

- **`local_fragment_aliases`** (field 14, #10780): a sparse map from fragment ids stored in the index
  files to committed fragment ids, so a commit retry can keep prepared index files. Bit 20
  (`FLAG_LOCAL_FRAGMENT_ALIASES`) guards it in both words while any map is nonempty; `v15.0.0` refuses
  such a table, v16 reads and maintains it for scalar indexes with batch remapping (#11280). Vector
  segments and segments storing stable row ids must not carry one.
- **`index_feature_flags`** (field 15, #11695, v16): per-segment capabilities checked in addition to
  `index_version`; a client that does not know a bit must not query, rewrite or extend the segment.
  "**No bits are defined yet.**" Its manifest bit 24 (`FLAG_INDEX_FEATURE_FLAGS`) is reserved and
  masked out, so every release through v17.0.0-beta.4 refuses a table that sets it.
- **`minor_version`** (field 16, #11907, #11908, v16): a staleness signal for maintenance that readers
  ignore. Opt in per table with `start_tracking_index_minor_versions()` or the config
  `lance.index.track_minor_versions = "true"`; that sets writer bit 25, which `v15.0.0` writers
  refuse and which is never cleared, even when the key is removed. `optimize_indices(
  max_rows_to_upgrade=n)` then rebuilds segments that `index_stats` reports as `behind`. Every
  built-in type is still at minor version 0, so today opting in only locks out older writers.

**Row-address domain: scalar and vector indexes are migrating from stable row ids to physical
row addresses** (`fragment_id << 32 | offset`), one index version at a time. Until now a
row-id-domain index on a stable-row-id table stored the logical `_rowid` and could not coexist
with a live FRI ("an FRI applied to raw row ids would silently corrupt them", #9481). The new
versions apply **only to segments built on a stable-row-id table** - "without stable row ids a
row id and a row address are the same value, so the pre-migration version is kept and old builds
see no forward-compatibility impact" (#9814). Each segment's `IndexMetadata::index_version`
records its domain, both versions stay readable, and segments of different domains are never
merged.

| Index | Address-domain version | Default on stable-row-id tables from |
|-------|------------------------|--------------------------------------|
| BTree | v1 (`BTREE_ROW_ADDR_DOMAIN_VERSION`, `rust/lance-index/src/scalar/btree.rs:151`) | `v14.0.0` (#9481, labeled breaking and `format-change`) |
| Bitmap | v1 (`bitmap.rs:178`) | `v15.0.0` (#9814) |
| LabelList | v2 (`label_list.rs:87`; v1 is the list-null-metadata floor) | `v15.0.0` (#9814) |
| JSON | v1 (`json.rs:87`) | `v15.0.0` (#9856) |
| NGram, RTree, MinHash LSH | v1 (`ngram.rs:85`, `rust/lance-geo/src/rtree.rs:78`, `minhash_lsh/mod.rs:115`) | `v15.0.0` (#9858) |
| FTS (inverted) | v4 (`inverted/index/format.rs:25`; v1-v3 are posting formats) | v16 (#11018) |
| Vector (IVF_*) | v4 (`_rowaddr` in the auxiliary file, `rust/lance-index-core/src/lib.rs:24`) | **not default**: v17 test-only opt-in (#11646) |

ZoneMap, BloomFilter and FM-Index always stored addresses.

**The vector address domain** was specified as v3 (#10299), but IVF_HNSW_RQ shipped as version 3, so
#11693 moved it to 4 and PCA to 5. v17 writes v4 only when the dataset has stable row ids and the
config `lance.vector_index.row_addr_domain = "true"`, which upstream calls "Experimental, test-only"
and will remove without deprecation; builds from precomputed partitions, shuffle buffers or
artifacts stay in the row-id domain. **Do not set it on a table that a v15 writer can touch.** v14, v15
and v16 readers skip a v4 segment and scan, correctly, and v14 refuses to write. But a v15 *writer*
passes every flag check and carries the coverage along without remapping: after a 15.0.0
`compact_files`, every KNN query tried on 17.0.0b4 returned zero rows, and after a 15.0.0 `update` of
an unrelated column the updated rows vanished from results (both reproduced). Rebuild the index if
that happened. 16.0.0rc3 is safe in both cases: it leaves the covered fragments uncompacted (#11866)
and marks updated rows unindexed (#13464, new in rc.3).

Consumer impact of the scalar moves:

- **External builders must change.** A BTree built outside this crate (Spark, custom
  pipelines) must now write `_rowaddr` values, not row ids, on stable-row-id tables: "This change
  will be disruptive for those users as they will need to change the column name and ensure they
  are reading row addrs and not row ids" (#9481).
- **Older builds skip, then can corrupt.** A pre-v14 reader skips a v1 BTree segment and scans
  the data, which is only slower. A pre-v15 *writer* is worse: "Older writers skip version 1
  B-tree segments but still extend their fragment coverage as if the stored identifiers were
  stable row IDs. An update to another column can then suppress fallback scans for moved rows and
  silently lose matches" (#10352, `critical-fix`, `v15.0.0-beta.7`). #10352 adds the writer-only
  manifest flag **`FLAG_ROW_ADDR_INDICES` (`1 << 18`)** for stable-row-id tables carrying
  address-domain BTree/Bitmap/LabelList segments, set and cleared automatically from the index
  list (section 7). It is **not on the v14 line** (absent through `v14.0.3`), so a v13 writer
  can still damage a table indexed by `v14.0.x`. The stopgap there is Rust
  `Dataset::migrate_to_non_reusable_field_ids()`: writer-only bit 15 makes v12 and v13 refuse every
  commit while they can still read. It is one-way, so take it on the first real write, never when merely
  opening a table. Lance 11 and older check writer flags only on append, so upgrade those first. And it "applies to newly written manifests; it
  does not modify historical snapshots or repair index coverage already corrupted by an older
  writer. Such an index must be rebuilt."
- **Plugin results.** `ScalarIndex::lookup` (#9875) names its row column `_rowaddr` or `_rowid`
  after the segment's result domain.

**A BTree on `_rowid` as a persisted reverse lookup** (#10150, `v15.0.0-beta.2`, spec only - "Runtime
implementation is separate"). "An ordinary BTree may index the logical `_rowid` column of a
table" when stable row IDs are on, `IndexMetadata.fields` is the single reserved field id `-3`,
`_rowid` is a non-nullable `UInt64`, and the index is address-domain v1+
(`docs/src/format/index/scalar/btree.md:54-66`). Keys are stable IDs, payloads physical
addresses; coverage may be partial, so "An index miss alone cannot distinguish an absent row from
an uncovered row" (`docs/src/format/table/row_id_lineage.md:296`). The same PR
states that opening a table does not require building the full in-memory row-ID map.

**Address-domain indexes under compaction on a stable-row-id dataset** (v11 fix). Stable row IDs
keep *row ids* stable across a rewrite, but not row *addresses* - so an index whose payload is
address-domain cannot simply follow its data. The Rewrite commit path branches on
`index.results_are_row_addrs()` - true for ZoneMap, BloomFilter and FM-Index details, and since
the migration above for segments at or above the version in the table
(`rust/lance-table/src/format/index.rs:256-275`): a row-id-domain index gets
`recalculate_fragment_bitmap` and follows its data to the new fragments, while an address-domain
index the commit did not remap gets `drop_rewritten_fragments`, because "its stored addresses may
point into fragments the rewrite dropped. Claiming coverage of the new fragments would make it
answer queries with addresses that no longer resolve, so drop the rewritten fragments from its
coverage instead and let the scanner fall back to a full scan for them"
(`rust/lance-table/src/transaction/manifest_build.rs:1507-1520`). The same drop now applies to a
registered external plugin "whose identifier domain is unknown" (#10111). Since
`v14.0.0-beta.1` (#9514) the drop is skipped when there is an FRI: readers derive the new coverage
from it. **FRI on a stable-row-id table works in release builds only from v17** (#12749);
through v16 `defer_index_remap=True` there fails with "not supported by this build of Lance". Even on
v17 every index must store row addresses and apply the FRI, so a table with a default vector index or
a JSON index is refused, and creating a vector index beside an FRI is refused too. The first such compaction sets bit 9 and "Lance releases
older than 17 cannot open that version or any later one" (`docs/src/guide/performance.md:571`). The
difference among the address-domain types is remap support: a type that can remap is rewritten in
place; "a type that cannot (e.g. ZoneMap or BloomFilter) instead loses coverage of the rewritten
fragments until it is rebuilt" (`index.rs:466-468`).

**ZoneMap and BloomFilter cannot remap at all, nor FM-Index before v16.** Each returns
`can_remap() -> false` and its `remap()` refuses: ZoneMap
(`rust/lance-index/src/scalar/zonemap.rs:1363,1374`), BloomFilter (`bloomfilter.rs:695,705`,
"BloomFilter does not support remap"). FM-Index gained eager remapping in v16 (#12099,
`fmindex.rs:4089`); on `v15.0.0` a plain compaction leaves its rewritten fragments unindexed. Two consequences
worth planning around: before v11 the bitmap was advanced unconditionally - and FM-Index was only
declared address-domain in v12 (#8855) - so a compacted address-domain index claimed fragments it
had no entries for. **That damage is not repaired by upgrading, and such an index must be
recreated**. After v11 the compacted fragments read as *unindexed* instead, so an incremental
`optimize_indices(append)` picks them up on the next maintenance pass rather than no-oping.

The caller-facing API for folding new data in is `optimize_indices(&OptimizeOptions)`
(`rust/lance/src/index/api.rs:650`). `OptimizeOptions` (`rust/lance-index/src/optimize.rs:14`,
`#[non_exhaustive]`) has three main constructors: `append()` adds a new delta segment over the new fragments;
`merge(N)` folds the delta updates plus the latest N segments into one; `retrain()` rebuilds
the whole index from current data (vector indexes only; it leaves scalar and FTS indexes alone). This is incremental maintenance -
distinct from dropping and recreating an index from scratch.

**Neither `append()` nor a default optimize collapses vector segments.** `append()` sets
`num_indices_to_merge: Some(0)` for every index type. The *default* `OptimizeOptions` differs by
family: scalar and FTS indexes fold the trailing segment (`unwrap_or(1)`,
`rust/lance/src/index/append.rs:962-964`), but for vector indexes "lance
will create a new delta index if no partition is split, otherwise it will merge all delta indices"
(`rust/lance-index/src/optimize.rs:28`). Three append-then-optimize rounds left one
BTree segment and four IVF_FLAT segments on both 15.0.0 and 17.0.0b4 (16.0.0rc3 also grew the
IVF_FLAT index to four). Pass
`num_indices_to_merge=N` (or consolidate, 11.1) to bound vector segments. **No automatic count- or
size-based collapse threshold exists**, so that is the caller's job; see `performance.md` Part B.

**Partitions split (above 4x target) and join (below 25%) automatically only when the merge count is
unset.** With an explicit count, pass `enable_partition_rebalancing=True` (Python and Java from v16,
#11461), which v16 also allows with `num_indices_to_merge=0` (#11702): it still appends a delta unless
a partition crosses a threshold, so an index built on a small table keeps up as it grows.

**A fragment reuse index keeps coverage visible.** With `defer_index_remap = true` the stored
per-index bitmaps keep the *old* fragment ids, but `load_indices` projects them through the FRI before
anything reads them, so `unindexed_fragments(<idx>)` and `index_stats` report the compacted fragments
as indexed (0 unindexed after a deferred compaction for BTree, IVF_FLAT and IVF_HNSW_SQ on both
15.0.0 and 17.0.0b4). The projected bitmaps "must never be persisted back to a manifest". A fragment
that mixes covered and uncovered sources stays unindexed. IVF_HNSW indexes survive deferred
compaction with deletions from `v15.0.0` (#11141); before it the partition failed to load.

**Two `v13.0.0` remap fixes that leave already-written indexes wrong - rebuild if the trigger
applies.** Both fixes change how a remap is computed, not existing index files.

- **#9421 - merge after a deferred-remap compaction emptied the index.** Building segments,
  compacting with `defer_index_remap: true`, then `merge_existing_index_segments` "produces an
  empty index. This affected five of eight scalar families": in the issue's repro (#9270) BTree,
  ZoneMap, BloomFilter, FM-index and LabelList returned 0 of 4 rows, while Bitmap, NGram and
  Inverted were fine (RTree and vector untested). Silent - queries read the merged index directly.
  After the fix, coverage shrinks where no mapping applies rather than over-claiming, so the
  uncovered rows cost a flat scan instead of vanishing.
- **#9203 - a fully deleted rewrite group starting at fragment 0.** `MissingAddrs` used address
  `0` as its exhaustion sentinel, but `0` is fragment 0 row 0, so Direct remapping dropped that
  row's deletion mapping and the index kept "an index entry pointing at fragment 0 row 0 after
  that fragment is removed" (#9200).

**v15 index-correctness fixes** (all `critical-fix` except #9755; none backported to v14.0.x).
Rebuild only where noted - the rest are query-time and heal on upgrade:

- **#9785 (BTree and other scalar) and #9872 (FTS), `v15.0.0-beta.2` - multi-segment indexes on
  stable-row-id tables returned stale rows.** After an update moves a row (same row id, new
  fragment) and `optimize_indices(append)` gives the new fragment its own segment, query masking
  used the union of all segments' coverage, so the old segment's posting passed: `WHERE id = 0`
  "through the index returns 1 row, a full scan returns 0", and FTS could "return the row for text
  it no longer contains, and can return it twice". Each segment is now restricted to its own
  coverage. **FTS: rebuild any index whose segments were merged before the fix** -
  merging "carries the stale posting into the merged segment, where it can no longer be filtered
  out".
- **#9755 (`v15.0.0-beta.2`) - accelerator-trained cosine IVF_PQ had very low recall** ("0.387 vs
  1.000 on 500k x 2048-d embeddings with CUDA"): the torch path trained the PQ codebook with
  cosine k-means on unnormalized residuals. The codebook is persisted, so **rebuild cosine IVF_PQ
  indexes built with `accelerator=`**; L2 and dot are unaffected.
- **#10408 (`v15.0.0-beta.8`) - FTS OR queries (WAND) could omit documents scoring above the
  returned top-k boundary.** Query-time.
- **#10559 (`v15.0.0-beta.9`) - FM-Index after a deferred-remap compaction** "remapped FM-index
  coverage while the loaded index still returned addresses in retired fragments, silently losing
  matches". The remapper is now applied to each partition's addresses. Query-time.
- **#9638 (`v15.0.0-beta.6`) - shared-scan batch IVF search returned stale vectors** after an
  in-place vector update plus `optimize_indices(append)`; single-query search was already correct.
  Query-time.

**Vector-segment and coverage checks added in `v15.0.0`** (all `critical-fix`):

- **#10761 and #11213 - mixed segments under one name.** A commit whose segments differ in column,
  metric or index type is refused ("vector index segment 1 has metric Dot, expected L2"), and a
  search over an index already mixed fails instead of ranking part of the rows by the wrong
  distance. Such an index must be replaced.
- **#10823 - merged segments hid stale entries.** Merged coverage recorded one build version; every
  contributing version is now checked, and unknown provenance goes to the scan path.
- **#11263 - optimize panicked** on legacy IVF segments and uint8 IVF_HNSW_FLAT. Legacy IVF_HNSW_PQ
  now returns `NotSupported` until retrained, and a legacy index on a stable-row-id table appends
  instead of merging.

**Index remap memory.** Eager compaction builds its old-to-new address map in `compact` form by
default from v16 (#9961; `lance.compaction.index_remap_mode`, still `direct` on `v15.0.0`). `direct`
materializes one entry per rewritten row: upstream measured 4.8 GB against 51 MB at 100M rows.

**The FRI has an operational cost model the spec page states and this file does not restate.**
`references/docs/format/index/system/frag_reuse.md` covers index *load* cost - every reader pays
remap work proportional to the accumulated history - and the cleanup duty. An FRI left untrimmed
is a slow, silent tax on open, so read that page before running compaction continuously.

**The cleanup rule changed at v13 and is stricter than the old one.** Rebuilding every
index past a reuse version is no longer sufficient on its own: "Cleanup must retain intermediate
transitions still needed to translate old addresses", and "External mapping files can be deleted only
when no retained dataset version references them." Use `cleanup_frag_reuse_index` (Python from v16,
#11910) rather than a hand-written trim.

**The FRI became a versioned format at v13** (#9136), with a second use case. `InlineContent`
field 1 is now `legacy_versions` and tagged `transitions` arrived at field 2 under
`index_version >= 1`, as a oneof of `OrderedCompaction` or `StablePartition`. The new one covers
**reclustering**: "A stable partition assigns source rows to destination fragments while
preserving their relative source order within each destination. This lets FRI reuse existing
indices after reclustering." Its payload is an immutable row-map Lance file with `uint16` labels
and an `LSPC`-magic counts matrix. Two
constraints to plan around: on a stable-row-id table "an index that stores stable row IDs must not
coexist with an FRI entry", whatever the FRI version (tagged histories are otherwise allowed
there, unlike at v13), and the advertising manifest bit (1024, `FLAG_FRAGMENT_REUSE_INDEX`) is supported from `v13.0.0` (#9420
moved `FLAG_UNKNOWN` off it) - section 7. Upstream also
walked back the conflict claim: "FRI does not remove conflicts between overlapping rewrites."

---

## 12. Distributed write and indexing

Lance exposes APIs for distributed work but provides **no scheduler** - the caller drives the
workflow (Ray and Spark integrations exist for the common cases). How a table is handed to a
remote executor is `TableIdentifier` (`protos/table_identifier.proto`) - two modes, see
`ops.md` section 16.

**Substrait.** `lance-datafusion` parses Substrait filter and aggregate expressions
(`parse_substrait` / `parse_substrait_aggregate`, `rust/lance-datafusion/src/substrait.rs:1328,1422`),
exposed through the Python bindings and the filtered-read exec node. This is the path for
handing Lance a language-agnostic serialized predicate rather than a SQL string - useful when
the planner producing the filter is not itself Rust or Python.

**Two-phase distributed write** (`docs/src/guide/distributed_write.md`):

1. **Parallel writes** - each worker generates `LanceFragment`s in parallel via
   `write_fragments(data, data_uri, schema=)`, returning `FragmentMetadata`.
2. **Commit** - gather all `FragmentMetadata` on one worker, serialize via
   `FragmentMetadata.to_json`/`from_json`, and commit in a single `LanceOperation`
   (`Overwrite`, `Append`, `Merge`, or `Update`) via `lance.LanceDataset.commit(uri, op,
   read_version=)`.

**Distributed indexing** (`docs/src/guide/distributed_indexing.md`). v8 unifies **all** index
builds onto one segment-based lifecycle: workers each build an index **segment** for a
fragment subset via `create_index_builder(...).fragments(...).execute_uncommitted()` (Rust;
`create_index_uncommitted(..., fragment_ids=)` in Python), writing under
`_indices/<segment_uuid>/`. The caller then commits segments as-is via
`commit_existing_index_segments(...)` or groups and merges them via
`merge_existing_index_segments(...)`. Within one commit, segments must have **disjoint
fragment coverage**. Uncommitted staging directories are cleaned by `cleanup_old_versions`.
The standalone `IndexSegmentBuilder` API (and its `build_all()` / `target_segment_bytes`
size-based grouping) was **removed in v8** from Rust, Python, and Java (PR #6997). **v16 reuses the
name for something else** (#12676, Rust only): `IndexSegmentBuilder::new(&dataset, columns, type,
params).fragments(ids).execute()` builds one uncommitted segment from `&Dataset`, without `&mut` or
index-name checks (`rust/lance/src/index/create.rs:278`). Distributed BTree and bitmap builds were folded into this
same framework (PR #7013, #6869) - the old Python Bitmap shard path
(`create_scalar_index(..., fragment_ids=)` + `merge_index_metadata(..., "BITMAP")`) is gone, and
`merge_index_metadata` itself is deprecated and errors for every type from v16 (#12588).

**Segment grouping is a separate decision from worker build, and it is yours to make.** Workers
only build segments; the caller decides which are committed as-is and which are merged first, and
that sets commit granularity and later merge cost (`distributed_indexing.md`, "Segment Grouping").

**v10 extends the segment lifecycle to the rest of the scalar family.** BLOOMFILTER (PR #7925),
RTREE (PR #7932), NGRAM (PR #7244), and LABEL_LIST (PR #7884) all gained segment-native
build/merge/commit, giving Python this cumulative segment-native set:
`BTREE, BITMAP, INVERTED, FTS, NGRAM, RTREE, ZONEMAP, BLOOMFILTER, LABEL_LIST`, later joined by
`MINHASHLSH` and `FM` (`python/python/lance/dataset.py:5946-5948`). Consequences:

- **`IndexSegment::new` grew** - 4 params in v9, 6 in v10 (`fields`, `dataset_version`), 7 now
  (`covering_fields`), and `into_parts` returns a 7-tuple; new accessors
  `fields() -> &[i32]` and `dataset_version() -> u64` (`rust/lance/src/index/api.rs:103,331`).
- Merged segments now inherit the **minimum** source `dataset_version` rather than the current
  manifest version (PR #7925) - so a merged segment's coverage claim stays honest.
- **NGRAM has a hard ordering constraint**: "NGRAM segments built before a deferred compaction
  must be merged before commit so their postings can be rebuilt against current row addresses"
  (`python/python/lance/dataset.py:5967-5969`). Creating an NGram index also now raises a *retryable*
  conflict against a concurrent deferred rewrite over overlapping fragments.
- Segment commit now issues its LIST calls concurrently (`buffered(io_parallelism)`,
  `rust/lance/src/index/lifecycle.rs:290`, PR #7657) - measured ~8x faster against remote storage
  (2837 ms -> 350 ms at 128 segments / 20 ms RTT).

`merge_existing_index_segments(...)` merges vector segments and "BTREE, BITMAP, INVERTED, NGRAM,
RTREE, ZONEMAP, BLOOMFILTER, LABEL_LIST, MINHASHLSH, and FM segments" (the `create_index_uncommitted`
docstring; every family tried merged on both 15.0.0 and 17.0.0b4 except RTREE and MINHASHLSH, not
tried). The guide's shorter list (`distributed_indexing.md:130-134`) is stale. **Vector model scope**: workers may share one trained IVF/PQ model
*or* use **independent segment models** - "each worker trains the IVF/PQ model for its own
`fragment_ids`. The resulting segments can be committed together as one logical index without
sharing centroids or codebooks" (PR #7148). **Merging needs a shared model**: the same centroids, for
IVF_PQ the same codebook, and for IVF_RQ/IVF_HNSW_RQ the same rotation, passed as
`rabitq_model=lance.lance.indices.build_rq_model(dimension, num_bits=)` to every worker (Java
`RQBuildParams.Builder.setModel`). Each RQ build otherwise draws its own random rotation and the merge
fails naming `fast_rotation_signs`. Merging is worth it: "10 unmerged segments took 2.2-2.7x as long
to search as one index". From v16, `PartitionArtifactBuilder` (#11830; Python and Java in v17, #13219)
lets an external encoder supply IVF assignments and PQ codes. Distributed builds
cover vector indexes, bitmap, segmented btree, segmented inverted (FTS), zone map, and
**LabelList** (added in v9, PR #7223); the
`filtered_read` proto serializes the `FilteredReadExec` scan operator for plan-then-execute
distributed scans.

**`optimize_indices` is distributable** (#9871, `v14.0.0-beta.21`, so in `v14.0.0`). It runs as
four phases - "plan (driver) -> execute (worker) -> merge (worker) -> commit (driver)" - over
serializable units: `plan_optimize_indices(dataset, options) -> OptimizeIndicesPlan { tasks,
merges }`, `OptimizeIndexTask::execute`, `OptimizeIndexMerge::execute`, and
`commit_optimize_indices` (`rust/lance/src/index/optimize.rs:384,633,1924`). The single-process
`optimize_indices` now runs the same four phases in one process, so "both paths share one
implementation and cannot drift apart". `OptimizeOptions` gains `max_rows_per_task` and
`max_rows_per_segment` packing targets. The commit is anchored at the plan's `read_version`:
appends and deletes after the plan are accepted, a concurrent commit to the same index or a
rewrite of indexed fragments is a retryable conflict, and a failed task just leaves its
fragments unindexed for the next optimize. Python got the bindings in #10328
(`v15.0.0-beta.10`): `OptimizeIndices.plan(dataset, {"max_rows_per_task": n})`, then
`task.execute(dataset)` / `merge.execute(dataset, built)` on workers and
`OptimizeIndices.commit(dataset, merged)`, with units pickling through their JSON form.

**Global BM25 statistics for distributed FTS** (#8938, `v15.0.0-beta.8`): a versioned protobuf
contract plus Rust/JNI/Java APIs that collect corpus-wide BM25 statistics across all committed FTS
segments, so an external engine can score shards consistently. "V1 supports one corpus with
Match/Phrase leaves. Executor-side payload consumption remains follow-up work." No Python API.
