# Lance performance - combined reference

Everything performance-shaped for Lance in one place - part of the Lance v17 reference
(`lance-format/lance@v17.0.0-beta.4`; stable pin `v15.0.0`).
**Part A** routes to the official guidance - which lives verbatim in this skill's
`references/docs/` mirror, so it is pointed at rather than re-copied - and then adds the
performance behavior upstream has *not* documented, derived from source and commit history.
**Part B** is field-verified practice from running Lance against remote object storage.

## Contents

- [Part A: Official guidance](#part-a-official-guidance)
  - [Where the official text lives](#where-the-official-text-lives)
  - [OpenTelemetry metrics](#opentelemetry-metrics-not-in-the-performance-guide)
  - [Performance changes not in the guide (v10, source-derived)](#performance-changes-not-in-the-guide-v10-source-derived)
  - [Performance changes not in the guide (v11, source-derived)](#performance-changes-not-in-the-guide-v11-source-derived)
  - [Performance changes not in the guide (v12, source-derived)](#performance-changes-not-in-the-guide-v12-source-derived)
  - [Performance changes not in the guide (v13-v14, source-derived)](#performance-changes-not-in-the-guide-v13-v14-source-derived)
  - [Performance changes not in the guide (v14-v15, source-derived)](#performance-changes-not-in-the-guide-v14-v15-source-derived)
  - [Performance changes not in the guide (v15 final-v17, source-derived)](#performance-changes-not-in-the-guide-v15-final-v17-source-derived)
- [Part B: Field-verified remote-storage practices](#part-b-field-verified-remote-storage-practices)
  - [The governing rule: minimize remote calls first](#the-governing-rule-minimize-remote-calls-first)
  - [Write path](#write-path)
  - [Local-filesystem crash safety and recovery](#local-filesystem-crash-safety-and-recovery)
  - [Index maintenance](#index-maintenance)
  - [Read path and query shaping](#read-path-and-query-shaping)
  - [Version-specific behavior (verify on your exact pin)](#version-specific-behavior-verify-on-your-exact-pin)
  - [Benchmarking traps](#benchmarking-traps)

# Part A: Official guidance

## Where the official text lives

Read these directly - they are byte-verbatim copies of the upstream docs at the tracked tag.

| File in `references/docs/` | Heading | Covers |
|----------------------------|---------|--------|
| `guide/performance.md` | (entire file) | Logging; trace events (File Audit, Dataset Events, Object Store Throttle Events, I/O Events, Execution Events, Memory Events); Threading Model; Memory Requirements (Metadata Cache, Index Cache, Diagnosing Cache Behavior, Scanning Data + Large allocations and transparent huge pages, Tuning remote scans, Cloud Store Throttling); Fragment Sizing; Conflict Handling + Fragment Reuse Index (tables with stable row IDs, v17); Indexes (BTree, Bitmap, Storage Requirements, Performance, Vector Index sizing formulas, AMX) |
| `guide/update_join.md` | (whole file, new in v15) | Fragment-update join strategy `auto` (default) / `hash` / `sort_merge`; `auto` keeps the hash join only while the input stays within `max_hash_rows` 250,000 and `max_hash_bytes` 1 GiB (`:44`); spillable sort-merge pool defaults to 256 MiB per execution partition (`:133`); from v16 the pool size also budgets LHS fragment decoding under `hash`, and a legacy V1/V2.0 unit that cannot fit is refused (`:49-50,162-176`); `MALLOC_ARENA_MAX` and tuning guidance (`:155-204`) |
| `guide/compaction.md` | (whole file, new in v17) | The default planner step by step: candidacy order, hard boundaries, index-coverage splits, column repacks, source budgets, binary-copy eligibility, remap and commit phases. It describes v17; check each knob on your pin |
| `guide/data_types.md` | "String and Binary Types" | Per-value (full-zip, values > 32 KiB) compression: in 2.1/2.2 only `zstd` is honored and an `lz4` request falls back to `zstd` with a warning; 2.3 honors the request; `compression-level` 1 compresses large text/JSON as well as level 3 at about twice the speed (`:33-43`) |
| `quickstart/full-text-search.md` | "Performance Tips" | FTS index maintenance (incremental `optimize`, coverage monitoring), index configuration best practices, query optimization |
| `guide/json.md` | "Performance Considerations" | `json_get_*` vs `json_extract`, JSON scalar index on hot paths, nesting depth, strict type conversion, array access |
| `format/table/transaction.md` | "CreateIndex Compatibility" | Why index creation is safe concurrently with appends/updates/deletes, and why unindexed fragments are fine |
| `format/index/scalar/fts.md`, `format/index/vector/index.md` | (whole files) | Per-index storage, memory, and training costs |
| `quickstart/vector-search.md` | (whole file) | ANN build and query tuning walkthrough |
| `guide/observability.md` | (whole file) | Logging, trace events, object-store metrics |
| `guide/object_store.md` | "General Configuration", "Local filesystem durability" | `block_size` read-coalescing gap (v13.0.0), `timeout`, retry knobs; v15 adds `scheduler_error_mode` (`best_effort` default, `fail_fast` cancels the rest of one logical request, `:90`), `object_store_cache_prune_threshold` (default 64, `:91`) and opt-in `local_fsync` (`:153-218`) - see also `ops.md` section 13 |
| `guide/distributed_indexing.md` | "Worker Shuffle Memory" | `LANCE_SHUFFLE_MAX_PRELOADED_OFFSETS_BYTES`, the per-shuffle IVF offsets budget (v13.0.0) |
| `guide/blob.md` | "Open file-like blob handles lazily" | Sequential blob reads buffer 512 KiB by default; `buffer_size=0` for unbuffered |

Provenance: `docs/src/guide/performance.md` edits by first tag, so you can tell what your pin's copy
lacks. #8387 (`v11.0.0-beta.4`) "Tuning remote scans"; #8540 (`v11.0.0-beta.16`) "AMX
Acceleration"; #8936 (`v12.0.0-beta.12`) the RQ block for the 5-bit default (worked example ~10.8 ->
~47.3 GiB); #9112 (`v12.0.0-beta.16`) `Dataset::frag_reuse_index()`; #9709 (`v14.0.0-beta.2`) the
Logging paragraph; #10153 (`v14.0.0-beta.22`) AIMD max rate 5000 -> 10000; and two v15 sections:

- #10524 (`v15.0.0-beta.9`) "Large allocations and transparent huge pages" (`:316-339`). Decode
  allocates a fresh buffer per batch; on an 11 GB string scan, page faults cost about as much CPU as
  decoding, and `GLIBC_TUNABLES=glibc.malloc.hugetlb=1` cut faults 9x and scan time 2-3.5x. Opt-in:
  one 256 MiB allocation measured 0.09 s -> 1.2 s under synchronous THP compaction on a long-running
  host, so measure on the deployment host first.
- #9781 (`v15.0.0-beta.10`) "Diagnosing Cache Behavior" (`:194-295`).
  `session().cache_diagnostics()` (Python; Java `getCacheDiagnostics()`, Rust
  `Session::cache_diagnostics()`) returns per-tier activity and occupancy, optionally `by_type`;
  `size_bytes()` is only "the session's deep-size estimate".

Fifteen commits changed it between `v15.0.0-beta.10` and `v17.0.0-beta.4`:

- **In `v15.0.0`.** Compute threads are `num_cpus` minus `min(2, num_cpus / 4)`, was a flat minus 2,
  so a 4-CPU host gets 3 and a 3-CPU host 3 (`LANCE_IO_CORE_RESERVATION`, #11425). Each AIMD category
  has its own keys, `lance_aimd_<category>_<setting>` (#11364). `LANCE_IVF_TRAINING_SAMPLE_BLOCK_ROWS`
  reads the IVF sample in runs, about one request per run instead of per row (#11270).
  `session.set_index_cache_capacity(...)` / `set_metadata_cache_capacity(...)` resize a live session
  (#10657). Memory trace events and `peak_reserved_bytes` per execution (#10754, #10866, #11037).
- **In v16.** The default read-ahead budget is no longer 2 GiB: 1/32 of a finite Linux cgroup limit,
  clamped to 32 MiB-2 GiB, else 256 MiB, **per scheduler** (#11611). Expect lower memory and possibly
  slower cold scans; set `io_buffer_size` or `LANCE_DEFAULT_IO_BUFFER_SIZE` to pin it. Native S3
  GET/HEAD ramps by 600 to 20,000 requests/s (300 to 11,000 in `v15.0.0`), S3 Express starts at 5,000
  (#11622, #12300). `lance_aimd_backoff_multiplier` (#11704). Memory events cover writes and
  maintenance too (#11134; #12588 drops a retired operation name).
- **In v17 (docs only).** `LANCE_IO_THREADS` sets request parallelism per store, not OS threads and
  not a process-wide cap (#12995). `defer_index_remap` on stable-row-ID tables: every index must
  store row addresses, and releases older than 17 cannot open the table afterwards (#13373).

The mirror is refreshed to `v17.0.0-beta.4`, so on the `v15.0.0` pin its I/O budget and S3 rate
defaults are wrong for you. The RQ block starts at `:754`.

## OpenTelemetry metrics (not in the performance guide)

Beyond the trace events in `guide/performance.md`, Lance can export metrics through the
`metrics` crate facade (Rust `metrics` feature). The `pylance` wheels are built with the
`metrics` feature enabled: install the OpenTelemetry extra (`pip install "pylance[otel]"`) and
call `instrument_lance_metrics`, which registers Lance's metrics as observable instruments on
your OpenTelemetry `MeterProvider` (`docs/guide/observability.md`, PR #7537). From `v15.0.0` this
includes process and component memory (`lance_memory_*`), which stays empty until
`LANCE_MEMORY_OBSERVE=1` or `lance.otel.set_memory_observation(True)`; RSS, cgroup and stage peaks
need Linux. v16 adds `lance_cleanup_*` phase timings and counters (#12669).

## Performance changes not in the guide (v10, source-derived)

These are upstream performance behaviors verified against the `v10.0.0-beta.7` source and
commit history. They are **not** in `docs/src/guide/performance.md` - upstream has not
documented them there - so treat this subsection as source-derived rather than official text.

**The cache backend changed, and it can silently refuse entries.** quick_cache is now the
default for both the index cache and the metadata cache, hard-wired in `Session::new` with no
env var or Cargo feature to opt out (PR #7953, #8013). quick_cache splits its weight budget
evenly across shards with no borrowing and **silently refuses entries heavier than a shard's
share**. Shards are `min(cpus / 2, capacity / 4 GiB)`, floor 1, so on a small-CPU or
small-capacity configuration a large index partition may never cache at all - with no error and
no log line, only a persistent miss. If a partition looks uncacheable, compute the per-shard
share before tuning anything else. Measured FTS gain at concurrency 128: 180.7 -> 1340.6 qps,
710 -> 96 ms, 47% -> 93% CPU. *Later:* from `v13.0.0` the session's index cache uses a single shard,
and from v16 (#11609) many lookup shards that borrow each other's budget, so an index entry is
refused only when it exceeds about the whole cache. The metadata cache keeps the fixed-share rule.
v16 counts refusals in `oversized_write_rejections` of `cache_diagnostics()` (#12255).

Cache keys also became opaque 16-byte BLAKE3 digests (`CACHE_KEY_FORMAT = "blake3-128-v1"`,
PR #7878) with **no legacy fallback** - every warm or persisted cache cold-misses once after
the upgrade. Budget for one cold window when rolling v10 out; do not read it as a regression.

**FTS query concurrency.** `LANCE_FTS_SEARCH_CHUNK` (default 16, min 1) sets how many
partitions are searched per CPU-pool task; chunking stops query concurrency from flooding the
pool with one small task per partition. Measured 227 -> 428 qps at concurrency 16. `=1` restores
the old per-partition shape. This is one of the few store-adjacent knobs worth knowing exists -
the default is right in the common case.

**FTS row-id resolution moved after the global top-k merge** (PR #7897): at most `limit` lookups
per query instead of per-partition. 4.1 -> 107.7 qps (26x), 3.9 s -> 148 ms on a 100M-doc
benchmark. The tradeoff is memory: each partition's ROW_ID column is now a separate weighed
index-cache entry at ~8 bytes/doc per partition (~800 MB for a 100M-doc index), and it now
counts against `index_cache_size_bytes`. Size the index cache accordingly.

**Segment commit LISTs concurrently** (PR #7657) - measured ~8x faster against remote storage
(2837 ms -> 350 ms at 128 segments, 20 ms RTT). This is a pure win requiring no action, but it
changes the shape of index-commit latency, so re-baseline before comparing against pre-v10
numbers.

**Compaction can now skip row-address map construction** entirely when no remappable data index
exists - FRI-only and system-index-only datasets included (PR #7778). If compaction was
previously dominated by the `_rowid` scan and RoaringTreemap build on such a dataset, that cost
is gone.

## Performance changes not in the guide (v11, source-derived)

Same caveat as above: verified against the `v11.0.0-beta.16` source and commit history, absent
from `docs/src/guide/performance.md`; paths re-resolved at `v17.0.0-beta.4`. RQ sizing is restated
in `references/indexes.md`.

**Large commits got much cheaper on the manifest side** (PR #7881). Transactions serialized
above 20 MiB are no longer inlined into the manifest and live only in their external
`_transactions/` file. Measured on a large workload: the full-commit manifest shrank from
1576 MiB to ~790 MiB (-50%). There is no configuration to set - it is automatic, and it matters
most on object storage, where manifest size is read on every dataset open.

**Two O(n) fixes on hot paths.** `build_manifest` no longer does `O(n*m)` fragment comparisons
for Update/Delete transactions (PR #8210), which shows up on datasets with many fragments; and
fixed-width decode buffers are now preallocated exactly via a new optional
`decoded_size_bytes` contract on the decompressor traits (PR #8091), cutting **index-cache entry
weight by up to 74%** on IVF_SQ configurations. The latter is a pure accounting improvement -
"This does not change the on-disk format" - but it means the same `index_cache_size_bytes` now
holds substantially more, so re-measure before shrinking the budget.

**FTS conjunctions are cheaper and cold search parallelizes.** Conjunction approximations are
now ordered by iterator cost (PR #8299: 1.50x fewer comparisons, 1.12x speedup, bit-for-bit
identical results and tie order), and doc lengths preload in parallel on the cold deferred
search path (PR #8119).

**The cache backend is no longer a hard-wired choice** (PR #7683), which softens the "no opt-out"
statement in the v10 subsection above. A process-wide registry accepts custom backends, and a
compact URI form (`moka://?capacity=1073741824`) selects one without code. Related: reported
cache sizes shrink after PR #8159, because shared `Arc`/Arrow allocations are no longer charged
once per entry - **recalibrate any alert thresholds keyed on `LanceCache::deep_size_of()`
rather than reading the drop as a regression.**

**Incremental compaction is now expressible** (PR #8116): `compact_files(max_source_fragments=N)`
bounds a run to N source fragments, "allowing compaction to proceed incrementally. Fragments are
processed oldest first." Also settable as the manifest config key
`lance.compaction.max_source_fragments`. This is the clean answer to "compaction takes too long
to ever finish in my maintenance window" - previously the only lever was letting it run to
completion.

**Two more budgets joined it at `beta.8`** (PR #8235, `breaking-change`-labeled):
`max_source_rows: Option<usize>` and `max_source_bytes: Option<u64>`
(`rust/lance-table-runtime/src/optimize/planning.rs:240,250`), each also settable as
`lance.compaction.max_source_rows` / `lance.compaction.max_source_bytes`. A first task larger than
the budget yields an empty plan; `source_budget_mode="soft"` (`v15.0.0`) admits it so incremental
runs always progress. Prefer
these over `max_source_fragments` when fragments vary widely in size - a fragment count is a
poor proxy for work when one fragment holds 100x the rows of another, and bytes is the closest
proxy to actual IO. And at `beta.14`, `excluded_fragment_ids: Vec<u32>` (`:273`, PR #8532)
keeps named fragments out of planning entirely - the lever for "compact everything except the
partition currently being written".

**AMX-FP16 changes index *results*, not just speed** (PR #8540, `beta.16`). This one is now
documented upstream - the "AMX Acceleration" section of `guide/performance.md` - but it deserves
flagging here because it is the rare performance change that alters what an index contains. On
Linux x86_64 with an AMX-FP16 CPU (Intel Granite Rapids / Xeon 6 and newer), `float16` vector
columns using `dot` route partition assignment through tile instructions. Three gates, all
required, all silently declining the work when unmet: `float16` + `dot`, `dimension >= 32` (one
tile pass covers 32 dimensions), and `num_centroids >= 16`
(32 through v14; #9234 admits 16-centroid blocks from `v15.0.0`, though the official guide still says 32). Below those sizes a tile pass costs more than it saves.

Where it does engage, **index build switches from an approximate graph search over the centroids
to comparing every vector against every centroid**. Recall improves and partition assignments
differ from what an older build produced - so a rebuild on new hardware is not a no-op, and an
A/B against an older index is comparing two different indexes. `LANCE_DISABLE_AMX=1` takes the
paths out of service without a rebuild, but because it also reverts assignment to the
approximate path, "an index built with it set is not equivalent to one built without it;
compare recall, not just build time". Availability is also a **build-time** property: the kernel
only exists if the build machine had clang >= 16 or gcc >= 13, with `LANCE_AMX_FP16_CC`
overriding the compiler choice (`rust/lance-linalg/build.rs:27`).

**There is no resident data cache.** A `Session` carries exactly two caches - `index_cache` and
`metadata_cache` (`rust/lance/src/session.rs:79-82`) - holding structural metadata (manifests,
schemas, page tables, row-id maps) and index pages. **Decoded column values are never cached**,
and there is no caching `ObjectStore` wrapper, so repeatedly taking the same rows re-reads their
value buffers from the object store every single call. If a workload does repeated point reads
of a hot row set, the cache to add is your own, above Lance; no amount of `index_cache_size_bytes`
tuning will do it.

What a `Session` *does* buy is sharing. Passing one `Arc<Session>` to several datasets via
`DatasetBuilder::with_session` (`rust/lance/src/dataset/builder.rs:421`) lets them share
index and metadata caches instead of each paying its own cold start - worth doing whenever one
process opens several datasets, which is the normal shape for a namespace of tables.

**Cold first search on remote storage is dominated by paging indexes in**, and the remedy is
`prewarm_index(name)` - or `prewarm_index_segments(name, segment_ids)` to warm only chosen
segments (`rust/lance/src/index/api.rs:510-560`; exposed on the Python `Dataset`). Note what
prewarming does *not* fix: it loads index structures, so a query whose cost is dominated by
**materializing the hit rows' other columns** - scattered point reads, roughly one per
hit-row-fragment - sees little benefit. Diagnose which half you are in before optimizing;
prewarm helps the index half only.

**Two per-operation stats structs that callers routinely discard.** Merge-insert returns
`MergeStats` with `num_inserted_rows` / `num_updated_rows` / `num_deleted_rows` and
`num_attempts` (`rust/lance/src/dataset/write/merge_insert.rs:1050`) - `num_attempts` is the
direct read on how much OCC contention a write is actually hitting, which is otherwise
invisible. And `Scanner::scan_stats_callback` (`rust/lance/src/dataset/scanner/builder.rs:528`)
delivers `ExecutionSummaryCounts` (see `indexes.md`) per scan, giving `iops`, `requests`, and
`bytes_read` without an `EXPLAIN ANALYZE` round trip - the cheapest way to verify that a
"minimize remote calls" change actually reduced calls.

**Multipart uploads no longer lose parts on retry** (PR #8174). The old path called
`put_part` again on failure, and native cloud stores allocate a fresh part number for that call,
so the retry skipped the failed part and completion failed with `Missing part`. Retries now
happen inside the HTTP connector. If you saw sporadic `Missing part` failures on large writes,
this is the fix; OpenDAL-backed stores were never affected and are unchanged.

## Performance changes not in the guide (v12, source-derived)

Verified against `v13.0.0-beta.4`; the env vars, proto fields 13/14 and the guide citation were
re-checked at `v14.0.0-beta.14`.

**Latest-version resolution stopped listing the whole `_versions/` prefix** (PR #8679). The
namespace path previously enumerated every historical manifest to find the newest: on a
~340k-version table that is ~344 sequential `ListObjectsV2` pages, "~25s of pure I/O wait",
paid by *every* `open_table` / `describe` / `merge_insert` that resolves the latest version.
Heals purely on upgrade, and it compounds with version bloat - a second reason to keep history
short beyond storage.

**Provider-native bulk copy** (PR #8770). `LANCE_IO_SERVER_SIDE_COPY_ENABLED` routes cloud
copies whose source and destination share an object-store client into the provider's own
server-side copy instead of streaming bytes through the client. The relevant cases are index
movement and copying between prefixes of one bucket. Deep clone separately bounds non-local
file movement to four concurrent files, overridable via `LANCE_DEEP_CLONE_STREAM_CONCURRENCY`.

**`LANCE_DEFAULT_IO_BUFFER_SIZE`** sets the I/O read-ahead of every scan that has no explicit
`io_buffer_size`, including the vector-shuffle input scan that dominates memory in a large index
build. Unset, that budget was 2 GiB through `v15.0.0`; from v16 it is derived from the cgroup limit
(provenance note above; `docs/src/guide/performance.md:304-308,709`).

**Blob v2 materialization got a byte budget** (PR #8919, beta.10), wired through the new
`FilteredReadOptions.materialization_readahead_bytes` (proto field 13). It is "a nonzero upper
bound on bytes reserved by Blob v2 materialization awaiting ordered emission in one scanner
execution"; admission follows output order and "one oversized output batch may exceed the bound
when no other batch is reserved". **If absent, Blob v2 materialization has no independent memory
bound** - which is the state you are in by default, so set it before scanning wide blob columns.
A sibling field 14, `batch_size_bytes`, gives the file reader a byte-based batch boundary
alongside the row-based `batch_size` (PR #8933, also carried through distributed
`FilteredReadOptions`).

**MemWAL memory accounting was wrong in a way that matters for sizing** (PR #7831).
`MemTable::estimated_size` counts buffered batches plus the PK bloom filter - "every in-memory
index is invisible to it." The sharp edge is HNSW: `OnlineHnswBuilder::try_with_capacity`
pre-allocates fixed-size node storage for `max_memtable_rows`, so a vector memtable commits its
**entire** graph on the first insert, not gradually. Measured: 125k rows -> 64.7 MiB, 500k ->
258 MiB, 1M -> 517 MiB, 2M -> 1033 MiB, all charged on row #1. Size `max_memtable_rows` against
that, not against the row count you expect to hold.

## Performance changes not in the guide (v13-v14, source-derived)

Verified against `v14.0.0-beta.14`; none of this is in `guide/performance.md`.

**Default IVF probing moved twice, so default-parameter latency and recall do not compare across
v12 -> v13 -> v14.** #9184 (`v13.0.0`) keeps probe settings unset until configured "so dataset
and MemWAL queries inherit adaptive defaults", and preserves "`nprobes(N)` as an exact
minimum/maximum setting". #9467 (`v13.0.0`) recalibrated dot-product Auto probing for Float32
IVF_FLAT at k <= 100 (initial floor/cap "k=1 | 0.14 | 56 partitions | 112 partitions"); before
it, "the full Wiki workload searches one partition at k=1 but every partition at k=10/100".
#9798 (`v14.0.0-beta.12`) extends the calibrated profiles from k=100 to k=100000 and adds
`search_effort` in 0..1, which "defaults to `None`, resolved internally to 0.5 (Auto). Explicit
effort takes precedence over fixed `nprobes`; explicit minimum/maximum bounds remain effective"
(`rust/lance/src/dataset/scanner/builder.rs:1146`). "Effort controls routing work, not a recall
guarantee", and the PR claims no performance measurements. For any benchmark that spans these
versions, pin `nprobes` (equal minimum and maximum select fixed probing). v16 moved Auto again
(#11615): a filter or deletions raise the probe budget at large k, which at k=100,000 with a 10%
filter took mean recall from 51.29% to 96.90% for 7-23% more p95 latency.

**The DataFusion spill pool now scales with cores, and concurrent builds stop sharing one.**
Through v12, `mem_pool_size()` was 150 MiB x `target_partition.unwrap_or(1)` - one partition's
budget feeding a session that ran one partition per core, so concurrent sort-heavy work failed
with `ResourcesExhausted ... ExternalSorterMerge`. #9183 (`v13.0.0-beta.5`) multiplies by
`target_partition.unwrap_or_else(get_available_parallelism)`
(`rust/lance-datafusion-exec/src/exec.rs:455-502`), and #9408 (`v13.0.0`) gives every spilling
execution a fresh session and pool instead of a cached shared one. The cost
is stated upstream: "concurrent executions can consume multiples of `LANCE_MEM_POOL_SIZE` and
`LANCE_MAX_TEMP_DIRECTORY_SIZE`. On resource-constrained hosts, limit concurrent index builds or
size those per-execution budgets accordingly." The Part B `LANCE_MEM_POOL_SIZE` bullet has the
version split.

**Cold point reads stopped paying for every page's metadata** (#7465, `v13.0.0-beta.3`,
breaking). `StructuralFieldScheduler::initialize` used to initialize "**every** page in a column
before scheduling, even when the read only touches one page"; it now initializes only the pages
the requested ranges overlap and submits the misses as one request "so adjacent ranges coalesce
into shared GETs instead of one request per page", caching per page (`PageDataCacheKey`). "Net
effect: a cold point/range read's metadata IO is invariant to the column's total page count."
This is the read-side fix for the tiny-page layout in Part B ("Binary-copy compaction of small
appends...").

**Two new knobs documented outside the guide** - the `block_size` read-coalescing storage option
(#9380) and `LANCE_SHUFFLE_MAX_PRELOADED_OFFSETS_BYTES` (#9434), both `v13.0.0`; routed in the
table above, detailed in `ops.md` sections 13 and 15.1.

## Performance changes not in the guide (v14-v15, source-derived)

Verified against `v15.0.0-beta.10` source and PR bodies, paths re-resolved at `v17.0.0-beta.4`;
first tag given per item. Every item is in the `v15.0.0` stable pin.

**The default HNSW search `ef` is floored at 256** (#9073, `v15.0.0-beta.2`).
`DEFAULT_MIN_EF = 256` (`rust/lance-index/src/vector/hnsw/builder.rs:1823`); an unset `ef` is now
`max(1.5 * k * refine_factor, 256)` (`:1842-1852`), and an explicit `ef` still wins in both
directions. From v16 (#11612) the floor is `min(256, nodes in the partition graph)`. The PR's single-partition measurements at k=10 (the default IVF_HNSW target of 1M rows
per partition makes routing inert below ~2M rows): GIST1M recall@10 0.567 -> 0.925 at p50 1.0 ->
3.5 ms, SIFT1M 0.828 -> 0.980 at 0.8 -> 1.7 ms, with bytes per query unchanged. Queries with
`k * refine_factor` above 171 are unaffected. Default-`ef` HNSW benchmarks do not compare across
this tag - pin `ef`.

**AIMD now budgets deletes and has a higher ceiling** (both in `v14.0.0`). #9707
(`v14.0.0-beta.15`): `delete_stream` "previously forwarded deletes without acquiring delete
tokens, allowing cleanup and bulk deletion to exceed the shared AIMD request budget"; deletes now
take one token per request attempt, and generic stores bound delete concurrency to 10. #10153
(`v14.0.0-beta.22`) raised the default max rate to 10000 (now in the guide). A cleanup that ran
unthrottled before can be paced by the delete controller after the bump.

**An IVF index built from `num_partitions` now records its target partition size** (#10154,
`v15.0.0-beta.4`, breaking). Before it, such an index carried no target, so `optimize_indices`
judged splits and joins against the type default, and "an optimize with nothing new to index can
leave the index with a single partition" (partitions under 1,024 vectors for IVF_FLAT/IVF_RQ,
2,048 for IVF_PQ were all joined). Whole-table builds now record `ceil(vectors indexed /
partitions trained)`; fragment-subset and multivector builds still record nothing, and
"Existing indexes are unchanged until they are rebuilt". If an index built with a partition count
collapsed after optimize, rebuild it on v15.

**Prefilters skip index segments they prove empty** (#10485, `v15.0.0-beta.8`). ANN and FTS compare
the prefilter mask with each segment's row set or fragment coverage and skip candidate scoring for
a segment with no selectable rows. Index and partition loading is "not cancelled or delayed", so the
win is CPU, not I/O. FTS keeps the original scoring statistics.

**Vector segments can be consolidated without retraining** (#10335, `v15.0.0-beta.2`).
`OptimizeOptions::consolidate(max_rows)` (`rust/lance-index/src/optimize.rs:190`) merges a suffix
of complete vector segments within a physical-row budget. Shared models merge directly, differing
models re-encode only the selected coverage with the newest segment's model, and it "never
trains". Legacy formats, shallow-clone sources and tagged fragment reuse are unsupported.

**Deletion reads got two GET-saving paths.**

- #10163 (`v14.0.0-beta.24`, in `v14.0.0`): `TakeBuilder::with_ignore_deletions`
  (`rust/lance/src/dataset/take.rs:653`; Python `_take_rows(..., ignore_deletions=True)`,
  public as `take_row_ids` from v16, `python/python/lance/dataset.py:2607`) skips reading every fragment's deletion file when
  building the row-id index. Measured on a 26,543-fragment table with 10,393 deletion files: the
  first take of a process dropped 30,264 -> 19,871 GETs and 49.1 -> 39.6 s. Use it only for ids
  known to be live, since a deleted row may come back with its stored values.
- #10164 (`v15.0.0-beta.8`): table config `lance.deletions.inline_max_bytes`
  (`rust/lance-table-runtime/src/io/deletion.rs:125`) keeps small deletion vectors in fragment metadata
  "with no `_deletions/` object". Any inline vector sets reader and writer
  `FLAG_INLINE_DELETIONS` (`1 << 19`, `rust/lance-table/src/feature_flags.rs:157,644-652`), and
  the migration is one-way - resetting the budget to 0 does not externalize existing vectors - so
  "readers must be upgraded before migration".

**Version-history cleanup got cheaper paths** (all `v15.0.0-beta.*`).

- #9764 (`beta.2`): with `delete_unverified=true`, cleanup skips reading the expired manifests
  selected by `before_version` or explicit `versions`.
- #10541 (`beta.8`): automatic cleanup now keeps tagged versions instead of failing. Before, the
  commit hook "only logged that failure", so auto-cleanup skipped every reclamation once an old
  tag became eligible, and untagged versions accumulated.
- #9438 (`beta.9`): `expire_versions` (`rust/lance/src/dataset/expire.rs:381`; Python
  `expire_versions(before=..., before_version=...)`) deletes only manifests and never reads them.
  On a table with a very large version backlog the docstring puts the difference at "hours
  against minutes". Data files become unreferenced for the next `cleanup_old_versions`, so the
  intended order is expire, then clean up. Its `keep_one_per` thinning carries a documented
  rollback risk on an actively committing table, and is meant for repair, not as a default.

## Performance changes not in the guide (v15 final-v17, source-derived)

Verified against `v17.0.0-beta.4` source and PR bodies. On the `v15.0.0` pin only the first group
applies; v16 items are in `v16.0.0-rc.3`, v17 items in betas only. Changes the guide does document
(I/O budget, S3 rates, compute threads) are in the provenance note above.

**In `v15.0.0`.**

- **Compaction stops rewriting byte-full files** (#10681, breaking). A fragment under the row target
  is no longer a candidate once its main data file reaches `min_bytes_per_file`, default 95% of
  `max_bytes_per_file` (also `lance.compaction.min_bytes_per_file`). See Part B, "Compaction
  non-convergence".
- **Cleanup deletes in bulk** (#10787): non-manifest candidates go out in 1,000-path requests once a
  batch holds 100. `delete_rate_limit` still counts paths, not requests.
- **Version listing pages** (#11007, #10966): `versions(offset=, limit=, descending=)` reads only that
  page's manifests, `count_versions()` reads none, and `versions()` now reads them concurrently.
- **`take(..., io_parallelism=N)`** (#11353) caps one take's active data reads. Unset, a take over many
  fragments can exceed `LANCE_IO_THREADS`, because each fragment has its own scheduler.
- **`array_length(col)`, its comparisons and NULL checks skip element payloads** (#10759) on V2.1+.

**New in v16.**

- **A read memory limit per session** (#10802): `Session::with_read_memory_limit(bytes)`, Python
  `lance.Session(read_memory_limit=...)` only from v17 (#12794). It is shared by every dataset opened
  with that session and covers scans, takes, Blob v2 payloads and compaction. "It limits what reads
  admit, not the process's memory": caches, sorts and joins are outside it. Off by default.
- **Wide scans return smaller batches by default** (#11619): with no batch size set, V2.1+ scans
  target 16 MiB per batch when 8,192 rows would exceed it. Filtered scans with variable-width columns
  keep row batching. Do not assume 8,192-row batches.
- **`ORDER BY col LIMIT n` can stop early on a BTree** (#11124, #11846, #12214): it reads the index in
  key order instead of sorting, also over partially covered data. On stable-row-ID tables it needs full
  coverage and no filter. `ordered_index="auto"` is the
  default; `"required"` fails with the reason it declined (#11925), `"off"` restores the sort.
- **Compaction builds the compact index remap by default** (#9961): `index_remap_mode` was `direct`
  through `v15.0.0` (table config `lance.compaction.index_remap_mode`). For 100M rows the map peaked at
  51 MB instead of 4.8 GB.
- **Cold IVF partition reads can be one GET** (#12147, #12396). New IVF_PQ, IVF_RQ, IVF_SQ and
  IVF_FLAT files store each partition's columns together when `num_partitions * columns <= 65,536`;
  the layout is a write-time property, so only rebuilt or merged segments have it. HNSW variants are
  excluded. Switches: `LANCE_IVF_COLOCATE_PARTITION_PAGES`, `LANCE_FILE_SINGLE_GET_RANGE=0`.
- **Large cloud takes bridge gaps up to 256 KiB** (#12423) when one request queues more than four
  waves of the store's I/O parallelism. An explicit `block_size` turns this off.
- **One fewer PUT per commit, opt-in** (#11232): `disable_transaction_file=True` keeps the transaction
  only in the manifest. Set it per write; readers older than 14.0 cannot rebase across such a version.
- **`LANCE_IVF_REQUEST_PLANNER=warp`** (#11637, opt-in) loads a search's uncached partitions in one
  planned read; not for IVF_RQ.

**New in v17 (betas).**

- **An unfiltered top-k reads wide columns only for the winners** (#13120). `order_by` + `limit` up to
  10,000 used to read every projected column of every row: 5.10 s -> 0.22 s cold for limit 10 on 1M
  rows with a 256-d vector.
- **`merge_insert` memory follows the source** (#12489): plan, scan and join share one pool sized by
  `LANCE_MEM_POOL_SIZE`. Before, a small partial-schema upsert "could hold the whole target table in
  memory, outside any pool".
- **`WriteParams::overlap_data_manifest_write`** (Rust, default false; #13004, #13233) runs a small
  data-file PUT (16 MiB budget) alongside the commit's LIST and rebase for appends and `merge_insert`.
- **`get_table_stats` `total_bytes`** (#12817) is now physical file size, so it reads higher and
  counts dropped columns until compaction.
- **`memory://` stores use the lite scheduler** (#13372): in-memory benchmarks do not compare across it.

---

# Part B: Field-verified remote-storage practices

Everything below comes from production benchmarks of a Lance-based application (2.2M-row
corpus) running against S3-compatible object storage - not from the official docs. Each
practice was measured with a before/after comparison and shipped; newer entries name the
Lance version they were measured on. Explanations that are reasoning or source-reading rather than
measurement say so inline. If an approach was tried and did not clearly win, it is not listed.
Code citations here were taken at the pin each finding names and are not re-targeted on every
refresh, so line numbers drift - resolve them by symbol name.

## The governing rule: minimize remote calls first

A tool that must work against arbitrary buckets (AWS, Hetzner, R2, MinIO, ...) cannot assume any
particular provider's rate limits or bandwidth. The order-of-magnitude wins in this document all
come from issuing **fewer remote calls** - fewer commits, fewer scans, fewer round trips - not
from tuning the store. Do that first. Explicit per-column compression metadata was tried and
yielded little real-world benefit relative to the effort: reducing what you read beats shrinking
it.

**Tuning the store is a legitimate second move, once call volume is already minimized.** v11
added an official "Tuning remote scans" section (`docs/src/guide/performance.md`, #8387) with a
concrete starting point for bandwidth-constrained access:

| Knob | Suggested start | Why |
|------|-----------------|-----|
| `LANCE_IO_THREADS` | 8 | Cloud stores default to **64**, which "can be too aggressive across regions or over the public internet"; it is per store, not a process-wide cap |
| `fragment_readahead` | 1 | "Set it to `1` to match the fragment-level I/O pattern, then increase it if the storage connection has spare bandwidth" |
| `batch_readahead` | 2 | Bounds decode-ahead work |
| `io_buffer_size` | 64 MB | Caps in-flight buffered bytes |

These are upstream's numbers for cross-region or public-internet access, not ours - we have not
A/B'd them against the workload behind Part B, and a value tuned for one bucket can misbehave on
another. Treat the table as a documented starting point to measure from, and keep the
benchmark-verified practices below as the primary lever.

Two counter-intuitive caveats from the same section, worth knowing before you tune:

- **`scan_in_order=True` does not serialize fragment reads.** "An ordered dataset scan still
  overlaps I/O from multiple fragments. `scan_in_order=True` controls the order in which batches
  are returned; it does not make fragment reads sequential." This is why a dataset scan issues
  more concurrent requests than scanning one fragment directly.
- **Lowering `batch_size` may not shrink the request.** "Lance reads encoded pages from storage,
  so reducing `batch_size` changes the returned and decoded batch sizes but may not reduce the
  initial range request."

Every practice below is an instance of the governing rule: fewer commits, fewer scans, fewer
round trips.

## Write path

- **Commit count, not row count, is the cost unit.** Each commit is roughly a 1-second
  object-store round trip and rewrites the manifest, which grows with fragment count, and
  every version is retained until cleanup. A full-corpus copy that issued one
  `merge_insert` per batch took 75.7 min / 354 commits; rewritten as a single-commit
  append path the same copy took 18.2 min / 1 commit. A bounded A/B on one delta measured
  3,890 ms (merge) vs 882 ms (append).
- **The anatomy of that cost: a commit is three sequential round trips.** A LIST of `_versions/`
  (the conflict scan - *not* a HEAD of the latest manifest), then an awaited PUT of
  the `.txn` file, then the conditional PUT of the manifest itself (`PutMode::Create`,
  `rust/lance-table/src/io/commit.rs:2424`). On non-lexically-ordered stores a fourth
  best-effort hint PUT follows. The LIST runs on **every attempt** by design, so a contended
  commit multiplies all three. At 50-100 ms RTT that is 150-300 ms per commit before any data
  moves - which is why commit count dominates.
  Note that inlining a sub-20 MiB transaction into the manifest cuts *read* round trips, not
  write ones: the separate `.txn` file is written either way through v15. From v16
  `disable_transaction_file` drops that PUT per commit (Part A, v15 final-v17).
- **Composite `merge_insert` keys are index-accelerated now - re-measure if you avoided them.**
  Lance used to accelerate only a *single-column* merge key, so any composite key fell back to
  scanning the key columns on every merge to locate rows (field-measured at an older pin: 143
  MiB read to write 8 rows, 6.36 s per call). Since v12, when **every** join column has a scalar
  index supporting exact equality (`indexed_join_keys`,
  `rust/lance/src/dataset/write/merge_insert/job.rs:212`), Lance ANDs one probe per column inside one
  `MapIndexExec` and the downstream hash join filters on the full composite key. Fragments outside
  the *intersection* of the indexes' bitmaps still scan. The design advice inverts:
  index all the key columns rather than collapsing to one synthetic key.
- **`Dataset::versions()` costs O(history) remote reads, not one.** Manifests are named
  `{u64::MAX - version}.manifest` (`rust/lance-table/src/io/commit.rs:103`) and the call lists them
  and reads **every** one (`rust/lance/src/dataset.rs:2874`). On a version-bloated remote store this
  is a fetch storm, with individual reads hitting the 120 s timeout. `v15.0.0` runs the reads
  concurrently (#10966), which shortens the call but not the request count; use
  `versions(limit=1, descending=True)`, `count_versions()` (both #11007) or `version()` instead. A
  second, non-storage reason to keep history short.
- **Use `Append` for append-shaped data; reserve `merge_insert` for genuine upserts.**
  Merge is commit-latency-bound on object storage; append is bandwidth-bound.
- **`merge_insert` accelerates only when *every* `on` column is indexed.** The v7/v8 rule was
  stricter - exactly one join column - but at v10+ the dispatch requires that all `on` columns
  carry an exact-equality scalar index (`rust/lance/src/dataset/write/merge_insert/route.rs:211-222`),
  plus `use_index == true` and `delete_not_matched_by_source == Keep`. A **partially** indexed
  composite key silently falls through to a full-table join. The cost lands in the read, not the
  write: a measured 8-row update wrote one data file and one deletion vector but **read ~143
  MiB**, scanning the full key columns across 2.1M rows to locate the 8 matches.
- **Manifest *size* grows with fragment count, so `_versions/` can dwarf the data.** Each
  manifest lists every current fragment. Measured on a fragmented store: `_versions/` at 110 MB
  across 178 manifests (~2.3 MB each for the older ones) against a much smaller data footprint;
  on a small-row table, 7.0 MB of data carried 54 MB of `_versions/` and 3.5 MB of
  `_transactions/`. Compaction reduces future manifest size; only cleanup reclaims the old ones.
- **Never commit per item.** A benchmark that committed once per logical unit produced
  3.3 GB of store for 40k tiny rows in ~20 min (manifest churn); the same work batched at
  ~100 units per commit was 17 MB in 1.6 s.
- **When batching is not enough, coalesce the commits themselves.** Lance has a public primitive
  for this that the docs barely surface: write N batches with
  `InsertBuilder::execute_uncommitted()` (`rust/lance/src/dataset/write/insert.rs:236`), which
  writes data files and returns a `Transaction` **without** committing, then publish them all with
  one `CommitBuilder::execute_batch(Vec<Transaction>)`
  (`rust/lance/src/dataset/write/commit.rs:658`) for a single manifest bump. The data-file writes
  can be fanned out concurrently; only the final commit is serialized. **Append-only for now** -
  the API's own warning reads "Only works for append transactions right now. Other kinds of
  transactions will be supported in the future." This is the right shape for a micro-batching
  ingest daemon, where commit count is the binding constraint.
- **Skip no-op merges.** A `merge_insert` where every row matches with
  `WhenMatched::DoNothing` still commits a new (empty) version. Pre-filter to genuinely
  new keys and skip the merge entirely when the set is empty.
- **Compute derived columns before the append.** Embedding-then-merge-back doubles
  commits and rewrites rows; embedding before the append lets the vector ride the row's
  birth commit for free.
- **Append retries are not idempotent.** Unlike `merge_insert` (which no-ops on re-read),
  a retried append after a lost commit ack duplicates rows, and Lance has no unique
  constraint: two appends of the same new key both commit, and so do two `merge_insert`s whose `on`
  column is not the table's unenforced primary key. **When `on` is exactly the declared primary key**
  (field metadata `lance-schema:unenforced-primary-key`), the second `merge_insert` conflicts and its
  retry sees the first one's row (run on 14.0.3, 15.0.0 and 17.0.0b4). So "read the existing keys,
  then append the missing ones" needs a single writer per key range. Retry only
  on genuine commit-conflict errors, and verify with `COUNT(*)` vs `COUNT(DISTINCT pk)`,
  not just missing-row checks. `v15.0.0` adds a Rust-only remedy (#11411):
  `CommitBuilder::with_append_idempotency_property` makes a resubmitted append report the version that
  already won (`Error::append_already_committed_version()`) instead of duplicating it.
- **Match Lance's typed conflict errors before wrapping them.** `CommitConflict`,
  `RetryableCommitConflict`, and `TooMuchWriteContention` are distinct variants
  (`rust/lance-core/src/error.rs:218,235,244`). Erasing them into an opaque application error
  early - `anyhow`, a generic `Storage` variant - makes every exhausted retry indistinguishable
  from a storage outage, and the retry loop can no longer tell "rebase and try again" from
  "give up". Match at the Lance boundary, not after three layers of `?`.
- **The same goes for "index absent".** `drop_index` on a missing name returns
  `Error::IndexNotFound` (`rust/lance/src/index/lifecycle.rs:2024`, variant at
  `rust/lance-core/src/error.rs:324`). A check that string-matched "not found" in the error text
  broke once application context wrapped the error, because only the outer message printed. A
  heal path that dropped an optional vector index then failed on every store too small to have
  built one. Match the variant, or downcast through the wrapper.
- **A retried write must re-read the latest version.** Lance rebases what it can internally; a
  conflict that comes back to the application has to be re-executed against a freshly opened
  latest version (`format-table.md` section 9.2). An application-side handle cache with a
  freshness window defeats this: measured, an update racing a fragment rewrite exhausted all 3
  application-level attempts in about 1 s, because every attempt reran on the same cached
  snapshot. Expire or refresh the handle after each failed attempt.
- **`merge_insert` silently changes execution mode with the source schema shape and the index.** A
  source with only the key plus the updated columns can patch those columns in place **only when every
  `on` column is indexed**; without the index the default (`MergeInsertWriteMode::Auto`) deletes the
  matched rows and writes whole new ones (`rust/lance/src/dataset/write/merge_insert/route.rs:211-268`).
  Through `v15.0.0` an indexed key always patches. From v16 (#12100) `Auto` prices both ways from stored
  column sizes and rewrites the matched rows when that is fewer bytes: 2 of 20,000 matched rows patched
  on 15.0.0 but moved to a new, unindexed fragment on 16.0.0rc3 and 17.0.0b4. Tables with stable row IDs
  or blob columns still patch. `write_mode("rewrite_columns")` forces the patch, with or without an index.
  A full-schema source always rewrites rows, with no warning.
  Project the source down to the key plus the columns actually being updated, and index the key.
- **Local-filesystem durability is delegated, not added - by default.** Lance's `file://` store is
  `object_store::LocalFileSystem` (`rust/lance-io/src/object_store/providers/local.rs:15,26`,
  `object_store 0.14.3`). Through `v14.0.3` Lance issues no fsync of its own on the commit path,
  and on v15-v17 that is still the default. Whatever crash-durability guarantee you get on a local
  dataset is that crate's, so do not assume a returned commit means the manifest bytes survived a
  power loss. **From `v15.0.0-beta.6`** (#9609) the opt-in storage option `local_fsync="true"`
  syncs local data, transaction and manifest files, plus directory entries on Unix, before a
  write reports success (`references/docs/guide/object_store.md:153-218`; Windows has no portable
  directory sync). It is a store setting, not a dataset property, so pass it on every writing open.
  See the next subsection for what the default costs you in practice.

## Local-filesystem crash safety and recovery

This is the sharpest edge in Part B, because the failure is **permanent and silent** and has no
analogue on object storage. Mechanism, verified at `v11.0.0-beta.2` and re-run on 15.0.0 and
17.0.0b4 (a zero-length and a bad-magic latest manifest both refuse to open; renaming it aside
opens N-1):

- **Latest-version resolution is "highest number wins", with no fallback.** On a local store
  Lance scans `_versions/` and keeps the maximum (`current_manifest_local`,
  `rust/lance-table/src/io/commit.rs:696`). A manifest that exists but is truncated or zero-length is
  a hard error naming the file - "Invalid format: manifest is only 0 bytes (minimum 16)" or "Invalid
  format: magic number does not match" (`rust/lance-table/src/io/manifest.rs:86,105`; on 14.0.3 a
  zero-length one reads "Invalid range 0..0 for object of size 0 bytes" and does not name the file). **There is no
  "fall back to version N-1" anywhere.** So an unclean stop that creates the manifest without
  flushing its bytes leaves a dataset that will not open, even though version N-1 is fully
  intact on disk.
- **Editing `latest_version_hint.json` back does nothing.** On a local store the hint file is
  never read when the directory scan succeeds - `current_manifest_path` takes the local branch before
  the hint is considered (`commit.rs:360-376`). It *is* written on local (`uses_version_hint`,
  `:408`), but writes are best-effort and the hint "never affects correctness (readers verify the
  hinted version and probe upward from there)". Rewinding it is inert.
- **The repair is to move the poisoned manifest aside**, not to touch the hint: quarantine
  (never delete) the sub-16-byte `*.manifest` files under `_versions/`, and the next-highest
  intact version becomes latest again. Rename rather than remove, so a misdiagnosis is
  reversible.
- **Then validate with a scan, not with `count_rows`.** `count_rows(None)` sums
  `physical_rows - deletions` straight from fragment metadata and opens no data file when the
  manifest carries the counts (`rust/lance-table-runtime/src/table.rs:764`). A zeroed or truncated data file that a surviving
  manifest still references is completely invisible to it - the row count reports fine while
  the data is unreadable. Only a drained scan proves integrity.
- **Object storage is structurally immune to this.** S3-style PUTs are atomic, so a killed
  writer leaves *no object* rather than an empty one, and there is no half-written manifest to
  poison the version sequence. This is a local-store-only failure class.
- If you run Lance on a local filesystem on hardware that can lose power, the mitigation on
  `v15.0.0-beta.6`+ is `local_fsync="true"` (above). On `v14.0.3` and earlier it is an
  fsync-on-write `WrappingObjectStore` (file plus parent directory after every put,
  multipart-complete, copy, and rename) installed innermost in the store-wrapper chain and gated
  to local URLs only. On every version, add a `_versions/` walk on open that rename-quarantines
  undersized manifests (still needed at `v17.0.0-beta.4`): #9609 makes the corrupt-file error name its path, but "Opening a corrupt
  latest version still fails instead of selecting an older version". A later A/B put a number on
  the fsync layer's cost, superseding an earlier
  "not detectable" reading: **+5.54 s real on a 130.86 s sync, +4.2%** - and that is with
  macOS's notoriously expensive `F_FULLFSYNC`. It stays small for a structural reason worth
  internalizing: Lance writes **few, large** files, so fsyncs amortize per-file, not per-row.
  Expect the same shape on any workload with that write profile, and expect it to degrade if
  you push Lance into many-small-files territory.
- **Verify recovery with a full-projection scan, not an id-only probe.** A scan that projects
  only the id column reads only that column's data files, so a crash-zeroed data file behind a
  *different* column - the classic case being a column added later, such as an embedding
  vector - stays invisible and the probe passes. Drain a scan that projects every column.
- The local-store rules above cover `file+uring://` as well as `file://`; both report
  `is_local() == true`. A scheme comparison written as `scheme == "file"` silently skips uring
  stores.

## Index maintenance

- **Batch index folds behind a threshold on rows *and* fragments; never fold on every write
  tick.** Folding FTS + vector indexes on each 5-minute sync cost 15-445 s of the sync; deferring
  folds until the unindexed tail reaches ~5,000 rows cut a 80-524 s sync to ~44 s. The
  deferred tail costs only ~50-350 ms extra per query (see next point). But the tail is paid per
  *fragment*, and that includes scalar BTree lookups: each fragment outside the index's
  `fragment_bitmap` costs one small (~126 B) GET per lookup. Measured on 11.0.0 against
  S3-compatible storage, a controlled fixture went 201 uncovered fragments -> 201 GETs, and 1 GET
  after folding. A table that gains a few rows per commit never trips a row threshold: one
  append-heavy table drifted to ~1,379 uncovered fragments and a lookup path issued 9,652 GETs
  (~7 per uncovered fragment). Fold on whichever of row count or fragment count crosses first.
- **A remote fold is close to fixed-cost per pass, not proportional to the delta.** Measured on
  S3-compatible storage, folding a delta of **~200 rows took ~346 s**; the same fold against a
  local store took **2-4 s for a delta of 424k rows**. The dominant cost is neither transfer nor
  verification but the index fold itself on the remote - roughly the same ~100x object-store
  penalty that shows up everywhere else in this document, and essentially a floor you pay to push
  even one new row. This is what makes a row-count threshold non-optional remotely: the amortized
  cost per row falls almost linearly with how much you batch behind it, so the threshold should be
  tuned against fold *frequency*, not against how stale the tail is allowed to get.
- **The mechanism behind that floor is one round trip per IVF partition, so fold latency tracks
  `num_partitions`, not delta size.** Instrumenting an 81-row fold that took 445 s showed **zero
  throttle, retry or 503 responses and zero warnings** - it was not remote-side throttling but
  sequential object-store round trips during the index append, one per partition, exposed to
  variable per-request latency. The "partition N is empty, skipping" lines are the visible trace
  of Lance walking all of them (256 in that run). Two consequences: a smaller `num_partitions`
  directly shortens every fold on remote storage, and a fold that looks throttled is worth
  measuring before you tune retry or concurrency settings, because those are not the bottleneck.
- **An unindexed tail is a latency concern, not a correctness one - if `fast_search` is
  off.** Lance answers FTS and vector queries as a union of the index scan and a flat
  scan of unindexed fragments. `fast_search` skips that flat arm, silently dropping the
  newest rows from results. Only enable it when no unindexed tail exists, and keep a
  tail-recall regression test. On v11, an unindexed tail additionally disqualifies the
  posting-backed compound FTS scorer (section 11.3), so it costs plan quality too.
- **Know exactly what the flat arm does, because it bounds your commit cadence.** It scans **every**
  unindexed fragment, and two properties make that cost scale badly. First, through `v15.0.0` the
  filter is always applied as a post-scan `FilterExec` over the scanned rows, even when a scalar
  index covers them. From v16 (#11615) covered tail fragments go through the scalar index
  (`use_scalar_index_for_residual`, `rust/lance/src/dataset/scanner/vector.rs:1366`; a plain
  comparison only when the index covers the whole tail). Both plans confirmed with `explain_plan` on
  15.0.0 and 17.0.0b4. So from v16, folding the cheap scalar index more often than the vector index
  shrinks this arm. Second, **limit/offset is not pushed down**, so a `k` of 10 does not shrink the
  scan. Without that index coverage, a selective filter does
  not save you here the way it does on the indexed arm.
  The practical consequence: every commit adds at least one fragment, and every fragment stays on
  this arm until the next `optimize_indices`. Query cost grows roughly linearly with **commits
  since the last fold**, not with rows. A one-second ingest cadence against hourly folds means
  thousands of fragments flat-scanned per query. For a frequent-append workload this - not commit
  throughput - is usually the first thing to fall over, and the fix is fold frequency, not a
  bigger machine.
- **Measuring the backlog: there is no `count_unindexed_rows()`.** The supported API is
  `Dataset::unindexed_fragments(idx_name)` on the `DatasetIndexInternalExt` trait
  (`rust/lance/src/index/loading.rs:703`) - public, but carrying "Internal use only. No API stability
  guarantees", so pin your Lance version if you depend on it. `index_statistics()` does surface
  `num_unindexed_rows`, but only inside an untyped JSON string and at the cost of a full
  `count_rows`. Prefer counting rows in the returned fragments.
- **Choosing ngrams over `simple`+stem costs relevance, not just RAM.** On a 111-query
  paraphrase set over the same corpus (Success@3, full corpus): word `simple`+stem scored
  **66/111** against production `ngram(3,5)` at **31/111** - roughly 2x better - while using
  ~5x less RAM (379 MB vs 1,868 MB at 2M rows) and ~4x less disk. ngram posting size scales with
  document *bytes*, not document count: a measured ngram(3,5) index over 161,718 text values
  produced 737 MB of postings, about **4.5 KB of index per document**, because every text emits
  one posting per `(length - n + 1)` substrings at each n in the range. Reach for ngrams only
  when you actually need substring/typo matching, and measure recall before assuming it helps.
- **Gate `cleanup_old_versions` to every Nth commit.** Its cost is O(accumulated
  versions), not O(delta): it consumed 8.8 s (58%) of a 200-row incremental sync and gets
  slower as versions pile up. Gating it on `dataset.version_id() % N` cut cleanup walks
  by ~87% with no behavior change.
- **Cleanup does not have to run on the write path at all.** The official guide documents an
  off-write-path alternative under "Other cleanup strategies"
  (`references/docs/guide/read_and_write.md`): drive cleanup from an external scheduler rather
  than from the writer. The tradeoff is stated plainly - it "keeps cleanup off the write path
  entirely, avoiding any impact to write latency, but requires setting up and maintaining
  additional infrastructure." For a latency-sensitive ingest path where the Nth-commit gate still
  shows up in tail latency, this is the next move.
- **"Pending cleanup" bytes are the retention window, not bloat.** Versions younger than the
  retention window are pinned by design, so an optimize pass over a young store legitimately
  reclaims zero. Know your actual window before calling it a leak: Python's
  `cleanup_old_versions` defaults `older_than` to **14 days** when none of `older_than`,
  `retain_versions` or `versions` is given (`python/python/lance/dataset.py:4190-4194`), while
  automatic cleanup uses whatever `lance.auto_cleanup.older_than` the dataset config carries - the
  docs example sets `"3600s"` (`docs/src/guide/read_and_write.md:1858`), which is where a "one hour" default
  is easily misremembered from. Never benchmark space reclamation on a store younger than the
  window actually in force.
- **A second, independent floor: unverified files are held for 7 days.**
  `UNVERIFIED_THRESHOLD_DAYS = 7` (`rust/lance/src/dataset/cleanup.rs:573`) is hardcoded through v16;
  v17 makes it the default of `unverified_min_age` (Python, #13049; Rust `with_unverified_min_age`).
  Lengthen it if a staged write can take over a week to commit. With
  the default `delete_unverified=false`, any file not reachable from a manifest but newer than
  7 days is treated as possibly-in-progress and refused for deletion **regardless of
  `older_than`**. Shortening the retention window does not touch this floor, so a store can sit
  well above its expected size for a week after heavy rewriting and still be behaving
  correctly.
- **A `replace=true` index rebuild roughly doubles store size until a later cleanup.**
  `create_index(replace=True)` writes the new index set and leaves the entire superseded set on
  disk as pending-cleanup - a measured rebuild roughly doubled both store size and object count
  until the next cleanup pass. Provision headroom for a full extra index set before rebuilding,
  and do not schedule a rebuild and a tight retention window against each other.
- **Real erasure is four steps, not a `delete`.** A delete writes a deletion vector; the bytes
  stay in the data file, in every older version, and in index files. Source-read at 12.0.0 and
  re-checked at `v14.0.0-beta.14` (a design review, not field-measured):
  1. **Rewrite the affected fragments.** Compaction only self-rewrites a fragment whose deleted
     share exceeds `materialize_deletions_threshold`, default `0.1`
     (`rust/lance-table-runtime/src/optimize/planning.rs:365,1058`), so a full-size fragment with a few
     deleted rows is skipped - set the threshold to `0.0` for an erasure pass.
  2. **Clean up the old versions.** Rust and Java `CleanupPolicy.before_version` removes every
     version below the anchor regardless of age - the filters AND only when set
     (`rust/lance/src/dataset/cleanup/policy.rs:28-41`). Python's `cleanup_old_versions` has no
     anchor argument: `retain_versions=N` resolves to one internally (`cleanup/policy.rs:93-130`), and
     `versions=[...]` names exact versions. On `v15.0.0-beta.9`+ Python can also
     `expire_versions(before_version=N)` first and then run cleanup to reclaim the files (Part A,
     v14-v15). The unverified floor above still applies. Then check the returned
     `failed_deletes` (below): on v13+ a cleanup that could not delete everything still returns
     success.
  3. **Rebuild the indexes.** Deletes do not conflict with `CreateIndex` - "it is ok for an index
     to refer to deleted rows" (`references/docs/format/table/transaction.md:207`) - so an index
     built from pre-delete data can commit after the delete and keep the deleted values in its
     files. An index's `dataset_version` is the version its build *read*, not its commit version,
     which makes it the field to check.
  4. **Do not sweep system indexes.** `load_indices()` returns `__lance_frag_reuse` and
     `__lance_mem_wal` alongside user indexes (`rust/lance/src/index/lifecycle.rs:2208`,
     `rust/lance-table/src/system_index.rs:22-24`), so "drop every index not on my list" must
     skip them.
- **Measure maintenance on the real remote store.** A full FTS consolidation rebuild
  measured ~1 min locally but 4.5-5 min (rewriting ~190 MB) against the remote store -
  round trips dominate. If a periodic rebuild can exceed your scheduler interval, rely on
  Lance OCC (conflicting commit -> retry) and keep rebuild cadence low rather than trying
  to serialize externally.
- **`optimize_indices(append())` never collapses anything - and the default does not bound vector
  segments either.**
  `append()` sets `num_indices_to_merge: Some(0)` (`rust/lance-index/src/optimize.rs:178-180`). **No
  automatic count- or size-based collapse threshold exists in the codebase**, so a pipeline that only
  ever calls `append()` accumulates delta segments without bound until something else breaks - and
  what breaks first depends on the index family, which makes the symptoms look unrelated. The
  *default* `OptimizeOptions` folds new rows into the trailing scalar or FTS segment, but for a vector
  index it merges only when partitions need splitting or joining and otherwise appends a delta: four
  10% appends with a default optimize after each left 5 vector segments and 1 BTree and 1 FTS segment
  (run on 15.0.0 and 17.0.0b4, IVF_FLAT, IVF_PQ and IVF_RQ). `num_indices_to_merge=1` kept the vector
  index at 1. `retrain: true` merges everything into one, vector indexes only. Pick an explicit
  ladder - collapse at a modest
  segment count, full rebuild at a higher one - and treat those numbers as correctness floors
  rather than tuning preferences.
- **`LANCE_MEM_POOL_SIZE` is the ceiling on large from-scratch scalar index builds, and its
  default depends on the version.** BTree/JSON training scans run with `use_spilling: true`
  (`rust/lance/src/index/scalar.rs:319`, `rust/lance-index/src/scalar/btree/merge.rs:214`), which
  wraps a DataFusion `FairSpillPool` sized from that variable
  (`rust/lance-datafusion-exec/src/exec.rs:590-605`), default
  `DEFAULT_LANCE_MEM_POOL_SIZE_PER_PARTITION = 150 MiB` (`exec.rs:443`) times a partition count.
  **Through v12 that count was `target_partition.unwrap_or(1)`, so with `target_partition` unset
  the pool was 150 MiB total, not per core**; from `v13.0.0-beta.5` (#9183) it is
  `get_available_parallelism()` (`exec.rs:455-462`), and from `v13.0.0` (#9408) each spilling
  execution gets its own pool - so N concurrent builds can now hold N pools (Part A, v13-v14). A
  large sort that fragments into more spill files than its fair-share slice can merge fails with
  a DataFusion `Resources exhausted ... ExternalSorterMerge` error rather than spilling further.
  On v12 raise `LANCE_MEM_POOL_SIZE`; on v13+ check concurrency first. `LANCE_BYPASS_SPILLING`
  (presence-only, `exec.rs:531-542`) disables the pool entirely.
- **Auto-cleanup is opt-in and interval-gated - but `skip_auto_cleanup` is Rust-only.** The
  per-commit hook returns immediately unless the dataset config carries
  `lance.auto_cleanup.interval` (or, on v15, `lance.auto_cleanup.policy_interval` for retention
  rules) and the current version is a multiple of it
  (`rust/lance/src/dataset/cleanup/policy.rs:189-196`), and `auto_cleanup` defaults to `None`
  (`rust/lance-table-runtime/src/write/params.rs:202`); the gate itself is an in-memory config read costing no
  I/O. When it *does* fire it is expensive exactly as documented - it "lists and reads every
  manifest in the dataset even when nothing is old enough to delete" (`write/params.rs:197-198`) - so
  choose the interval against version-accumulation rate, not write rate. Rust callers can also
  set `skip_auto_cleanup: true` (`write/params.rs:208`, builder at `write/commit.rs:297`); **pylance
  does not expose it** (only `auto_cleanup_options` /
  `enable_auto_cleanup` / `disable_auto_cleanup`), so from Python the lever is the interval or
  disabling the feature. Skipping it on your own writes does not cover commits Lance makes itself:
  `compact_files` on such a table still runs cleanup inline when the version is a multiple. **Interval
  `0` means every commit, not off** (`policy.rs:210`; both run on 15.0.0, 16.0.0rc3 and 17.0.0b4).
- **Cleanup runs outside the OCC protocol, which is *why* the 7-day floor exists.** Cleanup
  writes no manifest - it is a list-and-delete pass (per-file concurrent deletes since #9414,
  bulk requests for large batches since `v15.0.0`, #10787; `cleanup/deletion.rs`) - and the module doc states the bind directly: "It is also difficult to
  distinguish between a data/tx/idx file which was leftover from an abandoned transaction and a
  data file which is part of an ongoing operation (both will look like unreferenced data files)"
  (`cleanup.rs:27-29`). Hence `maybe_in_progress` holds anything newer than the threshold
  (`cleanup/deletion.rs:347`). The operational rule that follows: **never run cleanup with
  `delete_unverified=true` while writers are live** - that flag removes the only thing standing
  between a concurrent in-flight write and deletion of its data files.
- **Since `v13.0.0` cleanup does not fail on delete errors - it counts them.** #9414 replaced the
  fail-fast `remove_stream` with per-file deletes: "One transient failure must not discard a sweep
  over millions of objects. The file stays, is not counted as removed, and the next run finds it
  again by listing" (`rust/lance/src/dataset/cleanup/deletion.rs:1185-1187`). Only the first failure logs a
  warning, the count lands in `RemovalStats.failed_deletes` (`cleanup.rs:148-150`; Python `failed_deletes`,
  `python/python/lance/lance/__init__.pyi:200`), and the call returns `Ok`. A caller that drops
  the returned stats now reports a partial cleanup as complete; an independent review caught this
  on a v12 -> v13 upgrade. Do not turn `failed_deletes > 0` into a hard error on routine
  maintenance, which reverses the design and fails a sync on one transient DELETE. Do check it
  where completeness is the contract: an erasure or byte-purge path must retry until it is 0.
- **Never tune the AIMD limiter to fix "throttling" - issue fewer requests.** Lance wraps every
  cloud store in an AIMD limiter (Part A), and through `v15.0.0` its classifier treats any `Generic`
  object-store error whose message carries the retry-exhaustion suffix (`retries, max_retries`) as a
  throttle. Transport timeouts and 500s that exhausted their
  retries therefore log as "Throttle error detected" and shrink the rate, which once seeded a
  wrong "the ceiling is too low" theory. v16 (#12499) drops that match: "Retry metadata ... is not a
  throttle signal" (`rust/lance-io/src/object_store/throttle.rs:69-74`), so there the log line means a
  real 429/503. On remote stores the measured causes were always request
  volume - version-listing storms, full-column rescans, per-batch commits - and the fix was fewer
  requests, never widening `LANCE_AIMD_*`.
- **Object Lock / WORM retention must be off on the bucket.** Cleanup issues real
  deletes (single and, since `v15.0.0`, bulk; `rust/lance-io/src/object_store.rs:2744,2768`) covering
  unreferenced data files, old manifests, and transaction files. WORM retention blocks
  those deletes outright, so maintenance fails and the store grows without bound. (Compaction
  itself issues no deletes - it only writes new fragments and lets cleanup reclaim the old ones -
  so the failure surfaces at cleanup time, not at compaction time.)
- **Turning off stable row IDs is not the whole story on remap cost - and turning them on no
  longer avoids it.** The eager-remap gate is now `!defer_index_remap && has_address_style &&
  (!uses_stable_row_ids || needs_row_addrs(..))`
  (`rust/lance-table-runtime/src/optimize/commit.rs:420-422`), and row-address capture is skipped
  entirely when nothing will consume it (`optimize/execution.rs:538-539`). So a
  non-stable-row-id dataset with **no** address-style index pays no remap cost at all - the
  "every compaction rewrites every index entry" rule only bites when such an index exists.

  Stable row ids stopped being a remap exemption when scalar indexes moved to the row-address
  domain: BTree in #9481 (`v14.0.0`), Bitmap and LabelList in #9814, NGram, RTree and MinHash LSH in
  #9858 (all `v15.0.0`). Indexes built on such a version store physical row addresses in their
  postings, so a compaction materializes an old-to-new move for every rewritten row and remaps the
  index (`supports_eager_remap`, `rust/lance-table/src/format/index.rs:523`; the list there also has
  RTree, FM-Index and FTS from v16). Older row-id-domain
  segments still load and are never merged with address-domain data. ZoneMap and BloomFilter
  are address-domain too, but
  cannot remap (`can_remap() == false`, `rust/lance-index/src/scalar/zonemap.rs:1363`; FM-Index and RTree
  too through `v15.0.0`). Their rewritten fragments are *dropped* from coverage
  rather than remapped, unless a deferred remap through a fragment reuse index lets the bitmap be
  recalculated (#9514; correctness side and build caveats in `indexes.md` section 11.5). Before v11 the bitmap was instead advanced onto the new fragment ids, leaving
  zones pointing at dead ones. If your datasets predate v11 and carry any of those three, probe
  payload-vs-live fragment ids with `calculate_included_frags` once and recreate any index that
  mismatches - upgrading does not repair existing damage.
- **Replace the compaction planner rather than post-filtering its output.** `CompactionPlanner`
  is a public trait and `compact_files_with_planner` accepts any implementation
  (`rust/lance/src/dataset/optimize/planner.rs:142`, `rust/lance/src/dataset/optimize.rs:151`). The load-bearing detail is that an empty plan
  short-circuits before any commit (`rust/lance-table-runtime/src/optimize.rs:202`), so a veto-style planner produces **zero churn and zero
  new versions**, which post-filtering cannot promise. Byte-aware policy needs no extra I/O
  either: `DataFile.file_size_bytes` is already carried in the manifest as `CachedFileSize`.
  Measured on a heavy-row table, deriving `target_rows_per_fragment` from bytes instead of the
  1M-row default took daily rewrites from ~190 GB to under ~100 MB. A planner that *predicts*
  outputs must model the pinned version's split. v11 wrote exact-target outputs plus a tail
  (`max_rows_per_file: target_rows_per_fragment`); v12+ writes `max(1, floor(live / target))`
  outputs with rows spread evenly, because "Planner-sized tasks may exceed the target, but should
  remain one output instead of producing a target-sized fragment plus a stranded tail"
  (`optimize.rs:2642-2650` at `v14.0.0-beta.14`) - so one output can hold up to ~2x target.
  Field-verified across 11.0.0 -> 12.0.0 by source diff plus an A/B on a real-data copy.
- **Compaction bins split at index-coverage boundaries, and that is load-bearing.** The
  planner cuts each run wherever adjacent fragments differ in the user index segments covering them
  (`rust/lance-table-runtime/src/optimize/planning.rs:1462`; `references/docs/guide/compaction.md`,
  "Index coverage boundaries"), because
  a rewrite group straddling an index bitmap creates Rewrite-vs-CreateIndex conflicts (PR
  #6610), and a commit that mixes them fails with "split of indexed and non-indexed data". The
  consequence to design around: fragments whose index cannot follow the rewrite (ZoneMap,
  BloomFilter, and through v15 also FM-Index and RTree)
  come back as unindexed, so a loop that compacts and re-indexes until both are clean can chase itself.
  Compaction is an **operator-cadence** verb -
  running it at write cadence is the impedance mismatch.
- **Compaction non-convergence was confined to the reencode path, and is fixed in `v15.0.0`.**
  Through `v14.0.3` size candidacy is purely `physical_rows < target_rows_per_fragment`, with no byte
  term. The
  reencode writer flushes on whichever of the row target or byte cap fires first, so a
  byte-capped task can emit fragments that are *still* under the row target and stay candidates
  forever - one measured incident churned 31 rounds x 980 MiB of net-zero rewrites. #10681 skips a
  file already at 95% of `max_bytes_per_file` (`min_bytes_per_file`,
  `rust/lance-table-runtime/src/optimize/planning.rs:1061-1077`; six ~10 MB files at a 10 MB cap were
  left alone on 15.0.0 and 17.0.0b4). It needs a known single main file size: a fragment with
  deletions, several data files or an unset size stays a candidate. A workaround for this loop is
  unnecessary on v15+. Binary copy never looped:
  it ignores `max_bytes_per_file` entirely and flushes on the row target at whole-file granularity. Two caveats before you reach for it: `compaction_mode` defaults to
  `Reencode`, so this divergence only appears after explicitly opting into
  `TryBinaryCopy`/`ForceBinaryCopy`; and a **single blob column disqualifies binary copy for the
  whole dataset**. `max_bytes_per_file` is also effectively inert when unset - the writer
  default is 90 GiB.
- **Binary-copy compaction of small appends preserves tiny pages; use `Reencode` on append-heavy
  tables.** Binary copy concatenates source pages instead of re-encoding them, so a table built
  from many small appends keeps about one page per append per column, while a re-encode buffers
  `cache_bytes_per_column` (8 MiB default, `rust/lance-encoding/src/encoder.rs:293`) per column
  before cutting a page. The debt is invisible until a reader pays per page. Measured on Lance
  12.0.0 against S3-compatible storage, on an append-heavy table compacted with `TryBinaryCopy`
  across v7-v11: a take paid roughly one metadata GET per page, so a single-row lookup cost
  ~47,000 GETs; after a re-encode (93,937 pages -> 1,905 on the largest table) it cost ~700, a
  read path went from 30-38 s to 2.7 s, and live data shrank ~12%. The per-page cost matches the
  pre-#7465 `StructuralFieldScheduler::initialize` (Part A, v13-v14), which initialized every
  page with its own request. *Not explained by code:* that function is identical at `v11.0.0`
  and `v12.0.0` (`rust/lance-encoding/src/encodings/logical/primitive.rs:4407-4441` at
  `v12.0.0`), so what made 12.0.0 surface the cost is unidentified - the field attribution to a
  v12 reader change is unverified. v13's #7465 fixes the read side (measured ~14 GETs on the
  unrepaired layout), but the layout itself only heals by re-encoding. Detection costs one footer
  read per data file: a re-encoded file's narrowest column holds 1 page, while binary-copied
  append files showed 16-478 pages even in their narrowest column - flag files whose narrowest
  column has >= 16 pages.
- **`file_size_bytes` backfill is cheap on Lance-written stores.** `migrate_manifest` runs at
  every commit and issues one `ObjectStore::size` (HEAD) per data file whose size is unknown
  (`rust/lance-table-runtime/src/commit/migration.rs:48`), in parallel. Lance's own writers set the field at write
  time, so on a Lance-written store the cost is zero; it only bites data files adopted from
  elsewhere. The larger hidden cost in the same area is that **one** fragment missing
  `physical_rows` forces `migrate_fragments` across all fragments.

## Read path and query shaping

- **Freshness is poll-only, and polling is cheaper than it looks.** There is **no `subscribe`,
  `watch`, or version-notification API anywhere in the workspace** (re-checked at
  `v17.0.0-beta.4`) - a reader that must see new commits polls, full stop. The good news is the
  cost model (read at `v14.0.0-beta.14`): `Dataset::checkout_latest()`
  (`rust/lance/src/dataset.rs:645`) on an **unchanged** version costs
  a single list/head and does **not** re-read the manifest body, so a ~100 ms poll interval is
  affordable even remotely; you only pay manifest decode when the version actually moved. Budget
  for the changed case, not the steady state. The only alternatives are in-process
  `lance::dataset_events` tracing (same process only) and MemWAL's `WalTailer` (cross-process, but
  only for MemWAL tables - and see the parallel-stack caveat in section 10).

- **A latent timezone smell in scalar-index coercion - worth knowing, not currently a bug.**
  `safe_coerce_scalar`'s same-unit arm is
  `DataType::Timestamp(TimeUnit::Microsecond, _) => Some(value.clone())`
  (`rust/lance-datafusion-exec/src/expr.rs:445`, unchanged at `v17.0.0-beta.4`): when the literal's
  time unit already matches the column's, it returns the literal **unchanged, discarding the
  target timezone**. The other-unit branches clone the timezone correctly. At the pinned
  `datafusion-common` 55.x this is harmless: tz-aware `>=` and `<` predicates over a `us` column in
  UTC and America/New_York returned the full-scan counts through both ZONEMAP and BTREE (run on 15.0.0
  and 17.0.0b4). A DataFusion that makes `ScalarValue::partial_cmp` timezone-aware would turn this
  into silently-pruned zones.

  **Field report, older pin, does not reproduce on 15.0.0 or 17.0.0b4:** this has been observed firing as a real
  bug rather than a latent one - `ScalarValue::partial_cmp` across mismatched timezones returned
  `None`, so `>=`/`<=` were all false, every zone was pruned, and a tz-aware
  `Timestamp(us, "UTC")` column returns 0 rows in *both* directions. It is unescapable from the
  caller: a naive literal, an explicit `+00:00`, `cast(...)`, and
  `arrow_cast(..., 'Timestamp(us,"UTC")')` all return 0, because DataFusion normalizes the
  literal to the column's unit before pushdown and lands in the same-unit arm. The three ways
  out, in increasing order of pain: **drop the index** (the only one that does not rewrite
  data), migrate the column to `Timestamp(us, None)`, or fork the workspace via
  `[patch.crates-io]`. If you see a tz-aware timestamp predicate under-returning on a
  ZoneMap-indexed column, check this first - and pin your DataFusion.
- **A bare `Ne` predicate hits a slow path; And it with `IsNotNull`.** *(Observed on a Lance
  7-10 pin, not re-verified at v12 - treat as a thing to try, not a documented behavior.)* A
  `!=` filter carrying no `IsNotNull` conjunct ran 59.5 s; And-ing `IsNotNull` on a **narrow**
  column brought the same query to 7.35 s (~8x), and a related query went 130 s -> 12-17 s.
  This is distinct from the known "no per-column null metadata" cost below. The companion lever
  from the same investigation: when two columns are written together, filter on the narrow one
  rather than the fat one - swapping `embedding_model IS NULL` for `vector IS NULL` took a scan
  from 1.2 GB read to 149 KB.
- **Answer metadata questions from the manifest, never from a column scan.**
  `count_rows("col IS NOT NULL")` reads the entire column (Lance keeps no per-column null
  metadata to short-circuit it) - on a wide text column that was ~133 MB of reads per
  call. "Does this dataset have embeddings?" is answered by index presence in the
  manifest, not by `IsNotNull("vector")` (measured 6.8-44 s per call on S3). Cache counts
  that only change on ingest.
- **A small `LIMIT` does not bound I/O on an unfiltered scan.** Measured on 12.0.0 against
  S3-compatible storage: an unfiltered `scan(id) LIMIT 3`, used as a cheap existence check, cost
  470-650 requests and 60-110 MB (~3 s) for 3 rows, and removing it cut the enclosing operation's
  median from 7.47 s to 5.47 s. Readahead schedules whole pages across many files before the limit
  stops the stream, and after a re-encode each file's `id` column was one multi-megabyte page -
  the flip side of the tiny-page fix above: bigger pages make tiny reads cost more per page.
  **Fixed upstream in v13.0.0** (#9344, "prune V2 LIMIT/OFFSET scans by live row counts;
  measured 2026-10-13 on a 128-fragment fixture, 12 vs 13 pins, local + `shared-memory://`
  stores): on 12 the limit pushdown returns `None` for any stable-row-id dataset, so the scan
  planned all 128 fragments and read-ahead fanned 88-355 GETs across 48-127 files; on 13 the
  plan prunes to 1 leading fragment from manifest live-row counts (deletions included) - 4-5
  GETs, one file, ~4.5 KB, deterministic, identical scan results. The application-side
  workaround (restricting the check to one fragment) is unnecessary on 13. Confirmed on a real
  S3-compatible store (2026-10-13, ~4.9M-row table, warm process): 119 GETs / ~79 MB per probe on
  12, 1 GET / ~3 KB on 13. Same root as the
  "Lowering `batch_size`" caveat: the page, not the row, is the unit of I/O.
- **Scalar and JSON indexes accelerate `WHERE` pushdown only.** A `GROUP BY
  json_get_string(col, 'name')` or a join key extracted from JSON evaluates the
  expression per row with no predicate to push down - the whole fat column ships over the
  network. Materialize hot JSON fields as narrow native columns (indexed if selective):
  this took the flagship analytics queries from >30 s timeouts on S3 to 8.5-24 s, and
  35x/14x faster locally.
- **A fat column co-located with narrow rows defeats late materialization.** Even a
  selective predicate over the narrow columns pays the fat column's page I/O when the
  rows interleave on the same pages. Keep wide payload columns out of tables you scan
  analytically, or split the hot fields out.
- **Substring search over an unindexed column is a full scan** - a BTree cannot serve
  `LIKE '%needle%'`. The official substring answers are the NGRAM index (for
  `contains()`) and the FM-Index (v8+, exact-byte only, segmented, no BM25 ranking).
  Until one is built, narrow the scan with indexed/materialized predicates first. Two
  constraints decide which index is even possible: NGRAM requires a `Utf8`/`LargeUtf8` column
  and rejects `LargeBinary` outright, and NGRAM lowercases and ASCII-folds both sides while
  FM-Index matches raw bytes - so the two return different result sets for the same needle
  (`indexes.md` section 11.2). Do not benchmark one against the other without checking
  that they are answering the same question.
- **Tune a slow vector query before rebuilding the index.** `nprobes` (IVF partitions searched)
  and `refine_factor` (candidates re-ranked against full-precision vectors) are query-time
  parameters that trade latency for recall with no reindex
  (`docs/src/quickstart/vector-search.md:107-109`). Sweep those first; a rebuild with different
  build-time parameters is the expensive last resort. Related trap: `approx_mode="fast"` does
  not reliably mean ACORN ran - it is skipped when the prefilter mask passes all rows, leaves
  under 10% (through `v15.0.0`), or from v16 (#11612) when scoring the surviving rows is estimated
  cheaper than the graph walk. A null result from that flag may mean the path was never entered.
- **Scalar-index pushdown does not wait for scale.** The planner emits a `ScalarIndexQuery`
  whenever the index exists, with no row-count or selectivity heuristic anywhere in the
  expression module - the plan for four rows and for two thousand is identical. Useful in both
  directions: a small table does benefit from a scalar index, and an unwanted index scan will
  not "optimize itself away" on small data.
- **`Dataset::versions()` is not a metadata lookup.** It shows up in access logs as reads of
  historical manifests (Write path, above). Use `version()` / the current manifest for "what
  version am I on"; reserve `versions()` for genuine history browsing, and never put it on a
  hot path or a health check.
- **A bitmap index does not serve prefix `LIKE`; it falls back to a scan.** `col LIKE 'prefix%'` with
  only a BITMAP index works but scans the column: the planner is built `without_like_prefix`
  (`rust/lance-index/src/scalar/bitmap.rs:3573-3577`, #7351; run on 15.0.0 and 17.0.0b4). Older pins
  failed with "LIKE prefix queries are not supported for bitmap indexes". If you need both set
  membership and prefix matching on one column, a bitmap index alone is the wrong choice.
- **FTS prewarm is all-or-nothing on RAM by default, and the decoded index dies with the
  process.** `prewarm_index` on an inverted index makes the whole posting set resident; one
  deployment warmed FTS with a single synthetic query instead, because full prewarm had blown its
  RAM budget. Rust callers can pass `PrewarmOptions::Fts(FtsPrewarmOptions::new().best_effort())`
  to `prewarm_index_with_options`, which drops the requirement that the full working set "remain
  resident when the operation completes" (`rust/lance-index/src/traits.rs:78-121,315-317`); Python's
  `prewarm_index` exposes only `with_position` and `index_segments`. The cost being avoided is
  real: postings decode on a cold first FTS query measured 47-300 s against remote storage
  (Lance 11-12). *Reasoning from source, not measured:* the built-in cache backend is in-memory,
  so the decoded index is rebuilt in every new process; the backend trait carries a `CacheCodec`
  for persistent third-party backends and FTS posting lists have one
  (`rust/lance-index/src/scalar/inverted/cache_codec.rs`), but Lance ships no disk tier. What runs
  in production instead: caching the raw `_indices/<uuid>/` files on local disk through a
  `WrappingObjectStore`. Index files are immutable and UUID-addressed, so a hit is always
  correct - it removes the fetch, not the decode.
- **A blob column in SQL is a `{position, size}` struct descriptor.** Any cast or text
  operation on it surfaces as an opaque planner error (`Unsupported CAST from Struct(...) to
  Utf8View`) with nothing pointing at blobs as the cause. Read blob payloads through the blob
  APIs (`read_blobs` / `read_blob_ranges` / `take_blobs`) or
  `scanner(blob_handling="all_binary")`, not through SQL projection.

## Version-specific behavior (verify on your exact pin)

Same API, different behavior across majors - each of these was discovered in production,
not in release notes:

- **Lance 7.x: `optimize_indices` with `append()` silently full-rebuilds scalar
  (BTree/bitmap) indexes** - the O(delta) delta-segment path only works on v8+. On 7.x
  every fold rescans the whole indexed column.
- **Lance 7.0.0: incremental inverted-index (FTS) merge is broken twice over** - a
  token-id out-of-bounds panic once 4 delta segments accumulate, and an
  empty-delta-segment codec mismatch (`VarintDelta` vs `Fixed32` defaults) that poisons
  every subsequent merge. Consolidate by full rebuild (`create_index` with
  `replace=true`) instead of merging, and guard folds so an all-null tail never creates
  an empty segment.
- **Lance 7.x: `defer_index_remap=true` (Fragment Reuse Index) panics when combined with
  stable row IDs.** They are alternative solutions to the same problem - pick one. (v9
  rejects the combination cleanly.)
- **Stable-row-id datasets: `COUNT(*)` cannot use count pushdown before v9** (fixed
  upstream in PR #7360) - every count is a full scan plus a WARN. Don't count on the hot
  path; silence the warning with a scoped log directive, not a blanket mute.
- **`v8.0.0-rc.2` renamed the FM-Index proto message** (PR #7397), making FM indexes built by earlier v8
  pre-releases unreadable. Treat any Lance major bump as an index-lifecycle event:
  re-validate fold, merge, compaction, and count behavior end-to-end on the exact pinned
  version rather than trusting API presence.
- **13 -> 14 on stable-row-ID tables: one slow fold, then slow old readers.** The first index fold
  with unindexed rows rebuilds each legacy BTree from a full scan, once (measured on an S3-compatible
  store with about 9.4M indexed rows: 36 s on a 16-core desktop, 71-78 s on a laptop, 0.4-0.8 GB peak). A v13 reader stays correct but
  scans: full-text search with row hydration went 4.4 -> 40.8 s, lookup by id got 4.3x slower. Upgrade
  readers in the same sitting. In return v14 full-text queries read 64% fewer bytes at p50 (1.04 -> 0.37
  MB) with more requests (20 -> 28), and compaction, which now remaps those BTrees, took about 50%
  longer while total maintenance time stayed within noise.
- **A Lance major bump does not imply a redesign - or a small blast radius.** The major is
  bumped automatically by `ci/publish_beta.sh` on any `breaking-change`-labeled PR, so v9 -> v10
  is the *same dev line* renamed. Read the labeled PRs, not the version delta: v10's four are
  the blob null-selection change, the cache-key change, the compaction remapper signature, and
  the MemWAL rename.
- **v10 cold-misses every cache once.** Cache keys became opaque BLAKE3 digests with no legacy
  fallback (PR #7878), so the first run after upgrading re-populates warm and persisted caches
  from scratch. Expect one slow window; do not chase it as a regression.
- **v10 changed blob API return types to `Optional`** (PR #7903). Code that zipped blob results
  positionally against its inputs was already wrong whenever a null blob appeared (results were
  omitted, not `None`); after v10 it will not compile in Rust, and in Python it silently starts
  yielding `None` entries. Audit blob call sites as part of the bump.
- **v10 may reject a caller's "table not found" assumption.** The directory namespace no longer
  reports transient storage failures as `TableNotFound` (PR #7931) - a create-or-open path that
  treated that error as "absent" could previously overwrite a live table on a 503, and now sees
  `Throttling` / `ServiceUnavailable` / `Internal` instead.
- **crates.io carries finals and patches only, and a git tag is not a crate.** The newest
  published crate is `lance 15.0.0` (2026-11-30), after `14.0.3` (2026-11-15). The `v14.0.0` git tag
  never reached crates.io, so the Rust floor of the v14 line
  is `14.0.1`. Every beta and rc (`v16.0.0-rc.3` included) exists as a git tag with no crate.
  Pinning one means a git dependency, which also means no crates.io yank signal if it turns out
  bad.
- **Do not assume a given major shipped a final.** The auto-bump has now fired on **ten
  consecutive dev lines**, and *none* of `v7.2.0`, `v8.1.0`, `v9.1.0`, `v10.1.0`, `v11.1.0`,
  `v12.1.0`, `v13.1.0`, `v14.1.0`, `v15.1.0` or `v16.1.0` was ever released; some got
  betas, some only a `release-root/X.Y.0-beta.N` tag. `v12.0.0` through `v15.0.0`
  **did** ship finals (2026-09-17, 2026-10-07, 2026-10-26, 2026-11-30). Finals are cut on stabilization
  branches, so "not an ancestor of `main`" is normal and not a sign the release is unofficial.
  "Upgrade to the latest major" is still not a valid plan without checking which majors actually
  have finals - as of `v17.0.0-beta.4` that is `v15.x` and below (v16 is at `v16.0.0-rc.3`).
- **The `stable` -> 2.2 default broke default-param writers on v12 and silently moved
  benchmarks.** On 12.0.0, a dataset writer resolving the default format rejects any legacy
  blob-marked column: "Legacy blob columns (field metadata key ...) are not supported for file
  version >= 2.2" (`rust/lance/src/dataset/write.rs:1825` at `v12.0.0`). `v13.0.0` (#9459) makes
  dataset writers convert that input instead - "With `data_storage_version >= 2.2`, dataset
  writers convert this input to Blob v2" (`references/docs/guide/blob.md:836`) - and only
  lower-level file writers still reject it (`:896-897`). Separately, any bench or test built on
  `WriteParams::default()` changed file format at the 2.2 switch with no diff of its own, so
  numbers taken across that boundary compare two formats, not one change. Pin
  `data_storage_version` in anything you benchmark.
- **v12 row-id readahead raises transient heap on stable-row-id scans - a plateau, not a leak.**
  #8747 added a per-stream readahead, `ROW_ID_READ_AHEAD_ROWS = 64 * 1024`
  (`rust/lance-table/src/utils/stream.rs:856`, unchanged at `v17.0.0-beta.4`), gated on stable
  row ids. Five idle-host reruns on 12.0.0 measured **+11% to +23%** peak heap per query against
  11.0.0, small in absolute terms (~16.6 -> 20.4 MiB). The field analysis attributes it to each
  row-id decode rounding up to a 512 KiB chunk that zero-copy Arrow slices keep alive, multiplied
  by concurrent streams - reasoning, not separately measured. Re-baseline memory alerts across
  the bump rather than chasing a leak.
- **v12.0.0 -> v13.0.0 was a clean, measurable win for a remote-store reader.** The setup was a
  Rust application on about ten lance crates, file format pinned to 2.1, stable row ids, and a
  ~5M-row table on S3-compatible storage. No code change was needed to compile. Read output was
  byte-identical on 9 probes. A mixed-version round trip on a server-side copy was safe: v13
  synced and optimized, v12 read and wrote on top, and v13 re-read identically. On the same host:
  - Warm per-query request counts fell everywhere: FTS 36 -> 14, point get 39 -> 16 GETs
    (4.7 -> 0.9 MB), search 211 -> 155.
  - Cold point get: 6.29 -> 5.14 s median over 20 interleaved runs, peak RSS 580 -> 498 MiB.
  - Search peak memory fell 37%. One query-growth scenario's peak heap rose 12 -> 19 MiB, a
    per-query peak, not retained memory.
  - End-to-end one-shot read including a `LIMIT` freshness probe: 732 GETs / 85.9 MB / 6.71 s
    -> 89 GETs / 3.8 MB / 4.79 s. The probe alone went from 417 range reads across 108 files to
    4 GETs from one file - #9344's LIMIT pruning (Read path).

  The two upgrade notes it did need were cleanup's new non-fatal deletes (Index maintenance) and
  the per-execution memory pools (Part A, v13-v14). The 2.1 pin also had to stay explicit, since
  v13 would convert a legacy blob column to Blob v2 at 2.2.
- **v11 changes fragment-id semantics** (PR #8206). Overwrite no longer restarts ids at 0, and
  any commit producing duplicate ids is now rejected. Two audit items on a bump: code that reads
  a fragment by a hardcoded id after an overwrite, and any dataset written by Lance 0.16 or
  earlier that may already contain duplicate ids - those still read but can no longer be
  committed to, so a long-lived store may become read-only at exactly the wrong moment.
- **v11 changes HNSW graphs** (PR #8188): `m < 4` is now rejected, the persisted level layout was
  corrected, and greedy descent stops before level 0. Recall and latency both move. Re-baseline
  vector benchmarks across this bump rather than comparing to pre-v11 numbers.
- **v11 shrinks reported cache sizes** (PR #8159) without shrinking the cache - shared
  `Arc`/Arrow allocations are no longer double-counted per entry. An alert keyed on
  `LanceCache::deep_size_of()` will look like a sudden drop in cache utilization.
- **`lance.json` columns took a logical/physical roundtrip in `compact_files` until `v15.0.0`.**
  Through v14 (and up to `v15.0.0-beta.10`) compaction scanned JSON columns to `arrow.json` text and
  re-encoded them on write, benign only while the stored bytes were genuine JSONB. The compaction
  pipeline moved to `lance-table-runtime` (#11458) and reads fragments directly
  (`rust/lance-table-runtime/src/optimize/reader.rs:269`); on 15.0.0 and 17.0.0b4 the stored bytes came
  out of `compact_files` unchanged, invalid JSONB included. The durable rule stands: **never write
  plain UTF-8 JSON text into a
  column tagged `lance.json`** - encode JSONB, and let Lance own the representation. Compaction will
  not repair it.

## Benchmarking traps

Each of these produced a wrong conclusion that shipped or nearly shipped:

- **Copy-then-optimize measures `IndexCreate`, never the incremental fold.** To measure
  fold cost: build indexes first, append a small tail, then optimize. An
  always-compact profile also masks the fold signal with compaction noise.
- **Layout debt stays invisible until a new reader version charges for it - and a store your
  own experiments reshaped is not the production layout.** The binary-copy tiny-page layout
  (Index maintenance) accumulated for months at no visible cost, then surfaced as GET storms on a
  12.0.0 upgrade; the regression was in no reviewed diff. The first diagnosis blamed per-request
  latency on the copied prefix, which the page-count analysis later disproved, and a fix first
  validated on a test copy that earlier experiments had already rewritten looked better than it
  would on production. Benchmark on a fresh server-side copy of the real store, re-measure
  long-lived stores (not only fresh fixtures) on every major bump, and read pages-per-column
  from file footers before trusting a before/after.
- **A/B on the same warm cache state.** Index/rowmap caches are keyed by store URL; a
  freshly cloned store URL always cold-starts (tens of seconds) and looks exactly like a
  regression. Compare binaries against the same URL, and separate cold from warm runs.
- **Measure memory after the first vector query, at production scale.** The IVF index
  loads lazily on first vector query and stays resident: an FTS-only idle of ~564 MiB
  became ~1,365 MiB after one vector query on a 2.2M-row corpus. Cold or FTS-only numbers
  understate steady-state RSS by ~2x.
- **Benchmark write paths end-to-end including `optimize_indices`.** Freshly written
  fragments are unindexed; different write strategies leave different fragment counts,
  so the maintenance cost differs even when the write cost looks identical.
- **Attribute wins to the metric you actually gated.** Per-sync wall time is dominated by
  compaction and index-append variance (single index-appends spiked 40-70 s); a change
  that reduces cleanup walks by 87% may not move wall time at all. Use paired
  before/after rounds to separate store-latency noise from the change under test.
- **One run per side is not an A/B on a remote store.** A single-run v12 vs v13 comparison put
  `cleanup_old_versions` at 1.2 s vs 3.8 s, which looked like a regression from #9414's new
  delete path. A 4-pair interleaved A/B on one host measured 1.34 s vs 1.47 s, flat. A
  same-machine A/B of the same binary also swung 30-40% between passes, so nothing under ~20%
  was visible without many interleaved runs and medians. Cross-host pairs compare only request
  counts, never latency.
- **Request counts from a live store drift with store state.** Two runs of identical code about 50
  syncs apart (on two hosts, which request counts should not depend on) moved per-query GET
  counts 119 -> 121 and 27 -> 39. A store digest that hashes the
  URL does not identify a snapshot, so a "deterministic" count claim needs a frozen server-side
  copy. Capture the old version's read baseline before the new binary first writes to the real
  store: a new writer's commits change what the old reader would measure.
- **An in-process S3 mock cannot validate OCC.** Mock servers backed by a local filesystem
  typically implement conditional PUT as check-then-write, with a real race window between the
  existence check and the write, so two concurrent `PutMode::Create` calls can both succeed and
  the last one wins. Real S3, R2, GCS, and Azure do this atomically. A concurrency test that
  passes against such a mock proves nothing about commit safety - run OCC tests against a real
  conditional-put store, or against `s3+ddb://`.
- **`memory://` sharing is session-scoped, and the scoping is not what the URI suggests.**
  `MemoryStoreProvider::new_store` mints "a fresh in-memory object store for each call"
  (`rust/lance-io/src/object_store/providers/memory.rs:14`), but the registry caches by
  `(prefix, params)` with weak refs and the memory provider returns the **constant** prefix
  `"memory"` (`memory.rs:83`) - so within one `Session` *all* `memory://` URIs collapse to one
  cache key and two opens return the same store, whatever path you wrote in the URI. Across
  sessions they share nothing, because `Session::default()` builds a new `ObjectStoreRegistry`
  (`rust/lance/src/session.rs:808-813`), and `ObjectStore::memory()` bypasses the registry entirely
  (`rust/lance-io/src/object_store.rs:1548`). Both halves are test-isolation traps: distinct
  `memory://` paths in one session are *not* isolated from each other, and the same
  `memory://` path in two sessions is *not* shared. Use **`shared-memory://`** when you actually
  want a cross-session in-memory store - that scheme exists precisely because "`memory://` mints
  a fresh `InMemory` per `new_store` call"
  (`rust/lance-io/src/object_store/providers/shared_memory.rs:42`).
