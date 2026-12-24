---
name: lance-format
description: Deep reference for Lance v17 columnar format, its Rust crates, and pylance - file encodings, table format, indexes, schema evolution, time travel. Use when building on the Lance crates or reading .lance datasets, not the LanceDB product.
metadata:
  version: "0.23.0"
  categories: "development, integrations"
  topics: "lance, columnar-format, vector-search, rust, lakehouse"
  upstream: "lance-format/lance@v17.0.0-beta.4"
  openclaw:
    homepage: https://github.com/tenequm/skills/tree/main/skills/lance-format
    emoji: "🗄️"
---

# Lance v17 reference

Lance is an open columnar format for multimodal AI - "a columnar data format that is 100x
faster than Parquet for random access." It is not one format but a stack of interoperating
specs: a **file format**, a **table format**, **index formats**, **catalog specs**, and a
**namespace client spec**. The Rust workspace at `lance-format/lance` implements all of them
plus Python (`pylance`) and Java bindings.

This skill tracks **`v17.0.0-beta.4`** (the `lance-format/lance` git tag), the current
development frontier; **`v15.0.0`** is the stable pin, released 2026-11-30. v16 is at `v16.0.0-rc.3`.
Where a fact differs on the stable pin, the text says which release it starts in. Pin against tags,
not `main`.

Three layers of reference, load what the task needs:

- **The deep reference** - any concrete schema, parameter, proto, or constraint. Split by topic:

  | File in `references/` | Covers | Sections |
  |------|--------|----------|
  | `format-file.md` | What Lance is, the crates, file format, data types | 1-4 |
  | `format-table.md` | Dataset layout, manifests, fragments, schema evolution, versioning/tags/branches, row IDs, transactions + OCC, MemWAL | 5-10 |
  | `indexes.md` | Vector / scalar / FTS / geo indexes, distributed builds | 11-12 |
  | `ops.md` | Object store, capability matrix, source map | 13, 15, 16 |
  | `changelog-v7-v17.md` | The full v7 -> v17 delta | 14 |

  Cross-references written as "section N" resolve through `references/lance-reference.md`.
- `references/performance.md` - ALL performance guidance. Part A routes to the official text and
  adds the source-derived changes upstream has not documented; Part B is field-verified
  remote-storage practice. Load for any performance, tuning, maintenance-cost, or "why is this
  slow" question.
- `references/docs/` - a **verbatim mirror of the official docs** (`docs/src` at the tracked
  tag): every guide, quickstart, and format spec, unedited. Load when you need the full official
  text. Directory map below.

