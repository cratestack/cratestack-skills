---
name: cratestack-embedded
description: Building CrateStack's embedded offline-first mode — include_embedded_schema!, RusqliteRuntime, ModelDelegate, on-device SQLite for mobile, desktop, and the browser via wasm32 + OPFS. Load when the crate depends on package = "cratestack-sqlite", calls include_embedded_schema!, or when the task involves Flutter/flutter_rust_bridge, React Native/Expo, Tauri, sqlite-wasm-rs, OPFS persistence, or "why is my policy not enforced on device".
---

# Embedded mode (SQLite on device)

> **Verified against CrateStack 0.20.6.** CrateStack is pre-1.0 and its crates version
> together, so a minor release can break any of this. Check what you are actually on —
> `cratestack --version`, and the `cratestack-*` version in `Cargo.toml` — before relying
> on a fact here. Anything that arrived in a specific release is marked *(since X.Y.Z)*;
> the full feature-to-release map is in
> [cratestack/references/version-history.md](../cratestack/references/version-history.md).

```toml
cratestack = { package = "cratestack-sqlite", version = "0.19" }
# the generated code names both of these directly; neither is optional
cratestack-rusqlite = "0.19"
serde = { version = "1", features = ["derive"] }
```

```rust
use cratestack::include_embedded_schema;
include_embedded_schema!("schema.cstack");
```

The argument is the schema's **root** file; parts and imports *(since 0.19.0)* are tracked as rebuild dependencies through the generated
`SCHEMA_FILES`, and `SCHEMA_SOURCE` stays the root's text.

Sync API. `rusqlite` with **bundled** SQLite, no tokio on the data path. Compiles
to native *and* `wasm32-unknown-unknown` from the same source.

## Read this before you design anything

**Policies are not enforced here.** `@@allow` / `@@deny` still parse, still fail
compilation when malformed, and their slots are still compiled into the model
descriptor — but nothing in `cratestack-rusqlite` ever reads them. This is a
design decision, not a gap: clients are untrusted and authorization is the
server's job. An embedded build is never an enforcement boundary.

**Validators are generated but not automatically run.** `.validate()` exists on
`Create*Input` / `Update*Input`, and `CreateRecord::run` / `UpsertRecord::run`
deliberately do not call it (matching each other on purpose). If you want
validation on device, call `.validate()?` yourself. The one exception that does
run automatically is `ConflictTarget::validate` on upsert.

