# Lance v17 reference - table format (sections 5-10)

Part of the Lance v17 reference (`lance-format/lance@v17.0.0-beta.4`; stable pin `v15.0.0`).
Citations are `path:line` relative to the repo root; build a permalink as
`https://github.com/lance-format/lance/blob/v17.0.0-beta.4/<path>`. Line numbers drift between
tags - treat them as approximate. Cross-references written as "section N" use the original
16-section numbering; `lance-reference.md` maps every number to its file.

## Contents

- [5. Table format](#5-table-format)
  - [5.1 Dataset directory layout](#51-dataset-directory-layout)
  - [5.2 Manifest](#52-manifest)
  - [5.3 Fragments](#53-fragments)
  - [5.4 Deletion files](#54-deletion-files)
  - [5.5 Data overlay files (unstable, v9)](#55-data-overlay-files-unstable-v9)
  - [5.6 Fragment metadata tree (experimental, v13)](#56-fragment-metadata-tree-experimental-v13)
- [6. Schema evolution](#6-schema-evolution)
- [7. Versioning, tags, branches](#7-versioning-tags-branches)
- [8. Row IDs and lineage](#8-row-ids-and-lineage)
- [9. Transactions and concurrency](#9-transactions-and-concurrency)
  - [9.1 Commit protocol](#91-commit-protocol)
  - [9.2 OCC retry and conflict resolution](#92-occ-retry-and-conflict-resolution)
  - [9.3 Commit handlers](#93-commit-handlers)
  - [9.4 Cache keys and backend (v10, BREAKING)](#94-cache-keys-and-backend-v10-breaking)
- [10. MemWAL](#10-memwal)

Other files: `format-file.md` (1-4), `indexes.md` (11-12), `ops.md` (13, 15, 16),
`changelog-v7-v17.md` (14).

---

## 5. Table format

A Lance **dataset** (a "table") is a directory of immutable files plus a sequence of
versioned manifests.

### 5.1 Dataset directory layout

`docs/src/format/table/layout.md:24-54`:

```
{dataset_root}/
  data/          *.lance                    -- column data files
                 {data_file_stem}/*.blob    -- Blob v2 Packed / Dedicated sidecars
  _blobs/        {UUID}.blob                -- independently addressed Managed blobs (v14)
  _versions/     *.manifest                 -- one manifest per version
                 latest_version_hint.json   -- optional latest-version hint
  _transactions/ *.txn                      -- serialized Transaction protobuf per commit
  _deletions/    *.arrow / *.bin            -- deletion vectors (Arrow IPC / roaring bitmap)
  _indices/      {UUID}/...                 -- index content, one dir per index segment
  _refs/         tags/*.json branches/*.json -- tag and branch metadata
  _bt/           ...                        -- fragment tree objects (v13, experimental; 5.6)
  tree/          {branch_name}/...          -- per-branch datasets (v7)
  _mem_wal/ or _{dir_id}_mem_wal/           -- MemWAL shards (section 10; not in layout.md)
```

All file paths inside Lance files are stored **relative to their containing directory** -
copying the dataset root relocates it with no manifest edits.

**Base paths.** The manifest's `base_paths` array defines alternative storage locations
(`docs/src/format/table/layout.md:56-177`, `protos/table.proto:349-362`). A `BasePath` has an
`id` (uint32, from 0), optional `name`, `is_dataset_root` (true = standard subdirectory
layout; false = a flat file directory), and an absolute `path`. Data files, deletion files,
and index metadata each carry an optional `base_id` referencing a base; absent means relative
to the dataset root. Use cases: hot/cold tiering, multi-region distribution, shallow clones.
Gated by feature flag `FLAG_BASE_PATHS`.

### 5.2 Manifest

A manifest describes a single immutable version of the dataset (`protos/table.proto:38-346`).
Key fields: `fields` (the schema, all fields including nested), `fragments` (the
`DataFragment` list for this version), `version` (monotonically increasing u64), `timestamp`,
`writer_version`, `index_section` (file position of index metadata), `data_format`
(`file_format` + version string - every file in a version shares one format version),
`config` and `table_metadata` (string maps; `lance.`-prefixed config keys reserved),
`base_paths`, `branch` (optional; absent = main), `next_row_id` (only with stable row IDs),
`reader_feature_flags` / `writer_feature_flags`, `transaction_file`. Fields added since v13: `fragment_tree` (22, v13 - the experimental fragment metadata tree, 5.6),
`transaction_section` (23, v14 - the inline transaction's new home, section 9.1),
`max_allocated_field_id` (24, v14 - non-reusable field IDs, section 6), and the clustering pair
`clustering` (25) / `max_clustering_id` (26) (`protos/table.proto:322-338`, spec #9878 in the v14
final, runtime #10383 in `v15.0.0-beta.6`), and `table_uuid` (27, v17 beta).

**Table UUID (`v17.0.0-beta.3`, #12522 spec, #12523 code).** An opt-in identity that survives
commits, branches and overwrites, so a plan or cache made for a dropped table can be told from one
for its replacement at the same URI. Off by default and settable only at creation
(`write_dataset(enable_table_uuid=True)`, Rust `WriteParams::enable_table_uuid`); read it with
`ds.uuid`. Each clone of an enabled table gets its own UUID. It sets writer-only bit 26, so v12-v16
clients read such a table but refuse to write it. "Two absent UUIDs do not establish table
identity" (`docs/src/format/table/index.md:59-83`).

**Clustering and object metadata (v15).** A `Clustering` definition (`protos/clustering.proto:9`,
`references/docs/format/table/clustering.md`) is an immutable, provider-managed description of
how data was laid out; fragments (`DataFragment.clustering_id = 15`) and index segments
(`IndexMetadata.clustering_id = 12`) reference it, and both also gained an opaque
`map<string, string> metadata` (fragment field 16, index field 13) that "Those operations preserve
all entries, including unknown keys. New fragments do not inherit entries automatically"
(`protos/fragment_metadata.proto:86-100`, `protos/table.proto:477-490`). `max_clustering_id` "Never
decreases, including after definition removal or restore". Any of these sets the writer-only
`FLAG_OBJECT_METADATA` (bit 17, section 7); readers may ignore them. "Allocating the first definition
activates non-reusable field IDs in the same commit" (v16, `protos/table.proto:326`; section 6). Compaction planners can stamp
output fragments with a clustering ID and metadata (#10409) and compact caller-chosen fragment
groups in place (#10445). Restore brings back the target's definitions and keeps only the
allocation mark, and refuses concurrent table-metadata updates in either commit order (#10629,
beta.10).

Two manifest-adjacent messages worth naming explicitly. **`IndexSection`** is what
`index_section` points at - "a list of index metadata for one dataset version"
(`protos/table.proto:554-557`), so index metadata is versioned with the table rather than
living beside it. **`VersionAuxData`** (`:364-370`) attaches arbitrary key/value metadata to a
version and is explicitly "Only load on-demand", i.e. it is *not* paid for on every dataset
open the way `config` and `table_metadata` are - the right place for per-version annotations
that most readers never need.

**Manifest naming** has two schemes (`transaction.md:24-31`): **V1** = `{version}.manifest`;
**V2** = `{u64::MAX - version:020}.manifest` (20-digit, reverse-sorted, so the latest version
sorts first lexicographically - enables O(1) latest-version discovery on ordered stores).

### 5.3 Fragments

A `DataFragment` is a horizontal partition holding a subset of rows
(`protos/fragment_metadata.proto:13-101` - `DataFragment`, `DataFile`, `DeletionFile` and
`ExternalFile` moved out of `table.proto` in v13, #9060, which `import public`s the new file):
`id` (unique, incrementally assigned), `files` (one or more `DataFile`s, each storing a subset of
columns), an optional `deletion_file` (at most one per fragment per version), `physical_rows`
(total including tombstoned rows - live count = `physical_rows - deletion_file.num_deleted_rows`),
and optional row-id / version sequences, inline or (unstable, v13) spilled to hidden columns
(section 8).

A `DataFile` stores a subset of columns in the Lance file format, with `fields` (the field
IDs it contains), `column_indices`, file major/minor version, and optional `base_id`. Since
`v15.0.0-beta.2` (#9168, `feat(format)!`) a `DataFile` (field 8) and an `IndexFile` (field 3)
may carry `file_metadata_size_bytes`, the size of the file's metadata suffix: "This advisory hint
lets a reader fetch the last `file_metadata_size_bytes` bytes of the file before decoding the
footer. The footer stays authoritative" (`protos/fragment_metadata.proto:197-210`,
`protos/table.proto:551`); writers record the exact value or 0, and older readers ignore it. **Every
negative field id is reserved for system use**, and "A reader MUST skip any negative id when it
projects the dataset schema onto a data file" (`docs/src/format/table/index.md:162-171`): `-1` is
in-memory only, `-2` is the tombstone, and `-3`/`-4`/`-5` (v13, #9253) are the hidden `_rowid`,
`_row_created_at_version` and `_row_last_updated_at_version` lineage columns. **A field with no
backing data file reads as entirely NULL** - this is the mechanism behind zero-copy schema
evolution.

**Fragment ids are a dataset-lifetime high-water mark (v11, BREAKING, PR #8206).** Previously
an overwrite restarted ids at 0; now the first fragment an overwrite writes takes the next id
after the dataset's highest ever used, because "an id must never name two different sets of
rows, or per-fragment state keyed by id (caches, deletion files, row addresses) can be
attributed to the wrong rows" (`rust/lance-table/src/transaction/manifest_build.rs:1072-1075`). Three
consequences:

- Code that assumes a known id after an overwrite (`dataset.get_fragment(0)`) breaks - read ids
  from the manifest instead.
- An overwrite fragment carrying a deletion file is now **rejected**: "Overwrite fragments must
  be newly written, but fragment {} carries deletion file {}. Use Delete to commit deletions
  against existing fragments, or Merge to change their schema"
  (`rust/lance-table/src/transaction/validate.rs:833-847`), because a derived deletion path embeds the
  old id (5.4).
- **Any** commit producing duplicate ids is rejected (`check_fragment_ids`,
  `rust/lance-table/src/transaction/manifest_seal.rs:46`). Datasets written by Lance 0.16 and earlier could contain
  duplicates: they still read, but "can no longer be committed to" - they must be rewritten or
  rolled back to a version without the duplicate.

`ManifestNamespace::manifest_from_overwrite_transaction` is carved out and still restarts at 0.

#### Legacy manifests and fragment resolution

Two manifest shapes predate the current invariants and are **still readable**: fragments not in
id order (Lance 0.10 and earlier) and duplicate fragment ids (Lance 0.16 and earlier).
`find_fragment` has long handled both. **Its sibling `Dataset::get_frags_from_ordered_ids` did not
until `v16.0.0-beta.14` (#12351)**: it took the id's rank in the sorted id set as an index into
`manifest.fragments` in stored order, guarded only by a `debug_assert_eq!`. It now checks the
fragment it lands on and falls back to a manifest lookup
(`rust/lance-table-runtime/src/table.rs:746-762`).

**`v15.0.0` and every v14 still have the bug** (`rust/lance/src/dataset.rs:2827` at `v15.0.0`): on an
unsorted manifest `[7, 3, 5]`, id 7 resolves to fragment 5. A scalar index built there over a
fragment subset can train on the wrong fragments while recording the requested ids as its coverage.
On those releases, rewrite a Lance 0.10-era dataset before indexing a fragment subset. Separately,
`check_fragment_ids` compares adjacent fragments and relies on them being sorted.

**Do not key application state on fragment ids.** Independently of the above, any operation
that rewrites a fragment mints new ids, so caches, delta detectors, or coverage checks that
compare "are the base version's fragment ids still a subset of current?" will spuriously
invalidate. Note this is about fragment *identity*, not write volume: a matched `merge_insert`
updating one column writes a new per-column data file plus a deletion vector rather than
rewriting the whole fragment, so the physical cost is small even though the id churns.

### 5.4 Deletion files

Deletes are **soft**: a deletion file (deletion vector) marks deleted row offsets without
rewriting data files; at most one per fragment per version (`docs/src/format/table/index.md:234-264`).
Two formats: **Arrow IPC** (`.arrow`, a flat `UInt32Array` of offsets - sparse deletions; the spec
said `Int32Array` until #11438) and **roaring bitmap** (`.bin` - dense deletions). Offsets are 0-based
within the fragment; one outside it is rejected at write since v16 (#11602). Derived path:
`_deletions/{fragment_id}-{read_version}-{id}.{ext}`. Gated by `FLAG_DELETION_FILES`. Deletes
avoid invalidating indexes; accumulating deletions slow scans until compacted.

**Explicit deletion paths (`v15.0.0-beta.26`, #10914).** `DeletionFile.path` (field 5) names any
normalized path under `_deletions/`, so a fragment can be renumbered at commit without orphaning its
vector; "a fragment with a derived deletion file cannot be assigned a different `fragment_id`"
(`docs/src/format/table/index.md:240-257`). Mutually exclusive with `inline`. Sets
`FLAG_DELETION_FILE_PATHS` (bit 21): the reader bit while any fragment uses it, the writer bit for good.

**Inline deletion vectors (v15.0.0-beta.8, #10164, `breaking-change` + `format-change`).**
`DeletionFile.inline` (field 8) holds the vector in the manifest, "Always the BITMAP encoding
(a serialized Roaring bitmap of deleted row offsets), whatever `file_type` says"
(`protos/fragment_metadata.proto:320-326`), so a table whose fragments each lost a few rows stops
paying one request per fragment. Opt-in per table: `lance.deletions.inline_max_bytes` is a
per-vector byte budget, "Unset or `0` always writes a file"
(`rust/lance-table-runtime/src/io/deletion.rs:118-125`); `Dataset::inline_deletions` (Python
`ds.optimize.inline_deletions()`) migrates existing vectors that fit in one metadata-only commit.
Any inline vector sets `FLAG_INLINE_DELETIONS` (bit 19) in both words, so older clients refuse the
snapshot. **One-way**: "Setting the budget back to `0` stops new inline writes but does not
externalize existing vectors, so every reader that can open the table must be upgraded before
migration" (#10164).

### 5.5 Data overlay files (unstable, v9)

Overlay files supply **new values for a subset of `(row offset, field)` cells within a
fragment without rewriting the fragment's base data files** (`docs/src/format/table/data_overlay_file.md`)
- the cheap-cell-update counterpart to soft-delete's cheap-row-removal. Written and committed
via the new `DataOverlay` transaction op (section 9.1); a reader resolves each cell by taking
the highest-`committed_version` overlay that covers it, falling back to the base data file.
Overlays interact with indexes: for each overlay whose `committed_version` exceeds an index
segment's `dataset_version`, the covered rows are excluded from index results (they carry
updated values the index has not seen). The exclusion is field-aware, and since v13 the
fields checked range "over the union of the index's `fields` and `covering_fields`"
(`data_overlay_file.md:150`, #9159) - an overlay on a merely-carried column still excludes.

Gated by **feature flag 64** (`FLAG_UNSTABLE_DATA_OVERLAY_FILES`,
`rust/lance-table/src/feature_flags.rs:39`). This is **not a released feature**: writes require
`LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES` (`feature_flags.rs:302`), and in release builds the
flag is treated as unknown so a release reader/writer **refuses** an overlay dataset rather than
silently ignoring an overlay (`feature_flags.rs:927-928` - the gate is
`cfg!(debug_assertions) || env::var_os(...).is_some()`), still so at `v17.0.0-beta.4`. Since
`v15.0.0` such a build also refuses to *commit* one (#10560); earlier releases could write a dataset
they then could not reopen, which opens again once the variable is set. Compaction can fold fragments over an
overlay-count limit (PR #7772).

**Two overlay shapes.** "A single overlay is one of two shapes"
(`docs/src/format/table/data_overlay_file.md:74`): a **dense** overlay replaces a contiguous
run of row offsets, while a **sparse** overlay addresses scattered offsets and therefore carries
its own offset mapping. Which shape a writer emits determines how cheaply a reader can skip the
overlay for a given row range. The spec also has a dedicated "Scheduling compaction" section
(`:377`) covering when accumulated overlays should be folded back into base files.

**Writer support is still incomplete upstream**, and the spec says so in-line: "TODO: Fill in as
writer implementation progresses, including the status of single-file sparse overlays
(independent-length columns)" (`data_overlay_file.md:367-368`). Treat the read path as the
better-specified half.

**Overlays vs indexes (v10).** A batch of correctness work made index-served queries
overlay-aware, since an overlay can change a cell the index was built against. Index results now
exclude overlay-superseded rows: "`WHERE age = 25` after an overlay sets a row's age to 26 must
not return that row from the index; `WHERE age = 26` must find it" (PR #7549). The machinery is
a new module `rust/lance/src/dataset/overlay.rs` (`overlay_exclusion_offsets`,
`overlaid_fragments`, `collect_overlay_stale_frags`, `collect_overlay_stale_rows_for_segment`)
plus `with_overlay_block(RowAddrMask)` builders on `DatasetPreFilter`, `FilteredReadOptions`,
`MaterializeIndexExec`, and `ANNIvfSubIndexExec`. Query plans change shape only when stale
overlays exist - BTree and ANN gain a targeted `TakeExec` re-evaluation, FTS drops whole stale
segments to `FlatMatchQueryExec`; with no overlays it is "O(num_fragments) boolean check, zero
allocations". Two follow-up fixes: a `RewriteRows` UPDATE touching only a non-indexed column no
longer drops overlaid rows from index-path results (PR #7926), and with stable row IDs a
fragment carrying both a deletion and an overlay no longer masks the wrong row and leaks the
stale indexed value - unmapped offsets are now a hard error (PR #7918).

### 5.6 Fragment metadata tree (experimental, v13)

**A spec, not a usable layout - this build refuses tree tables.** #9060 (v13.0.0) "adds a fragment
metadata tree to the Version Manifest so fragment updates do not rewrite the full fragment list":
fragment records move into immutable Lance leaves keyed by fragment id, with validated changes
held above the leaves as mutations until a rewrite is worth it (spec
`references/docs/format/table/fragment_metadata.md`, diagram `fragment_metadata_tree.svg`). A tree
table sets `Manifest.fragment_tree` (field 22), leaves `Manifest.fragments` empty, and sets
`FLAG_FRAGMENT_TREE` (bit 12, 4096) in both flag words (`fragment_metadata.md:54-57`) - the flag is
mandatory because "Old readers skip unknown fields and would otherwise see an empty table"
(`protos/table.proto:49`). Tree objects live under `_bt/`, and "Readers must reject absolute
paths and paths outside `_bt/`" (`fragment_metadata.md:93-95`); the messages are in
`protos/fragment_metadata.proto` (`FragmentTreeMetadata` onward, `:368`).

The page itself says "Support for creating or reading tree tables is not yet available in released
Lance versions" (`fragment_metadata.md:9-11`), and the code agrees: the bit is "Reserved for fragment
trees. Readers and writers reject it until implemented" (`rust/lance-table/src/feature_flags.rs:93`)
and is masked out unconditionally in `supported_flags_when` (`:992`), with no env opt-in - still
true at `v17.0.0-beta.4`.

---

## 6. Schema evolution

Every field, including nested fields, has a unique integer **field ID**, assigned in
depth-first order from 0 at table creation (`docs/src/format/table/schema.md:218-320`). Since
`v15.0.0-beta.2` (#9898, `format-change`) a writer may instead "take the IDs supplied with the
input schema, such as the Arrow field metadata `lance:field_id`"; a field without one gets an ID
above the largest supplied, a negative supplied ID counts as none, supplied IDs must be unique,
and every ID of the new table must be below 2^30 (`schema.md:225-234`). This applies only at
creation - on a non-reusable-ID table the writer discards field-ID metadata on fields added later
(`:271-274`). An ID is **preserved** for as long as its field exists, **unique** within a version,
and **sparse**; it is unique only within one branch of one dataset, so an external reference must
name the dataset and branch too (`:314-316`). Internal references always use field IDs, never
names or positions. Nested fields link via `parent_id` (`-1` for top-level). The spec now calls a
cast a **type replacement**: it "creates a replacement field with a new ID and retires the old
identity" (`:394-395`). The `json` logical type is JSONB in an Arrow `LargeBinary` field tagged
`lance.json` (`references/docs/guide/json.md:23`); the byte-level encoding is maintained by the
`lance-jsonb` crate (v14, #9534). **There is no JSONB spec page**: #9194 added
`format/table/jsonb.md`, #9889 reverted it because it "was auto-merged even though its
`format-spec-vote` check had been vetoed", and the resubmission #9905 is still open, so the
crate's code is the only byte-level reference.

**Non-reusable field IDs (v14.0.0-beta.9, #8658, `format-change`).** In the legacy mode a writer
"may choose the next ID from fields the current version still references. It may therefore reuse
the ID of a dropped field" (`schema.md:265-267`). Setting `Manifest.max_allocated_field_id`
(proto field 24) switches the dataset to a persistent high-water mark: every new field gets an ID
above it, and field-ID metadata a caller puts on new fields is discarded (`:268-274`). The
marker pairs with `FLAG_NON_REUSABLE_FIELD_IDS` (32768) in the **writer** word only - a manifest
with the reader bit is rejected as corrupt, since "non-reusable field IDs only require writer
support" (`rust/lance-table/src/feature_flags.rs:1221`). **Off by default at every tag, new datasets
included** (`v17.0.0-beta.4` still reuses a dropped column's ID once no data file lists it, for example after
compaction). Opt in at
creation with `enable_non_reusable_field_ids=True` (v16, #11628; ignored on an existing dataset), or
by an explicit, one-way migration commit (`Dataset::migrate_to_non_reusable_field_ids`,
`rust/lance/src/dataset.rs:3565`; Python and Java since v16, #11472): "After activation, a
restore must fail if it targets a version that does not set `max_allocated_field_id`"
(`schema.md:294-295`), and an overwrite then gives every field, nested ones included, a new ID
even when names and types are unchanged (`:396-398`). Before activating, every client that can
write the table must enforce writer feature flags; one that ignores them "may discard the
high-water mark and allow field IDs to be reused" (`:290-292`).

Schema changes are **metadata-only** wherever possible (`docs/src/guide/data_evolution.md`):

**Per-fragment column writes (v11, #8313; renamed to `write_columns` by #8622).**
`FileFragment::write_columns` writes one fragment's data for a column the schema already has, so
distributed workers can each backfill their own fragment: "To recompute a new column, declare it first
with an all-null `add_columns`, then stage its data" (`rust/lance/src/dataset/fragment.rs:1115`).

- **Add column** - assign a new field ID, update the schema. Schema-only add is very fast.
  File format <=2.1 cannot add sub-columns under an existing struct; 2.2 can extend nested
  struct fields (including structs nested in lists). Since v9, adding an **all-null `Map`
  column** is allowed (PR #7462; previously rejected because Arrow's non-null `entries`/`key`
  child failed the nullable check).
- **Drop column** - remove the field from the schema; metadata-only, does not delete data on
  disk; reversible while old versions are retained. Physical removal happens only after
  compaction + version cleanup. 2.2 supports nested sub-column removal.
- **Rename / reorder** - change `name` or order; field IDs unchanged.
- **Type change / cast** - may require rewriting that column to new data files (other columns
  untouched). Since v8, `alter_columns` **fails fast** if the column has an index attached -
  it no longer silently drops/invalidates the index; you must `drop_index()` first (PR #7158,
  breaking: `Error::invalid_input("Cannot cast column(s) [...]: they have N index(es) attached
  ... Drop the index(es) with drop_index() before altering")`). v9 **allows Dict <->
  value-type casts** via `alter_columns` (PR #7289). Since `v15.0.0` a lossy cast (timestamp unit
  truncation, decimal rounding, float overflow) errors instead of committing changed values (#11257),
  and a cast keeps primary- and clustering-key markers (#10837); other field metadata only since v16
  (#11679).

**Schema edits that corrupted reads, now refused at commit.** v16 rejects a field-metadata update
that changes how stored data decodes, such as marking an existing list or struct `packed` (#11331);
`v15.0.0` commits it and every row of the column reads back NULL. v17 rejects adding a non-nullable subfield
with no data under an existing container (#13201); on `v15.0.0` that commit succeeds and every later
scan of the container fails until the subfield is dropped or made nullable again.

**Zero-copy data evolution.** Because each data file holds a distinct set of field IDs and a
missing field reads as NULL, a writer can add and backfill a column by **appending new data
files to existing fragments** with computed values - no full table rewrite. This is the
mechanism for ML feature engineering and adding embeddings to an existing dataset. When a
column is rewritten, the old data file's field ID becomes the tombstone `-2` and a new data
file is appended.

**`FileFragment::merge_columns` lost `max_field_id` (v13.0.0, #9547, `breaking-change`).** It used
to assign the new schema field ids from the caller's `max_field_id` while the `Updater` assigned
data-file field ids from the manifest; "When the two differed, the `Merge` commit succeeded but
the new columns read back as `null` (or, with dropped columns, could alias stale data)". It now
always derives ids from the dataset manifest (`rust/lance/src/dataset/fragment.rs:947`). Rust-only
signature break - Python `LanceFragment.merge` and Java `Fragment.mergeColumns` are unchanged. The
fix is not retroactive: columns already merged with a mismatched id still read as null.

Lance also supports an **unenforced primary key** and **clustering key**, declared via field
metadata (`lance-schema:unenforced-primary-key`). "Unenforced" - Lance does not always
validate uniqueness; it is used for merge-insert dedup and last-write-wins. PK fields must be
non-nullable leaf primitives; clustering-key fields may be nullable.

**Merge-insert (upsert / find-or-create).** `MergeInsertBuilder` defaults to find-or-create
semantics ("By default this will build a job that has the same semantics as find-or-create",
`rust/lance/src/dataset/write/merge_insert/builder.rs:24`); enable `when_matched(WhenMatched::UpdateAll)`
for upsert - note `UpdateAll` rewrites whole fragments. The default behavior for **duplicate
source rows that match the same target** is to **fail the operation**
(`SourceDedupeBehavior::Fail`, `merge_insert.rs:452-463`); opt into `SourceDedupeBehavior::FirstSeen`
to keep the first and skip later duplicates. Empty `on` keys fall back to the schema's
unenforced primary key.

**That failure is deterministic, and it is not a conflict - do not let an OCC retry loop eat
it.** The error reads "Ambiguous merge inserts are prohibited: multiple source rows match the
same target row on ({})" (`merge_insert.rs:250`) and is raised as `Invalid user input`, i.e. it
describes the *source batch*, not the state of the table. Retrying it re-runs the same
comparison against the same input and fails identically every time, so a generic
"retry the Lance operation on error" wrapper turns one clear error into N attempts and a
misleading exhausted-retries message. Match on the error class at the Lance boundary and retry
only genuine commit conflicts; fix ambiguous input by deduping the source or selecting
`SourceDedupeBehavior::FirstSeen`.

**The third clause: `when_not_matched_by_source_*`.** Beyond "row in both" (`when_matched`) and
"row only in source" (`when_not_matched`), merge-insert can act on **target rows the source did
not mention**. `when_not_matched_by_source_delete()` removes them, and the predicate form
`when_not_matched_by_source_delete("age >= 40")` (`docs/src/guide/read_and_write.md:420`) deletes
only those matching a condition. This is what makes the **"replace a portion of data"** pattern
work (`read_and_write.md:395`): scope a merge to a slice of the table by combining an unmatched
source with a predicate, so one atomic commit replaces exactly that slice rather than requiring
a separate delete-then-append. Without it, "sync this partition to look like my source" is two
transactions and a window where the table is inconsistent.

---

## 7. Versioning, tags, branches

Every commit creates a new immutable version with a monotonically increasing `version`
number; all versions form a serializable history enabling time travel
(`docs/src/format/table/transaction.md:5-7`). Writes (append, overwrite, index ops,
compaction) create versions; **creating or deleting tags or branches does not**. Time travel
is `checkout_version` by version number, tag name, or `(branch, version)` tuple.

**Listing versions cheaply (v11, #8523).** `versions()` reads and deserializes *every* manifest,
which is why it is expensive on a long-lived dataset over object storage. `version_refs()`
returns `VersionRef`s by listing manifest locations only - use it whenever you need version
numbers rather than full metadata (`rust/lance-table-runtime/src/table.rs:1173,1234`; Python
`dataset.version_refs()`). When only the current branch tip matters, `latest_version` is
cheaper still. `get_fragment` also became a binary search over the manifest at `beta.16`
(#8636), with a check-and-fall-back-to-linear-scan guard for legacy manifests whose fragment
lists are unsorted (Lance <= 0.10) or contain duplicate ids (Lance <= 0.16).

### Feature flags

The manifest carries `reader_feature_flags` and `writer_feature_flags` bitmaps; an
implementation seeing an unknown flag must return "unsupported" (`docs/src/format/table/versioning.md`):

| Bit | Flag | Meaning |
|-----|------|---------|
| 1 | `FLAG_DELETION_FILES` | Fragments may carry deletion files |
| 2 | `FLAG_STABLE_ROW_IDS` | Stable row IDs; fragments carry a row-id-to-address index |
| 4 | `FLAG_USE_V2_FORMAT_DEPRECATED` | Deprecated, unused |
| 8 | `FLAG_TABLE_CONFIG` | Table config present in the manifest |
| 16 | `FLAG_BASE_PATHS` | Dataset uses multiple base paths |
| 32 | `FLAG_DISABLE_TRANSACTION_FILE` | Transaction recorded in the manifest, not a separate `.txn` file (writer-only) |
| 64 | `FLAG_UNSTABLE_DATA_OVERLAY_FILES` | Fragments may carry data overlay files; **unstable** - release builds reject it unless explicitly opted in |
| 128 | `FLAG_COVERED_INDEX_METADATA` | Some index declares covering columns (`IndexMetadata.covering_fields`). Without bit 8192 the **legacy suffix contract** holds: the carried columns are the trailing suffix of `fields` in emission order, and a column both keyed and carried appears twice (v11 final; section 11) |
| 256 | `FLAG_MIXED_DATA_FILE_VERSIONS` | **Supported** as of the `v12.0.0` final - the snapshot may reference recognized V2 data files at different exact versions; both reader and writer bits must be set and stay set |
| 512 | `FLAG_FRAG_REUSE_WITH_STABLE_ROW_IDS` | Stable row IDs plus a fragment reuse index (v13, #9119). **Supported in every build since `v17.0.0-beta.3`** (#12749); v13 through v16 release builds refuse it, no env override |
| 1024 | `FLAG_FRAGMENT_REUSE_INDEX` | The FRI records tagged transitions (`index_version >= 1`). **Supported since `v13.0.0`** (#9420); paired and sticky |
| 2048 | `FLAG_SPILLED_ROW_LINEAGE` | Some fragment keeps lineage sequences in hidden data-file columns (v13, #9253; section 8). **Supported in every build since `v14.0.0-beta.16`** (#9802); the old name `FLAG_UNSTABLE_SPILLED_ROW_LINEAGE` is a `#[deprecated(since = "14.0.0")]` alias and the env var is gone. Spilling itself stays opt-in (`lance.row_lineage.spill`) |
| 4096 | `FLAG_FRAGMENT_TREE` | Fragment records live in a fragment tree, `Manifest.fragments` empty (v13, #9060; 5.6). **Reserved - always refused** |
| 8192 | `FLAG_INDEPENDENT_COVERING_FIELDS` | `fields` holds only keys and `covering_fields` is an independent declaration; requires bit 128 in both words (v13, #9159). **Supported since `v15.0.0-beta.20`** (#10662), set only while an index needs it; v14 refuses it |
| 16384 | `FLAG_MANAGED_BLOBS` | Blob v2 descriptors address Lance-owned objects (v14.0.0-beta.4, #9293); paired, sticky across restore. Opt-in from v14 through v15; **set by default since v16 when a new 2.2+ table has a Blob v2 column** (#12694, below) |
| 32768 | `FLAG_NON_REUSABLE_FIELD_IDS` | Field-ID high-water mark in force (v14.0.0-beta.9, #8658; section 6). **Writer word only** |
| 65536 | `FLAG_ZONE_WRITE_SEEDS` | Data files embed version 1 zone write seeds (`references/docs/format/index/scalar/zone_write_seeds.md`). Reserved in the v14 final (#9564), **supported since `v15.0.0-beta.1`** (#10102), activated only by `lance.zone_write_seeds.version = "1"` since `v15.0.0-beta.33` (#11433, below); paired, sticky across clone and restore |
| 131072 | `FLAG_OBJECT_METADATA` | Clustering definitions/references, a nonzero `max_clustering_id`, or nonempty fragment / index-segment `metadata` (section 5.2). Reserved in the v14 final (#9878), **supported since `v15.0.0-beta.6`** (#10383). **Writer word only**; recomputed, not sticky |
| 262144 | `FLAG_ROW_ADDR_INDICES` | Stable-row-ID table holding an index that stores physical row addresses (section 8). `v15.0.0-beta.7`, #10352. **Writer word only**; cleared when the last such index is removed |
| 524288 | `FLAG_INLINE_DELETIONS` | Some `DeletionFile.inline` vector lives in the manifest (5.4). `v15.0.0-beta.8`, #10164. Both words |
| 1048576 | `FLAG_LOCAL_FRAGMENT_ALIASES` | An index segment maps the fragment ids in its files to committed ones (`IndexMetadata.local_fragment_aliases`). Reserved in `v15.0.0` (#10780), **supported since v16** (#11280); paired, recomputed |
| 2097152 | `FLAG_DELETION_FILE_PATHS` | Some `DeletionFile.path` is explicit (5.4). `v15.0.0-beta.26`, #10914. Both words; only the writer bit is sticky |
| 4194304 | `FLAG_BTREE_KEY_LAYOUT` | Composite B-tree keys (#10358). Writer word only. **Reserved - always refused** |
| 8388608 | `FLAG_DECIMAL32_AND_DECIMAL64` | Schema holds, or once held, a `decimal:32` / `decimal:64` field; needs file version 2.3 (v16, #11594). Paired, sticky |
| 16777216 | `FLAG_INDEX_FEATURE_FLAGS` | Some segment sets `IndexMetadata.index_feature_flags` (v16, #11695). Paired. **Reserved - always refused** |
| 33554432 | `FLAG_INDEX_MINOR_VERSIONS` | Segments record `IndexMetadata.minor_version` (v16, #11908). Writer word only, sticky; set only on request (`ds.start_tracking_index_minor_versions()`) |
| 67108864 | `FLAG_TABLE_UUID` | `Manifest.table_uuid` is set (5.2; `v17.0.0-beta.3`, #12523). Writer word only, sticky; opt-in at creation |

**Flags at or above `1 << 27` are unknown** at `v17.0.0-beta.4` and must be rejected as "unsupported"
(`rust/lance-table/src/feature_flags.rs:205`; `docs/src/format/table/versioning.md:56`). The boundary
per release: `1 << 9` in `v12.0.0`, `1 << 14` in `v13.0.0`, `1 << 18` in every `v14.0.x`, **`1 << 23` in
`v15.0.0`**, `1 << 26` in `v16.0.0-rc.3`, `1 << 27` in `v17.0.0-beta.4`. Below it,
`supported_flags_when` (`feature_flags.rs:981-997`) clears, per release build:

| Build | Declared but refused |
|---|---|
| `v14.0.x` | 64 (unless `LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES` is set), 512, 4096, 8192, 65536, 131072 |
| `v15.0.0` | 64 (same), 512, 4096, 1048576, 4194304 |
| `v16.0.0-rc.3` | 64 (same), 512, 4096, 4194304, 16777216 |
| `v17.0.0-beta.4` | 64 (same), 4096, 4194304, 16777216 |

**Which bits an ordinary write sets.** Create, append, compact, B-tree, FTS, ZoneMap and IVF on a
default table leave both words `0` with the `v15.0.0` and `v17.0.0-beta.4` wheels alike, and the
`v15.0.0` wheel reads and writes the `v17.0.0-beta.4` tables (run for this file). The first delete
sets 1 until compaction, a branch or shallow clone sets 16, any table config sets 8, and stable row
IDs set 2 plus 262144 once a row-address index exists. The one default that changed is Blob v2
(16384, v16). Since v17 the refusal error names the unsupported bits as `2^N` (#13194); before, it
printed only the whole word.

**Bit 128 changed hands mid-v11 - this is the trap.** v11 first allocated it as
`FLAG_MEM_WAL_INDEX_CATCHUP` (#8263), then **retired that flag** (#8680) and handed the
reclaimed bit to `FLAG_COVERED_INDEX_METADATA` (#8535) before `v11.0.0` shipped. The
index-catchup flag does not exist at the final or at v12, and the proto field
`Transaction.UpdateMemWalState.require_index_catchup` was deleted from the wire with it.

A reader without bit 128 "would answer a query on a merely-carried column with an index keyed on
a different column and return wrong neighbours with no error"; a writer without it "would
maintain the index as though every entry of `fields` were keyed". **Both must refuse the table.**

**The reclamation has a named exposure window.** Upstream chose the bit precisely because the
current released build already treats it as unknown - but "builds from the window where the bit
was allocated to index catch-up (v11.0.0-beta.4 through beta.17) still count it as supported and
will open a covering dataset rather than refuse it; that exposure comes with the reclamation and
is inherited by whichever flag takes the bit." Do not run a pin inside that window against data
a newer writer may touch.

**MemWAL catch-up is no longer flag-gated.** With the flag gone, the semantics are
unconditional: "A shard absent from `index_catchup` for an index means that index is *not* known
to have caught up, so the shard's SSTables must be retained until some commit records that it
has." There is no longer a legacy "absence means fully caught up" reading and no one-way flag to
set - an absent shard simply means *unknown*, and a repair is scheduled.

**Bit 256 was spent in the `v12.0.0` final.** `FLAG_MIXED_DATA_FILE_VERSIONS` is still declared
`1 << 8`, but the compile-time assert relaxed from `== FLAG_UNKNOWN` to `< FLAG_UNKNOWN`, and
`FLAG_UNKNOWN` moved `1 << 8` -> `1 << 9`. Tests now assert both
`can_read_dataset(FLAG_MIXED_DATA_FILE_VERSIONS)` and `can_write_dataset(...)`, so this layer
accepts mixed manifests. The follow-ups landed with it: #8581 (validation), #8582 (per-operation
V2 write targets), #8583 (propagation across dataset operations) and #8584 (compaction
targeting) are in `v12.0.0`; #8585 exposed it in the bindings in the v13 line.

**Sticky and paired sets.** `STICKY_PAIRED_FLAGS` is `FLAG_MIXED_DATA_FILE_VERSIONS |
FLAG_FRAGMENT_REUSE_INDEX | FLAG_MANAGED_BLOBS | FLAG_ZONE_WRITE_SEEDS`, plus
`FLAG_DECIMAL32_AND_DECIMAL64` since v16, carried in both words across the reset in
`apply_feature_flags` and into derived manifests by `inherit_sticky_feature_flags`
(`feature_flags.rs:609,867`); `STICKY_WRITER_FLAGS` adds, on the writer side only,
`FLAG_NON_REUSABLE_FIELD_IDS`, `FLAG_DELETION_FILE_PATHS` (v15), `FLAG_INDEX_MINOR_VERSIONS` (v16) and
`FLAG_TABLE_UUID` (v17) (`feature_flags.rs:244-254`). Bits 17 to 20 are **not** sticky: they are
re-derived on every commit (17 from the manifest plus the index list,
`apply_index_object_metadata_flag`, `:816`; 18 and 20 from the final index list, `:799` and `:776`,
which restore and clone must also call; 19 from the fragments). A **half-set** paired bit is a hard error, not an ambiguity: "Manifest has only
one of the {name} reader and writer feature bits set, so its semantics are undefined" for
mixed-version, Managed Blob, zone write seed, fragment alias, Decimal32/64 and index segment flags, and "FRI requires both reader and writer feature
flags" for 1024 (`validate_paired_feature_flags`, `:1141-1201`). For bit 32768 the high-water mark
and the writer bit must agree and the reader bit must stay clear (`:1208-1225`). Bit 128 is carried
by its own path, and bit 8192 is retained together with it. Mixed-version
flags also "remain set even if compaction later makes the files homogeneous again"
(`docs/src/guide/read_and_write.md:1937-1938`).

**Docs vs code at `v17.0.0-beta.4` - trust the code.** One live split: the page says "Bits 12, 22, 24,
and 25 are reserved and remain unsupported" (`docs/src/format/table/versioning.md:56`), but the build
supports 25 (`mark_supported(&mut supported, FLAG_INDEX_MINOR_VERSIONS, true)`,
`feature_flags.rs:995`). The older splits on bits 512, 8192, 65536 and 131072 closed as support landed.
The page also warns that writers before 12.0.0 "did not check writer flags on every commit path", so
restore or compaction from one can silently clear a writer flag (`versioning.md:58-60`).

**Managed-blob do-not-pin window: `v14.0.0-beta.4` through `beta.13`.** Managed blobs first shipped
in beta.4, and in those betas "Ordinary Blob V2 writes currently activate `FLAG_MANAGED_BLOBS` and
require newer readers, even when callers never requested managed storage" (#9891). `v13.0.0` and
earlier refuse such a table, and the bit is sticky across restore - "Existing beta-written flagged
datasets retain their fence." Same shape as the bit-128 window above: never write Blob v2 data with
those builds to a table that an older client must still read.

**Managed blobs are the default again from v16 (#12694), on new tables only.** Creating a 2.2 or 2.3
table with a Blob v2 column records schema metadata `lance.blob.managed = "true"` and sets bit 16384 in
both words, so `v13.0.0` and earlier cannot open it; `v14.0.3` and `v15.0.0` read, append
to and delete from a 2.2 one (run here). A 2.3 one opens there but every scan fails, because the 2.3
encoding itself changed in v16 (#11828). Raw descriptor scans then return `kind` 4 or 5 for out-of-line
payloads instead of 1 or 2. Create with `"false"` to opt out; existing unflagged tables stay on sidecars
until they commit `"true"` (`docs/src/guide/blob.md:186-223`). Before opting an existing table in,
stop maintenance by older clients: a handle opened before activation "can delete adopted sidecars that
newer snapshots still reference" (`docs/src/guide/blob.md:231-242`).

**Zone write seeds: the default-ZoneMap lockout is gone from the `v15.0.0` final.** In
`v15.0.0-beta.1` through `beta.32` a ZoneMap with default options on a string, binary, decimal or
nested column set sticky bit 65536, which every `v14.x` release refuses (#10102). #11433
(`v15.0.0-beta.33`) removed that: seeds stay at version 0 and set no flag unless a commit itself writes
the table config `lance.zone_write_seeds.version = "1"`; "an inherited `"1"` alone does not"
(`feature_flags.rs:133-142`). Once set, the bit survives clone, restore and dropping the index;
setting `"0"` only returns later writes to version 0. **A table one of those betas already flagged
stays flagged**, so do not run them against data a v14 client reads. The remaining one-way switches
are opt-in: inline deletion vectors (bit 19, 5.4), seed version 1, a table UUID, non-reusable field IDs
and index minor versions (the last three fence writers only). Since v16, `lance.zone_write_seeds.enabled`
collects seeds for columns with no ZoneMap yet, without touching the flag (#11373).

### Tags

A tag labels a specific version. Stored as JSON under `_refs/tags/`, always at the root
regardless of branch. Tag JSON: `branch` (optional; absent = main), `version`, `createdAt` /
`updatedAt` (RFC 3339), `manifestSize`, `metadata`. **Tagged versions are exempt from
`cleanup_old_versions()`** - to remove a tagged version you must delete the tag first
(`docs/src/guide/tags_and_branches.md:102-106`). Tag names: alphanumeric, `.`, `-`, `_`; no
`/`. Tag updates are conditional since v16 and report a conflict if another writer moved the tag; GCS,
Azure and network filesystems still need external coordination (#11543,
`tags_and_branches.md:30-51`). `ds.tags.observe(name)` guards a promotion (v16, #12373), and its
`publish(target, metadata)` swaps version and metadata together (v17, #13084). `tags.create` and
`create_branch` take `metadata=` since v16 (#11544).

**A shallow clone is not protected by its source.** The source "does not track external clones", so
cleanup there can delete files the clone reads. Tag the source version before cloning and keep the tag
while the clone lives (`tags_and_branches.md:330-374`, #12393). Branches in one root are protected.

### Branches (v7)

Branches are Git-like parallel histories (`docs/src/format/table/branch_tag.md`). A branch
dataset is technically a **shallow clone** of its source, with version-specific files under
`tree/{branch_name}/` carrying their own `_versions/`, `_transactions/`, `_deletions/`,
`_indices/`. Branch metadata is JSON at `_refs/branches/{name}.json` (`/` URL-encoded as
`%2F`): `parentBranch`, `parentVersion`, `createAt`, `manifestSize`, `metadata`. Each branch
has its **own linear version history** - version numbers can overlap across branches, so use
`(branch_name, version)` tuples as global identifiers. **`main` is reserved (v13.0.0, #7180,
`format-change`)**: creating a branch named `main` is rejected, and "The exact name `main` is a
virtual name for the default branch" - no `main.json` is ever written
(`docs/src/format/table/branch_tag.md:20-22`). "In reference contexts, `"main"` is an alias for the
default branch and is equivalent to `None`", so `("main", 2)` and `(None, 2)` name the same version
(`docs/src/guide/tags_and_branches.md:18-23`). Branch names are case-sensitive. Branches hold references to data files - cleanup will not delete files still referenced by a
branch, so unused branches must be deleted to reclaim space.

Branch names may no longer reuse a dataset-owned directory name after the first path segment
(e.g. `exp/data`), checked ASCII-case-insensitively (#10447, `v15.0.0-beta.8`); older branches
with such names stay readable, and deleting one removes only the reference.

**Deleted and orphaned branches (`v15.0.0`).** A handle to a deleted branch used to acknowledge writes
into an unlisted `tree/<branch>` directory; commits and checkouts now fail with "branch ... does not
exist" (#10736, `critical-fix`). `create_branch` refuses a name whose directory still holds old
manifests until `force_delete_branch` clears it (#10737). `delete_branch` removes the reference before
the files, so an error can arrive after the branch is gone. v16 rejects branching or cloning a detached
version, which used to report success and leave an unopenable copy (#11326). v17 coordinates branch
deletion with tag writes through records under `_refs/intents/`: writers need list and delete rights
there, and a crash can leave a record that must be removed by hand (#12885,
`tags_and_branches.md:301-321`). `ds.branches.deletion_blockers(name)` lists what still pins a branch
(v17, #13466).

`cleanup_old_versions(policy)` deletes old manifests, unreferenced data/deletion/index files.
A file referenced by no manifest is deleted only if >=7 days old unless `delete_unverified`
is set or `unverified_min_age` (v17) changes the window. **Default age: two weeks** - Python `older_than` "defaults to two weeks" when no
`keep_one`, `retain_versions` or `versions` is given (`python/python/lance/dataset.py:4189-4193`),
and Rust `AutoCleanupParams::default()` is `interval: 20, older_than: TimeDelta::days(14)`
(`rust/lance-table-runtime/src/write/params.rs:77-84`). Automatic cleanup is **opt-in**:
`WriteParams.auto_cleanup` "Defaults to `None` (auto-cleanup disabled)" and applies only to a new
dataset (`params.rs:188-202`; Python `write_dataset(auto_cleanup_options=None)`, `dataset.py:7616`);
an existing table opts in through config keys or `ds.optimize.enable_auto_cleanup`. Upstream
warns that enabling it makes every `interval`-th commit list and read every manifest. `CleanupPolicy`
knobs: `before_timestamp`, `before_version`, `delete_unverified`,
`error_if_tagged_old_versions` (default true for manual cleanup), `clean_referenced_branches`,
`delete_rate_limit` (max delete requests/sec, to avoid S3 throttling) and `delete_concurrency`
(max concurrent deletes across the cleanup and its cascaded branches, default the store's I/O
parallelism; #9774, v14 final; `docs/src/guide/read_and_write.md:1796-1805`). A newer
`Dataset::cleanup(policy)` API (new in v8, PR #7147) splits this into `explain()` (returns a
`CleanupExplanation` of what would be removed - a dry run) and `execute()`; v9 exposes both to
**Python and Java** (PR #7248). Every `lance.auto_cleanup.*` and `lance.compaction.*` key is now
registered in `references/docs/format/table/table_config.md` (#8673).

**Retention policies (v15.0.0-beta.8, #10306).** Ordered rules replace the single age cut:
`KeepOne(per_interval, older_than)` thins history to one version per interval past an age, and
`RemoveAll(older_than)` expires everything older (Python `lance.CleanupPolicy` / `KeepOne` /
`RemoveAll`; Rust `cleanup::retention::CleanupRule`, `rust/lance/src/dataset/cleanup/retention.rs:22-34`).
"`CleanupPolicy()` defaults to a single `RemoveAll(older_than=timedelta(days=14))`, matching
existing cleanup behavior"; ages must strictly increase, `RemoveAll` must be last, and
"`KeepOne.older_than` must be at least two days", measured from the hinted commit timestamp
(`read_and_write.md:1685-1697`). Automatic cleanup takes the same rules as
`lance.auto_cleanup.policy` (JSON) plus `lance.auto_cleanup.policy_interval` (a version count),
and `validate_auto_cleanup_config` refuses to mix them with the legacy keys: "retention rules
require lance.auto_cleanup.policy_interval; remove lance.auto_cleanup.interval and
lance.auto_cleanup.older_than before activating retention cleanup"
(`rust/lance-table/src/feature_flags.rs:319-369`). "Older clients ignore this activation key and
leave automatic retention cleanup disabled" (`read_and_write.md:1741-1742`).

**Other v15 history controls.**

- `expire_versions` / `explain_expire_versions` (#9438, beta.9; Python `ds.expire_versions`):
  "Delete expired manifests, and only manifests" - data, deletion and transaction files are left
  for a later `cleanup_old_versions`, and it never removes the newest version, a tagged version
  on the current branch, or a branch root (`rust/lance/src/dataset/expire.rs:369-385`). The PR
  title states the point: "remove history without reading manifests".
- `Dataset::restore_from(expected_latest_version)` (#10556, beta.8,
  `rust/lance/src/dataset.rs:1359`): restores only if the caller's expected version is still
  HEAD, with one conditional attempt and no rebase - plain `restore` silently rebases over an
  intervening commit. `UpdateFieldMetadataBuilder::with_expected_latest_version` (#10655,
  beta.9) is the same fence for field metadata.
- Automatic cleanup now keeps old tagged versions instead of failing every run: it "starts from
  `error_if_tagged_old_versions(false)`" (#10541, beta.8); manual cleanup keeps the default `true`.
- Cleanup refuses a detached checkout, where every attached version sorts below the handle and
  could all be removed (#10331, beta.8, `critical-fix`).
- Cleanup keeps every file a **detached** version references, and never removes a detached manifest
  (#10611, `v15.0.0-beta.17`, `critical-fix`). Before, it deleted files only a detached version used and
  that version became unreadable. Detached versions therefore never expire on their own: delete their
  manifests yourself to reclaim space.
- A tag record naming its branch `"main"` (older Java bindings wrote these) did not protect its version
  from cleanup before v16 (#12283).
- Managed blobs are garbage-collected by reference: a packed object is kept whole while one range in it
  is live. `ds.optimize.evacuate_blob_packs()` (v17, #12734) repacks sparse ones, and `force=True` purges
  deleted payloads from the current head only; old snapshots still pin them. Objects in `_blobs/` newer
  than five minutes, or possibly referenced by uncompacted MemWAL data, survive even
  `delete_unverified=True` (v17, #12904).
- `Version.manifest_size: Option<u64>` (#9102, `rust/lance-table-runtime/src/table.rs:1228`) and
  `ManifestLocation.last_modified` (#9438, `rust/lance-table/src/io/commit.rs:300` - the object's
  write time, not `Manifest::timestamp`) are new; both break Rust struct literals.

**Cleanup deleted branch-referenced files before v15.0.0-beta.8.** #10327 (`critical-fix`):
"Cleanup on main or on a legacy parent deleted files these branches still read" for branches
written by Lance 2.x; #10392 (a branch recording the same location under another URI spelling),
#10447 (nested branch names colliding with data directories), #10488 (retained branch source
snapshots) and #10489 close the rest. Files already deleted are not recoverable by upgrading.

---

## 8. Row IDs and lineage

A row has two identifier forms (`docs/src/format/table/row_id_lineage.md`):

- **Row address** - the current physical location. A 64-bit value:
  `row_address = (fragment_id << 32) | local_row_offset`. Exposed as `_rowaddr`. Changes when
  data is reorganized by compaction or updates. "Secondary indices (vector indices, scalar
  indices, full-text search indices) reference rows by their row addresses"
  (`row_id_lineage.md:30`) - on stable-row-ID tables this is now literally true for more index
  types (below).
- **Row ID** - a logical identifier. With **stable row IDs disabled (the default), the row ID
  equals the row address.** With stable row IDs enabled, each row gets a unique
  auto-incrementing u64 (exposed as `_rowid`) that stays constant for the row's lifetime even
  as physical location changes.

**Stable row IDs** are normally enabled at dataset creation (manifest flag bit 2). Since
`v11.0.0-beta.15` (#8521) an existing dataset can also be migrated in place with
`Dataset::migrate_to_stable_row_ids`, which supersedes the older "cannot be turned on later"
rule. It is one `Merge` commit that assigns row-id sequences to every fragment and flips the
feature flag atomically; because `Merge` conflicts with all data-modifying operations, "a
successful commit guarantees no concurrent write occurred". Two operational catches:
**no retries are attempted** (`with_max_retries(0)`), so quiesce concurrent writers first and
retry yourself on conflict; and it is idempotent, returning `Ok(())` immediately if the table
already uses stable row IDs (`rust/lance/src/dataset.rs:3511`). The spec adds two preconditions
(`row_id_lineage.md:76-78`): on a manifest with no writer version, first commit a no-op delete
with predicate `false` and reopen, because "affected releases may have recorded stale counts,
which would produce incomplete row ID sequences"; and "drop every secondary index so no index
entry remains in the dataset metadata" with index builds quiesced, since an in-flight index
commit "can otherwise attach stale physical row addresses after activation". Recreate indexes
afterwards.

**Row-address indexes on stable-row-ID tables, and the writer fence (v14.0.0-beta.16 ->
v15.0.0-beta.7).** On a stable-row-ID table, B-tree segments from format version 1 (#9481,
`v14.0.0-beta.16`), Bitmap (version 1) / LabelList (version 2) segments (#9814, `v15.0.0-beta.2`),
NGram, RTree and MinHash LSH version 1 (#9858) and JSON version 1 (#9856, all in `v15.0.0`), and FTS
version 4 (#11018, v16) store **physical row addresses**, not row IDs (vector version 4 is opt-in, v17,
#11646; `rust/lance-table/src/format/index.rs:256-276`): "A segment persisted before
format version 1 (`IndexMetadata::index_version`) stores a row id here instead"
(`references/docs/format/index/scalar/btree.md:52`). Tables without stable row IDs keep the old
versions, since there the two are equal. "Older writers skip version 1 B-tree segments but still
extend their fragment coverage as if the stored identifiers were stable row IDs. An update to
another column can then suppress fallback scans for moved rows and silently lose matches"
(#10352); Bitmap and LabelList segments have the same exposure. The fix
is the writer-only `FLAG_ROW_ADDR_INDICES` (bit 18, `rust/lance-table/src/feature_flags.rs:149-153`),
derived from the final index list on every commit, restore and clone. It "does not modify
historical snapshots or repair index coverage already corrupted by an older writer. Such an index
must be rebuilt." **Unfenced window:** tables written by `v14.0.0-beta.16` through every `v14.0.x`
(the fence is in no v14 release) and `v15.0.0-beta.1` - `beta.6` carry address-domain segments
without the bit. Older readers skip an unsupported index version and scan the data. For an FTS index built by v16 or v17
on a stable-row-ID table, `v15.0.0` logs "version 4, which is not supported (<=3), ignoring it": a query
that names its column still answers by scanning, a plain-string query without a column errors (run here).
**Do not let `v15.0.0` compact such a table**: it is not fenced out, its commits clear bit 18, and its
compaction leaves the index unremapped, so v16 and v17 then return no FTS hits, with no error and full
reported coverage. `optimize_indices` does not repair it; recreate the index with `replace=True` (run here). A B-tree on the logical `_rowid` (field `-3`) is also the spec'd persisted reverse
lookup, "using its existing address-domain format" (`row_id_lineage.md:286-292`, #10150).

Assignment uses a monotonic `next_row_id` counter in the manifest; on a
commit conflict the writer rebases by re-reading the latest counter. On update, Lance writes a
new physical row, keeps the same `_rowid`, marks the old physical row deleted, and the row-id
index maps `_rowid -> (new fragment, new offset)`.

Row-id sequences are stored per fragment as a `RowIdSequence` protobuf (`protos/rowids.proto`)
with five compact segment encodings (Range, RangeWithHoles, RangeWithBitmap, SortedArray,
Array) - bitpacked. A row-id index is built at table load by aggregating all fragments'
sequences.

**Inline or spilled to hidden columns (v13, #9253, `format-change`; stable since `v14.0.0-beta.16`).** The `external_*`
arms of the three sequence oneofs (`DataFragment` fields 6, 8, 10) are **retired and reserved** -
"No Lance writer ever emitted them; the column arms replace that design"
(`docs/src/format/table/row_id_lineage.md:254-258`; `reserved 6, 8, 10`,
`protos/fragment_metadata.proto:77`), and Rust's `RowIdMeta::External` /
`RowDatasetVersionMeta::External` variants went with them. Sequences "small enough (~200KB encoded
and under)" stay inline (`row_id_lineage.md:195-197`); "A larger sequence is **spilled to a hidden
column of one of the fragment's data files**" (`:199-200`). The new arms `column_row_ids` (12),
`column_last_updated_at_versions` (13) and `column_created_at_versions` (14) are empty
`RowLineageColumn` markers: the column is found by reserved field id `-3` (`_rowid`), `-4`
(`_row_created_at_version`) or `-5` (`_row_last_updated_at_version`) in one of the fragment's
`files`, and must hold exactly `physical_rows` non-null values (`:199-237`). Rules worth knowing:

- Only values fixed before the commit spill (ids and created-at versions carried over by
  compaction or row rewrites); commit-assigned values stay inline so a retry can rewrite them
  (`:239-245`). A fragment with a v1 data file must keep every sequence inline (`:211-214`).
- Opt-in per table via the `lance.row_lineage.spill` config key, threshold
  `lance.row_lineage.inline_max_bytes` (default `200 * 1024`,
  `rust/lance-table-runtime/src/rowids/spill/write.rs:56-69`); "a table that never sets it is unchanged"
  (`row_id_lineage.md:246-248`).
- Any column arm sets bit 2048 in both words; a reader without it "would take the fragment to have
  no row IDs at all" (`:250-253`). **Supported in every build since `v14.0.0-beta.16`** (#9802 in
  code, #9886 in the docs): "Spilled row lineage is a stable table-format feature. Readers and
  writers that do not support bit 11 MUST refuse a dataset that requires it. Supporting the flag
  does not opt a table into spilling" (`:261-264`). The env var
  `LANCE_ENABLE_UNSTABLE_SPILLED_ROW_LINEAGE` is gone; `v13.0.0` and `v14.0.0-beta.1` - `beta.15`
  release builds refuse the bit unless that env var is set. (History: #9800 declared it stable in beta.12, #9885
  reverted that in beta.13 because it "merged before the required format vote completed".)

**Change data feed** (stable row IDs only): each row tracks `created_at_version` and
`last_updated_at_version`, queryable via SQL predicates on `_row_created_at_version` and
`_row_last_updated_at_version` to find rows inserted or updated between two versions. Before
`v15.0.0-beta.8` the row-change readers (inserted / updated / upserted rows between versions) on a
table **without** stable row IDs "silently returned empty change sets"; they now reject it (#10521).
Before v16 a partial update could stamp untouched rows with the previous version, so an updated-rows
delta returned them (#12729). Delta readers take `columns=` for inserted (v16, #12483), updated and
upserted rows (v16, #12693), and `change_counts()` counts changes without reading payloads (v17, #13417).

### Stable row IDs in hand-assembled transactions

If you build fragments yourself and commit them (distributed write, Ray/Spark workers), stable
row IDs stop being automatic and become **your** responsibility. Three rules, all of them
silent-failure modes if broken (`docs/src/guide/distributed_write.md`):

- **Populate `row_id_meta` on every fragment you write.** A fragment written without it commits
  successfully while **silently giving every rewritten row a fresh identity**, breaking `_rowid`
  for anything downstream that depends on it. There is no error.
- **Never mint row ids yourself.** Ids come from a counter in the manifest, and a commit that
  loses a race is retried against the version that won - which may have consumed the very ids
  you picked. The commit assigns them after conflict resolution.
- **Leave `created_at_version_meta` and `last_updated_at_version_meta` as `None`.** Lance
  derives both at manifest-build time; supplying them is not needed.

Build the metadata with `lance.fragment.RowIdSequence` (v11, #8356). Duplicate ids are now
rejected outright - previously `[1, 1, 2]` silently encoded to `[1]`, because the segment
encodings represent a sorted run as a range plus its holes, so a repeated value became a shorter
sequence with a spurious hole.

---

## 9. Transactions and concurrency

Lance uses **MVCC**: each commit creates a new immutable version; concurrency is **optimistic
with automatic conflict resolution** (`docs/src/format/table/transaction.md`).

### 9.1 Commit protocol

A transaction commits by writing the next manifest file, which must be written exactly once
even under concurrent writers. This relies on atomic object-store primitives -
**rename-if-not-exists** or **put-if-not-exists** (conditional PUT). A `Transaction` protobuf
is written to `_transactions/{read_version}-{uuid}.txn`, then the manifest. A
conflict-free commit is 1 read IOP + 2 write IOPs. Since v16 the `uuid` in that name is minted per
attempt and is **not** `Transaction.uuid` (#11657): resolve the file through
`Manifest.transaction_file`, never by building the name. (On v15.0.0 the names match, and
resubmitting a committed transaction that then fails deletes the committed version's file.)

The `Transaction` message carries `read_version`, `uuid`, optional `tag`, a
`transaction_properties` string map, and a `oneof operation` with **17 wire operation types**
(`protos/transaction/transaction.proto:373-398`; one file, `protos/transaction.proto`, before v15):

`Append`, `Delete`, `Overwrite`, `CreateIndex`, `Rewrite`, `DataReplacement`, `DataOverlay`,
`Merge`, `Restore`, `ReserveFragments`, `Update`, `Project`, `UpdateConfig`,
`UpdateMemWalState`, `Clone`, `UpdateBases`, and `CompositeOperation` (Transaction V2, new in the
`v15.0.0` final, below).

The Rust `Operation` enum has **18 variants** since `v15.0.0` - those 17 plus `Unknown {}`
(`rust/lance-table/src/transaction/operation.rs:48-282`, #9482), which is never encoded on the
wire (below). `DataOverlay` arrived in v9 (PR #7535/#7536): it attaches overlay files
supplying new values for a subset of `(row offset, field)` cells without rewriting a fragment's
base data files (section 5). It is **unstable** - env-gated by
`LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES`, and release builds refuse overlay datasets (feature
flag 64 treated as unknown). The `oneof operation` tags
run 100-116, and field numbers 100-199 are formally reserved for operations (`:369-371`). Do **not**
count `RewriteRows` / `RewriteColumns` toward the total - those are variants of `UpdateMode`, a different enum living
in the same Rust file.

**Transaction V2: action sets** (#7954, #8644-#8646; in the `v15.0.0` final). A `CompositeOperation`
is an ordered list of `UserStep { description, actions }`, where each action is a manifest *delta*,
committed atomically (`protos/transaction/actions.proto`). "The wire format is not experimental"; the
Rust API is, and "some operations cannot be expressed as actions yet"
(`rust/lance-table/src/transaction/action.rs:48-52`).

- **Never written by default.** `CommitBuilder::execute` returns `NotSupported` unless the caller sets
  `with_experimental_composite_operations(true)` per commit
  (`rust/lance-table-runtime/src/commit/builder.rs:964-973`); Java and Python cannot build one.
- **Vocabulary**: 24 actions in v15.0.0, 25 in v17. `AddFragment`, `AddDataFile`, `AddField`,
  `AddBase`, `AddClustering`, `TombstoneFieldData`, `RemoveFragment`, `SetDeletionFile`,
  `AddOverlays`, `RefreshRowVersionMetadata`, `UpdateCompactedSsTables`, `AlterField`, `DropField`,
  `AddIndexSegment`, `RemoveIndexSegment`, `AdjustIndexCoverage`, `DropIndex`,
  `AppendFragReuseTransition`, `TrimFragReuse`, `ReserveFragmentIds`, `ReserveRowIds`, `ResetTable`,
  `ConfigUpdate`, `AssertUniqueKeys`, `AssertCellsUnchanged`. An id minted in the operation is a `Local`
  token resolved at apply. Since v16 fields are private: build through `new` / `try_new`, or
  `*_unchecked` where the caller certifies stored bytes (#11014).
- **Readers.** Any version opens and scans the table. To read history or check conflicts, pre-v14 fails
  to decode it, v14 sees `Unknown` (conflicts with everything), v15.0.0 decodes it. An action the build
  does not know is an error, never skipped: clustering ids and object metadata travel in new arms
  (tags 25-27; format in v16 #11961, runtime in v17 #11973), so v15 and v16 refuse those.
- **Conflicts.** Two action sets compare what they touch; isolation is snapshot, so a write computed
  from a read must declare it with `AssertCellsUnchanged`. Against a legacy operation v15.0.0 always
  returns a retryable conflict; since v16 (#10473, #10474) both forms are compared over the commit
  window, and only operations that cannot state a footprint (`UpdateMemWalState`, `Unknown`, fragments
  with spilled row IDs) still always conflict. `transaction.md:867-869` still says every mixed pair
  fails closed; the code is authoritative.

**The inline transaction moved to manifest field 23 (`v14.0.0-beta.2`, #9482).** "Lance v1.0
through v11.0 decode the inline transaction (manifest field 21) while opening a version, and fail
if it contains an operation they don't know" - so any new op type written inline would make that
version unopenable for them. New writers store it in `transaction_section` (field 23), which
those readers ignore; `transaction_section_deprecated` (21) is still read for old manifests but
"New writers must leave it absent" (`docs/src/format/table/transaction.md:41-47`,
`protos/table.proto:232,241`). Decoding is now total: "An undecodable or unsupported Transaction
message must not make the manifest unreadable", and an op number in 100-199 the reader does not
know decodes as `Operation::Unknown`, which "conflicts with every concurrent transaction" and must
never be re-encoded or committed (`transaction.md:45`). Rust-side breaks: exhaustive matches need
an `Operation::Unknown { .. }` arm, and since v15 a `CompositeOperation(_)` one
(`Unknown` is `#[non_exhaustive]` and cannot be constructed
outside `lance-table`), and `From<&Transaction>` for `pb::Transaction` / `format::Transaction`
became `TryFrom`, failing on `Unknown`. The PR is labeled `format-change`, **not**
`breaking-change`, so the release bot did not count it toward the major bump - the label is a floor.

**Large transactions spill out of the manifest (v11, PR #7881).** Transactions whose serialized
size exceeds `MAX_INLINE_TRANSACTION_BYTES` are no longer inlined into the manifest and live
only in their external `_transactions/` file; readers use the existing fallback path. The
shipped threshold is **20 MiB** - `rust/lance-table-runtime/src/commit/publish.rs:353` under
`#[cfg(not(test))]`; the 64 KiB figure quoted in the PR description is the `#[cfg(test)]` value only.
The transaction file is retained as long as the manifest referencing it.

**The opposite switch is public since v16 (#11232).** `with_disable_transaction_file(true)`
(`write_dataset(disable_transaction_file=True)`) skips the `_transactions/` file, inlines the
transaction whatever its size and sets writer flag 32. It is per commit (a later commit without it
writes the file again) and defaults to false. Writers before v1.0.0 refuse that version; readers before
v14 return no transaction for it and "cannot rebase a concurrent commit across it".

**Proto renames (v10, BREAKING for proto consumers).** The MemWAL vocabulary change (section 10)
touched `protos/table.proto` and the transaction proto: message `FlushedGeneration` ->
`SsTable`, `MergedGeneration` -> `CompactedSsTable`; `ShardManifest.flushed_generations` ->
`sstables` (tag 8), `MemWalIndexDetails.merged_generations` -> `compacted_sstables` (tag 9),
`Transaction.Update` field 5 and `Transaction.UpdateMemWalState` field 1 likewise renamed, and
`IndexCatchupProgress.caught_up_generations` keeps its name but changes element type. **No
message or field was deleted and no tag number was reused or renumbered** - "Proto field numbers
are unchanged (wire-compatible), and `ShardManifest` persists as protobuf, so there is no
on-disk change" (PR #7943). The break is at the generated-symbol level: anything compiling these
protos must regenerate. Separately, `cache_key_prefix = 8` was removed and reserved in the
non-`protos/` file `rust/lance-index/protos-cache/cache.proto` (PR #7878).

Notable semantics: `Rewrite` reorganizes data without semantic change (compaction) and
changes row addresses; `Merge` adds columns and is "overly general" / high-conflict (prefer
`Rewrite`/`DataReplacement`/`Append`); `Update` has two modes - `REWRITE_ROWS` (optimal when
few rows change) and `REWRITE_COLUMNS` (optimal when few columns change across many rows);
`Clone` (shallow = metadata-only referencing the source via `base_paths`, or deep = native
object-store copy) can only be the first operation in a dataset so it never conflicts.
`DataReplacement` gained `data_change` (field 2, #9705, `v15.0.0-beta.2`): "Absent means true,
which is what a writer that predates this field meant. False means the values were only moved to
new files: index coverage, overlays, and row update versions are left as they are"
(`protos/transaction/transaction.proto:315-320`) - the way to re-layout a column without invalidating indexes.

**A raw deep `Clone` commit is rejected (v13.0.0, #9555).** A deep clone is two steps -
`Dataset::deep_clone` copies the files, then commits `Clone { is_shallow: false }`, which rewrites
every reference to the target. Python `LanceDataset.commit(LanceOperation.Clone(...))` and Java
`CommitBuilder.execute` could submit that commit without the copy: "The commit succeeds and
`count_rows()` looks right, but the target has no `data/` directory and any scan fails".
`CommitBuilder::execute` now refuses it with `InvalidInput` before any I/O (Python raises
`OSError`, Java `IllegalArgumentException`); shallow clones and `create_branch` are unaffected.
Targets created the old way must be re-cloned with `deep_clone`.

### 9.2 OCC retry and conflict resolution

`commit_transaction` computes `target_version = read_version + 1`, then runs a retry loop
(`rust/lance-table-runtime/src/commit/transaction.rs`). Each attempt loads concurrent transactions since
`read_version`, builds a `TransactionRebase`, and produces a rebased transaction. The retry
budget is `CommitConfig.num_retries`, **default 20** (`rust/lance-table/src/io/commit.rs:2524`;
settable via `CommitBuilder::with_max_retries`), alongside a wall-clock `retry_timeout`, default
30 s (`DEFAULT_COMMIT_RETRY_TIMEOUT`, `rust/lance-table-runtime/src/commit/retry.rs:28`; process-wide
override `LANCE_COMMIT_RETRY_TIMEOUT_SECS`; `CommitBuilder::with_retry_timeout`). `with_timeout` bounds
the whole call, default 30 minutes. Backoff is slot-based, seeded from the first attempt's observed
commit latency. `num_retries == 0` on an `Overwrite` triggers strict-overwrite mode (not subject to any
rebasing). **v17 fixed an off-by-one** (#12554): n now buys the first attempt plus n retries; through
v16 it bought `max(n, 1)` attempts, so 1 meant no retry.

`delete`, `update` and `merge_insert` wrap this in a second loop that re-plans on a retryable conflict:
`conflict_retries` 10, `retry_timeout` 30 s. Since `v15.0.0` (#11379) that deadline is checked before a
commit starts and never cancels a started one; before, a write that had landed could be reported as
`TooMuchWriteContention`, and retrying `n = n + 1` applied it twice.

**Safe re-submission of an append** (`v15.0.0`, #11411): put a job id in `transaction_properties` and
call `CommitBuilder::with_append_idempotency_property(name)`. If an append with that value committed
after the same `read_version`, no version is published and `Error::append_already_committed_version()`
names the winner. Every writer must opt in and reuse the original `read_version`. Python
`commit(append_idempotency_property=)` / `AppendAlreadyCommittedError` and Java since v16 (#12519).

**The retry clock starts after catch-up (v14 line, #9631; not in `v13.0.0`).** The first attempt
replays every version committed since the read version; that no longer counts against
`retry_timeout`. Before, an index build or compaction thousands of versions behind could fail its first
conflict with `TooMuchWriteContention: Attempted 1 times, but failed on retry_timeout`.

Three conflict outcomes:

- **Rebasable** - the transaction is transformed to incorporate the concurrent change while
  preserving intent, then retried automatically inside the commit layer.
- **Retryable** - cannot rebase but can be re-executed at the application level against the
  new version; returns a retryable conflict error. **"Against the new version" is the caller's
  job (field-observed):** an application-level retry must reopen or `checkout_latest` the
  dataset before re-running the operation. Retrying on the same cached `Dataset` handle re-plans
  against the same stale snapshot and loses the same race every time - an update racing a
  concurrent fragment rewrite exhausted three attempts in about a second until the handle was
  refreshed between attempts, after which it succeeded on the next try.
- **Incompatible** - a fundamental conflict; the commit fails non-retryably.

Compatibility is per-operation and not bidirectional. Examples: `Append` is compatible with
almost everything including itself (conflicts with `Overwrite`/`Restore`/
`UpdateMemWalState`, and since `v15.0.0-beta.8` with a `Merge` that replaced a field it wrote -
below); `Rewrite` is incompatible with `CreateIndex` by default because it
changes row addresses - **unless a fragment reuse index or stable row IDs are in use**, which
decouple logical identity from physical address and let those operations proceed without
conflict.

Two `v13.0.0` matrix changes, both closing silent-corruption rebases:

- **`Restore` vs `UpdateConfig`** (#9361, `format-change`). An `UpdateConfig` carrying schema or
  field-metadata updates could rebase over a restore in either commit order, reinstating metadata
  the restore discarded. It is now an **incompatible** conflict in both directions - "UpdateConfig
  (only if it updates schema or field metadata, which a restore rewinds)"
  (v15.0.0 wording; now
  `docs/src/format/table/transaction.md:376-383` and `:491-493`). Plain config upserts still
  rebase over a restore.
- **`Update` vs `Project`** (#9436). `Update` used to tolerate any `Project`, so "a column rewrite
  could commit over a projection that removed the very field it rewrote", leaving a data file for
  a field the schema no longer has. `check_update_txn` now returns a **retryable** conflict when a
  concurrent `Project` dropped any field in `fields_modified`
  (`rust/lance-table-runtime/src/commit/conflict_resolver/check.rs:478-493`) - the same
  rule `DataReplacement` already had. The spec's Update compatibility list (`transaction.md:441-470`)
  does not mention it yet; the code is authoritative.

Four `v15.0.0` matrix changes of the same kind - each turns a silent rebase into a conflict
(retryable, except the last), so callers that previously "succeeded" may now see conflicts:

- **`Project` vs schema / field-metadata updates** (#10512, beta.8): "Stale `Project` transactions
  replace the complete schema from their read version and currently rebase over schema or field
  metadata updates, silently discarding committed metadata." Now a conflict in either order.
- **`Append` vs a concurrent column replacement** (#10502, beta.8): a nullable cast or
  drop-and-readd replaces field IDs, and "Appended files could retain the old IDs and silently
  read back NULL under the new schema." Append now checks its files' field IDs against the
  concurrent `Merge` - so `Append` is no longer compatible with every `Merge`.
- **`CreateIndex` vs `DataReplacement` of a packed parent** (#10341, beta.8, `critical-fix`): an
  index on `s.x` "could commit over a concurrent replacement of `s` and return stale rows".
- **`Restore` vs table-metadata updates** (#10629, beta.10): **incompatible** in either commit order,
  so stale clustering-provider keys cannot be replayed over restored definitions.

Also in `v15.0.0`, a commit that depends on its read version's schema is refused when
`cleanup_old_versions` removed versions in between (#11079).

**v17 relaxes deletes and per-key metadata.** On v15.0.0 each of these conflicts:

- Two deletes hitting the same rows: the deletion vectors are unioned (spec #12742, code #12739). An
  `Update` on either side still retries. `num_deleted_rows` now counts rows this commit removed.
- A delete over a `data_change = false` column repack of its fragment (#12566, #12551). An `Update`
  over one still retries (`check.rs:614-624`).
- Field-metadata updates of different keys on one field (#12918).

**And closes more silent losses**: a stale delete, or delete-only merge, over a `DataOverlay` covering
its rows (#12292 v16, #13401 v17); a stale whole-map `update_config(..., replace=True)`, which cleared
the winner's keys (#13234, v17, incompatible); `drop_index` racing a compaction that re-UUIDed the
segment, which reported success and dropped nothing (#13115, v17, retryable).

**`preserves_nullability` on `Project` / `Merge`** (v11, #8347,
`protos/transaction/transaction.proto:179,192`). The default `false` means "this operation makes no
nullability assertion". A nullability
*tightening* must **not** set it: the producer proved the claim by scanning at its read version,
so a concurrent write can falsify it - which is why such a projection now **conflicts with any
value-write in either commit order**. The hole this closed: `alter_columns` proved NOT NULL by
scanning, then committed a `Project` that conflicted with nothing, so a write racing the scan
could land nulls that then fail to read under the tightened schema.

**Dataset *creation* is not covered by any of this.** OCC protects *commits*; the create path
has no retry loop at all - `do_commit_new_dataset` carries an in-repo
`// TODO: Allow Append or Overwrite mode to retry using` comment
(`rust/lance-table-runtime/src/commit/create.rs:490`) and returns `DatasetAlreadyExists` on collision
(`:571`, `:588`) - after first checking whether an ambiguously reported write was in fact its own
(`verify_commit_outcome`). The retry classifier matches exactly one arm,
`Error::RetryableCommitConflict` (`rust/lance-table-runtime/src/commit/retry.rs:184`), returning every
other error immediately (`:216`);
and `execute_with_retry` takes an existing snapshot (`Arc<S>`), so it structurally cannot cover
creation.
Upstream's own concurrency test creates the dataset first and *then* races appends. Racing
`create` from multiple processes is an application-level problem: create once, or treat
`DatasetAlreadyExists` as "someone else won" and re-open.

### 9.3 Commit handlers

The commit strategy is pluggable via the `CommitHandler` trait. Routing by URI scheme
(`rust/lance-table/src/io/commit.rs`):

| Scheme | Handler |
|--------|---------|
| `file` / `file-object-store` (non-Windows), `s3`, `gs`, `az`, `abfss`, `oss`, `tos`, `memory`, `shared-memory`, `goosefs` | `ConditionalPutCommitHandler` (`rust/lance-table/src/io/commit.rs:1862-1879`) |
| `cos`, `cosn` since v16 (Tencent) | `TencentCosCommitHandler` - **fails closed**, see below (v11, #8369) |
| `file` (Windows) | `RenameCommitHandler` |
| `s3+ddb` | `ExternalManifestCommitHandler` (DynamoDB; requires the `dynamodb` feature) |
| anything else | `ConditionalPutCommitHandler` since `v15.0.0`, unless its provider says otherwise (v16); `UnsafeCommitHandler` before |

**Unrecognized schemes are safe by default from `v15.0.0-beta.8` (#8773).** Before, "every other
scheme fell through to `UnsafeCommitHandler`, which blind-writes the manifest with no
create-if-not-exists guard" - concurrent writers to an out-of-tree store registered through the
`ObjectStore` registry could overwrite each other and all report success. Now they get
put-if-not-exists and a loud conflict; a store that genuinely lacks conditional put must opt back
into `UnsafeCommitHandler` with a caller-supplied handler or, since v16 (#8774), by returning
`CommitHandlerType::Unsafe` from `ObjectStoreProvider::commit_handler()`. During a mixed rollout the GooseFS caveat
(`ops.md`) applies: an older writer still blind-writes, so upgrade every writer first.

**Tencent COS is the one store that cannot self-coordinate** (v11, #8369). COS silently ignores
put-if-not-exists on buckets that have *ever* had versioning enabled - even if versioning is now
suspended - so under the old `ConditionalPutCommitHandler` routing two concurrent writers could
both report success while one manifest overwrote the other. `cos://` now fails closed: a write
**requires** a custom distributed `commit_lock` or a custom `CommitHandler`, and errors without
one. If you have been writing to COS on an older Lance, treat past concurrent commits as
suspect.

`ConditionalPutCommitHandler` is the current default for nearly all stores. It uses the
object store's native conditional write (`PutMode::Create`, i.e. `If-None-Match: *`):

- **Plain `s3://`** works for safe concurrent writes - S3 supports conditional PUT natively,
  so no external lock is needed.
- **S3 Express** (directory buckets) - auto-detected; routed the same way.
- **GCS / Azure** - native atomic writes.
- **`s3+ddb://`** remains available for environments where conditional writes are
  unavailable: a DynamoDB table coordinates commits via conditional writes
  (`?ddbTableName=...`). The `ExternalManifestStore` remembers `(uri, version) -> manifest
  path` and stages then finalizes the manifest in the object store.

Note: the `commit.rs` module doc still says the S3 default is `UnsafeCommitHandler`
(`rust/lance-table/src/io/commit.rs:17-18`, unchanged at `v17.0.0-beta.4`) - that comment is
stale; the actual routing sends `s3://` to `ConditionalPutCommitHandler`.

**v10 commit-path changes.** `CommitBuilder::with_source_store` (`rust/lance/src/dataset/write/
commit.rs:154`, PR #7545) enables cross-store and cross-account `deep_clone`: per-file copy
streams source -> target when the stores differ and keeps the server-side `ObjectStore::copy`
fast path when `store_prefix` matches. The retry backoff is capped at `MAX_SLOTS = 128`
(`rust/lance-core/src/utils/backoff.rs:87`, PR #7883), but because "the cap is proportional to `unit`,
not absolute, a slow first attempt can still produce a multi-minute single sleep". Two correctness
fixes:
`Dataset::filter_deleted_ids` returned wrong results on stable-row-id datasets, breaking
`optimize_indices` with `batch.num_rows() != chunk.len()` (PR #7704), and `filter_addr_or_ids`
now errors on mismatched input lengths instead of silently truncating.

**v11 (beta.8): object storage became authoritative for external manifest stores (PR #8499).**
The external store is now described as "the concurrency coordinator and fast version index",
not the commit itself. The protocol re-labels its steps:

1. Stage the manifest under `{dataset}/_versions/{version}.manifest-{uuid}`.
2. **Reserve** the version in the external store with put-if-not-exists. This "selects one
   immutable staging object; it is not yet the canonical commit" - the previous wording called
   this step the commit.
3. Copy staging -> `{dataset}/_versions/{version}.manifest`. "Successful materialization at
   this deterministic path is the commit point."
4. Update the external-store pointer to the finalized path.

The load-bearing rule is about the ETag: **"Do not persist that ETag in the external store."**
Concurrent finalizers can copy the *same* selected immutable bytes into different physical
generations, and COPY plus external-store publication is not atomic, so a retained ETag makes
later readers reject a perfectly good canonical manifest with `Manifest e_tag mismatch` - a
dataset that reads as broken while its bytes are fine. Every helper therefore publishes the
same stable path-and-size tuple, and readers "ignore any legacy stored ETag because it is
neither content identity nor dataset-incarnation identity", validating **size** instead. The
HEAD's ETag is still handed to the current caller, purely so runtime caches do not collapse a
newly committed `Dataset` into an older cached one at the same URI and version.

Fault tolerance was re-cut along the same seam: a failure between steps 2 and 3 leaves a
pending reservation that readers retry; a failure between 3 and 4 leaves the canonical object
**committed** (readers use it and may repair the index); staging deletion is garbage collection
and never affects the commit outcome. Rollout needs no migration or quiesced cutover - new
readers ignore legacy stored ETags and legacy readers already accept finalized rows without
one - but while legacy *finalizers* remain in the fleet the pre-existing race can still
republish a stale ETag that a legacy reader rejects. Full protocol:
`references/docs/format/table/transaction.md`.

**v12 (beta.12): predecessor-conditioned publication (PR #8800), a `breaking-change`-labeled PR.**
`ExternalManifestStore::put_if_predecessor` "reserves a version only if the store's record for the
predecessor still carries the identity the writer observed", and `CommitHandler::commit_after`
publishes on that condition. Its contract is explicit that this is not the ordinary conflict path:
"Commit only if `predecessor` is still the manifest at its version, decided with the reservation;
otherwise [`Error::PrerequisiteFailed`], never a conflict"
(`rust/lance-table/src/io/commit.rs:1456-1458`).

The identity comes from a new `ManifestLocation` field - "A token unique to this manifest record
in the commit handler's store ... A dataset recreated at the same version has a different one"
(`pub identity: Option<String>`). **That field is the actual compile break**: the new trait
methods are all default-implemented, so only code constructing `ManifestLocation` with a struct
literal must change. No built-in store implements the conditioned contract, and unconditioned
commits behave exactly as before. The same struct broke literals again in `v15.0.0-beta.9`
(#9438): `last_modified: Option<DateTime<Utc>>` is "the object's write time, not
`Manifest::timestamp`", populated only by listings (`rust/lance-table/src/io/commit.rs:290-300`);
pass `None` when the source cannot provide it.

### v2 manifest paths are a compatibility fence

`CommitBuilder::enable_v2_manifest_paths` is **default true** for new datasets. The v2 naming
scheme is what "allow[s] constant-time lookups for the latest manifest on object storage" instead
of listing `_versions/`, but its own doc carries a warning worth reading before writing a dataset
other systems must read: "turning this on will make the dataset unreadable for older versions of
Lance (prior to 0.17.0)" (`rust/lance/src/dataset/write/commit.rs:244-253`). The parameter has no
effect on an existing dataset - migrate one with `Dataset::migrate_manifest_paths_v2`.

### 9.4 Cache keys and backend (v10, BREAKING)

Cache keys became an opaque 16-byte BLAKE3 digest (PR #7878). The format is stamped as
`pub const CACHE_KEY_FORMAT: &str = "blake3-128-v1"`
(`rust/lance-core/src/cache/key.rs:23`), and `InternalCacheKey` is now a newtype over
`[u8; 16]` (`key.rs:91`) rather than a three-field struct. **There is no runtime legacy-key
fallback**: every warm or persisted cache cold-misses after the upgrade. Upstream's guidance is
"Persistent backends should include `CACHE_KEY_FORMAT` in their physical namespace and allow
entries from older formats to age out."

Removed with it: `CacheBackend::invalidate_prefix`, `LanceCache::keys`, `CacheKeyIterator`,
`LanceCache::with_backend_and_prefix`, `Session::index_cache_keys`,
`Session::metadata_cache_keys`. Migration: "Replace `with_backend_and_prefix` with
`with_backend(...).with_key_prefix(...)`." New exports: `CacheKeySchema`, `CacheNamespace`,
`InternalCacheKey`, `KeyBuilder`, plus `QuickCacheBackend` and `recommended_cache_shards`.

**v11 added a component to the Row Id Sequence key** (#8078): it is now
`Dataset URI, fragment_id, row_id_meta`, up from `Dataset URI, fragment_id`. This was a
correctness fix, not a tuning change - keyed on `fragment_id` alone, a `WriteMode::Overwrite`
against a shared `Session` served the *previous* generation's sequence, corrupting stable row
ids. See the data-loss roundup in `changelog-v7-v17.md`. Java can now also select a registered
native cache backend by URI (e.g. `moka://?capacity=1048576`) or `CacheBackendConfig`, mutually
exclusive with the size options (#8446).

**quick_cache is now the default backend** for both the index cache (PR #7953) and the metadata
cache (PR #8013) - hard-wired in `Session::new`, with no env var or Cargo feature to opt out.
The operationally important consequence is an **admission ceiling**: the metadata cache (and the
index cache in v10-v12) splits its weight budget evenly across `min(cpus / 2, capacity / 4 GiB)`
shards (floor 1, rounded down to a power of two) and refuses entries heavier than a shard's share,
with no error. The index cache uses one shard from `v13.0.0` and, since v16 (#11609), shards that
borrow each other's budget, so only an entry larger than about the whole cache is refused. The io_uring handle cache (needs TTL) and the MemWAL SSTable cache (needs
predicate invalidation) stay on moka. Measured FTS effect at concurrency 128: 180.7 -> 1340.6
qps, 710 -> 96 ms, 47% -> 93% CPU.

**Cache backends became pluggable in v11 (PR #7683)**, which reopens the "no opt-out" statement
above. A `BackendConfig { kind, options: HashMap<String, String> }` plus a process-wide registry
(`register_backend`, `build_from_config`, `rust/lance-core/src/cache/registry.rs:126,153`) let
you supply your own implementation, and `parse_backend_uri` / `build_from_uri`
(`cache/backend_uri.rs:51`) accept a compact single-string form -
`moka://?capacity=1073741824`. Wired into sessions via `Session::with_cache_backends`
(`rust/lance/src/session.rs:551`). The only built-in `kind` is `moka`, whose sole option is
`capacity`. Duplicate `kind` registration returns an error rather than silently overriding an
existing constructor.

**Reported cache sizes changed in v11 (PR #8159, behaviourally breaking).** `CacheBackend` gained
a defaulted `deep_size_of_entries` method (`rust/lance-core/src/cache/backend.rs:458`), because
`LanceCache` previously "returned the backend weighted size, whose per-entry weights are each
computed with a fresh `DeepSizeOf` context. Shared `Arc` and Arrow allocations were therefore
charged once per cache entry, and shared `LanceCache` handles could charge the full cache
repeatedly." `approx_size_bytes` is now documented as a fallback "when exact entry traversal is
unavailable". Source-compatible, but **anything budgeting or alerting against
`LanceCache::deep_size_of()` will see smaller numbers after upgrade** - recalibrate thresholds
rather than treating the drop as a cache regression.

---

## 10. MemWAL

**MemWAL is experimental.** It is an LSM-tree architecture layered on a normal Lance table to
absorb high-throughput streaming writes while keeping indexed read performance
(`docs/src/format/table/mem_wal.md`). The Lance table is the **base table**; on top sit
**shards** that take writes and are asynchronously merged back. The spec is an on-disk-layout
contract; in-memory buffering and scheduling are implementation-defined.

### Architecture

> **Terminology changed in v10 (PR #7943, #7957).** What earlier versions called a *flushed
> MemTable* / *flushed generation* is now an **SSTable**, and *merge* into the base table is now
> **compaction**. The rename runs through the spec, Rust, Python, Java, and the protos. Field
> numbers are unchanged, so on-disk data and the wire format are compatible - but every symbol
> and binding name changed, with **no deprecation shims**. Mapping table at the end of this
> section.

- **Shard** - the unit of write scale-out; exactly one active writer per shard. For
  primary-key tables, all rows of a PK must map to one shard (otherwise inter-shard compaction
  order can resurrect stale rows). Append-only MemWAL tables may omit the primary key.
  Sharding is also a **read** optimization, not only a write one: "When sharding specs are
  available, the planner evaluates query predicates against shard fields and skips shards whose
  computed shard values cannot match" (`mem_wal.md:634`). A predicate over the shard field
  therefore prunes whole shards before any data is touched - so choosing shard fields that
  appear in common filters buys read selectivity, not just write parallelism.
- **MemTable** - holds rows before flush; a list of Arrow record batches. **A MemTable does not
  have a generation** - generation numbers belong to SSTables. `current_generation` in the shard
  manifest "is the generation number to assign to the next SSTable created by flushing the
  MemTable" (`docs/src/format/table/mem_wal.md:327`).
- **WAL** - durable storage of all MemTables in a shard, ordered by generation. Each WAL
  entry is an Arrow IPC stream file at `_mem_wal/{shard_id}/wal/` (`_{dir_id}_mem_wal/` for an
  incarnation created by v15, see Fencing and GC), named with bit-reversed
  64-bit binary (spreads sequential writes across S3 partitions). The writer epoch is in the
  Arrow schema metadata under `writer_epoch` for fencing; since `v14.0.0-beta.5` (#9712,
  `format-change`) a `generation` key records the MemTable generation the entry's batches belong
  to, so replay can rebuild generation boundaries (absent in WAL-only mode, `mem_wal.md:106`). The
  same PR added `ShardWriter::evolve_schema`, which moves a live writer onto a base-table schema
  change by sealing the active MemTable instead of forcing a reopen and WAL replay.
- **SSTable** - "the immutable result of flushing a MemTable" (`mem_wal.md:132`), itself a Lance
  table at `_mem_wal/{shard_id}/{hex}_gen_{i}/`, with pre-built indexes and a PK bloom filter.
  The name is deliberate despite the layout: "Unlike a classic LSM sorted string table, a MemWAL
  SSTable is not sorted by key; random access is instead served by its BTree primary-key
  sidecar. It is called an SSTable because it is an immutable, persisted, indexed run"
  (`mem_wal.md:137`). Its columns "carry the base table's field ids as of the MemTable's schema,
  not ids numbered afresh, since readers and the compactor match them to the base table's columns
  by field id" (`:134`). **`v14.0.0-beta.9` through `beta.12` broke this**: with #8658 "every new
  dataset renumbers its fields from 0, so after a column drop the ids stop lining up and values
  land in the wrong column" in flushed generations. #9857 fixed it in beta.13; generations flushed
  by those betas after a column drop must not be compacted into the base table.

  **v12 added three optional accounting fields** to the `SsTable` proto message (#8981,
  `v12.0.0-beta.14` - the only `format-change`-labeled PR in that range):
  `in_memory_bytes` (field 3), `physical_rows` (field 4), `primary_key_bytes` (field 5)
  (`protos/table.proto:763,768,779`). They record "what the SSTable holds, as the writer's
  MemTable accounted for it at flush" (`mem_wal.md:153-154`).
  **v17 adds** `oldest_write_millis` (field 6) and `blob_bytes` (field 7) (#12904).

  Three traps. (1) These are **payload estimates, not read-cost bounds**: `in_memory_bytes`
  "excludes the per-array structure a reader materializes, so a consumer budgeting memory from it
  must add its own headroom." (2) `physical_rows` counts "the older duplicates of a primary key
  that the generation's deletion vector masks. A scan applying the deletion vector yields fewer."
  (3) **Absence is not zero**: "An entry written before they existed records none of them, and a
  reader must not treat an absent value as zero; `primary_key_bytes` is also absent on a table
  with no primary key" (`mem_wal.md:182-184`). Downstream code constructing `SsTable` with a
  struct literal needs updating.
- **Shard manifest** - source of truth per shard: `writer_epoch`, shard assignment, WAL
  pointers, and "**SSTable generation state**: `current_generation` and `sstables`"
  (`mem_wal.md:313`). Versioned, immutable, committed via put-if-not-exists.
  **v12 renamed and narrowed `ShardManifestStore`** (#8640): `read_latest` -> `latest`,
  `read_latest_uncached` -> `refresh_latest`, and `write` became crate-private - callers reach
  it through `commit_update`, `claim_epoch`, or `initialize_shard`
  (`rust/lance/src/dataset/mem_wal/manifest.rs:199,216,764`). Existing `commit_update` closures
  need no change: setting `version: current.version + 1` is exactly what the check expects.
- **MemWAL Index** - one per table, centralizing config, **compaction progress**
  (`compacted_sstables`, "the last SSTable compacted into the base table for each shard",
  `mem_wal.md:43`), index catchup, and shard snapshots. Tied to the `UpdateMemWalState`
  transaction. Config gained **`maintain_all_indexes`** (`MemWalIndexDetails` field 12,
  `protos/table.proto:885`; #9335, v14 line): set, `maintained_indexes` is ignored and the set "is
  resolved from the table's indexes each time a MemTable is built, so an index created after the
  MemWAL was installed is picked up and a dropped one falls out"; an index kind the writer cannot
  mirror is skipped rather than making the table unwritable, while an explicitly named one it
  cannot mirror is an error (`mem_wal.md:381`). "Absent and empty `maintained_indexes` mean maintain
  nothing, while set and empty means maintain everything."

**Two MemWAL internals live only in the mirror.** `references/docs/format/table/mem_wal.md`
carries the reader-side **"Query Planning" / "Indexed Read Plan"** model - how sources are
collected and ranked, where "Each source is tagged with its shard and freshness tier. SSTable
sources are also tagged with their generation" - and, in Appendix 3, the exact **bucket transform
hash** (32-bit wrapping `fmix`/`rotl32` mixing) that decides shard bucketing. Read the mirror for
either; reimplementing bucketing from anything else will not interoperate.

### MemWAL is a parallel stack, not an integration into `Dataset`

Three properties decide whether MemWAL is adoptable for a given system, and none of them are
stated in the spec pages. All three were re-verified at `v17.0.0-beta.4`.

- **`Dataset::scanner()` has no MemWAL integration.** It returns base-table rows only, and
  checks for a MemWAL only to refuse cursor pagination and `total_hits` on such a table
  (`rust/lance/src/dataset/scanner/pagination_exec.rs:1521`, `metadata.rs:413`). Fresh rows -
  MemTable, WAL, and un-compacted SSTables - are reachable
  only through `LsmScanner` (`rust/lance/src/dataset/mem_wal/scanner/builder.rs:205`), which is a
  **narrower** API than the normal scanner: no SQL, no joins, no aggregation, no `take` (ordered
  top-k in Rust since #9214, `v15.0.0`; Python `order_by` only from v17). Through v16 the caller assembles `ShardSnapshot`s from the shard
  manifests; v17 adds `LsmScanner::latest(dataset)` and `Dataset::mem_wal_shard_snapshots()` (#12844, Python and
  Java too), which see flushed SSTables but not another process's MemTable or WAL. A system
  needing DataFusion-grade query over fresh data does not get it from MemWAL.
- **No manifest feature flag marks a MemWAL table.** The defined flags run through bit 26
  (`rust/lance-table/src/feature_flags.rs:18-205`) and none of them means "this table has a
  MemWAL" - the one that briefly existed, `FLAG_MEM_WAL_INDEX_CATCHUP`, was retired before the
  `v11.0.0` final. So an ordinary reader opens the dataset happily and **silently sees only
  base-table data**, missing everything not yet compacted. That is a correctness-of-expectation
  hazard with no error surface, not a format hazard.
- **No SSTable compactor ships in-tree.** The spec fully describes an SSTable Compactor and a
  Garbage Collector, but the workspace contains no struct implementing either - adopting MemWAL
  means writing and operating both yourself.

**Read freshness.** The ordering rules grew from three to five, with the MemTable given its own
explicit tier: "The active MemTable is newer than every published SSTable" (`mem_wal.md:81`),
and any uncompacted SSTable wins over the base table. The background job formerly called the
*MemTable Merger* is now the **SSTable Compactor**: "The compaction uses Lance merge-insert
semantics and updates `compacted_sstables[shard_id]` atomically with the base-table commit"
(`mem_wal.md:540`).

### The appender/tailer/flusher model

Rust write path (`rust/lance/src/dataset/mem_wal/`):

- **`ShardWriter`** - the main per-shard writer interface. `ShardWriter::open` does
  epoch-based fencing once.
- **`WalAppender`** - the lowest-level primitive: single-entry synchronous atomic appends via
  put-if-not-exists, no buffering, owns the object store + epoch + position state.
- **`WalFlusher`** - buffers the WAL for durability.
- **`WalTailer`** - ordered reader of WAL entries from one shard.
- **`MemTableFlusher`** - flushes a frozen MemTable to a Lance file (producing an SSTable).

`ShardWriterConfig.enable_memtable` (default `true`) controls whether a MemTable layer is
maintained. With `enable_memtable == false` (**WAL-only mode**) no MemTable/index is
allocated and `index_specs` must be empty. Key defaults: `durable_write` true,
`max_wal_buffer_size` 10MB, `max_wal_flush_interval` 100ms, `max_memtable_size` 256MB,
`max_memtable_rows` 100,000, `max_unflushed_memtable_bytes` 1GB (backpressure budget - writes
block, never fail).

**v17 changes how a writer is configured.** Table defaults recorded at `initialize_mem_wal` were
ignored on open through v16; now explicit options win over table defaults, then built-ins (#13026).
Defaults stored by older versions stay ignored unless `with_unversioned_defaults()`. Rust opens through
`mem_wal_writer_builder(shard_id)`; `mem_wal_writer(id, config)` is deprecated. New table-level settings:
`max_in_flight_wal_puts` (default 1, max 4, #13057) and `blob_upload_deadline` (5 min).
`max_wal_flush_interval` must now be above 0 and at most 60 s. `ShardWriter.flush()` is public in Python
and Java (#12875, #13171).

Python `ShardWriter.put()` / `delete()` cap one call's buffered input at `max_bytes`, 256 MiB by
default, and reject more before submitting (`v15.0.0`, #11228; Java v17, #13134).

### In-memory HNSW

The in-memory MemTable can carry a **Lance-native HNSW vector index** (new in v7 - PR #6795;
constructor `MemIndexSpec::hnsw` since v14, formerly `MemIndexConfig::hnsw`). HNSW is
self-contained (no centroids/codebook needed); only the distance metric is inherited from the
base index. Also supported as MemTable indexes: BTree scalar and FTS.

**MemTable index kinds became plugins (v14.0.0-beta.11, #9803-#9805, unlabeled Rust breaks).**
"Removed: `MemIndexKind`, `MemIndexConfig`, `BTreeIndexConfig`, `HnswIndexConfig`,
`FtsIndexConfig`, `validate_index_configs`, `IndexStore::from_configs`. Replacements:
`MemIndexSpec` (with `btree`, `hnsw`, `fts` constructors), `validate_index_specs`,
`IndexStore::from_specs`" (#9803). A `MemIndexPlugin` declares which base-table index it
maintains, and `MemIndexSpec` (`rust/lance/src/dataset/mem_wal/index/plugin.rs:601`) carries the
plugin, field ids, columns, resolved params and the base index's `index_details`; `ShardWriter::open`
and `replace_index_configs` take `Vec<MemIndexSpec>`. #9804 removed `ScalarPredicate` and
`BTreeIndexExec` in favour of `ScalarMemIndexExec`, which "answers a filter from any filter
index"; #9805 added `ShardWriterConfig.index_overrides` for per-index build parameters. Since v9, **prefiltered LSM vector and full-text search** is supported across
all three source tiers (base table, SSTables, in-memory MemTable), threading a prefilter
through the Python and Java bindings (PR #7138).

### Fencing and GC

Writer fencing is epoch-based, single-writer-per-shard: a writer increments `writer_epoch` in
the shard manifest; a writer whose local epoch is below the stored epoch is fenced and must
abort. Fenced writers' WAL entries are not discarded (they were valid when written) and are
replayed by the new writer. SSTables and their WAL files become GC-eligible only
after the SSTable is compacted into the base table, all indexes have caught up, and no retained
base version references them. MemWAL GC is separate from `cleanup_old_versions`.

**MemWAL incarnations (`v15.0.0-beta.6`, #10432, `format-change`).** A stale writer, flush or
compaction job can outlive the MemWAL it belongs to (MemWAL disabled, table dropped and recreated)
and used to write into the next incarnation's `_mem_wal/`. Now `initialize_mem_wal` mints an
8-hex `dir_id` into `MemWalIndexDetails.dir_id` (field 13): it "Names this MemWAL's storage
directory, `_{dir_id}_mem_wal/` under the table's base path; empty means the legacy `_mem_wal/`"
(`protos/table.proto:923-931`). Every MemWAL commit names it (`UpdateMemWalState.dir_id = 2`,
`Update.mem_wal_dir_id = 11`, `protos/transaction/transaction.proto:265,358`), and manifest build rejects a
mismatch with the new never-retryable `Error::StaleMemWal` (`rust/lance-core/src/error.rs:432-439`).
Lifecycle primitives: `fence_shard` "writes a sentinel at the WAL tip ... so that writer's next
PUT-IF-NOT-EXISTS fails" (`rust/lance/src/dataset/mem_wal/wal.rs:2005-2011`), and
`ShardManifest.sealed_by` (field 16, `SealedBy { txn, sealed_at_millis }`) records who sealed a
shard. Path helpers, `ShardWriterConfig`, `LsmScanner` and `LsmDataSourceCollector` all take the
`dir_id`; Python defaults it to `""` and Java passes the legacy empty id. Two caveats: **no
feature flag guards it**, so a pre-v15 client ignores the unknown field and resolves the legacy
`_mem_wal/` paths; and the spec page `mem_wal.md` still describes only `_mem_wal/`. Also in v15:
after a terminal SSTable flush failure the writer stops admitting writes, and "A flush that gives
up, including when close cancels retries, requires reopening the writer and replaying the WAL"
(#9959, beta.2, `breaking-change`).

**What a MemWAL table refuses, and since when.**

- **Restore** (v16, #10140): rejected when the current or target version has a MemWAL, because restore
  "cannot roll back MemWAL shard state". v15.0.0 performs it, rolling back `compacted_sstables` while
  newer SSTables stay visible.
- **Dropping a primary-key column** (v16, #11043) or **a sharding source column** (v17, #13000).
  v15.0.0 allows both, breaking key matching or shard routing.
- **Branches and clones** get their own `dir_id` with cleared progress since v17 (#13145). Before, a
  branch, shallow or deep clone kept the source's identity and `compacted_sstables`, so reusing a shard
  id hid its first writes. The fix "does not repair existing tables".
- **Emptied tables** are credited index catch-up since v16 (#10140); on v15.0.0 their SSTables are
  never trimmed.

**Blob v2 in MemWAL (v17, #12640).** Payloads go straight to the base table's
`_blobs/{uuid}.blob`, so compaction adopts them without rewriting. Replay rejects legacy packed or
dedicated descriptors: flush blob shards before upgrading. `cleanup_old_versions` keeps every `_blobs/`
object newer than an age watermark (oldest SSTable or WAL write minus `blob_upload_deadline`), even
under `delete_unverified`, and keeps them all if any SSTable lacks `oldest_write_millis` (#12904).
Cleanup in v15 and v16 has no such guard, so do not run it on a table a v17 MemWAL writer feeds.

The spec treats the **garbage collector as a named subsystem** with its own removal preconditions
("The garbage collector may remove obsolete SSTables after:",
`docs/src/format/table/mem_wal.md:549`) rather than as an incidental cleanup step, and carries a
matching **reader-consistency model** ("Reader consistency depends on:", `:599`) plus an
**LSM-tree merging read** section describing how a reader overlays shard state on the base table.
One physical guarantee worth relying on when reasoning about replay and scan order: "SSTable rows
are written in forward insert order" (`:209`).

**Forcing a flush.** `ShardWriter::force_freeze_active` (`force_seal_active` before v14) returns a
`FreezeFence` (`rust/lance/src/dataset/mem_wal/write/writer.rs:2461,2849`; `SealFence` in v11-v13, PR
#8051) with `frozen_generation() -> Option<u64>` (`None` on a no-op) and a bounded `wait()` for the
flushes outstanding at that point. In v11 the stringly-typed
`MemIndexConfig::detect_index_type` (which returned `"btree" | "fts" | "vector"`) was removed in
favour of a free `is_maintainable_index_type(type_url) -> bool` plus a typed
`MemIndexKind { BTree, Hnsw, Fts }` (PR #8095). Both are gone again in v14 - the plugin registry
of #9803 (In-memory HNSW above) replaced the closed kind enum.

### The v10 rename map

Everything below changed name only; semantics are unchanged unless noted.

| Layer | Before | After |
|-------|--------|-------|
| Proto message | `FlushedGeneration` | `SsTable` (`protos/table.proto:746`) |
| Proto message | `MergedGeneration` | `CompactedSsTable` (`protos/table.proto:802`) |
| Proto field | `ShardManifest.flushed_generations` (tag 8) | `sstables` |
| Proto field | `MemWalIndexDetails.merged_generations` (tag 9) | `compacted_sstables` |
| Proto field | `Transaction.Update` field 5, `UpdateMemWalState` field 1 | `compacted_sstables` |
| Rust enum | `LsmDataSource::FlushedMemTable` | `LsmDataSource::SsTable` |
| Rust types | `FlushedMemTableCache`, `GenerationWarmer` | `SsTableCache`, `SsTableWarmer` |
| Rust module | `scanner/flushed_cache.rs` | `scanner/sstable_cache.rs` |
| Rust builders | `with_flushed_cache`, `with_flushed_generation` | `with_sstable_cache`, `with_sstable` |
| Rust fns | `open_flushed_dataset`, `util::flushed_memtable_path` | `open_sstable`, `sstable_path` |
| Rust field | `FlushResult.generation: FlushedGeneration` | `FlushResult.sstable: SsTable` |
| Rust fn | `merged_generation_for_shard` | `compacted_generation_for_shard` |
| Rust builder | `MergeInsertBuilder::mark_generations_as_merged` | `mark_sstables_as_compacted` |
| Python | `lance.MergedGeneration` | `lance.CompactedSsTable` |
| Python | `ShardSnapshot.with_flushed_generation` | `with_sstable` |
| Python | `mark_generations_as_merged(generations=)` | `mark_sstables_as_compacted(sstables=)` |
| Java | `org.lance.memwal.FlushedGeneration` / `MergedGeneration` | `SsTable` / `CompactedSsTable` |
| Java | `ShardSnapshot.withFlushedGeneration`, `flushedGenerations()` | `withSsTable`, `sstables()` |
| Java | `MergeInsertParams.markGenerationsAsMerged`, `markedGenerations()` | `markSstablesAsCompacted`, `getCompactedSstables()` |

**Deliberately kept unchanged**: the flush *verb*, the WAL-durability terms
(`all_flushed_to_wal`, `rows_flushed`, `unflushed_memtable_bytes`), and the generation *number*
concept (`LsmGeneration`, `current_generation`, the on-disk `_gen_{i}` path component).

Two v10 fixes in this area: block-filtered LSM scans returned fewer rows than requested when a
stale prefix consumed the pushed-down source limit (PR #7917, which also removed
`LsmScanPlanner::with_overfetch_factor`), and `TaskExecutor::shutdown_all` now returns the first
handler-cleanup error or task panic instead of always `Ok(())` (PR #7915).

### Fragment reuse index

A related system index (`docs/src/format/index/system/frag_reuse.md`): it lets a compaction
**defer index remap**. Normally compaction must remap every index (so it conflicts with index
optimization); with a fragment reuse index, a compaction that removes fragments A,B and
produces C records the mapping, and at query time row addresses for A,B are translated to C.
This removes the compaction-vs-index-build conflict at the cost of a small per-load remap -
though upstream now qualifies the claim: "FRI does not remove conflicts between overlapping
rewrites" (`frag_reuse.md:224`).

**At v13 the FRI has a versioned on-disk contract** (#9136). `InlineContent` field 1 was renamed
`versions` -> `legacy_versions`, and a `transitions` list added at field 2, gated on
`IndexMetadata.index_version >= 1`; each transition is a oneof of `OrderedCompaction` or
`StablePartition`. "Each legacy group can be interpreted as an ordered-compaction transition,
forming one history with the new records" (`frag_reuse.md:58-60`). A **stable partition** "assigns
source rows to destination fragments while preserving their relative source order within each
destination", which lets FRI reuse existing indices after reclustering - not just after
compaction (`:29-31`). Its payload is an immutable row-map Lance file under
`_fri/<map_id>/stable_partition.lance` with `uint16` labels and an `LSPC`-magic 28-byte-header
counts matrix in a global buffer (`:113-154`).

Two hard rules come with it. **An index that stores stable row IDs must not coexist with an FRI
entry**: "writers must refuse to record a transition while such an index exists, and to add such an
index while an FRI entry exists" (`:214-216`; the earlier ban on tagged histories for every
stable-row-ID table is gone from the spec since v15.0.0). And cleanup is no longer "trim anything fully rebuilt
past" - it "must retain intermediate transitions still needed to translate old addresses", and
"External mapping files can be deleted only when no retained dataset version references them"
(`:201-203`).

**Manifest bits.** Publishing FRI index version 1 sets `FLAG_FRAGMENT_REUSE_INDEX` (1024) in both
words, retained thereafter (`frag_reuse.md:236-238`); the bit is supported since `v13.0.0` (#9420,
section 7). Untagged (version 0) FRI needs no flag. Separately, any table version holding both
stable row IDs and an FRI (even untagged) sets `FLAG_FRAG_REUSE_WITH_STABLE_ROW_IDS` (512), because
older systems "could silently corrupt such tables" (`:207-212`, #9119). Release builds support that bit
**from v17** (#12749): there `compact_files(defer_index_remap=True)` works on a stable-row-ID table
whose indexes store row addresses. v15 and v16 release builds refuse both that call and such a table.