`references/maintenance.md` covers refreshing this skill against a new upstream tag. Upstream
also ships agent skills in its repo, `skills/lance-table-maintenance/` (#9610) and
`skills/lance-user-guide/`; this skill stays the format reference.

## Lance vs LanceDB

These are two different things and conflating them produces wrong answers.

- **Lance** - the format and engine. The `lance-format/lance` repo; the `lance` /`lance-*`
  Rust crates; `pylance`. It gives you datasets, the file/table format, indexes, commits,
  scans. Consumed directly by DuckDB, Polars, Ray, Spark, PyTorch, DataFusion, or your own
  Rust/Python code. **This skill is about Lance.**
- **LanceDB** - a separate database *product* (`lancedb/lancedb`) built on top of Lance. It
  adds a query-builder API, an embedding registry, rerankers-as-API, multi-language SDK
  parity, and managed Cloud / Enterprise tiers. Not covered here.

**The wider ecosystem** (separate repos, own version lines, none covered here): Flink streaming
writes (`lance-flink`), PostgreSQL reads via `pglance`, read-only Apache Doris queries, a Cypher
graph engine (`lance-graph`), a dataset browser (`lance-data-viewer`), agentic context management
(`lance-context`), C/C++ (`lance-c`) and Go (`lance-go`) bindings, and namespace catalogs for Hive, Polaris, Gravitino, Unity Catalog, AWS Glue,
Iceberg, BigLake, Dataproc and OneLake.
The canonical docs site is **`lance.org`**. Generated per-language SDK docs live at
`lance-format.github.io/lance-python-doc` for Python and
[javadoc.io](https://www.javadoc.io/doc/org.lance/lance-core/latest/index.html) for Java - the
matching `lance-format.github.io/lance-java-doc` path 404s.

Linking the `lance` crate in `Cargo.toml` means you are using Lance directly - use this skill.
For LanceDB internals, the storage layer underneath is still Lance, so this skill remains the
authority for the format itself.

**The wrapper can hide format features.** LanceDB leaves stable row IDs off unless `storage_options`
sets `new_table_enable_stable_row_ids` to `"true"` (LanceDB Python 0.26.0, Rust and Node 0.23.0 on); it is not a named
`create_table` argument, so it is easy to miss. If a format-level capability matters to your design,
check how the wrapper exposes it before assuming the format settles the question.

## The crate workspace

29 crates under `rust/` plus `lance-protos` (27 plus it at `v15.0.0`). **`lance` is the public entry
point** - `Dataset`, scanner, indexes, commits; everything else (`lance-table`, `lance-file`,
`lance-encoding`, `lance-index`, `lance-io`, `lance-core`, `lance-datafusion`, `lance-linalg`,
`lance-namespace*`, ...) is a layer beneath it. `lance-table-runtime` (v15) opens, reads, writes and
commits tables without DataFusion. Edition 2024.

| Line | arrow | datafusion | pyo3 | MSRV | Python |
|------|-------|------------|------|------|--------|
| v16, v17 | 59.2 | 55 | 0.29 | 1.98.0 | 3.11+ (#12428) |
| `v15.0.0` | 59.2 | 55 | 0.29 | 1.95.0 | 3.10+ |
| v14.0.x | 58 | 54 | 0.28 | 1.94.0 | 3.10+ |

Full table with roles, versions, and every workspace dep in `references/format-file.md` section 2.

**Build prerequisites differ by line.** From `v15.0.0` (#10216) a default Rust build never invokes
`protoc`. Through v14 six crates compile protobufs in `build.rs`, so every consumer needs a real
`protoc` (or the `protoc` cargo feature); a toolchain-manager shim can fail there because build scripts
run outside the project's pin file - point `PROTOC` at a real binary. The default features pull in nine
storage backends; trim `default-features` when you do not need them.

**If you depend on anything below `lance`, expect moves.** v11 deleted `lance-encoding::version`
with no re-export (`LanceFileVersion` and `ConcreteFileVersion` live in `lance-file::version`),
removed `lance_io::encodings`, and gave each format its own `versions/v2_{0,1,2,3}` module
(#8020-#8026). The transaction code moved to a `rust/lance-table/src/transaction/` module tree
(#8053/#8054/#8056); a `lance::dataset::transaction` shim still re-exports `Operation`,
`Transaction`, `TransactionBuilder`, `RewriteGroup` and `UpdateMap`. v14 and v15 removed the
`lance-linalg` batch distance functions (#10086, #10088) and `PlannerIndexExt` (#10251); v15 also merged
`lance-arrow-scalar` / `-stats` into `lance-arrow` (#11294) and moved the R-tree to `lance-geo` (#10579).
Section 2.1.

## File format versions

The file format carries a single major.minor version. `data_storage_version` is set per dataset
at creation - but since `v12.0.0` it is **no longer fixed once the dataset exists**. It is the
*default* for writes that omit a target: "Create and overwrite establish this default; append,
update, merge-insert, and compaction do not change it." An existing V2 dataset can take `"2.0"`,
`"2.1"`, `"2.2"` or `"2.3"` per operation without rewriting its other files (#8582-#8585), so one
dataset can hold data files at several exact V2 versions. **V1 and V2 still cannot be mixed.**
Section 3.

| Version | Status | Notes |
|---------|--------|-------|
| `0.1` (`legacy`) | deprecated | Original format. The docs call it "no longer writable", but the code still writes it; since v15 creating a dataset on it logs a removal warning (#9476) |
| `2.0` | stable | Removed row groups; null support for lists/FSL/primitives |
| `2.1` | previous default | Adaptive structural encodings; better integer/string compression; nulls in struct fields; better nested random access. Was the default from Lance 5.0.0 until `v12.0.0-beta.15` |
| `2.2` | **current default** (`stable`) | Map type, Blob v2, `VariablePackedStruct`, larger mini-blocks. Required for Map and Blob v2 |
| `2.3` | `next`; unstable in code | Planar layout, ALP, AxisDelta, Pcodec, FSST dictionaries, Decimal32/64. #12246 (v16) calls the *spec* stable, but `is_unstable()` and the writer warning still say otherwise. **2.3 files do not cross the v15/v16 boundary in either direction**: most column shapes fail with a hard error. Rewrite them as 2.2 with the release that wrote them |

**`stable` resolves to 2.2** (#8657), which is also the enum `#[default]`, at all three current lines;
`next` resolves to 2.3 and there is no 2.4. The docs only call `stable` an "alias for the default
version", so the code is the authority. Pin an explicit number for deterministic behavior: anything
relying on `WriteParams::default()` silently changed format at the 2.2 switch in v12. Files at 2.0 to 2.2
read both ways across 14.0.3, 15.0.0, 16.0.0rc3 and 17.0.0b4.

Since `v13.0.0` (#9459) legacy blob metadata written to 2.2+ is converted to Blob v2, and a 2.0/2.1
table can append Blob v2 without a rewrite. Blob v2 tiers by size: **64 KiB inline, 4 MiB dedicated**,
packed `.blob` objects between. **From v16 new Blob v2 tables use managed blobs** (bit 14 below).

The release *selectors* (`LanceFileVersion`) are a type distinct from the persisted identity
(`ConcreteFileVersion`). Details in `references/format-file.md` sections 3.1 and 3.6.

## Version landscape

The major is bumped by a bot, not a human: `ci/publish_beta.sh` re-roots at `MAJOR+1` whenever
any PR since the release root carries the GitHub `breaking-change` label. A major bump therefore means
"some labeled breaking change landed", not a redesign. It has fired on **ten consecutive lines** (7.2
through 16.1): the last minor final ever shipped is `v7.1.0`, and a `.1` beta pin is a dead end.

Recent finals: `v12.0.0` (2026-09-17), `v13.0.0` (2026-10-07), `v14.0.0` (2026-10-26) to `v14.0.3`
(2026-11-15), **`v15.0.0`** (2026-11-30). Finals are cut on a stabilization branch (`release/vX.Y`), **not
an ancestor of `main`**: rc tags, a vote, then the final. Fixes reach it as backports, often with **new PR
numbers**, so match a fix by title.

| Major | Its breaking theme |
|-------|--------------------|
| **v17** (current, `v17.0.0-beta.4`) | Row-address vector indexes, opt-in (#11646); missing non-null subfields rejected (#13201); REST ids containing the delimiter rejected (#13411). Net-new: table UUID, FRI on stable row IDs, overlapping deletes rebase |
| **v16** (`v16.0.0-rc.3`) | FTS stores row addresses (#11018); reads confined to the table's own storage (#12429); index minor versions (#11908); 2.3 spec frozen (#12246); Python 3.10 dropped. Unlabeled but bigger: managed blobs by default (#12694), cosine distances halved (#12091, #12295) |
| **v15** (`v15.0.0`, 2026-11-30) | arrow 59 / DataFusion 55 / pyo3 0.29 (#10397); Python classes moved to `lance._dataset.*` (#10602); Transaction V2 (#7954); `IVF_HNSW_RQ` (#10522); row-address Bitmap, LabelList, NGram, RTree, MinHash (#9814, #9858); byte-aware compaction (#10681) |
| **v14** (`v14.0.0` 2026-10-26; `v14.0.3` 2026-11-15) | `ScalarIndexPlugin::load_index` takes `index_version` (#9518); BTree v1 stores row addresses (#9481); 2.3 Planar grammar (#9920-#9922); `lance-linalg` batch fns removed (#10086). Unlabeled: inline transaction moved to manifest field 23 plus `Operation::Unknown` (#9482) |
| **v13** (`v13.0.0`, 2026-10-07) | `WriteParams.file_writer_options` (#9192); lazy page-metadata init with a per-page metadata cache key (#7465); BM25F (#7905); JSON accessor API (#9479); `merge_columns` field ids (#9547); duplicate-pair output (#9551); covering-fields spec split (#9159) |
| **v12** (`v12.0.0`, 2026-09-17) | `WrappingObjectStore::wrap_paginated` (no default); MemWAL `ShardManifestStore` narrowed; `lance-namespace` response objects; predecessor-conditioned external stores; namespace merge-insert key lists; caller-provided Writer / `open_part` removed (#9072); `json_extract`/`json_get` stop routing to JSON indices (#9101). Unlabeled but bigger: `stable` -> 2.2 and the IVF_RQ 5-bit default |
| **v11** (`v11.0.0`, 2026-08-30) | Fragment ids became a dataset-lifetime high-water mark; `lance-file` / `lance-encoding` reorganization; transaction code moved to `lance-table`. Net-new: covering indexes, `merge_insert` `write_mode`, row-address prefilter |
| **v10** | Blob APIs preserve null selections; cache keys became opaque BLAKE3 digests; async `create_remapper`; MemWAL renamed generation -> SSTable. Net-new: sparse structural pages |
| **v9** | Python 3.9 dropped; FTS creation takes `block_size` (#7466) and defaults to on-disk format v2. Net-new: data overlay files (unstable, env-gated), `lance-index-core` |
| **v8** | All index builds unified onto one segment-based lifecycle; `alter_columns` fails fast when casting an indexed column (#7158). Net-new: FM-Index, `lance-derive`, multi-bit IVF_RQ, `approx_mode`, TOS + GooseFS |
| **v7** | Object-store access scoped to a dataset base (#6647). Net-new: `lance-select` (v7.1.0) |

**`v15.0.0` is the stable pin** on GitHub Releases, crates.io and PyPI. crates.io carries **finals only**
(`14.0.0` never reached it, so the v14 floor there is 14.0.1), so a beta or rc pin means a git
dependency; beta and rc wheels are on fury.io (`https://pypi.fury.io/lance-format`), up to
`pylance-17.0.0b4`. Java prereleases are on `https://maven.lance.org` since v16 (#11675).

Full per-tag deltas with every PR citation: `references/changelog-v7-v17.md`.

## Manifest feature flags

A reader or writer refuses a manifest that sets a bit it does not support. The supported set is
`FLAG_UNKNOWN - 1` minus whatever the build masks out, so **the docs table is not the authority -
`rust/lance-table/src/feature_flags.rs` is**. Bits 0-6 are long-standing. `FLAG_UNKNOWN` moved
`1 << 14` (v13.0.0) -> `1 << 18` (v14) -> `1 << 23` (`v15.0.0`) -> `1 << 26` (v16) -> `1 << 27` (v17):

| Bit | Flag | Status at `v17.0.0-beta.4`, and since when |
|-----|------|-----------------------------|
| 6 | data overlay files | Release builds refuse it unless `LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES` is set |
| 7 | `FLAG_COVERED_INDEX_METADATA` | Supported since v11 final (#8535) |
| 8 | `FLAG_MIXED_DATA_FILE_VERSIONS` | Supported since v12; sticky; a half-set manifest is a hard error |
| 9 | `FLAG_FRAG_REUSE_WITH_STABLE_ROW_IDS` | Supported since v17 (#12749); v13 to v16 release builds refuse it |
| 10 | `FLAG_FRAGMENT_REUSE_INDEX` (tagged FRI) | Supported since `v13.0.0` (#9420); sticky |
| 11 | `FLAG_SPILLED_ROW_LINEAGE` | Supported since v14; opt-in via `lance.row_lineage.spill=true` |
| 12 | `FLAG_FRAGMENT_TREE` | Reserved, refused; the spec exists (#9060) |
| 13 | `FLAG_INDEPENDENT_COVERING_FIELDS` | Supported since `v15.0.0` (#10662) |
| 14 | `FLAG_MANAGED_BLOBS` | Sticky. Opt-in via `lance.blob.managed` in v14 and v15; **default for new Blob v2 tables since v16** (#12694) |
| 15 | `FLAG_NON_REUSABLE_FIELD_IDS` | Writer-only, sticky, opt-in (#8658; at creation since v16, #11628) |
| 16 | `FLAG_ZONE_WRITE_SEEDS` | Sticky; since `v15.0.0` only with `lance.zone_write_seeds.version = "1"` (#11433) |
| 17 | `FLAG_OBJECT_METADATA` | Writer-only, v15: clustering or nonempty fragment/index metadata (#10383) |
| 18 | `FLAG_ROW_ADDR_INDICES` | Writer-only, v15 (#10352): fences older writers off row-address indexes |
| 19 | `FLAG_INLINE_DELETIONS` | v15 (#10164): deletion vectors stored in the manifest |
| 20 | `FLAG_LOCAL_FRAGMENT_ALIASES` | Supported since v16 (#11280) |
| 21 | `FLAG_DELETION_FILE_PATHS` | v15 (#10914); the writer bit is sticky |
| 22, 24 | B-tree key layout, index feature flags | Reserved, refused |
| 23 | `FLAG_DECIMAL32_AND_DECIMAL64` | v16, file version 2.3 only; sticky |
| 25 | `FLAG_INDEX_MINOR_VERSIONS` | Writer-only, sticky, v16, opt-in. The docs still call it unsupported |
| 26 | `FLAG_TABLE_UUID` | Writer-only, sticky, v17, opt-in at creation (#12523) |

"Sticky" means the bit survives every later commit, so setting it once permanently raises the floor of
the table. **A default write sets none of these** on 15.0.0 or 17.0.0b4 (Blob v2 columns aside), and
15.0.0 reads and writes such v17 tables.

**Mixed-version hazards.**

- **Never let `v15.0.0` compact a stable-row-ID table whose FTS index v16 or later built.** Bit 18 does
  not stop it, the index is left unremapped, and v16/v17 full-text search then returns nothing, with no
  error and full reported coverage (reproduced). Only recreating the index repairs it.
- **Row-address indexes and v13 writers:** a v13 writer can silently damage an index on a stable-row-ID
  table indexed by v14, which has no fence (#10352 is v15). Rebuild; upgrade all writers together.
- **A new Blob v2 table made by v16 is closed to v13 and older for good.** Create it with
  `lance.blob.managed = "false"` if such readers remain. Ordinary Blob v2 writes from
  `v14.0.0-beta.4` to `beta.13` did the same.
- **Do not pin `v15.0.0-beta.1` to `beta.32`** where v14 must read: a default ZoneMap there sets sticky
  bit 16. **Nor `v11.0.0-beta.4` to `beta.17`**: they misread bit 7 and return wrong neighbours.
- Inline deletions (`lance.deletions.inline_max_bytes`) are a one-way migration.

**Covering indexes** (#8535) - `IndexMetadata.covering_fields` names the columns an index *carries*
values for, so a query projecting only those needs no base-table take. Without bit 13 the carried columns
are the trailing suffix of `fields`; with it `fields` holds only keys. FTS `covering_columns` (v16) is the
first builder to use this, and it locks out v14 and older. Section 11.

## What changed in v15, v16 and v17

Unchanged: `CommitConfig.num_retries` 20, `stable` = 2.2, lance-namespace pins (Rust 0.13.0, Java 0.12.0,
Python `>=0.13.0,<0.14`). Transaction ops: **17 on the wire, 18 Rust variants** since `v15.0.0`
(`CompositeOperation`, Transaction V2: opt-in per commit, never written by default).

**Indexes moved to the physical row-address domain** on stable-row-ID tables, one index version at a
time: BTree (v14), Bitmap, LabelList, JSON, NGram, RTree and MinHash (v15), FTS (v4, v16). Vector is v4
behind a test-only v17 switch. Older *readers* skip a version they do not know and scan (a plain-string
full-text query without a column errors). Plain compaction remaps every type except ZoneMap and
BloomFilter (and FM-Index and RTree before v16), which lose coverage until re-optimized.

**`v15.0.0` (stable)**
- Python `Tag`, `Branch`, `IndexFile`, `DatasetStats` and others live in `lance._dataset.*` only (#10602);
  numpy is an optional extra (#11084); `count_rows(fragments=)` raises instead of ignoring it (#11347).
- HNSW default `ef` is floored at 256 (#9073): better recall, 2-3.5x latency. Unknown URL schemes get a
  conditional-put commit handler instead of a blind write (#8773).
- Compaction skips files at 95% of `max_bytes_per_file` (#10681), so byte-capped tables converge.
- `retry_timeout` no longer cancels a commit that already started (#11379); before, a landed update could
  be reported as failed and applied twice. Rust appends can be made idempotent (#11411; Python v16).
- Retention policies (#10306), external scalar index plugins (#10111), `any_element` filters (#10901).
- **`v15.0.0` problems fixed only later:** incremental `optimize_indices` writes wrong codes to **dot
  IVF_PQ** (#12320, repair with `retrain=True`); a nested `merge_insert` join key can overwrite the wrong
  row (#11306); a served namespace can leak storage credentials or escape its root (#11903, #12282,
  #12189); `sort_by()` crashes the interpreter (#12948).

**v16**
- **Read boundary (#12429):** a base in another bucket, account or scheme needs `base_store_params` on
  every open; external blobs with `base_id=0` need
  `read_params={"allow_external_blob_outside_bases": True}`; a remote table never reads local bases.
- **Unrefined cosine `_distance` on quantized indexes is `1 - cos`**, half the old value (#12091, #12295,
  unlabeled): halve hard-coded thresholds and `distance_range`.
- `fuzziness=None` in Python now means automatic, not exact (#12384). `json_extract` equality uses a JSON
  index again (#11651). Default scan read-ahead drops from 2 GiB to 1/32 of the cgroup limit, else 256 MiB
  (#11611). S3 read ceiling 20,000 req/s (#11622).
- New: SQL `hybrid(...)` (vector plus full-text, #11066; there is still no plain ANN in SQL),
  `ORDER BY <btree column> LIMIT k` served from the index (#11124), `plan_splits` for distributed readers
  (#12372), session read memory limit (#10802).

**v17**
- `max_retries=n` is n retries after the first attempt (#12554); through v16, 1 meant no retry.
- Overlapping deletes rebase (#12739) and `defer_index_remap` works on stable-row-ID tables if every index
  stores row addresses (#12749), which a default vector index does not.
- Opt-in table UUID, `write_dataset(enable_table_uuid=True)` (#12523); `evacuate_blob_packs` reclaims
  payloads of deleted rows (#12734); MemWAL stores blobs as managed blobs (#12640).

**Rebuild, rewrite or repair, not just upgrade.**
- 13 -> 14: FTS indexes with `remove_stop_words` (default) or Latin, Arabic, Greek, Russian, Tamil, Korean
  or CJK text (#10045-#10052); also after #9865, #10109, #10003, #10004, #10041, #9768.
- 14 -> 15: FTS indexes merged under stable row IDs before #9872; IVF_PQ built with `accelerator=` (#9755
  cosine, #11199 dot); BloomFilter after #11054.
- 15 -> 16: FTS with `icu` stop words (#11518) or `code` plus `split_identifiers` (#12317); dot IVF_PQ
  (#12320); ZoneMap after a column rewrite plus deferred compaction (#10945, #13344 in v17);
  `listelement` indexes; 2.3 files.
- 16 -> 17: FTS over combining marks (#12775), `index_operators` (#12792) or non-ASCII
  `split_identifiers` (#12857).

Conditions for each in `references/changelog-v7-v17.md`.

**Security:** PyO3 RUSTSEC-2026-0176/0177 are fixed from `v15.0.0` (#10397) and unfixed in every v14 tag.

## Earlier majors in brief

**v14 and v13** - #9482 moved the inline transaction from manifest field 21 to **23** and added
`Operation::Unknown` (no `breaking-change` label). `merge_columns` field ids come from the manifest
(#9547; the bug made merged columns **silently read back as null**). BM25F `CombinedFieldsQuery` (#7905).
Default IVF probing moved unlabeled: #9184 adaptive bounds, #9467, and #9798 `search_effort` (0 to 1,
resolved to 0.5; overrides `nprobes`). Explicit cloud storage options beat env vars (#9719); `main` is the
reserved default-branch alias (#7180); the DataFusion memory pool is 150MB per *effective* partition with
per-execution pools (#9183, #9408). S3 `aws_copy_if_not_exists` defaults to `multipart` from 14.0.1.
Rebuild, rewrite or repair after #9018, #9239, #9394, #9421, #9352, #9203, #9218, #9219, #9573,
#9447, #9176, #9595, #9085, #9760, #9524, #9620, #7706, #9857.

**v13 betas** - `WriteParams.file_writer_options` (#9192, struct literals fail to compile);
**lazy page-metadata init** (#7465): `StructuralFieldScheduler::initialize` takes
`requested_ranges`, and caching moved from per-column `FieldDataCacheKey` to per-page
`PageDataCacheKey`, so **every warm or persisted metadata cache cold-misses** across the upgrade -
the payoff is that "a cold point/range read's metadata IO is invariant to the column's total page
count". The FRI got a versioned on-disk contract (#9136). Java's `lance-namespace` moved to 0.12.0
(#8979). Opt-in resolve cache for `hf://` reads (#9236).

**v12** - mixed data-file versions shipped (#8581-#8584; Python and Java bindings in v13, #8585); `stable` -> 2.2 (#8657); **IVF_RQ
defaults to 5 bits**, ~4.4x the 1-bit index size (#8936; set `num_bits=1` to opt out);
`WrappingObjectStore` implementors must add `wrap_paginated` - "There is deliberately no default"
- and paged listing via `read_dir_page` means walking until the token is `None`, never until a
page comes back short; namespace merge-insert keys have **arity-dependent NULL semantics** (a
composite key's NULL "matches nothing"); `inline_optimization_enabled` flipped `true` -> `false` (#9180).

**v11** - fragment ids are a dataset-lifetime high-water mark (#8206): overwrite no longer
restarts at 0, and datasets with duplicate ids read but no longer commit. `LanceFileVersion` lost
`Ord` (#8027/#8028). `Operation::Project` / `Merge` gained `preserves_nullability` (#8347). The
external-manifest protocol made object storage authoritative (#8499) - a retained ETag makes
readers reject a good manifest with `Manifest e_tag mismatch`. Before v12 (#8101), repeat
`merge_insert` silently duplicated rows on nullable primary keys; remove existing duplicates by hand.
Rebuild HNSW indexes built before v12 (#8834, #9053).

## Performance questions

For anything performance-shaped - slow scans or searches, remote/object-storage cost, index
maintenance cost, memory sizing, version bloat, benchmarking - load
`references/performance.md` first. Part A routes to the official guidance plus the undocumented
source-derived changes; Part B is field-verified practice against S3-compatible storage. The
governing rule stays **minimize remote calls** - fewer commits, fewer scans, fewer round trips -
because that is where the order-of-magnitude wins are. The official **"Tuning remote scans"**
section gives a starting point for cross-region or public-internet access, where the cloud
default of 64 concurrent requests is too aggressive: `LANCE_IO_THREADS=8`,
`fragment_readahead=1`, `batch_readahead=2`, `io_buffer_size=64MB`. It is a legitimate second
move once call volume is already minimized. Through `v15.0.0` a "Throttle error detected" log is not
proof of a rate limit: the AIMD classifier counts any retry-exhausted error as a throttle (fixed in v16,
#12499). Either way the fix is fewer requests, not wider `LANCE_AIMD_*` limits.

**A default `optimize_indices()` does not bound vector segments.** It folds scalar and FTS indexes but
appends a vector segment per call (four 10% appends left five). Pass `num_indices_to_merge` or
consolidate. And `create_index` on too few rows succeeds with nothing indexed: check `num_indexed_rows`.

**AMX-FP16** (#8540) is the one performance change that alters *results*, not just speed: where
it engages, IVF partition assignment becomes **exact instead of approximate**, so recall improves
*and* assignments differ from an older build. It is shape-gated (`float16` + `dot`,
`dimension >= 32`, `num_centroids >= 16`, 32 through v14). `LANCE_DISABLE_AMX=1` disables it and reverts
assignment to the approximate path too.

Two cache facts to know before tuning anything remote: Lance has **no resident data cache** (a
`Session` holds only index and metadata caches, never decoded values, so repeated point reads
re-pay object-store IO), and one `Arc<Session>` shared via `DatasetBuilder::with_session` lets
datasets share it. Cold first search is dominated by paging indexes in - `prewarm_index` is the
remedy, and for FTS it loads the whole inverted index into RAM. #7465 changed the metadata cache
key shape, so the first run after a v13 upgrade re-pays that paging.
v15's `cache_diagnostics()` (#9781) shows what the caches actually hold.

**Layout debt is version-dependent.** Binary-copy compaction of small appends preserves tiny
pages; a reader that pays per page (v12) turns that into tens of thousands of GETs per lookup.
Re-encode append-heavy tables, and benchmark on a fresh copy of the real store - details and
measurements in `references/performance.md` Part B.

**Time travel is not an archive mechanism.** Versions look like free history, but
`cleanup_old_versions` with no arguments removes every version **older than 14 days** (Python
default and `AutoCleanupParams`), and cleanup is part of routine maintenance - so a design that
treats old versions as the durable record loses them on the first pass. Auto-cleanup itself is
**opt-in** (`WriteParams.auto_cleanup` defaults to `None`); once on, an interval of `0` means every
commit, not off. Keep an explicit archive if you need one. The reverse also holds: `delete` alone
does not erase data - old versions, unrewritten fragments, blob packs, and indexes (deletes do not conflict
with index creation) all keep it until rewritten, cleaned up, and rebuilt. Cleanup reports
partial failure in `RemovalStats.failed_deletes` and still returns `Ok` (#9414) - check it where
completeness is a contract.

## Official docs mirror

`references/docs/` mirrors `docs/src` of `lance-format/lance` at the tracked tag, verbatim -
63 markdown files plus 5 diagrams. Quickstart pages and a few others pull code from `--8<--` includes
that are not mirrored; read those snippets in `docs/snippets/` upstream.

| Directory | Files | Covers |
|-----------|-------|--------|
| `guide/` | 21 | CRUD, compaction, performance, object store, distributed write + indexing, JSON, tokenizers, data types, data evolution, blob, arrays, tags/branches, migration, observability, row IDs, indexing, vector search, scalar indexing, full-text search, update joins |
| `quickstart/` | 7 | PyLance getting started, versioning, vector search, full-text search; Rust; Java; Spark |
| `format/` | 1 | Spec-stack overview |
| `format/file/` | 3 | Container spec, structural encodings + compression (incl. the 2.3 Planar layout), format versions |
| `format/table/` | 13 + 1 svg | Layout, schema, transactions (**conflict-resolution matrix**), versioning, row-id lineage, branch/tag, MemWAL, data overlay files, fragment metadata tree, clustering, Blob v2, table config keys |
| `format/index/` | 1 + 4 svg | Index lifecycle, fragment coverage, compaction interplay, covering contracts |
| `format/index/scalar/` | 13 | fts, fmindex, ngram, btree, bitmap, bloom_filter, label_list (`array_has_any/all`), zonemap, zone_write_seeds, rtree, json, minhash_lsh, list_element |
| `format/index/vector/` | 1 | IVF / PQ / SQ / RQ / HNSW / PCA concepts and storage layout |
| `format/index/system/` | 2 | Fragment reuse index, MemWAL system index |
| `integrations/` | 1 | DataFusion SQL over Lance, incl. JSON functions and `hybrid(...)` |

**Not mirrored:** `docs/src/images/` and the `format/*.png` assets, so image links in the
mirrored pages do not resolve - the prose is self-contained, and the five `.svg` diagrams *are*
mirrored. Also out by design: `quickstart/index.md` (a LanceDB quickstart), `community/`,
`examples/`, `integrations/{index,pytorch,tensorflow}.md`; and the landing stubs and contributor
files (`format/AGENTS.md`).

**A whole tier of docs is not in this repo at all**, so it cannot be mirrored and cannot be
enumerated from a clone. `docs/make-full-website.sh` assembles `format/catalog`,
`format/namespace`, `guide/spark`, and the integration sections (DuckDB, HuggingFace, Ray, Trino, Flink,
Context, ...) at build time from nine sibling repos with their own version lines - the checked-in
`integrations/index.md` links `duckdb/index.md`, `trino/index.md` and similar as if they were
local, but those paths do not exist in the tree. For any of those, read `lance.org` rather than
this mirror. Protobuf message bodies are likewise expanded at build time from `protos/` by
`mkdocs_protobuf`, so the mirrored spec pages show `%%% proto.message.X %%%` placeholders where
the site shows a rendered schema.