**There is no migration runner on device.** `create_table_sql(&DESCRIPTOR)` emits
`CREATE TABLE IF NOT EXISTS` and apps run it at startup. The CLI *can* emit
SQLite migration SQL (`cratestack migrate diff --backend sqlite`), but nothing
applies it for you — execute it yourself with `conn.execute_batch`. The
checksum-guarded applier in `cratestack-sqlx` is Postgres-only. What does exist
*(unreleased on main, cratestack#1526)* is a **schema check at open**, below: it
notices that the schema changed and refuses or wipes. It never alters a table.

**Defaults are applied by the runtime, not the table** *(since 0.17.0, cratestack#1234)*.
`create_table_sql` never alters an existing table, so the runtime binds literal defaults and
`now()`/`uuid()`/`cuid()` itself on create, and writes matching `DEFAULT` clauses only for new
tables (`cuid()` gets none). Nothing on the device can fill the other kinds, so the embedded
`Create*Input` keeps those fields, where the server input drops them:

- **`@default(auth().field)`:** a required field. Pass the current user's value.
- **`@default(dbgenerated())` and registered functions:** an `Option`. `Some` is bound; `None`
  leaves the column to a trigger or `DEFAULT` the app adds through `with_connection`.
- **A required one that comes back NULL:** refused with `RusqliteError::UnfilledDefault`
  (`VALIDATION_ERROR` per batch item), and the insert is rolled back.

Before this, every non-builtin `@default` was written as NULL and the create failed decoding
the row. Verified against `crates/cratestack-sqlite/tests/embedded_literal_defaults.rs` and
`embedded_database_defaults.rs`.

**There is no supported sync engine** *(prototype only, in the repository since 0.16.0 and
still unpublished on 0.19.1)*. Server-to-device sync is not a released feature. The
framework repository does contain an **unpublished** prototype, the `cratestack-sync` crate (`publish = false`) and
`examples/sync-notes`, behind ADR 0020, which is still *Proposed*
(`cratestack-docs/internals/sync-engine-adr.md`). It is not on crates.io, it is not
generated from the schema (its registries are hand-written, and the `@@sync`
attribute it proposes does not exist), and its API will change. Do not add it as a
dependency, and do not write `@@sync`.

If a user needs sync today, it is application code. Do not use an `updatedAt`
timestamp as the pull cursor: it skips transactions that commit late. The ADR
explains why, and what the prototype uses instead.

## The smallest program that works

```rust
use cratestack::include_embedded_schema;
use cratestack::{RusqliteRuntime, rusqlite_backend::ddl::create_table_sql};

include_embedded_schema!("examples/sqlite_quickstart.cstack");

use cratestack_rusqlite::ModelDelegate;
use cratestack_schema::models::Note;
use cratestack_schema::{CreateNoteInput, NOTE_MODEL};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let runtime = RusqliteRuntime::open_in_memory()?;      // or ::open(path)

    runtime.with_connection(|conn| {
        conn.execute_batch(&create_table_sql(&NOTE_MODEL)).expect("create table");
        Ok(())
    })?;

    let notes = ModelDelegate::<Note, uuid::Uuid>::new(&runtime, &NOTE_MODEL);

    let id = uuid::Uuid::new_v4();
    notes.create(CreateNoteInput { id, title: "First note".into(), body: "…".into(),
                                   pinned: true, createdAt: cratestack::DateTime::now() }).run()?;

    let fetched = notes.find_unique(id).run()?.expect("exists");
    let all = notes.find_many()
        .order_by(cratestack_schema::note::createdAt().desc())
        .run()?;
    Ok(())
}
```

Run the real thing: `cargo run --example sqlite_quickstart -p cratestack-sqlite`
(source: `crates/cratestack-sqlite/examples/sqlite_quickstart.rs`).

## Bootstrapping the store without SQL *(unreleased on main, cratestack#1526, refs #1382)*

Do not hand-write the `create_table_sql` loop in new code. `include_embedded_schema!` now emits
a `store` module inside `cratestack_schema`. Source: `crates/cratestack-macros/src/include/embedded/store.rs`
(the generator) and `crates/cratestack-rusqlite/src/bootstrap.rs` (the runtime half); the test that
drives it, with a real SQLite and no skip path, is `crates/cratestack-sqlite/tests/store_bootstrap.rs`.

```rust
use cratestack_schema::store;

let runtime = store::open("app.db")?;              // RusqliteRuntime::open + bootstrap
// or, on a Connection you already hold:
let outcome = store::bootstrap(&mut conn)?;        // BootstrapOutcome::{Created, UpToDate, Reset}
```

| Call | Does |
| --- | --- |
| `store::plan()` | `BootstrapPlan { schema_sha256, statements }`: a `CREATE TABLE IF NOT EXISTS` per model, then a `CREATE [UNIQUE] INDEX IF NOT EXISTS` per `@unique`, `@@unique` and `@@index` (`where:` kept), named as `cratestack migrate` names them; `using:` / `opclass:` dropped (Postgres-only) |
| `store::bootstrap(&mut conn)` / `open(path)` | one transaction: create, or confirm; a different schema is `BootstrapError::SchemaMismatch` and **nothing changes** |
| `store::bootstrap_or_reset(&mut conn)` / `open_or_reset(path)` | the same, but a different schema **drops every table and view in the database**, then creates the schema again (`Reset`) |

How it decides: the first bootstrap records `SCHEMA_SHA256` and the crate version in a
`_cratestack_store (key, value)` table. Equal digest is `UpToDate` (the `IF NOT EXISTS` statements run
again, rows stay). **No recorded digest** (a store you built by hand from the same DDL) is *adopted*: outcome
`Created`, existing tables and rows untouched, digest recorded. A different digest is a mismatch.
`BootstrapError` is `Sqlite`, `Runtime` or `SchemaMismatch(Box<SchemaMismatch>)`, whose `stored`
(`StoredSchema { sha256, version: Option<String> }`), `expected_sha256` and `expected_version` say what
differed. `cratestack_rusqlite::bootstrap::stored_schema(&conn)` reads the recorded digest read-only (`None`
if never bootstrapped).

Rules that bite:

- **Reset is for a cache.** `_or_reset` wipes rows and also any table your app added, not only the schema's
  (the test creates a stray `leftover` table and it goes). Never use it on data that exists only on the device.
- **The digest is the whole schema's**, not the tables'. Comments, `///` docs, whitespace and declaration order
  do not change it; a policy, an index or a view's SQL does (`crates/cratestack-core/src/schema_identity.rs`),
  so a server-only edit still reads as a mismatch and `open_or_reset` wipes the store. Only the digest decides,
  not the version: a CrateStack upgrade that leaves the schema alone does not wipe anything.
- **It needs the facade named `cratestack`** (the generated module calls `::cratestack::rusqlite_backend`,
  `::cratestack::rusqlite` and `::cratestack::RusqliteRuntime`), as for every embedded macro. The PR records that
  `examples/tauri-native` and `examples/tauri-web`, which call `cratestack_macros` directly, were **not**
  switched to it.
- A failing statement rolls the whole bootstrap back.
- There is still no `ALTER TABLE`: a schema change is a refusal or a wipe, or a migration you write.

### Deleting a store *(unreleased on main, cratestack#1526)*

SQLite leaves `-wal`, `-shm` and `-journal` files beside the database, so `std::fs::remove_file` on the main
file is not enough. Native: `cratestack::delete_store(path)` (also `cratestack_rusqlite::delete_store`;
`std::io::Result<()>`, not built for wasm32) removes the three sidecars, then the file, and ignores any that
are missing. **Drop every connection first**: Unix unlinks a file another connection holds open, leaving it
writing to something unreachable; Windows refuses and returns the error. Source:
`crates/cratestack-rusqlite/src/store_files.rs`.

## The three types you actually use

**`RusqliteRuntime`** — the connection handle. `open_in_memory()`, `open(path)`,
`with_connection(|conn| …)`. One `Mutex<Connection>` inside, **not `Clone`** by
design; share it with `Arc`. It is `Send + Sync`. Opening sets
`PRAGMA foreign_keys = ON` and best-effort `journal_mode = WAL`.

**`ModelDelegate<'a, M, PK>`** — `ModelDelegate::new(&runtime, &NOTE_MODEL)`.
Cheap; construct it at the call site. `find_many()`, `find_unique(id)`,
`create(input)`, `upsert(input)`, `update(id).set(input)`, `update_many()`,
`delete(id)`, `delete_many()`, `aggregate()`, and the `batch_*` family.

**`ViewDelegate<'a, V, PK>`** — same shape for views. `@@no_unique` views get
`ViewDelegateNoUnique` with no `find_unique`.

Every single-row and `*_many` write builder has `.run()`, `.run_in_tx(&conn)`,
and `.preview_sql()`; the `batch_*` builders have only `.run()`.
`find_many()` chains `where_`, `where_expr`, `where_optional`, `order_by`,
`limit`, `offset`, `include`, `select`, then `.run()` / `.paginate(PageInput)`.

Keyset paging *(since 0.19.4, cratestack#1304)*: embedded has no route, so no `?cursor=`. `cratestack-sqlite` re-exports
`parse_keyset_sort`, `keyset_order_spec`, `keyset_after`, `CursorPage`, `encode_cursor` and `decode_cursor`;
`keyset_after` builds an ordinary `FilterExpr` for `find_many().where_expr(..)`, with the query fetching
`limit + 1` rows ordered by the sort columns plus the primary key. Worked example (verbatim shape):
`crates/cratestack-rusqlite/tests/cursor_pagination.rs`. No policy enforcement, as everywhere in embedded.

Two guardrails worth knowing: `update_many()` and `delete_many()` **refuse to
run with zero filters** (they return `RusqliteError::Validation`), and
`.for_update()` exists but is a **silent no-op** — it is there so the same source
compiles against the server backend. The server's `.lock(Lock::..)`, `.nowait()` and `.skip_locked()` *(unreleased on main, cratestack#1530)*, `claim()` do
**not** exist here (SQLite has no row locks: a compile error, not a no-op). Grouped aggregates *do* exist here
*(unreleased on main, cratestack#1539)*: `delegate.aggregate().group_by(["kind"]).select([agg::count_all()])
.having(agg::count_all().gt(1i64)).run::<T>()?` with `T: FromRusqliteRow`, synchronous, soft-delete scope only,
no `.as_text()` / `WideInt`; see `cratestack-data-integrity` ("Grouped aggregates"). Test:
`crates/cratestack-rusqlite/tests/grouped_aggregates.rs`.

## Transactions

There is no `db.transaction(…)` helper. Use rusqlite's own:

```rust
runtime.with_connection(|conn| {
    let tx = conn.transaction()?;
    let row = delegate.create(input).run_in_tx(&tx).map_err(|e| match e {
        RusqliteError::Sqlite(err) => err,
        _ => rusqlite::Error::InvalidQuery,
    })?;
    tx.commit()?;
    Ok(row)
})
```

Dropping `tx` without committing rolls back. Batch writes already run in one
transaction with a `SAVEPOINT` per item; the cap is 1000 items.

## Composite primary keys: `@@id([a, b])` *(unreleased on main, after 0.24.0, cratestack#1571, refs #1449)*

`include_embedded_schema!` accepts `@@id([a, b])` (it did not through 0.24.0). The macro emits `models::<Model>Key`
(one named field per key column, `new(..)`, `From` a tuple) implementing the new `SqliteKey` trait in
`cratestack-rusqlite`; a blanket impl covers every single-column key, so models with a scalar `@id` are unchanged.
From `crates/cratestack-sqlite/tests/composite_key.rs` (fixture `JobTransition`, `@@id([jobId, seq])`):

```rust
let db = ModelDelegate::<JobTransition, JobTransitionKey>::new(&runtime, &JOB_TRANSITION_MODEL);
db.create(CreateJobTransitionInput { jobId: 1, seq: 2, state: "running".to_owned(), note: None }).run()?;
let found = db.find_unique(JobTransitionKey::new(1, 2)).run()?;
let by_tuple = db.find_unique((2, 1).into()).run()?;
```

`find_unique` (also the projected form), `update`, `delete` and `upsert` match every key column (the upsert conflict
target is all of them), and the DDL carries a table-level `PRIMARY KEY (a, b)`. **Not shipped:** REST routes, RPC ops,
generated clients and composite foreign keys; `include_client_schema!` and the CLI generators still refuse `@@id`.
The embedded layer enforces no policies, so the only refusals are the table's own (the composite `PRIMARY KEY`, a key
that matches no row).

## What the macro refuses to compile

These are hard `compile_error!`s at macro expansion, not runtime surprises:

| In the schema | Why |
| --- | --- |
| `query` blocks | No `@@embedded_sql` twin exists for a query; deliberate scope boundary |
| `@computed` fields | Embedded has no response-composition boundary |
| `@@materialized` views | SQLite has no materialized views |
| `extension pgvector` / `extension postgis` | Postgres-only, rejected regardless of features |
| an `mcp { }` block, `@mcp(tool)`, or `@@mcp(resource: …)` *(since 0.13.0)* | MCP needs policy enforcement, which embedded does not do; rejected permanently |
| `extension webtransport { }` *(since 0.17.1)* / `extension websocket { }` *(since 0.18.0)* | Server subscription bindings; the embedded role serves no subscriptions, so the block could only be a silent no-op |
| a `Decimal` field with no `decimal = …` macro argument | Backend must be chosen explicitly |

And these are **silently skipped** rather than rejected — the more dangerous
category, because nothing tells you:

`procedure` declarations · `event` blocks and `@@emit` · `@@audit` · `@version`
optimistic locking · views declared `@@server_sql` only · everything about HTTP,
routes, RPC and transports · subscriptions: `@@subscribe`, and *(since 0.18.0)*
`subscription procedure` and `topic` — the embedded macro emits no subscription code
(`docs/design/subscriptions-websocket.md` §9).

Spatial and pgvector distance **filters** compile but `panic!` at runtime.

Relation filters and sorts here read the related table **raw**. The server role
scopes them to the related model's read policy and `@@soft_delete` *(since
0.13.0)*; the embedded role does not, by design — so an embedded relation
filter or sort still sees tombstoned related rows even though embedded `find_*`
hides them, and a self-relation path is still evaluated uncorrelated.

## Browser (wasm32 + OPFS)

Default VFS on wasm is memory. Persistence requires installing the OPFS SAH-pool
VFS **from inside a dedicated Worker** — `SyncAccessHandle` is worker-only per
spec, and calling from the main thread returns `OpfsInstallError::NotSupported`.

```ts
await init();
init_panic_hook();
try {
  await install_opfs();     // async, Worker only
  open_db('notes.db');
} catch (error) {
  open_in_memory();         // legitimate fallback; say so in the UI
}
```

Those names are the example's own `#[wasm_bindgen]` exports
(`examples/embedded-browser-webpack/src/lib.rs`), not framework API — you write
them. The framework call inside `install_opfs` is
`cratestack_rusqlite::opfs::install_opfs_vfs(&OpfsOptions::default()).await`.

Deleting an OPFS store *(unreleased on main, cratestack#1526)*:
`cratestack_rusqlite::opfs::delete_store(name, &OpfsOptions).await` removes `name-journal`, `-wal`, `-shm`,
then `name`, ignoring missing ones, inside a Dedicated Worker. Pass the same `vfs_name` and `directory` the
store was opened with; it never wipes the pool or changes the default VFS. Errors, `OpfsDeleteError`:
`InUse(name)` (a connection to it is still open in this worker), `Install(OpfsInstallError)` (`NotSupported`
on the main thread; a second tab that holds the pool is expected to land here too) and `Vfs(message)`.
**Unverified:** it is compile-checked for `wasm32-unknown-unknown` only. The PR's own checklist leaves
"OPFS in a browser" unchecked, and `InUse` is recognised by matching the pool's error text (`FileInUse`).
Say so to the user, and check `crates/cratestack-rusqlite/src/opfs.rs` against the `sqlite-wasm-vfs` version
you are on, instead of promising it works in a browser.

Build prerequisites that bite: `rustup target add wasm32-unknown-unknown`,
`cargo install wasm-pack`, and **a wasm-capable clang** — `sqlite-wasm-rs`
compiles SQLite's C source with `cc-rs`, and Apple's stock Xcode clang has no
wasm32 backend (`brew install llvm`; on Debian/Ubuntu `clang` + `lld`).

`include_client_schema!` alongside `include_embedded_schema!` depends on the
version:

- **0.14.0 and earlier:** `cratestack-sqlite` re-exports `client_rust` only off
  wasm32, so the generated client fails in a browser build with ``cannot find
  `client_rust` in `cratestack` ``, and `cratestack-client-rust` itself does not
  compile there (its `tokio` edge carries `rt-multi-thread`). Use `fetch` from
  JS, or the generated TypeScript client, instead.
- **0.14.1 and later** *(cratestack#1104)*: the facade re-exports `client_rust`
  on every target and the runtime builds for `wasm32-unknown-unknown`, with
  reqwest on the browser's `fetch`. Use the async generated client.
  `RuntimeHandle`, the blocking FFI surface, is native-only: a `fetch` future
  cannot resolve while `block_on` blocks the thread. `rustls` is not in the
  wasm graph, and `ensure_crypto_provider()` is a no-op there.

CI runs `cargo check --target wasm32-unknown-unknown` on the facade (and,
since 0.14.1, on the client runtime), but a host or wasm32 `cargo check` is not
a `wasm-pack build`: a missing-import bug once survived because host `cargo
check` passed while `wasm-pack build` did not. Build for wasm explicitly before
believing it works.

## Host integrations

| Host | Shape | Detail |
| --- | --- | --- |
| Flutter | `flutter_rust_bridge` over a `cdylib` crate | [references/hosts.md](references/hosts.md#flutter) |
| React Native / Expo | local Expo native module over a C ABI + JNI | [references/hosts.md](references/hosts.md#react-native-expo) |
| Tauri | `tauri-native` (native SQLite in the shell) vs `tauri-web` (wasm in the webview) | [references/hosts.md](references/hosts.md#tauri) |
| Async Rust host (axum, daemon) | `Arc<RusqliteRuntime>` + `tokio::task::spawn_blocking` | below |

A CLI, an FFI `cdylib`, or wasm-in-a-worker needs none of this — they are
already synchronous hosts. You need `spawn_blocking` only when an async runtime
owns the thread:

```rust
let runtime = Arc::clone(&state.runtime);
let rows = tokio::task::spawn_blocking(move || {
    ModelDelegate::<Note, Uuid>::new(&runtime, &NOTE_MODEL).find_many().run()
}).await??;
```

Reference implementations: `examples/embedded-webhook` (axum) and
`examples/embedded-daemon` (batching daemon).

## Traps

**`@@map` / `@map` on the embedded role** *(since 0.20.1, cratestack#1375)*. There is no migrate step on device, so adding or
changing `@@map` creates a new empty table and orphans the old rows, and adding `@map` to an existing
column errors. Re-sync or wipe the embedded cache when a mapping changes.

**Every column is `BLOB`.** The generic DDL helper emits BLOB for every column,
because BLOB affinity is the only one that preserves the bound storage class.
Consequence: **integer primary keys do not alias rowid, so there is no
auto-increment**. If you need one, write that `CREATE TABLE` yourself through
`with_connection`. Do not reach for `@default(autoincrement())`: `cratestack check`
refuses it *(since 0.16.0, cratestack#1128)*, pointing at `@default(dbgenerated())`,
which on the embedded role makes the field an `Option` in `Create*Input` (above). The helper also emits no composite indexes, foreign keys, or
named constraints. *(Unreleased on main, cratestack#1526)* `store::plan()` adds the schema's `@unique`,
`@@unique` and `@@index` as separate `CREATE INDEX` statements; it still adds no foreign keys. With the
hand-written `create_table_sql` loop those indexes do not exist.

**Both entry macros emit a module literally named `cratestack_schema`.** To use
`include_embedded_schema!` and `include_client_schema!` in one crate — a real,
supported combination, see `examples/tauri-native` — wrap each in its own `mod`. The same holds for two embedded schemas in one crate; see
`examples/shared-types-import` (billing and shipping modules sharing an imported file, and
[multi-file schemas](../cratestack-schema/references/multi-file.md)).

**The schema path is relative to `CARGO_MANIFEST_DIR`**, not to the `.rs` file.

**`.cstack` fields are camelCase**, so embedded crates usually carry a crate-level
`#![allow(non_snake_case)]`.

**The macro emits `::cratestack::*` paths**, so the facade must be in
`Cargo.toml` under the name `cratestack` even in a crate that otherwise only
touches `cratestack-rusqlite`.

**`--all-features` breaks a framework-workspace build** — not because of the
`decimal-*` backends, which have been additive since 0.8.0 (cratestack#505), but
because it turns on `cratestack-client-flutter`'s `frb-glue` (uncommitted frb
glue, **E0583**) and `cratestack-pg`'s `crypto-aws-lc-rs`, a deliberate
`compile_error!`.

**`embedded_flutter_native` is excluded from every workspace command**
(`--exclude embedded_flutter_native`). The reason is *not* the underscore in its
name — it is that the crate has an unconditional `mod frb_generated;` whose
source is generated by `flutter_rust_bridge_codegen` and deliberately not checked
in, so a fresh checkout fails with **E0583**. If you write your own frb-bridged
crate, prefer `cratestack-client-flutter`'s pattern instead: gate
`mod frb_generated;` behind an off-by-default `frb-glue` feature and stay a
normal workspace member.

**One crate = one database role.** `libsqlite3-sys` declares `links = "sqlite3"`
and Cargo permits only one such crate per graph, which is the mechanical reason
the server and embedded facades are kept disjoint. Server-plus-embedded means two
crates. Embedded-plus-client in one crate is fine.

*(Since 0.19.3)* CrateStack uses `rusqlite` 0.41.1 (`libsqlite3-sys` 0.39.1, bundled SQLite 3.54.1;
RUSTSEC-2026-0459). A crate that depends on `rusqlite` itself must pin 0.41 too (it was 0.40), or Cargo
resolves two `links = "sqlite3"` crates and refuses the build.

**`cratestack-client-store-sqlite` is not this.** It is an offline request
journal for the HTTP client runtime, not the embedded ORM. It also holds the signed offline queue's items and counter *(unreleased on main, after 0.24.0)*; see
`cratestack-clients`.
