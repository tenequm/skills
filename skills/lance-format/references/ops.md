# Lance v17 reference - object store, capabilities, source map (sections 13, 15, 16)

Part of the Lance v17 reference (`lance-format/lance@v17.0.0-beta.4`; stable pin `v15.0.0`).
Citations are `path:line` relative to the repo root; build a permalink as
`https://github.com/lance-format/lance/blob/v17.0.0-beta.4/<path>`. Line numbers drift between
tags - treat them as approximate. Cross-references written as "section N" use the original
16-section numbering; `lance-reference.md` maps every number to its file.

## Contents

- [13. Object store](#13-object-store) - URI schemes, `storage_options`, per-backend config,
  commit handlers per backend, `LANCE_*` env vars
- [15. Capability matrix](#15-capability-matrix) - what Lance can and cannot do
- [16. Source map](#16-source-map) - where each spec, proto, and crate lives in the repo

Other files: `format-file.md` (1-4), `format-table.md` (5-10), `indexes.md` (11-12),
`changelog-v7-v17.md` (14).

---

## 13. Object store

The object store is chosen by URI scheme (`docs/src/guide/object_store.md`): `s3://`,
`s3+ddb://` (S3 + DynamoDB commits), `gs://`, `az://` / `abfss://`, `oss://` (Alibaba),
`cos://` (Tencent; also `cosn://` from v16, #12309), `tos://` (Volcengine, new in v8), `goosefs://` (feature `goosefs`, on
by default in `lance`), `hf://` (Hugging Face, read-oriented, new in v13), `file://`, `file+uring://`
(Linux only), `memory://`, `shared-memory://` (in-memory, cross-component). Apache Ozone (documented in v14,
#9601) adds no scheme: its S3 Gateway "exposes the standard S3 REST API, so Lance uses it through
the existing S3 code path" (`object_store.md:1054-1056`) - plain `s3://` with `endpoint`, the
`ozone s3 getsecret` key pair, and `virtual_hosted_style_request: "false"` for the gateway's
default path-style mode (`:1081-1133`).

**`hf://` has an opt-in resolve cache with a staleness hazard** (#9236). Setting
`storage_options={"hf_enable_resolve_cache": "true"}` "reuses resolved HTTP download URLs and
XET file metadata across readers"; it "Defaults to `"false"`" (`object_store.md:833`). The caveat
is a correctness one, not a tuning one: "Enable the resolve cache only when existing files will
not change. Updates, including changes behind a moving branch or tag, may remain invisible while
cached results are reused" (`:839-841`). A moving branch or tag is exactly the common Hugging Face
setup, so leave it off unless you are pinned to an immutable revision - `hf://datasets/<owner>/
<repo>@<revision>/<path>` pins one in the URL, and a conflicting `hf_revision` / `revision` option is
rejected (#11310, `v15.0.0`; before it two pinned commits of one repo could share a store).

The underlying stack moved in the `v12.0.0` final: `object_store` 0.13 -> **0.14** and OpenDAL
-> **0.59** (#9123), with OpenDAL reaching 0.59.2 in the v13 line. `v14.0.0` moved `object_store`
to **0.14.2** and `reqwest` 0.12 -> **0.13** with aws-lc-rs TLS instead of ring (#10028); `v15.0.0`
keeps both and v16 moves to `object_store` **0.14.3**. Anything depending on `object_store` types transitively needs the matching
bump.

`file+uring://` is a **local** store, not a remote one: `is_local()` returns true for `file`,
`file+uring` and `file+direct` (`rust/lance-io/src/object_store.rs:1580-1582`), so a scheme check
written as `scheme == "file"` silently excludes the others. `file+direct` (v16) reads with
`O_DIRECT`, Linux only, and "is **not** registered by default" - insert it into an
`ObjectStoreRegistry` yourself (`object_store/providers.rs:284-286`). `prefers_lite_scheduler()`
covers uring and, from v17 (#13372), both memory schemes (`object_store.rs:1891-1895`).
Config comes from environment variables or the `storage_options` map passed to
`lance.dataset` / `lance.write_dataset`.

`shared-memory://` is opt-in and distinct from `memory://`: `memory://` mints a fresh
in-memory store per call, while `shared-memory://<authority>` resolves - across object-store
registries, threads, and unrelated components in the same process - to one process-global
`InMemory` backend keyed by the URL authority. The pool is never evicted and grows for the
process lifetime; it is meant for tests and harnesses that coordinate a writer and an
independent reader. Pick distinct authorities for isolation
(`rust/lance-io/src/object_store/providers/shared_memory.rs:16-28`).

General options (`object_store.md:58-91`): `allow_http` (default false), `connect_timeout` (5s),
`timeout` (30s), `client_max_retries` (3), `client_retry_timeout` (180s), `download_retry_count`
(3), `proxy_url`, `user_agent`, and **`block_size`** (v13.0.0, #9380) - the read-coalescing gap:
"Gap in bytes below which two reads of one file are merged into a single request. Default, `4096`
for local files and `65536` for object stores" (`object_store.md:69`). It takes a raw byte count (a
`64KiB` suffix is rejected, `rust/lance-io/src/object_store.rs:3823-3838`). Raising it trades
bytes for requests on scattered reads such as a `take` of rows spread across a file - the
remote-storage lever when request count, not bandwidth, is the bottleneck.
`download_retry_count` only reaches every scan and `take` since #10008 (`v14.0.0-beta.22`):
"`Reader::get_range` now goes through `do_get_with_outer_retry`", so before it the setting was
ignored on ranged reads (`rust/lance-io/src/object_reader.rs:301`). The same PR makes an
unsampleable AIMD backoff range fail at store build and rejects an explicit `aws_credentials`
on the OpenDAL S3 path.

**Client retry backoff is configurable from v16** (#11704), native S3 / Azure / GCS only:
`client_backoff_init_ms` (100), `client_backoff_max_ms` (15000), `client_backoff_base` (2.0), or
`LANCE_CLIENT_BACKOFF_{INIT_MS,MAX_MS,BASE}`; the option beats the variable, and "These settings do
not configure OpenDAL's retry layer" (`object_store.md:93-101`). Streaming downloads also resume from
the first undelivered byte inside the `download_retry_count` budget (#11255, `v15.0.0`).

**Rust embedders can set transport and pool sizes in code.** `ObjectStoreParams::http_connector`
(#10471, `v15.0.0`) supplies the HTTP connector of the native S3 / GCS / Azure stores; it sees every
retry attempt, `use_opendal` refuses it, and registry sharing is by `Arc` identity, so reuse one per
bucket (`object_store.rs:693-705`). `ObjectStoreParams::io_parallelism` and
`lance_core::utils::tokio::configure(ComputeConfig)` (#11714, v16) override `LANCE_IO_THREADS`,
`LANCE_CPU_THREADS` and `LANCE_IO_CORE_RESERVATION`; `configure` fails once the pool size has been
read. The same PR reads `LANCE_IO_THREADS` at store construction and rejects `0`, which v15 clamps
to 1.

**Three options are new in `v15.0.0`** (none is in any v14 tag):

- **`scheduler_error_mode`** (#8780, `v15.0.0-beta.8`) - "`best_effort` preserves the default
  behavior. `fail_fast` returns the first observed error and cancels the remaining physical reads
  in the same logical request. Other requests are not cancelled" (`object_store.md:90`); it can be
  set session-wide (`:114-130`).
- **`object_store_cache_prune_threshold`** (#10385, beta.8) - default `64`, `0` disables the sweep;
  "Mainly relevant when a shared session opens many tables with distinct storage options, such as
  tables opened through a namespace that vends per-table credentials" (`:91`). Before it, dead
  registry entries "accumulate forever" - a few KB per table opened through a shared `Session`.
- **`local_fsync`** (#9609, beta.6) - default `"false"`; when `"true"`, "Lance syncs local data,
  transaction, and manifest files before reporting successful writes, including copied files
  during deep clones" (`:213-218`). "Pass the option again when reopening a dataset for later
  writes; it is a store setting, not a dataset property." Without it a crash could leave "an empty
  latest manifest or data file" (#9609), and such errors now carry the path.

**Explicit cloud options now beat environment variables** (#9719, `v14.0.0-beta.11`). Before it,
"Explicit cloud storage options such as `region` could lose to `AWS_REGION` because environment
merging compared key spellings", and conflicting aliases (`region` and `aws_region` both set)
resolved by HashMap iteration order across the AWS, Azure and GCP conversions. Now any spelling a
caller supplies blocks the environment default for that key, and alias conflicts resolve
deterministically: exact canonical spelling first, then its case variants, then lexical order
(`rust/lance-io/src/object_store.rs:3721-3776`). On an older pin, unset the conflicting `AWS_*`
variable rather than trusting the option. **On `v15.0.0` and older `AWS_ALLOW_HTTP` /
`AZURE_STORAGE_ALLOW_HTTP` / `AZURE_STORAGE_USE_HTTP` / `OBJECT_STORE_CLIENT_MAX_RETRIES` /
`OBJECT_STORE_CLIENT_RETRY_TIMEOUT` still overwrite explicit `allow_http`, `client_max_retries` and
`client_retry_timeout`**; v16 fills them from the environment "only when the caller has not set them"
(#12725, `:3778-3814`). GooseFS master addressing still ranks the environment first (below).

**`request_timeout` is not a key** - it appears in no Lance source at any recent tag, and #8706
corrected the docs to `timeout`. Anything still passing `request_timeout` is silently setting
nothing. `timeout` bounds the *entire* request, from connection until the response body
finishes, and applies per individual request - so on a large write it must cover one complete
multipart part upload. Raise it alongside `LANCE_INITIAL_UPLOAD_SIZE`.

**Multipart part sizing** - `LANCE_INITIAL_UPLOAD_SIZE` sets the first part's size, clamped to
5 MB..5 GB minus one byte (values outside the range are clamped with a warning, not rejected;
"AWS rejects single-PUT bodies of exactly 5 GiB", `rust/lance-io/src/object_writer.rs:211-229`).

**AIMD request throttle.** Cloud stores sit behind one AIMD rate controller per operation class
(reads, writes, deletes, lists; `docs/src/guide/performance.md:392-472`). General defaults: start
2000 req/s, +300 per clean second, ceiling 10000 (5000 before `v14.0.0`, #10153), halve on throttle,
burst 100 (`rust/lance-core/src/utils/aimd.rs:47-53`). **Reads on native S3 with the default endpoint
go higher**; a custom endpoint, OpenDAL, GCS and Azure keep the general numbers:

| Native AWS reads | start | increment | ceiling | burst |
|---|---|---|---|---|
| `v15.0.0` general-purpose (#11364) | 2000 | 300 | 11000 | 100 |
| v16+ general-purpose (#11622) | 2000 | 600 | 20000 | 100 |
| v16+ S3 Express (#12300) | 5000 | 2000 | 20000 | 250 |

From `v15.0.0` each class is tunable alone: `lance_aimd_<read|write|delete|list>_<setting>`, its
uppercase env var, then the generic `lance_aimd_<setting>` and `LANCE_AIMD_*`, in that order. v16
adds `lance_aimd_backoff_multiplier` (default 1.0, no growth; #11704) and stops counting any
retry-exhausted error as a throttle, so a 500 or timeout no longer cuts the rate (#12499). Deletes are budgeted too since #9707 (`v14.0.0-beta.15`):
"`AimdThrottledStore::delete_stream` previously forwarded deletes without acquiring delete
tokens"; now each request attempt takes a token and generic stores issue at most 10 concurrent
deletes (`rust/lance-io/src/object_store/throttle.rs:60`). Cleanup adds its own
`delete_concurrency` / `delete_rate_limit` (#9774; `lance.auto_cleanup.*` table config,
`docs/src/guide/read_and_write.md:1798-1805`).

**Bulk copy strategy** (v12, #8770). Set `LANCE_IO_SERVER_SIDE_COPY_ENABLED` to a truthy value
(`1`, `true`, `on`, `yes`, `y`, case-insensitive) to route cloud copies whose source and
destination share the same object-store client into the provider-native server-side copy
operation instead of streaming bytes through the client - the relevant case for index movement
and for copying between two prefixes of one bucket (`object_store.md:220-237`). Deep clone
separately bounds non-local file movement to four concurrent files;
`LANCE_DEEP_CLONE_STREAM_CONCURRENCY` overrides that operation-specific limit
(`rust/lance/src/dataset.rs:214,3742`).

Per-backend highlights:

- **S3** - `aws_region`, `access_key_id` / `secret_access_key` / `session_token`,
  `aws_endpoint` (for S3-compatible stores like MinIO - both region and endpoint required),
  `aws_server_side_encryption` (`AES256` / `aws:kms` / `aws:kms:dsse`) + `aws_sse_kms_key_id`.
  `aws_profile` is a storage option from `v15.0.0` (#11360; it beats `AWS_PROFILE` and also drives
  the `s3+ddb://` DynamoDB client), environment-only before. **`aws_provider_scheme`** (PR #8103) pins a
  dataset to one credential provider instead of the default chain - "useful when two datasets in
  the same process need different AWS auth (for example, one bucket using IRSA and another using
  ECS container credentials)" (`docs/src/guide/object_store.md:401-404`). Exactly three values,
  each failing hard rather than falling back: `token` (static credentials), `ecs` (container
  credentials), and `irsa`, which reads `AWS_WEB_IDENTITY_TOKEN_FILE`, `AWS_ROLE_ARN` and optionally
  `AWS_ROLE_SESSION_NAME` from the environment (`:410`). Anything else errors with "Invalid aws_provider_scheme '{}'. Valid
  values are: token, ecs, irsa" (`rust/lance-io/src/object_store/providers/aws.rs:1031`).
- **S3 conditional copy defaults to `multipart`** from `v14.0.1` (#10364, main #10363): the
  builder sets `S3CopyIfNotExists::Multipart` unless the caller overrides
  `aws_copy_if_not_exists` (`aws.rs:246-251`). `v14.0.0` (PyPI / Maven only) instead used a
  git-patched streamed conditional copy, which is why that release never reached crates.io.
  Some S3-compatible stores reject the multipart copy (a Ceph-based one answered 411 in field use). On
  `v14.0.1` to `v14.0.3` that blocks creating tables through the directory namespace, which claims its
  marker file with a conditional copy, while commits to existing tables keep working; `v15.0.0` writes the
  marker with a conditional PUT on S3 (#10764). Workaround on v14:
  `aws_copy_if_not_exists = "header:If-None-Match:*"`. Probe conditional PUT and conditional copy
  separately, with a second write to the same key: a store can enforce the first and ignore the second.
- **S3-compatible endpoints: set the region explicitly, and know why.** The docs state the
  requirement plainly - `aws_region` "must be specified for S3-compatible stores"
  (`object_store.md:344`) - because SigV4 embeds the region in the signed credential scope even
  when the endpoint is not AWS. But the code does **not** enforce it: with an endpoint and no
  region option, `resolve_s3_region` returns only the AWS profile's region, possibly `None`
  (`aws.rs:564-602`), and credential building then falls through the AWS SDK default region chain
  to `DEFAULT_REGION = "us-west-2"` (`aws.rs:690-711`). There is no error path for a missing
  region, so an omitted `aws_region` **silently signs with whatever region the environment
  happens to carry, else `us-west-2`**, rather than failing fast - producing signature errors, or
  worse, quiet misrouting on providers that accept any region string. Third-party endpoints also
  usually need `virtual_hosted_style_request` (or `aws_virtual_hosted_style_request`) set
  explicitly - both spellings parse to one `object_store` config key, and since #9719 the canonical `aws_` spelling wins when both are given; it defaults to `False`
  (`object_store.md:353`).
- **S3-compatible stores may fake conditional writes** (docs, #9763, `v15.0.0-beta.2`): "Some
  S3-compatible stores, including Garage, accept this header but ignore the condition and
  overwrite existing objects. Concurrent writers can then both report success while silently
  losing acknowledged data. Lance does not check whether the store enforces this condition"
  (`object_store.md:484-494`). Verify `If-None-Match: *` enforcement, or give every writer the
  same distributed `commit_lock` (Python) / `CommitLock` or `CommitHandler` (Rust) (`:505-520`).
- **S3 Express** - directory buckets; auto-recognized via the `--x-s3` suffix, or set
  `s3_express: "true"`; reachable only from a same-region EC2 instance. Its listing is not
  lexically ordered, so the `latest_version_hint.json` mechanism accelerates latest-version
  lookup there.
- **GCS** - `GOOGLE_SERVICE_ACCOUNT` (JSON file) or `service_account_key`. Default HTTP/1;
  `HTTP1_ONLY=false` for HTTP/2. **`use_opendal=true` on GCS and Azure doubles the path prefix through
  `v15.0.0`** - `gs://b/p/t.lance` is stored under `p/t.lance/p/t.lance/` and the native store cannot
  open it. v16 writes the normal layout (#12724), so a table written the old way sits at the doubled path
  for v16.
- **Azure** - `account_name` / `account_key`, service principal, SAS tokens, managed
  identity, workload-identity federation.
- **Alibaba OSS** - `oss_endpoint` (required), `oss_access_key_id`, `oss_secret_access_key`.
- **Tencent COS** (`object_store.md:754`) - `cos://bucket/path` with `cos_endpoint`
  (or, from v16, just `cos_region`), `cos_secret_id`, `cos_secret_key`, and optional
  `cos_security_token` / `cos_enable_versioning`; env vars are read
  from the `COS_` or `TENCENTCLOUD_` prefixes. **Writes need a commit lock**: "Tencent COS does
  not reliably enforce put-if-not-exists on buckets that have ever had versioning enabled, even if
  versioning is now suspended. To prevent silent manifest overwrites, Lance requires a custom
  distributed commit lock for COS writes" (`:806-811`; `TencentCosCommitHandler`,
  `rust/lance-table/src/io/commit.rs:1866`, since #8369 in v11). Reads need none.
- **Volcengine TOS** (new in v8, `object_store.md:724`) - `tos://bucket/path` with
  `tos_endpoint` required (e.g. `https://tos-cn-beijing.volces.com`), plus `tos_region` and
  access-key options; env vars `TOS_*` or `VOLCENGINE_*`.
- **GooseFS** (new in v8, documented at `object_store.md:854`) -
  `goosefs://host:port/path` (default port `9200`), or `goosefs:///path` with an empty authority
  (v13.0.0, #9364). **The master address resolves environment-first**, "highest priority first:
  1. The `GOOSEFS_MASTER_ADDR` environment variable. 2. `goosefs.master.rpc.addresses` or
  `goosefs.master.hostname` in `goosefs-site.properties` ... 3. The `goosefs_master_addr` storage
  option ... 4. The host and port from the URL authority" (`object_store.md:1005-1016`). That is the
  reverse of the cloud-provider rule above: an exported `GOOSEFS_MASTER_ADDR` or a site file on
  the host silently outranks the address you pass, so a per-dataset `goosefs_master_addr`
  (HA-aware: `"addr1:port,addr2:port"`) only takes effect where neither exists. Optional keys:
  `goosefs_write_type` (`MUST_CACHE` / `CACHE_THROUGH` / `THROUGH` / `ASYNC_THROUGH`),
  `goosefs_auth_type` (`nosasl` / `simple`), `goosefs_auth_username`, `goosefs_block_size`,
  `goosefs_chunk_size` (`rust/lance-io/src/object_store/providers/goosefs.rs:30-38`).

  **`storage_options` keys must be lowercase** (#8940, `v12.0.0-beta.12`) - a wrong-case key is
  now a hard error rather than a silently ignored value: "Uppercase or mixed-case spellings such
  as `GOOSEFS_MASTER_ADDR` are rejected with an explicit error - they are not ignored, and they
  are not treated as the matching environment variable" (`object_store.md:1025-1027`). A config
  that appeared to work by accident will start failing loudly on upgrade.

  **`goosefs_block_size` / `goosefs_chunk_size` accept unit suffixes** (#8943): "Accepts a raw
  byte count or GooseFS suffixes such as `64MB` (binary units: `1KB = 1024`). Optional."
  (`object_store.md:1034-1035`).
  **In v11 GooseFS commits became safe** (PR #8134): manifest commits now use
  `ConditionalPutCommitHandler` (`PutMode::Create` / if-not-exists), "backed by GooseFS master's
  atomic no-replace rename so concurrent writers cannot clobber each other's versioned
  manifests" (`object_store.md:868-871`), replacing `UnsafeCommitHandler`. **Mixed-version
  writers are a data-loss hazard during the rollout**: "The `if-not-exists` guarantee only holds
  when **every** writer for a dataset routes through this new handler. A writer running an older
  Lance release still selects `UnsafeCommitHandler` for `goosefs://` and writes the version path
  unconditionally, which can overwrite a manifest that an upgraded writer has already won"
  (`:875-880`). Upgrade all writers before relying on it.

**Unrecognized schemes default to conditional put from `v15.0.0-beta.8`** (#8773). Before it,
"every other scheme fell through to `UnsafeCommitHandler`, which blind-writes the manifest with no
create-if-not-exists guard" - the case for out-of-tree providers registered at runtime. Now the
fallback arm is `_ => CommitHandlerType::ConditionalPut`
(`rust/lance-table/src/io/commit.rs:1862-1878`), so concurrent commits "fail loudly with a
conflict instead of silently clobbering each other's manifests"; a store without conditional put
must supply its own commit handler. The v14 line still falls back to
`UnsafeCommitHandler` - the same mixed-version hazard as GooseFS above.

**Multipart upload retries (v11, PR #8174).** A failed part upload used to be retried by calling
`MultipartUpload::put_part` again, but "Native cloud stores allocate a new part number when that
method is called, so the retry skipped the failed part and completion reported `Missing part`."
Retries now happen inside the HTTP connector, preserving part identity, for native S3/Azure/GCS.
The `LANCE_CONN_RESET_RETRIES` env var (default 20) was removed along with the old writer-level
resubmission path. #9913 (`v14.0.0-beta.16`) closed the completion side: `complete` "drains the
recorded part ids before it sends the completion request", so its retries also failed with
"Missing part"; it is now called once and retried at the HTTP layer. **OpenDAL stores got retries
only in `v15.0.0-beta.8`** (#8363): a shared `RetryLayer` on the OpenDAL S3, Azure, GCS, TOS, OSS,
COS, Hugging Face and GooseFS stores, reusing `client_max_retries` ("the existing default is 3 and
0 disables retries"), for errors OpenDAL marks temporary, with exponential backoff from 100 ms to a
15 s base delay plus jitter. On the v14 line a transient 429 from an OpenDAL backend still fails
the request.

**AMX variables** (PR #8540): `LANCE_DISABLE_AMX` (runtime) turns the AMX-FP16 paths off and reverts
IVF partition assignment to the approximate path, so an index built with it set is **not** equivalent
to one built without it. `LANCE_AMX_FP16_CC` (build time) picks the compiler for the AMX kernel
(`rust/lance-linalg/build.rs:27`), which needs clang >= 16 or gcc >= 13.

Grep trap: `LANCE_AMX_CFG_SEARCH`, `LANCE_AMX_CFG_GEMM`, and `LANCE_AMX_TILE_COUNT` look like
env vars in a tree-wide `LANCE_[A-Z_]*` grep but are **C preprocessor macros** in
`rust/lance-linalg/src/simd/amx_fp16.c:107-137`. They are not readable from the environment.

**Base-aware access (v7).** `Dataset::object_store` takes an `Option<u32>` base id - `None`
for the primary store, `Some(base_id)` for an additional base. Caching/instrumentation
wrappers are applied per `store_prefix` and propagate to all base stores.

**Per-base `storage_options` (v9, PR #7608).** For multi-base datasets you can scope a storage
option to one base with a `base_<id>.<key>` key (`docs/src/guide/object_store.md:240-272`): "A
storage option key of the form `base_<id>.<key>` applies `<key>` only to the base path with
that manifest id. Every base inherits the unscoped options; base-scoped entries add to or
override them for that base only." Base ids are assigned when bases are registered
(`initial_bases` ids "are assigned sequentially starting at 1, in order"); keys that don't match
the pattern exactly (e.g. `base_url`) are treated as regular options. Precedence: an exact
per-base parameter map (`base_store_params`, keyed by base-path URI or prefix) beats a
`base_<id>.<key>` scoped key. Through v16 a scoped key that spells the option differently from the
shared one (`base_1.access_key_id` over `aws_access_key_id`) is silently ignored; fixed for S3, Azure
and GCS in v17 (#13296).

**v16 confines reads to the dataset's own storage authority (breaking, #12429).** Nothing of this is
in `v15.0.0`. A manifest can name any base, so a base in another bucket, account or scheme is now
refused at open: "Registered storage base '...' is outside the dataset's storage authority".

- **Same authority needs nothing.** Scheme plus bucket / container must match (`s3+ddb` = `s3`,
  `cosn` = `cos`, HF repo plus revision); same-bucket shallow clones, chained clones and branch URIs
  open as before.
- **Cross-bucket bases need an explicit grant on every open**:
  `lance.dataset(uri, base_store_params={"s3://other/prefix": {...}})`, Rust
  `DatasetBuilder::with_base_store_params`, Java `ReadOptions.Builder.setBaseStoreParams`. The longest
  matching prefix wins and its options are independent: primary credentials are never inherited, and
  `base_<id>.<key>` cannot authorize another authority.
- **External blobs with `base_id=0` are denied on read.** For trusted tables pass
  `read_params={"allow_external_blob_outside_bases": True}`, which also admits ungranted cross-store
  bases. It is separate from the write option of the same name. Java has no read opt-in - register a
  base and rewrite those blobs.
- **A remote dataset never reads a local base or local blob**, whatever is granted
  (`rust/lance-table-runtime/src/base.rs:134-173`).

The stricter table-prefix confinement of #12258 (v16 betas 13-16) was reverted by #12429; ignore its
`--base-storage-options` and `table_root_uri` advice. Isolation between prefixes of one bucket stays
the job of the vended credentials.

**Storage options are not table config.** Per-dataset settings that persist with each version
(`lance.auto_cleanup.*`, `lance.compaction.*`, ...) live in the manifest `config` map; their
registry is `docs/src/format/table/table_config.md`, where "Keys prefixed
with `lance.` are reserved for the Lance library itself" and "Unrecognized keys, including
unrecognized keys with a `lance.` prefix, should be ignored by readers" (`:5-12`).

**v10 object-store and runtime changes.**

- **`LANCE_CPU_THREADS` and `LANCE_IO_CORE_RESERVATION` are now validated** instead of
  `.parse().unwrap()`-panicking on garbage (`rust/lance-core/src/utils/tokio.rs:67-123`,
  PR #7856). `LANCE_CPU_THREADS` must be at least 1; `LANCE_IO_CORE_RESERVATION` still allows 0
  (reserve no cores for IO). **Unset it now scales as `min(cpus / 4, 2)`** (`:254-256`, #11425,
  `v15.0.0`), a flat 2 before - so machines with 2 to 7 CPUs get more compute threads and wider default
  scan readahead.
- **Namespace behavior change worth auditing call sites for**: the directory namespace no longer
  collapses storage failures into `TableNotFound`. Upstream's motivation - "During a stress run
  on a popular cloud provider, 503 errors when listing objects failed and the dir namespace
  reported the affected tables as non-existent" - meant a create-or-open caller could **overwrite
  a live table** because a transient listing error read as "does not exist". Throttles and 5xx
  now surface as `Throttling` (21) / `ServiceUnavailable` (17) / `Internal` (PR #7931). Callers
  catching `TableNotFound` (4) to mean "absent" must be updated. Alongside it,
  `create_table_version` enforces strict version CAS (only `latest+1`) and is idempotent on
  retry when the resubmitted manifest content matches; `declare_table` returns
  `TableAlreadyExists` when `.lance-reserved` exists; and directory-namespace `query_table` now
  honors `structured_query` FTS, which was previously **silently ignored** - "a `structured_query`
  was silently ignored, so the scan ran with no FTS filter and returned all rows" (PR #7592).
- **`lance-namespace` 0.8.5 -> 0.11.1 at v12** (PR #8903; `python/pyproject.toml` now pins
  `lance-namespace>=0.11.1,<0.12`, Java moved 0.7.7 -> 0.11.1). Four `LanceNamespace` methods
  return a response object instead of a bare value, and callers must unwrap:
  `count_table_rows` -> `CountTableRowsResponse` (`.count` / `.getCount()`), `query_table` ->
  `QueryTableResponse` (`.data` / `.getData()`), `namespace_exists` -> `NamespaceExistsResponse`,
  `table_exists` -> `TableExistsResponse`. Anyone implementing `LanceNamespace` themselves needs
  the same signature updates. A missed unwrap surfaces at runtime.
- **`lance-namespace` pins split across the bindings from v13 on.** Rust's
  `lance-namespace-reqwest-client` moved 0.12.0 -> **0.13.0** at `v13.0.0` (#9184) while Python
  stayed at `>=0.11.1,<0.12` and Java at 0.12.0. v14 (#9822, `v14.0.0-beta.10`) moves Python to
  **`>=0.13.0,<0.14`** "so the released Python SDK can be consumed alongside clients using the new
  probe-bound fields" (`maximum_nprobes = 0` now decodes as the unbounded sentinel); Java is still
  0.12.0, and all three pins are unchanged at `v15.0.0`, `v16.0.0-rc.3` and `v17.0.0-beta.4`. A `v13.0.0`
  pylance therefore cannot be resolved into one environment with a lance-namespace 0.13 client.
- **REST namespace wire changes in `v14.0.0`** (all `v14.0.0-beta.22`). #9993: `count_rows`,
  `tags/list`, `stats` and index stats are POST, and `count_rows` returns a bare integer -
  "Compatibility: a client from an earlier release gets 405 from a new adapter on
  `list_table_tags`." #10190 conforms `RestNamespace` / `RestAdapter` to the spec (identity sent as
  `x-api-key` and `Authorization`, `branch` forwarded on insert / merge_insert / index drop, spec
  `ErrorResponse` 400s). #10192 adds `batch_create_table_versions`, `batch_commit_tables` and
  `update_field_metadata` to `LanceNamespace`, defaulting to not supported. #9998 fixes the
  DirectoryNamespace manifest keying tables and namespaces by one id: "`drop_namespace` on a
  table's id deleted the table's manifest entry and left its data on disk."
- **Namespace security fixes that first ship in v16.** On `v15.0.0` and older: the credential vendor
  cached on only the first 64 characters of the bearer token, so two JWTs sharing a prefix got each
  other's vended storage credentials (#11903); `DirectoryNamespace.create_table` returned the
  namespace's own static credentials to the caller, REST clients included (#12282); and in
  directory-only mode a table name like `../x` wrote outside the namespace root (#12189). A served
  namespace should not stay on v15.
- **Namespace breaks by release.** `v15.0.0`: Python `create_table_version`,
  `describe_table_version` and `batch_delete_table_versions` always return response models, never a
  dict (#11113); timestamp and duration types carry unit and timezone in the JSON schema (#11059); a
  version with no namespace record is `NotFound` (`ValueError` in Python), and cleanup may delete its
  staging manifest (#10826). v16: `time32:<unit>` / `time64:<unit>` instead of bare names (#11506); a
  pickled namespace dataset keeps its client, so a custom client must be picklable (#11947), and
  `commit()` keeps it too (#12660) - on v15 a dataset restored in a Ray or Spark worker commits past
  the namespace; destructive cleanup is refused for REST and custom clients (#12713). v17:
  `RestNamespace` rejects an id part that is empty or contains the delimiter (default `$`) before
  sending, since `drop_table(["a$b"])` dropped `["a", "b"]` (#13411,
  `rust/lance-namespace-impls/src/rest.rs:520-567`); `table_exists` honors `version` (#12933).
- **Latest-version resolution stopped listing the whole prefix** (v12, PR #8679). It previously
  walked all of `_versions/`: on a ~340k-version table that is ~344 sequential `ListObjectsV2`
  pages, "~25s of pure I/O wait", paid by every `open_table` / `describe` / `merge_insert` that
  resolves the latest version. Heals purely on upgrade. A related v14 fix, #9691: on stores
  without ordered listing a retry after partial output could skip keys, and "Latest-manifest
  lookup could then select an older dataset version"; it now errors instead.

`latest_version_hint.json` (`{"version": N}` under `_versions/`) gives fast latest-version
lookup on stores where listing is not lexicographically ordered (S3 Express, local FS); it is
purely an optimization, always safe to delete, and skipped where listing is already ordered.
Disable globally with `LANCE_USE_VERSION_HINT=0`.

---

## 15. Capability matrix

What Lance can and cannot do at `v17.0.0-beta.4`; rows that differ on the `v15.0.0` stable pin
say so.

**Storage and format**

| Capability | Status |
|------------|--------|
| Local FS, S3 (+ S3-compatible, incl. Apache Ozone via its S3 Gateway), S3 Express, GCS, Azure, Alibaba OSS, Tencent COS, Volcengine TOS | yes |
| GooseFS (`goosefs://`) | yes (default feature `goosefs`) |
| In-memory store (`memory://`, `shared-memory://`) | yes |
| Durable local writes (`local_fsync`) | yes, opt-in (from `v15.0.0`) |
| Multi-base storage (hot/cold, multi-region, shallow clone) | yes (`FLAG_BASE_PATHS`); from v16 a base in another bucket needs `base_store_params` to read (#12429) |
| File format 2.1, 2.0, legacy 0.1 | yes (0.1 still writes, deprecated with a removal warning) |
| File format 2.2 (Map type, Blob v2) - **the current default** | yes, stable |
| Mixed exact V2 versions within one dataset | yes (`FLAG_MIXED_DATA_FILE_VERSIONS`, v12 final) |
| File format 2.3 Planar pages (sparse structure, generic block codecs) | yes, but `next` / unstable in code. The spec text was frozen in v16 (#12246) after wire changes (#11828), so do not carry 2.3 files over from `v15.0.0` |
| Concurrent writes on plain `s3://` | yes (native conditional PUT) - only if the provider really enforces `If-None-Match: *`; otherwise a shared commit lock |
| Concurrent writes on `cos://` | only with a custom distributed commit lock |
| Concurrent writes - GCS / Azure / local | yes |
| Concurrent writes on an unrecognized (runtime-registered) scheme | conflict-safe by default from `v15.0.0` (#8773); unsafe on v14 |

**Data and schema**

| Capability | Status |
|------------|--------|
| Full Arrow type system, nested structs/lists | yes |
| Map type | yes (file format 2.2) |
| JSON type (JSONB), JSON path filtering and indexing | yes |
| Blob v2 - large binary, lazy `BlobFile` streaming, external URIs | yes (2.2) |
| Managed blobs (`_blobs/<uuid>.blob`, bit `2^14`) | yes, v14+ readers only, sticky. Opt-in through `v15.0.0`; default for new Blob v2 tables from v16 (#12694), opt out with `lance.blob.managed="false"` at creation |
| Zero-copy add/drop/rename column (metadata-only) | yes |
| Cell-level updates without base-file rewrite (data overlay files) | yes, but unstable (env-gated `LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES`; release builds refuse) |
| Row lineage spilled to hidden data-file columns (`lance.row_lineage.spill`, bit `2^11`) | yes, stable since `v14.0.0-beta.16` (#9802); opt-in per table; `v13.0.0` refuses such a table |
| Fragment metadata tree (fragment records outside the manifest, `_bt/`, bit `2^12`) | no - spec only; readers and writers reject the bit |
| Type change / cast | yes (rewrites that column); refused while the column is indexed - drop the index, cast, recreate |
| Time travel, tags, branches | yes |
| Stable row IDs (opt-in at creation; existing datasets can migrate) | yes |
| Change data feed | yes (stable row IDs only) |
| Persistent table UUID | v17 only, opt-in at creation (`enable_table_uuid`, bit `2^26`, #12523) |

**Indexes and search**

| Capability | Status |
|------------|--------|
| Vector ANN - IVF + FLAT/HNSW + FLAT/PQ/SQ/RQ, incl. `IVF_HNSW_RQ` from `v15.0.0` (#10522) (RQ multi-bit, `num_bits` 1..=9; `approx_mode` fast/normal/accurate) | yes |
| ACORN-1 prefiltered HNSW traversal | yes, opt-in (`approx_mode="fast"`) |
| Distance metrics L2 / Cosine / Dot / Hamming | yes |
| Scalar - btree, bitmap, label-list, ngram, zonemap, bloom filter, FM-Index | yes |
| FM-Index substring / prefix / regex search on raw bytes | yes (segment-based) |
| Full-text search - BM25, multilingual tokenizers, phrase queries | yes (Lance-native); stop-word lists rewritten in `v14.0.0`, rebuild older indexes |
| Geo / RTree spatial index + geo UDFs | yes (`geo`, a default feature of `lance` and in the wheels) |
| Distributed / segmented index builds (vector, bitmap, btree, FTS, ngram, rtree, zone map, bloom filter, label-list) | yes (no scheduler) |
| Hamming clustering / near-duplicate detection over binary hashes | yes (v9 utility) |
| MinHash LSH near-duplicate text index | yes, **experimental** (v13.0.0; format may change, rebuild required) |
| `COUNT(*)` pushdown | yes (unfiltered count is answered from metadata, with or without stable row IDs) |
| SQL over datasets | via DataFusion (`LanceTableProvider`) - projection / filter / limit, plus a `hybrid(...)` table function from v16; no plain ANN, see below |

**Concurrency and ops**

| Capability | Status |
|------------|--------|
| MVCC + optimistic concurrency, automatic rebase | yes |
| Pluggable commit handlers (conditional-put, DynamoDB, lock) | yes |
| MemWAL high-throughput streaming writes | yes, **experimental** |
| Two-phase distributed write | yes |
| Namespaces (Directory, REST) + DataFusion catalog bridge | yes (REST wire changed in `v14.0.0`, #9993) |
| Compaction, version cleanup, fragment reuse index | yes |
| Retries on OpenDAL-backed stores | yes from `v15.0.0` (#8363); none on v14 |

**Not in Lance** - a query-builder API, an embedding registry, rerankers as an API, managed
Cloud/Enterprise tiers (those are LanceDB, a separate product); authentication / user
identity; a built-in cross-dataset join planner (use DuckDB/DataFusion on top); a metrics
dashboard.

**The SQL surface has no plain vector search.** `LanceTableProvider::scan` pushes down projection,
filter, limit and in-order-ness (`rust/lance/src/datafusion/dataframe.rs:214-280`) and never calls
`Scanner::nearest`. There is no `ORDER BY vec <-> query LIMIT k` and no vector-distance UDF:
`register_functions` adds `contains_tokens`, the JSON functions, list-element predicates
(`any_element` from `v15.0.0`; `all_elements`, `count_elements`, `find_element` and
`filter_elements` from v16) and geo UDFs,
which are geometric distances (`rust/lance-datafusion/src/udf.rs:214-236`). **From v16 the one route
to a vector index in SQL is `hybrid(...)`** (#11066), registered by `Dataset::sql()` itself, which
fuses an ANN and a full-text search by RRF (default) or `"fusion":"weighted"` with `alpha`:

```sql
SELECT id, _relevance_score FROM hybrid('dataset', '{"column":"vec","q":[0.1,0.2]}',
  '{"match":{"column":"text","terms":"cat"}}',
  '{"vector_candidates":100,"fts_candidates":100,"limit":10}')
```

On `v15.0.0` it fails with "table function 'hybrid' not found". For ANN alone use the scanner. The
`fts` table function is not registered by `Dataset::sql()` on any line; add it to your own
`SessionContext` (`rust/lance/src/dataset/udtf.rs:447`). `Dataset.sql` binds `$1` / `$name` parameters
from `v15.0.0` (Python `parameters=`, #10439).

---

### 15.1 Operational notes that bite

**Migrating an existing dataset to stable row IDs has a prerequisite checklist.** Upstream now
documents the procedure rather than treating creation-time opt-in as the only path, and the
prerequisites are strict: "Before migration, stop all index builds and index commits, drop every
secondary index so no index entry remains in the dataset metadata, and keep index creation
quiesced until migration completes." There is a legacy-manifest pre-step too - run a no-op
`false`-predicate delete first to recompute physical row counts, because "affected releases may
have recorded stale counts, which would produce incomplete row ID sequences." Do not run the
migration directly on such a manifest. Rust has the call on `v15.0.0`; Python
`migrate_to_stable_row_ids()` and Java `migrateToStableRowIds()` arrive in v16 (#11150).

**Lance has no dataset-level identity by default, which quietly breaks external caches.** v17 adds
an opt-in UUID (`write_dataset(..., enable_table_uuid=True)`, read back as `ds.uuid`; #12523) that
survives commits, branches and restores while clones and recreated tables get a new one. It can only
be set at creation and fences writers that do not know bit 26. Without it `ds.uuid` is `None`, and
every other candidate identity - fragment ids, row ids, version numbers - **restarts when a dataset is
recreated**. So a cache keyed on any of them still looks current after the
dataset it described was dropped and rebuilt, and silently answers against different data. The
check that works on any table needs no new persisted state: sample a few row ids and `take_rows` them
from the dataset; if what comes back disagrees with what the cache recorded, the cache describes
a different dataset - discard and rebuild.

**An index-free copy is not a dataset root minus `_indices`.** `_indices` is part of the root and
manifests can reference index metadata, so copying a dataset directory and deleting the index
subtree produces a root whose manifest points at things that are gone. For an index-free archive,
write fresh dataset roots from scans instead of editing a copied one.

**Net-new surface worth knowing** (v12 final and the v13 line): `Dataset::frag_reuse_index()` is
public (#9112) and returns `None` when the loaded version has no FRI; `FileFragment::write_overlay`
returns a real `OverlayWriter` keyed by `_rowaddr` (#8761, still env-gated behind
`LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES`); Python gained `lance.bitmap.Bitmap` (a real
RoaringBitmap binding, #7837), `deep_clone()` (#9181), `base_paths()` (#9191) and
`update_columns(with_offsets=True)` (#8891); Java gained `DataStorageVersion`, `FileWriteOptions`
and `ScanOptions.indexSegments`. Namespace table listing is finally bounded - #9165 moved
`list_directory_tables` onto the v12 `read_dir_page` so "a bounded caller only pays for what it
asks for", with a 1000-entry page hint.

**Commit retry timeout**: `LANCE_COMMIT_RETRY_TIMEOUT_SECS` (#9177) overrides
the commit retry timeout, still 30s by default. The old grep trap still holds:
`LANCE_AMX_CFG_*` and `LANCE_AMX_TILE_COUNT` are C macros, and `LANCE_FACTOR` is a substring of
`BALANCE_FACTOR`.

**Two more arrived in `v13.0.0`; one of them left in `v14.0.0`.**

| Variable | Effect |
|----------|--------|
| `LANCE_ENABLE_UNSTABLE_SPILLED_ROW_LINEAGE` | **Removed in `v14.0.0`** (#9802): bit `2^11` is supported in every build, and table config alone decides whether a writer spills. On `v13.0.0` it opted a release build into reading and writing spilled lineage (#9253), **presence-only** - `std::env::var_os(..).is_some()`, so `=0` or `=false` still enabled it. The overlay gate keeps that pattern (`rust/lance-table/src/feature_flags.rs:926-928`) |
| `LANCE_SHUFFLE_MAX_PRELOADED_OFFSETS_BYTES` | Per-shuffle budget for the IVF two-file shuffler's preloaded offsets table (#9434), default 256 MiB (`rust/lance-index/src/vector/v3/shuffler.rs:674-675`). `0` disables preloading; invalid values error. The limit "applies to each shuffle, so memory use adds up across concurrent builds" and excludes decoded data and index construction (`docs/src/guide/distributed_indexing.md:96-115`) |

`v15.0.0` adds tuning knobs absent from every v14 tag: `LANCE_FTS_POSTING_GROUP_MAX_BYTES` /
`LANCE_FTS_POSTING_GROUP_MAX_TOKENS` (mutually exclusive; byte default 32 KiB,
`rust/lance-index/src/scalar/inverted/index/grouping.rs:7-10`), `LANCE_TUPLE_MAX_SEEKS` (default
8192 seeks per planned tuple query, `rust/lance-index/src/scalar/tuple/planner.rs:86-89`), and the
IVF_RQ residency / latency knobs `LANCE_RQ_ORIGIN_LATENCY`, `LANCE_RQ_RESIDENT_COLUMNS`,
`LANCE_RQ_RESIDENT_LIFETIME`, `LANCE_RQ_ENTRY_COLUMNS` and the benchmark knob
`LANCE_RQ_SEQUENTIAL_PLANE_LOADS` (`rust/lance-index/src/vector/storage.rs:1075-1380`). Added since,
all found by diffing the env reads of the four tags:

| Variable | First in | Effect |
|---|---|---|
| `LANCE_MEMORY_OBSERVE` | `v15.0.0` | Process memory metrics and events, off by default (#10451); a non-boolean value fails the observed operation |
| `LANCE_IVF_SCORING_TASK_BYTES` | `v15.0.0` | Smallest slice one scoring task takes, 1 MiB (#10828) |
| `LANCE_IVF_TRAINING_SAMPLE_BLOCK_ROWS` | `v15.0.0` | Sample IVF training rows in contiguous runs, default 1 (#11270); fewer requests, slightly worse centroids on ordered data |
| `LANCE_FTS_PIPELINED_MERGE=1`, `LANCE_FTS_PIPELINE_*` | `v15.0.0` | Opt-in bounded FTS build merge (#11017) |
| `LANCE_FTS_DIRECT_POSITIONS` | `v15.0.0` | Default on; any value but `1` disables it (#11017) |
| `LANCE_CLIENT_BACKOFF_*`, `LANCE_AIMD_BACKOFF_MULTIPLIER` | v16 | Retry backoff, above |
| `LANCE_IVF_REQUEST_PLANNER` | v16 | `warp` or `off`; plans the partition reads of one IVF search together, unset leaves it to the session (#11637) |
| `LANCE_ENCODING_BOUNDED_DICT`, `LANCE_PARALLEL_TAIL_READ`, `LANCE_FILE_SINGLE_GET_RANGE` | v16 | Default-on optimizations; `0` disables (#11626, #12146, #12147) |
| `LANCE_IVF_COLOCATE_PARTITION_PAGES` | v16 | Overrides the automatic partition-page colocation of flat IVF builds (#12147, #12396) |

v17 adds no user knob and drops `LANCE_FMINDEX_DEMAND_PAGE_BYTES`.

Grep trap for this range: `LANCE_BTREE_BENCH_MANY_FRAG_ROWS`,
`LANCE_TEST_SHUFFLE_OFFSET_PRELOAD_CHILD`, and on v15 `LANCE_*_TEST*` names such as
`LANCE_SESSION_METRICS_TEST` or `LANCE_THINNING_TEST_URI` match a `LANCE_[A-Z_]*` sweep but are
test and bench hooks, not user knobs; so are v16's `LANCE_BENCH_*` and every `*_TEST_*` / `*_CHILD`.

### 15.2 Python and Java API breaks since v14

- **Python 3.10 is gone in v16** (`requires-python >=3.11`, #12428); `v15.0.0` is the last line that
  installs on it. Free-threaded `cp315t` wheels start in v16 (#12018; not for Windows arm64).
- **numpy stops being a hard dependency in `v15.0.0`** (extra `pylance[numpy]`, #11084), so add it yourself if
  you relied on it arriving transitively.
- `count_rows(fragments=...)` raises `TypeError` from `v15.0.0`; it ignored the selection before
  (#11347). Use `LanceFragment.count_rows`.
- **`LanceDataset.sort_by` and `join_asof` segfault the interpreter through v16** (inherited from
  pyarrow); v17 raises `NotImplementedError` (#12948). Use `order_by=` on `scanner()` / `to_table()`.
- v16 raises `TypeError` for a Pydantic tuple with mixed element types, whose values were truncated
  silently before (#12515).
- Java: `OptimizeIndices.commit` requires the planning options from `v15.0.0` (#10755).
  `Dataset.updateConfig` deletes every key you did not pass until v17 (#13305), and `Merge` after a
  dropped column could store added columns under the wrong names until v17 (#13302).

### 15.3 Useful API that is easy to miss

Checked on the 15.0.0, 16.0.0rc3 and 17.0.0b4 wheels unless marked Rust.

| API | From | Use |
|---|---|---|
| `ds.io_stats_incremental()` / `io_stats_snapshot()` | before v14 | Requests and bytes since the last call: the direct check on a remote-cost claim |
| `scanner.plan_splits(max_rows=, max_bytes=)` | v16 (#12372) | Divide one scan into fragment slices for distributed readers; v17 can group by index coverage (#13227) |
| `scanner.to_page(n, page_token=)` | v17 (#13185), Rust v16 (#12128) | Keyset paging over a pinned snapshot instead of `OFFSET`; not with limit, offset or search |
| `any_element(list, 'pred')`, `array_any_match(list, x -> pred)` | `v15.0.0` (#10901, #10947), experimental | Filter on one element of a `list<struct>`; the only predicates a `listelement` index serves |
| `~ ~* !~ !~*`, then `CASE` in filters | `v15.0.0` (#11156), v16 (#11605) | Regex match and conditional filters |
| `commit_message=` on delete, update, merge, compaction, restore, schema edits | v16 (#12347 and follow-ups) | Audit note stored in the transaction |
| `commit(..., append_idempotency_property=)` | v16 (#12519), Rust `v15.0.0` (#11411) | Safe re-submission of an append (section 9) |
| `lance.CancelToken()` | v17 (#11722) | Cancel a running call from another thread |
| `lance.batch_udf(checkpoint_file=)` | before v14 | Resume a long `add_columns` backfill |
| Rust crate `lance-table-runtime` | `v15.0.0` (#11437) | Open, read, write and commit without DataFusion |

C/C++ ([lance-c](https://github.com/lance-format/lance-c)) and Go
([lance-go](https://github.com/lance-format/lance-go)) bindings live in their own repos with their own
version lines.

## 16. Source map

Where to look in `lance-format/lance` at `v17.0.0-beta.4`.

| Topic | Path |
|-------|------|
| Format spec overview | `docs/src/format/index.md` |
| File format | `docs/src/format/file/{index,encoding,versioning}.md` |
| Table format | `docs/src/format/table/{index,layout,schema,transaction,versioning,branch_tag,row_id_lineage,mem_wal,data_overlay_file,fragment_metadata,blob,table_config,clustering}.md` (`fragment_metadata.md` is the experimental fragment tree; `blob.md` is the Blob v2 contract and `table_config.md` the `lance.*` config key registry, both new in `v15.0.0`; there is no `jsonb.md`, reverted by #9889) |
| Index spec | `docs/src/format/index/{index.md,vector/,scalar/,system/}` (scalar incl. `scalar/fmindex.md`, `scalar/minhash_lsh.md`, `scalar/json.md`, `scalar/zone_write_seeds.md`, and the experimental `scalar/list_element.md`, new in `v15.0.0`) |
| User guide | `docs/src/guide/{arrays,blob,data_evolution,data_types,json,object_store,observability,read_and_write,performance,tags_and_branches,tokenizer,distributed_write,distributed_indexing,migration,full_text_search,indexing,row_ids,scalar_indexing,update_join,vector_search,compaction}.md` (`compaction.md` is new on the v17 line) |
| Integrations | `docs/src/integrations/{index,datafusion,pytorch,tensorflow}.md` |
| Protobuf schemas | 17 at the top level: `protos/{file,file2,table,fragment_metadata,merge_analysis,rowids,index,index_old,ann,filtered_read,table_identifier,encodings_v2_0,encodings_v2_1,encodings_v2_3,clustering,fts,cache_diagnostics}.proto`, plus `protos/transaction/{transaction,actions,common}.proto` - from `v15.0.0` the transaction messages are a directory, not `transaction.proto`. `fragment_metadata.proto` holds `DataFragment` / `DataFile` / `DeletionFile`, moved out of `table.proto`; `index_old.proto` is a v9 forward-compat shim; `file.proto` is the legacy v1 container |
| Rust workspace | `rust/` (entry point `rust/lance/`). **29 crate dirs from v16, 27 at `v15.0.0`.** `v15.0.0` adds `lance-table-runtime` ("Open, read, write, and commit Lance table snapshots", split out of `lance` by #11437 and follow-ups) and folds `arrow-scalar` / `arrow-stats` into `lance-arrow` (#11294); v16 adds `lance-index-utils` and `lance-io-ffi` (experimental C interface for external store providers, #12442) |
| Commit / OCC | `rust/lance/src/io/commit.rs`, `rust/lance-table/src/io/commit.rs` (`commit_handler_from_url`, the scheme -> handler table, `:1761-1881`); the commit loop and retry in `rust/lance-table-runtime/src/commit/` |
| Transactions | `rust/lance-table/src/transaction/` (`lance::dataset::transaction` is an inline re-export module in `rust/lance/src/dataset.rs:112`) |
| MemWAL | `rust/lance/src/dataset/mem_wal/` |
| Indexes | `rust/lance-index/src/` |
| Object store | `rust/lance-io/src/object_store/` (AIMD defaults in `rust/lance-core/src/utils/aimd.rs`) |
| Table config keys | `docs/src/format/table/table_config.md` |
| File-version identity | `rust/lance-file/src/version.rs` (both `LanceFileVersion` and `ConcreteFileVersion`; `lance-encoding/src/version.rs` was deleted in v11) |
| Cache keys / backends | `rust/lance-core/src/cache/` (`key.rs`, `quick.rs`, `moka.rs`, `backend.rs`, `codec.rs`, `registry.rs`) |
| Data overlay resolution | `rust/lance/src/dataset/overlay.rs`, `rust/lance-table-runtime/src/overlay/` |
| Read authority, base binding | `rust/lance-table-runtime/src/base.rs` |
| Release train / breaking detection | `ci/publish_beta.sh`, `ci/check_breaking_changes.py`; rcs and patch finals via `create-release-branch.yml`, `create-rc.yml`, `approve-rc.yml` on `release/vX.Y` (`release_process.md`) |

**`TableIdentifier` (`protos/table_identifier.proto`)** is how a table is handed to a remote
executor for distributed read/write, and it has two modes the filename alone does not reveal:
"1. uri + serialized_manifest (fast): remote executor skips manifest read. 2. uri + version +
etag (lightweight): remote executor loads manifest from storage" (`:11-12`). Mode 1 trades
message size for a saved round trip - the right default when the manifest is already in hand
and the executor count is modest; mode 2 keeps the message small when fanning out widely, at
one manifest read per executor.

Auto-generated API docs and the language-agnostic namespace spec live in sibling repos under
`github.com/lance-format`. The canonical docs site is `lance.org`. To refresh this reference,
see the maintenance note in `../SKILL.md`.
