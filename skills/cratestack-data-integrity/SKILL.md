---
name: cratestack-data-integrity
description: CrateStack's data-integrity surface — idempotency keys, rate limiting, optimistic locking with @version and If-Match, @@audit logging and redaction, @@soft_delete, upsert and conflict targets, batch operations, @isolation, trusted-proxy client IP, @@paged, composite keys, computed fields and multi-tenancy. Load for money-path or compliance-shaped work, or when a question mentions Idempotency-Key, 412, ETag, tombstones, DO UPDATE, audit redaction, X-RateLimit headers, tenant scoping, serializable transactions, IsolatedCratestack, 409 TRANSACTION_ABORTED, row locks (`.lock(Lock::..)`, `for_update`, `skip_locked`, `55P03`), `claim()` queue claims, `tx.now()`, grouped aggregates (`group_by`, `agg::`, `WideInt`), `transaction_with`, `TxOptions`, `RetryPolicy`, `tx.savepoint`, `tx.set_local`, `ConflictTarget::any`, `run_without_returning`, `set_expr`, `latest_per`, `distinct_on`, `after_tuple`.
---

# Data integrity

> **Verified against CrateStack 0.20.6.** CrateStack is pre-1.0 and its crates version
> together, so a minor release can break any of this. Check what you are actually on —
> `cratestack --version`, and the `cratestack-*` version in `Cargo.toml` — before relying
> on a fact here. Anything that arrived in a specific release is marked *(since X.Y.Z)*;
> the full feature-to-release map is in
> [cratestack/references/version-history.md](../cratestack/references/version-history.md).

CrateStack calls this "banking readiness". Most of it is real and test-backed.
Some of it is declared-but-inert, and the difference is the single most important
thing on this page.

## Durable retry input *(since 0.18.1, cratestack#1297)*

A prepared keyed unary mutation freezes the original encoded body, media type, route, query and conditional headers. Persist it before the first send and restore it with matching client/service/contract/tables; do not re-encode after compact negotiation changes. This preserves request-hash inputs but provides neither a durable queue nor a server store, nor proof that the business action is still authorized. Secure the journal and verify its integrity. See [clients](../cratestack-clients/SKILL.md#durable-prepared-mutations-since-0181-cratestack1297) for the API and its boundaries.

## Three tiers — know which one a feature is in

**Wired and enforced.** Idempotency, rate limiting, optimistic locking, audit,
soft delete, pagination, size bounds, trusted proxy, computed fields.

**Shipped but not wired to any route.** The five `batch_*` ORM primitives
(`batch_get`, `batch_create`, `batch_update`, `batch_delete`, `batch_upsert`) are
complete — per-item expected version, per-item policy, savepoint isolation, a
designed response envelope — and are referenced **nowhere** in the codegen. They
are callable only from hand-written Rust inside a procedure. The only batch
*endpoint* that exists is `POST /rpc/batch`. Composite `@@id([...])` parses, emits correct DDL, and *(unreleased on main, after 0.24.0, cratestack#1565, refs #1449)* has typed Postgres builders under
`include_server_schema!(.., db = Postgres)`, and embedded SQLite ones under `include_embedded_schema!` *(unreleased on main, after 0.24.0, cratestack#1571, refs #1449)*; no REST/RPC route serves it, and `db = None`, the client macro and the CLI generators reject it.

**Validated and then discarded.** `@@retain(days: N)` lands on the descriptor and
**nothing ever reads it** — there is no GC job. `@isolation("serializable")` was
in this tier on **every release through 0.14.0**: every procedure
ran at the server default, so call `run_in_isolated_tx` by hand. It is enforced
since 0.14.1 *(GHSA-r67q-4qqq-g9gm)*, with a different handle type; see
"Transaction isolation" below.

## Idempotency

`@no_idempotency` *(actually enforced since 0.11.1, when admission moved into the
L3 `cratestack-exec` crate)* is a bare procedure attribute (`@no_idempotency(false)` is
rejected — it would read as re-enabling while doing the opposite). A `procedure`
(query kind) is idempotent by default; a `mutation procedure` is not. Model
reads are idempotent, model writes are not.

Wire behaviour, with `IdempotencyLayer` installed:

| Situation | Response |
| --- | --- |
| Replay (same key, same body hash) | Original status and every original header except `Date`, `Content-Length`, `Connection` and `Transfer-Encoding`, plus `Idempotency-Replayed: true` |
| Same key, different body | **422**, code `VALIDATION_ERROR`, message starting `idempotency_key_conflict` |
| Reservation still in flight | **409** (`CONFLICT`) plus `Retry-After: 1` |
| Body over 2 MiB with a key | **400** (not 413 — two source comments say 413 and are wrong) |
| No `VerifiedPrincipal`, no `Authorization` and no `ConnectInfo` | **412** |
| An `@isolation` procedure's own `409 TRANSACTION_ABORTED` *(since 0.14.1)* | **not recorded**: the key is released, so the same key runs the call again |
| A 401/403 the generated dispatch produced **before any procedure body ran**: the `AuthProvider`'s `authenticate` refusal (procedures and model routes), `@allow`/`@deny`, `@authn`, `@authorize` *(since 0.17.2, cratestack#1261)* | **not recorded**: the key is released, so a client that renews or steps up resends under the same key and the call runs once. A refusal a procedure **body** returns is still recorded (it may have written first). On 0.17.1 and earlier every refusal is recorded and replayed |

The fingerprint is SHA-256 over `method \0 path_and_query \0 content_type \0 body`.
**The query string is included on purpose** — `POST /transfer?dry_run=true` must
not collide with `?dry_run=false`.

Only `POST`, `PATCH`, `PUT`, `DELETE` reach the logic. Keys must be ASCII,
non-empty, and at most 255 characters.

Three traps:

1. **The default principal fingerprint fails closed.** It hashes `Authorization`,
   falls back to the `ConnectInfo` peer IP, and **412s if it has neither**. No
   example in the repo serves via `into_make_service_with_connect_info`, so a
   cookie- or mTLS-authenticated deployment 412s every request until you supply
   `.with_principal_fingerprint(...)`.
   *(since 0.14.0, cratestack#1006)* A `VerifiedPrincipal` request extension now
   comes **first**, keyed `princ:<sha256 hex>` (the rate limiter already did
   this); the COSE envelope layer inserts one for every signed request, so a
   COSE-only client is no longer 412'd. See "Upgrading past cratestack#1006"
   below.
2. **A nested router needs `build_rest_op_resolver_with_prefix` /
   `build_rpc_op_resolver_with_prefix`.** Otherwise every lookup misses and
   `@no_idempotency` silently does nothing.
3. **The exemption is wider than the attribute.** Installing a resolver exempts
   everything flagged idempotent-by-default, which includes every read op. Under
   `transport rpc` reads arrive as `POST /rpc/{op_id}` and really do reach the
   layer. Nothing stops a query `procedure` from writing — if one does, the
   resolver has just removed its protection.

Store contract worth knowing if you implement one: `reserve_or_fetch` must be
concurrent-safe (two simultaneous callers see exactly one `Reserved`), and
reclaiming an expired row **must rotate the reservation token**. `complete`
freezes the outcome — a 5xx replays as the same 5xx until a fresh key is used.

### Upgrading past cratestack#1006 *(since 0.14.0)*

The default order is now `VerifiedPrincipal` → `Authorization` → `ConnectInfo`
→ 412. **Breaking** for an app that already inserts `VerifiedPrincipal` in
front of `IdempotencyLayer` (its own middleware, or the envelope layer): it
moves to the `princ:` namespace, so a key whose first attempt landed before the
deploy and whose retry lands after it **runs again**. Keep the old namespace
for the deploy, and drop the call once the idempotency TTL has passed:

```rust
let idempotency = IdempotencyLayer::new(store, ttl).with_legacy_principal_fingerprint();
// or, inside your own fingerprint fn (returns Result<String, CratestackError>):
// cratestack::idempotency::legacy_principal_fingerprint(&request)
```

Custom `.with_principal_fingerprint(..)` functions are unaffected.

### Idempotency under the envelope layer *(since 0.14.0, cratestack#1006)*

With `EnvelopeLayer` as the router's last `.layer(..)` (see `cratestack-server`),
this layer sees the **opened** request, so the body hash covers the inner
payload (CBOR unless a payload type was negotiated), not the COSE bytes. A client that re-seals a retry (fresh `cti`, same
payload, same `Idempotency-Key`) gets the stored response, sealed afresh for
the new request. The signature binds `Idempotency-Key` **exactly as sent**
(untrimmed), so:

- the client must include the key in what it signs, or the call is the
  envelope's unsigned **401**;
- a proxy that strips or alters the key breaks the signature (**401**), instead
  of turning a replay into a second execution;
- sending `Idempotency-Key` (or `If-Match`) **twice** is an unsigned **400**
  before anything is verified;
- *(since 0.15.4, cratestack#1168)* a retry must repeat its `Cratestack-Payload-Accept`:
  a stored response in a type the retry did not negotiate is a sealed **500**, never
  sent.

## Rate limiting

`@no_rate_limit` is bare and **requires `extension rate_limit { }`** in the
schema. Token bucket: `RateLimitConfig::new(burst, refill_per_second)`.

Allowed responses carry `X-RateLimit-Limit` and `X-RateLimit-Remaining`. A 429
carries `Retry-After` and **no budget headers**. There is **no
`X-RateLimit-Reset`** anywhere.

Store-failure policy is deliberately asymmetric: a **transport-class** failure
(Redis connection dropped) fails **open** with a warning, because nobody caused
it and it self-heals. A store that is **reachable and refusing** (Redis `OOM`,
which any unauthenticated caller can induce) fails **closed under every policy**.
`with_store_error_policy(StoreErrorPolicy::Deny)` makes even transport failures
refuse.

Bucket cardinality is bounded atomically in the store, not in the layer
*(since 0.11.1, breaking — #871)*:

| Request carries | Bucket key | Scope | Cap | Fallback |
| --- | --- | --- | --- | --- |
| `VerifiedPrincipal` extension | `princ:<sha>` | — | none | — |
| `Authorization` + `ConnectInfo` | `auth:<sha>` | `peer:<addr>` | 128 | `ip:<addr>` |
| `Authorization` only | `auth:<sha>` | `global` | 8192 | `overflow` |
| `ConnectInfo` only | `ip:<addr>` | — | none | — |
| neither | **refused, 412** | | | |

*(since 0.14.0, cratestack#1006)* The COSE envelope layer is what produces a
`VerifiedPrincipal` for signed traffic (`cose:<hex thumbprint>` by default,
`ThumbprintPrincipal::with_prefix(..)` or a custom `PrincipalMapper` to change
it), so a signed client lands in its own `princ:` bucket. That requires the
envelope **outside** `RateLimitLayer` (its last `.layer(..)`), which means
signature verification, with its key and nonce lookups, runs before the rate
limit: put an IP-level limiter outside the envelope layer. A `429` answered to
a signed request is sealed.

Past the cap it **collapses into the fallback bucket, never refuses** — refusing
would hand an attacker a deterministic global outage. IPv6 is aggregated to /64;
IPv4 is not. Redis Cluster is not a supported deployment for this store (three
un-hash-tagged keys give `CROSSSLOT`).

**Subscriptions** *(since 0.19.3)*. SSE opens (`/rpc/subscribe/<op>`, `GET /<plural>/$subscribe`,
`GET /$procs/<name>`) are charged once by `RateLimitLayer` when it wraps the generated router.
**WebSocket and WebTransport are not covered by the layer and are unlimited by default**: opt in with
`WebSocketConfig::new().rate_limit(layer.for_subscriptions())` and
`WebTransportConfig::new(..).rate_limit(layer.for_subscriptions())` (or
`SubscriptionRateLimiter::new(store, config)`). One token per WS `Request` frame / WT stream (upgrade and
`Init` are free), charged after the per-socket cap and before policy; an unknown op is charged. Bucket
`princ:<sha256 of the principal key>`, else `ip:<peer>` (IPv6 /64), shared by WS and WT, and with HTTP when the
`VerifiedPrincipal` string equals the principal key (not for COSE's `cose:<thumbprint>`). An anonymous WS served
without `into_make_service_with_connect_info::<SocketAddr>()` is refused `failed_precondition`. A throttle is an
`err` frame on that request id before `Ready`: `code: "resource_exhausted"`, `details.retry_after_secs`; the
socket stays open and generated clients do not fall back to another binding. Subscription ops still cannot be
`@no_rate_limit`. Store failures follow `StoreErrorPolicy` and the store timeout. A WS router merged *under*
`.layer(RateLimitLayer)` also pays a token for its upgrade GET: merge it outside the layer.
(`docs/design/subscriptions-websocket.md` §6.7; `crates/cratestack-api/tests/websocket_rate_limit.rs`.)

Honouring `@no_rate_limit` is opt-in: `RateLimitLayer` rate-limits everything
until told which op a request is. Either install a predicate,
`.with_should_rate_limit_fn(build_rpc_ops_filter(OPS))` (REST:
`build_rest_ops_filter(ROUTE_TRANSPORTS)`), or, *(since 0.13.0, cratestack#877)*,
a resolver from the same builders idempotency uses:
`.with_op_resolver(cratestack_axum::idempotency::build_rpc_op_resolver(OPS))`.
Prefer the resolver: it has a `_with_prefix` variant. The builders live in
`idempotency`, not `ratelimit`, and return a non-`Clone` value — call the
builder once per layer. `with_op_resolver` and `with_should_rate_limit_fn`
replace each other.

Two gaps: **`/rpc/batch` is always rate-limited wholesale**, regardless of the
ops inside — the lookup runs before the body is decoded, and that is an accepted
tradeoff, not a bug. And the **filters have no `_with_prefix` variant**, so a
nested `/api/rpc/...` mount wired through a filter fails closed and silently makes
`@no_rate_limit` inert. Use
`with_op_resolver(cratestack_axum::idempotency::build_rpc_op_resolver_with_prefix("/api", OPS))`
there *(since 0.13.0)*.

The admission decision itself lives in `cratestack-exec`
(`OpExecutor::admit_rate_limit`, *since 0.13.0*). An op nobody could identify is
**charged** — the same "apply the protection" answer idempotency gives by
reserving. Key
derivation, the store-error policy, the lookup timeout and the `429` stay in
`cratestack-axum`.

## Optimistic locking

`@version` on a required `Int` field (or `BigInt`, *since 0.15.4*; its `ETag`
round-trips above 2^53), at most one per model, never the PK. Zero
is fine and normal — "exactly one per model" is a docs-site error.

Flow: read, capture the `ETag` (a strong validator, `"7"`), send it back as
`If-Match` on `PATCH` or `DELETE`, retry on 412. **Omitting `If-Match` on a
versioned model is itself a 412.** `If-Match: *` is a 400.

Under the COSE envelope layer *(since 0.14.0, cratestack#1006)*, `If-Match` is
**signature-bound** exactly as sent: a client must sign it, a proxy that strips
or alters it gets the unsigned 401, and sending it twice is a 400. The
response's **`ETag` is not bound** (no response header is): don't treat it as
authenticated.

On a version mismatch the runtime re-reads the row **through the read policy**
before answering. If you can see it and the version differs, you get 412 with
`"version mismatch: expected N, found M"`. If you cannot see it, you get
`Forbidden` — so **policy denials stay indistinguishable from missing rows**.

*(since 0.15.0, cratestack#1117)* That probe, create policies and their relation
`EXISTS` lookups, and the upsert update-policy gate run **on the write's own
connection**, not a second pooled one. Inside one transaction (`db.transaction(..)`,
`run_in_tx`, `batch_*`) they see the caller's own uncommitted writes: a stale `If-Match`
after the caller's own version bump is 412, not 403, and a parent created earlier in the
transaction authorises its child. Under `REPEATABLE READ` / `SERIALIZABLE` they read the
caller's snapshot, and a probe error (a `40001`) aborts the caller's transaction. On
0.14.x they ran on the pool, outside the transaction (except inside an `@isolation`
procedure, since 0.14.1).

`update_many` has no `if_match` slot at all and bumps every matched row
unconditionally; bulk update is not an optimistic-locking idiom. `upsert` bumps
the version but **does not honour `if_match`** — for "update only if version = N"
use an explicit transaction with `find_unique` then `update.if_match(N)`.
`batch_update` does carry a per-item expected version.

## Audit

`@@audit` is bare. **There is no duplicate check**, so a second `@@audit` is a
silent no-op.

Rows go to `cratestack_audit`, inserted **inside the mutation's transaction** —
you can never see a committed row whose audit entry did not also commit.
Columns: `event_id, schema_name, model, operation, primary_key, actor, tenant,
before, after, request_id, occurred_at, delivered_at, attempts, last_error`.

Redaction markers, exactly:

| Attribute | Marker |
| --- | --- |
| `@pii` | `[redacted-pii]` |
| `@sensitive` | `[redacted-sensitive]` |
| `@server_only` | omitted entirely (serde skips the field) |

**The docs site says `<redacted: pii>` and `<redacted: sensitive>`. Both are
wrong.** Match on the bracket forms. Redaction happens before the row is written,
so the value is unrecoverable from the audit table. Both the snake_case column
name and its camelCase transposition are redacted.

`AuditSink` fan-out happens **after** the owning transaction commits, never
inside it. A caller-managed `run_in_tx` cannot dispatch for you — it returns the
`AuditEvent`s and you call `dispatch_audit_sink` after your own commit. The
database table is canonical; the sink is a best-effort projection.

## Soft delete

`@@soft_delete` is bare, no duplicate check. The column is **hardcoded
`deleted_at`** — you cannot name a different one. The model needs no field for
it, but on Postgres the table needs a nullable `deleted_at TIMESTAMPTZ` column,
and `cratestack migrate` does **not** emit one (its IR is built from declared
fields only; every PG test fixture adds the column by hand).

`DELETE` becomes `UPDATE … SET deleted_at = NOW()` (plus a `version` bump if the
model has one). Every read injects `deleted_at IS NULL` as the first `WHERE`
clause — but **a view's own SQL body must filter tombstones itself**; views
report no soft-delete column.

Relation filters and sorts **through** a soft-deleted model skip its tombstones
too *(since 0.13.0, GHSA-p55v-6xv5-93p3)*: `?author.name=…`, `where=`,
`sort=author.name` and the RPC `list` slots treat a tombstoned related row as
absent, like `?include=` does (a sort key through it reads `NULL`). **Before
0.13.0 they did not**: the correlated subquery saw tombstones. The embedded
backend still does — its relation filters and sorts ignore `@@soft_delete`
although its `find_*` hides tombstones.

Re-deleting a tombstone matches zero rows and surfaces as `Forbidden` (403,
`delete policy denied this operation`) — the same answer as a missing row or a
policy denial, and `deleted_at` does not move. There is no
`undelete` helper; reviving deliberately means an explicit
`UPDATE … SET deleted_at = NULL`.

**The one to remember: plain `.upsert().run()` on a `@@soft_delete` model
overwrites a tombstone.** The pre-flight probe deliberately treats tombstones as
"no row", so the `DO UPDATE` statement then writes over the tombstoned row and
the runtime classifies it as an insert, emitting a `Created` event and an
`AuditOperation::Create` with `before = None` — and **the update-policy gate does
not run**. `deleted_at` is not in the `SET` list (unless the model declares it
as a field), so the row stays tombstoned and hidden; the source comment calls
this "revives", but `upsert_do_update_sql.rs` never touches the column.
`.do_nothing()` does not share the defect; it returns `CratestackError::Conflict`.
This is a known, documented defect, not a misunderstanding.

`@@retain(days: N)` parses, validates, lands on the descriptor, and **is never
acted on**. Run your own scheduled job.

## Upsert

`.upsert(CreateXInput)` is generated only for models whose `@id` is
client-supplied. A server-generated PK makes it a **compile error**.

`.on_conflict(ConflictTarget::columns(&["owner_id", "provider"]))` targets a real
`UNIQUE` constraint; the input must carry a value for every column in the tuple.
`ON CONFLICT ON CONSTRAINT <name>` is not exposed. Partial unique indexes work
via `ConflictTarget::columns(&[..]).where_index("status = 'active'")`
(`predicate()` is only the getter).

The **create** policy is checked on every call, before the probe. The **update**
policy is checked only when the locked probe finds a live row, against that row.
A source comment says "both must allow" up front; the code does not: a caller
with create but not update permission inserts a new key and gets 403 on an
existing one.

`upsert_update_columns` is: scalar columns, minus the PK, minus `@version`, minus
`@readonly`, minus `@server_only`, minus anything with `@default(...)`.
Auth-derived defaults are excluded specifically so upsert cannot become "take
ownership of any row I name" — which also means the framework does **not** verify
on the update branch that the existing row belongs to the caller. That is the
update policy's job.

`.do_nothing()` is server-only and returns
`UpsertOutcome::{Inserted, Existing}`. It still evaluates the update policy
against an existing row it will never mutate, so a caller without update
permission gets 403 rather than the row's contents (the 403 still tells a
create-authorized caller the key exists). It row-locks with `SELECT ... FOR UPDATE`,
so the database role needs `UPDATE` privilege, and the id must be client-supplied.

### `.insert_if_absent()`: no lock, no UPDATE privilege *(unreleased on main, cratestack#1521, closes #1376)*

For an append-only store (nonce store, idempotency ledger, evidence log) whose role may only `INSERT` and
`SELECT`, use `db.<model>().insert_if_absent(CreateXInput)` instead of `.upsert(..).do_nothing()`. Same input as
`.create(..)`; Postgres (plain and `.bind(ctx)`) and `cratestack-rusqlite`. Source:
`crates/cratestack-sqlx/src/query/write/insert_if_absent.rs`; tests `crates/cratestack-pg/tests/insert_if_absent.rs`
(the restricted-role test shows `.do_nothing()` failing `permission denied` for the same role).

```rust
let outcome = db.nonce()
    .insert_if_absent(CreateNonceInput { token, note })
    .on_conflict(ConflictTarget::columns(&["token"])) // default: the primary key
    .run(&ctx).await?;                                // SQLite: .run() / .run_in_tx(&conn)
match outcome {
    InsertIfAbsentOutcome::Inserted(row) => {}          // this call inserted it
    InsertIfAbsentOutcome::Existing(Some(row)) => {}    // already there, untouched
    InsertIfAbsentOutcome::Existing(None) => {}         // there, but no row handed back
}
```

Builder: `.on_conflict(ConflictTarget)`, `.without_read_back()`, `.preview_sql()`, `.run(&ctx)`,
`.run_in_tx(&mut tx, &ctx)`. Outcome helpers: `was_inserted()`, `inserted()`, `into_record()`. It is one
`INSERT ... ON CONFLICT (<target>) DO NOTHING RETURNING`, then, only on a conflict, a plain `SELECT` (no
`FOR UPDATE`) of the existing row, so `INSERT` and `SELECT` privileges suffice. Rules:

- A server-generated id works only with `.on_conflict(ConflictTarget::columns(..))` on another unique column;
  `ConflictTarget::columns(..)` must match a real unique index.
- The create policy applies. A `Created` event and an audit entry are written on `Inserted` only.
- The read-back uses the **read** policy and the soft-delete column, not the update policy. `Existing(None)`
  means `.without_read_back()`, a row the caller cannot read, a soft-deleted row, or a row deleted in between;
  do not treat it as "absent".
- The read-back looks the row up by the target columns, so the input must set them, else a validation error
  names the column (use `.without_read_back()` when a database default fills the key).
- Concurrent calls: one `Inserted`, one `Existing`, no error. The read-back is a snapshot, not a lock; use
  `.do_nothing()` when the answer must hold until commit.
- The embedded delegate has no policy, audit or outbox. Server-side Rust API only: no REST, RPC or client change.

### Targetless, expression-index and INSERT-only shapes *(unreleased on main, cratestack#1532, closes #1443)*

`ConflictTarget` (now `#[non_exhaustive]`: a `match` needs a wildcard arm) gains, for `insert_if_absent` only
(Postgres and `cratestack-rusqlite`): `ConflictTarget::any()` = `ON CONFLICT DO NOTHING` (a conflict on ANY unique
index is skipped) and `ConflictTarget::expression(&["member", "sha256(signed_bytes)"])` =
`ON CONFLICT (member, (sha256(signed_bytes)))`. The expression strings are verbatim SQL from a `&'static` constant,
never request data. `.where_index(..)` works on the expression form and is a `Validation` error on `any()`; an empty
expression list is a `Validation` error. Source `crates/cratestack-sql/src/values/conflict_shapes.rs`; tests
`crates/cratestack-pg/tests/insert_if_absent_shapes.rs`.

- **Neither names a plain column to read back by**, so `.without_read_back()` is required, else a `Validation` error
  before any write. A conflict is `Existing(None)`.
- **`.upsert(..)` and `.do_nothing()` refuse both** with a `Validation` error naming `insert_if_absent`. An
  expression-index upsert is not implemented.
- **`RETURNING` needs the SELECT privilege**, so the plain `.run(..)` fails for an INSERT-only role even with
  `.without_read_back()`. Use `.run_without_returning(&ctx)` (a bare `INSERT ... ON CONFLICT DO NOTHING`, returns
  `bool`: `true` = this call inserted) or `.run_in_tx_without_returning(&mut tx, &ctx)` (returns `RunInTxOutcome<bool>`,
  the value is `.value`); the `.bind(ctx)` forms drop the `ctx` argument. Any target works. `any()` needs INSERT only; an
  expression target also needs SELECT on the columns it names (`GRANT SELECT (member, body)`). Postgres only.
- **`create_without_returning(input)`** (plain and `.bind(ctx)`): a plain `INSERT` with no `RETURNING` for the same
  role; `.run(&ctx)` returns `()`, `.run_in_tx(&mut tx, &ctx)` returns `RunInTxOutcome<()>`. Create policies and the
  `Conflict` mapping are as for `.create(..)`. Postgres only.
- **Both no-`RETURNING` forms refuse a model with `@@emit(created)` or `@@audit`** (`Validation`): both record the
  inserted row.
- Server-side Rust API only: no REST, RPC or client change.

## Batches

Three unrelated things share the word.

1. **`POST /rpc/batch`** — a transport aggregator. Not atomic, each frame its own
   transaction, envelope always 200, per-frame status in the frames. It passes
   one cloned header map to every frame, so it **structurally cannot express N
   different `If-Match` values** — batching versioned updates through it would be
   silently wrong. Cap 1000 frames, checked before any frame runs, over it is a
   422.
2. **`update_many` / `delete_many`** — one filter, one shared patch. Policy
   compiles once into the `WHERE`, so **"denied by policy" and "did not match the
   filter" are indistinguishable**. Takes no expected version: it bumps
   `@version` on every matched row.
3. **`batch_get` / `batch_create` / `batch_update` / `batch_delete` /
   `batch_upsert`** — item-addressed, per-item version, per-item policy, one
   outer transaction with a savepoint per item so a failing item rolls back only
   itself. **Not reachable from any generated route.**

The `BatchResponse { results, summary }` / `BatchItemStatus { Ok, Error }`
envelope in `cratestack-core` documents `POST /<model>/batch-*` routes that **do
not exist**.

## Transaction isolation

`@isolation("read_committed" | "repeatable_read" | "serializable")`,
case-insensitive, `_` or a space as the separator. No `READ UNCOMMITTED`.

**On every release from 0.2.0 through 0.14.0 it was inert.** The
level was validated and then ignored: the procedure ran on the pool at the
server default, normally `READ COMMITTED`, on REST, RPC, `/rpc/batch` and MCP.
Measured upstream: two concurrent declared-serializable withdrawals of 100 from
a balance of 100 both succeeded. On those versions, run the transaction
yourself:

```rust
run_in_isolated_tx_with_retries(pool, TransactionIsolation::Serializable, 3, |tx| async { … })
```

Retries on SQLSTATE `40001` (serialization failure) and `40P01` (deadlock),
**including errors raised from `commit()` itself** — SSI defers write-skew to
commit time. Composing write-builder `run_in_tx` calls inside does not get
automatic audit-sink fan-out or `@@emit` delivery; dispatch after `Ok` returns.
*(since 0.14.1, GHSA-r67q-4qqq-g9gm)* It retries **only database errors**: a
typed one by its SQLSTATE alone, an untyped `Database(String)` by its text. An
error the body builds itself whose message contains `40001` (echoed request
data) is returned on the first attempt; every release through 0.14.0 retried
it. Out of retries it still returns the last error (a `40001` is
`DatabaseTyped`, 500), never `TRANSACTION_ABORTED`.

### Enforced since 0.14.1 *(GHSA-r67q-4qqq-g9gm)*

A procedure declaring `@isolation(level)` runs inside one transaction begun with
`BEGIN ISOLATION LEVEL <level>`, on every path that can execute it: REST, RPC,
each `/rpc/batch` frame, MCP `tools/call`, and `<procedure>::invoke_with_db`.
Its `@allow`/`@deny` and `@authorize` checks, its body, the policy checks of its
writes (create policies, the `@version` probe, upsert update-policy checks) and
the `@computed` fields of its output all run in that transaction. Design:
framework `docs/design/procedure-isolation.md`.

**The handle changes type — breaking.** The `ProcedureRegistry` method takes
`db: &IsolatedCratestack` (generated in `cratestack_schema`, only for a
`db = Postgres` schema that declares an `@isolation` procedure). It has the
model accessors, `bind_context` / `bind_auth`, `transaction(..)` (a savepoint
inside the procedure's transaction), `dispatch_audit_sink` (queued until
commit) and, when the schema declares a `topic`, `topics()` *(since 0.18.0)* (publishes
delivered only if the attempt commits; see `cratestack-rpc`'s
`references/subscriptions.md`). It has **no `pool()`, `events()`, `views()` or `queries()`** —
`db.pool()` is `E0599`. Raw SQL goes through the savepoint:

```rust
// crates/cratestack-pg/tests/procedure_isolation_support/mod.rs (trimmed)
async fn withdraw(
    &self,
    db: &IsolatedCratestack,
    ctx: &CratestackContext,
    args: p::withdraw::Args,
    _authorized: p::withdraw::Authorized,
) -> Result<p::withdraw::Output, CratestackError> {
    let account = db.iso_account().find_unique(args.args.accountId).run(ctx).await?
        .ok_or_else(|| CratestackError::NotFound("no account".into()))?;
    // … check, then db.iso_account().update(id).set(..).run(ctx).await?
}

let level = db
    .transaction(async |tx| {
        sqlx::query_scalar::<_, String>("SELECT current_setting('transaction_isolation')")
            .fetch_one(&mut ***tx)
            .await
            .map_err(cratestack::cratestack_error_from_sqlx)
    })
    .await?;
```

`<procedure>::invoke_with_db` of such a procedure takes
`FnOnce(IsolatedCratestack, Authorized) -> Fut + Clone`, called once per attempt.

What bites:

- **The body must be re-runnable.** On `40001` / `40P01`, from a statement or
  from `COMMIT`, the attempt rolls back and authorization, body and resolvers run
  again: 3 retries by default, jittered backoff,
  `Cratestack::builder(pool).with_isolation_max_retries(n)` to change it (`0`
  means none). An attempt that saw a retriable error is retried even if the body
  swallowed it. Work through the handle is rolled back with the attempt;
  anything else (HTTP calls, e-mail, state in `self`) is **repeated** — make it
  idempotent or move it behind `@@emit`. `AuditSink` fan-out and the outbox drain
  happen once, after the committing attempt.
- **One operation at a time.** Concurrent (`tokio::join!`) or re-entrant
  (`.run(ctx)` inside `db.transaction(..)`) use of the handle is an
  `INTERNAL_ERROR`, not a deadlock. Inside `transaction`, use `run_in_tx(tx, ctx)`.
- **Never send `COMMIT`, `ROLLBACK` or `END` through `tx`.** A savepoint that
  cannot be closed (raw SQL failed and the error was not returned, or the
  transaction was ended), or a `transaction(..)` cancelled or panicking half-way,
  fails the attempt with `INTERNAL_ERROR` even if the body returns `Ok`. Work
  before a raw `COMMIT` is already durable and cannot be undone.
- **`@computed` resolvers of the output run inside the attempt**, after the body,
  before `COMMIT`: their `&Cratestack` is attempt-bound for model accessors and
  `transaction(..)`, a resolver error rolls the attempt back, and they re-run with
  it. Its `pool()`, `views()`, `queries()` and `events()` still run on the pool.
- **Nested calls join.** A resolver that calls another `@isolation` procedure's
  `invoke_with_db` with that `&Cratestack` runs it once as a savepoint of the same
  attempt (the outermost attempt owns retries). A stricter declared level than the
  attempt's is refused, and so is a second joined call while one is running.
  A procedure called through a pool you hold yourself gets its own transaction.
- **Refused:** with `@stream`, on a `subscription procedure` *(since 0.18.0)*, and
  under `provider = "none"` (all parse errors),
  and with `include_server_schema!(.., db = None)` (`compile_error!`). The
  embedded and client roles have nothing to enforce.
- **Size the pool:** each in-flight call holds one connection for its whole
  transaction. `@isolation` does not make `/rpc/batch` atomic.

**Retries exhausted: `409 TRANSACTION_ABORTED`** (RPC `aborted`), the new
`CratestackError::TransactionAborted`, with the fixed message `transaction could
not be completed because of concurrent updates; retry the request`. Nothing was
committed: resend it, under the same `Idempotency-Key` if you like —
`IdempotencyLayer` and MCP admission release the key for this outcome instead of
recording it. It is not `CONFLICT`, which a retry repeats.

**Only the owner says so.** Only the generated REST, RPC or MCP dispatch of the
`@isolation` procedure whose own retries ran out answers `TRANSACTION_ABORTED`.
Any other abort that reaches a response — a procedure (with or without
`@isolation`) propagating another's with `?`, a resolver's, or a hand-written
handler returning `invoke_with_db`'s result — is `500 INTERNAL_ERROR` (RPC
`internal`), recorded and replayed under the key, because that caller may have
committed work of its own. Do not retry it under a new key. Application code
builds a `TransactionAbort` only with `exhausted(..)` or `propagated(..)`.

Upgrading: `grep -rn '@isolation'` your schemas; for each procedure change
`db: &Cratestack` to `db: &IsolatedCratestack`, replace `db.pool()` with
`db.transaction(..)`, delete any hand-written `run_in_isolated_tx(db.pool(), ..)`
wrapper, and check the body and its output's resolvers can run twice. Also
since 0.14.1, and not tied to `@isolation`: the framework's own reads
(`find_unique`, `find_many`, projections, aggregates), the `@authorize` probe,
create-policy lookups and `@@audit` writes now fail with `DatabaseTyped` rather
than `Database` (same `DATABASE_ERROR`, 500) — a `match` on `Database(_)` must
also match `DatabaseTyped(_)`, or use `code()` / `db_sqlstate()`.

### Advisory locks in a transaction *(unreleased on main, cratestack#1516, Postgres only)*

The `tx` of `db.transaction(async |tx| ..)` can take a Postgres advisory lock on **the transaction's own
connection** (source: `crates/cratestack-sqlx/src/advisory.rs`; test `crates/cratestack-pg/tests/advisory_xact_lock.rs`):

```rust
let key = tx.advisory_key(&format!("transfer:{account_id}"), 0).await?; // hashtextextended(text, seed), run by the database
tx.advisory_xact_lock(key).await?;                // waits, no timeout of its own
let got: bool = tx.try_advisory_xact_lock(key).await?; // never waits; true if held (also when already held)
```

`key` is `impl Into<AdvisoryKey>`: an `i64` or an `(i32, i32)`; the two forms are different key spaces. Never take an
advisory lock with raw SQL on `db.pool()`: that runs on another connection and is released at once. Only
transaction-level locks exist (no unlock, no session-level lock). Rules to apply when generating code:
take every lock **before the first write** and in one global order (sort keys); advisory locks are not ordered against
row locks, so pick one order (advisory first) and keep to it, triggers included; prefer `try_advisory_xact_lock`
where "someone else is doing it" is an acceptable answer (it cannot deadlock), or bound the wait with
`SET LOCAL lock_timeout`; derive keys with `advisory_key` from a namespaced string, because the key space is flat
and database-wide; inside an `@isolation` procedure `db.transaction` is a savepoint, so the lock lives until the
outer transaction ends. An `Err` (a `40P01` deadlock victim included) aborts the transaction: return it. On
SQLite, and on every release before this lands, the methods do not exist; there is no schema, REST, RPC or client
surface.

### Row-locking reads, `claim()`, the database clock *(unreleased on main, cratestack#1530 and #1531, Postgres only)*

**Row locks on a read** (cratestack#1530, closes #1418; source `crates/cratestack-sqlx/src/query/read/row_lock.rs`; test
`crates/cratestack-pg/tests/row_lock_read.rs`). `find_unique(..)` and `find_many()` (plain, `.select(..)`, `.include(..)`,
on the plain and `.bind(ctx)` delegates) take `.lock(Lock::Update | NoKeyUpdate | Share | KeyShare)` (`FOR UPDATE`,
`FOR NO KEY UPDATE`, `FOR SHARE`, `FOR KEY SHARE`; `Lock` is exported from `cratestack`), plus `.nowait()` (fails `55P03`)
or `.skip_locked()` (last one wins; Postgres rejects both). `.for_update()` stays and means `.lock(Lock::Update)`.

```rust
db.transaction(async |tx| {
    let acct = db.account().find_unique(id).lock(Lock::NoKeyUpdate).run_in_tx(tx, &ctx).await?;
    // ... update through run_in_tx(tx, &ctx); the lock lasts until db.transaction commits or rolls back
    Ok::<_, CratestackError>(())
}).await?;
```

Rules to apply when generating code: a locked read **must** run through `run_in_tx` (or inside an `@isolation` procedure,
whose `.run(ctx)` is already on the transaction). `.lock(..).run(ctx)` or `.for_update().run(ctx)` on the pool returns
`CratestackError::BadRequest` (a runtime error, not a compile error); **before this change `.for_update().run(ctx)` on the
pool ran unlocked**, so old code that did that now fails. `.nowait()` / `.skip_locked()` without `.lock(..)` is also
`BadRequest`. The read policy and soft-delete scope apply in the same statement (only readable rows are locked); only the
model's own rows are locked, not a relation filter's rows nor the side-loaded `.include(..)` relation. Keep the locked
section short and take locks in one order, before the first write. SQLite has no row locks: `.lock(..)` does not exist on
`cratestack-rusqlite` (a compile error), while `.for_update()` there is still the silent no-op. No schema, REST, RPC or
client surface.

**`claim()`** (cratestack#1531, refs #1441; source `crates/cratestack-sqlx/src/query/write/claim.rs`; test
`crates/cratestack-pg/tests/claim_batch.rs`): a queue claim in one statement,
`UPDATE .. WHERE pk IN (SELECT pk .. ORDER BY .. LIMIT n FOR UPDATE SKIP LOCKED) RETURNING ..`.

```rust
let batch: Vec<Job> = db.job().claim()
    .where_(job::status().eq("pending"))
    .order_by(job::dueAt().asc())
    .limit(50)                                   // required, n >= 1: without it `run` fails before any SQL
    .set(UpdateJobInput { status: Some("claimed".into()), owner: Some(worker.clone()), ..Default::default() })
    .run(&ctx).await?;
```

Methods: `.where_`, `.where_expr`, `.where_any`, `.where_optional`, `.order_by`, `.limit`, `.set(input)`,
`.preview_sql()`, `.run(&ctx)`, `.run_in_tx(&mut tx, &ctx)` (a `RunInTxOutcome<Vec<M>>`; audit fan-out and outbox drain are
the caller's, as for `update_many`); the `.bind(ctx)` form drops the `&ctx`. Returns exactly the rows updated, at most `n`,
in no guaranteed order; a short or empty batch is normal because rows another transaction holds are skipped, never waited
for. Same as `update_many`: update policy, soft-delete filter, `@version` bump, `@@audit` and `@@emit(updated)` per row.
`.set(..)` takes the caller's values (lease instant, claim token), not the database clock. Only this model's rows are locked
(a relation filter is an `EXISTS` subquery). **Not done: `limit_per`** (per-group limit before the global one); do not
generate it. No SQLite form, no REST, RPC or client surface.

**The database clock** (cratestack#1530; source `crates/cratestack-sqlx/src/clock.rs`). `@default(now())` is the
application's clock. To read the database's, each returning `cratestack::DateTime` in one round trip: `tx.now()`
(`clock_timestamp()`, moves between statements: use it to stamp), `tx.transaction_now()` (`transaction_timestamp()`, one
value per transaction; can precede a commit the transaction waited for, so do not use it to order events), `db.now()`
(`clock_timestamp()` on the pool, also on the `@isolation` handle, where it reads on the pool, not the procedure's
transaction). Read the clock after taking row locks if the stamp must order after the writers that held them. A clock
value inside `SET` / `WHERE` (`Expr::now()`) is **not** implemented.

### Grouped aggregates *(unreleased on main, cratestack#1529 and #1539, refs #1446; Postgres and `cratestack-rusqlite`, server-side Rust only)*

`aggregate()` alone is one scalar per round trip. `aggregate().group_by([..]).select([..])` returns one typed row per
group (source `crates/cratestack-sqlx/src/query/read/aggregate_group.rs`, `aggregate_expr.rs`, `wide_int.rs`; test
`crates/cratestack-pg/tests/grouped_aggregates.rs`):

```rust
use cratestack::agg;
let rows: Vec<Census> = db.grouped_job().bind(ctx).aggregate()
    .group_by([job::kind()])
    .select([agg::count_all(), agg::min(job::dueAt()),
             agg::count_all().filter(job::dueAt().lt(20)).alias("overdue")])
    .run_in_tx(&mut tx).await?;          // or .run::<Census>() on the pool
```

`T` is any `sqlx::FromRow<PgRow>` type (hand-written in the test: the sqlx derive is not re-exported by the
`cratestack::sqlx` shim); its fields are the group columns plus each aggregate's alias: `count` for `count_all()`,
`<fn>_<column>` otherwise (`count_<col>`, `sum_<col>`, `avg_<col>`, `min_<col>`, `max_<col>`), or `.alias("..")`.
Functions: `agg::{count_all, count, sum, avg, min, max}`. Per aggregate: `.filter(f)` / `.filter_expr(e)`
(`FILTER (WHERE ..)`), `.alias(&'static str)`, `.as_text()` (`::text`, decode as `Option<WideInt>`, an `i128` newtype
exported from `cratestack`, so `SUM(bigint)` above `i64::MAX` is exact). The builder also has `.where_`, `.where_expr`,
`.where_any`, `.where_optional` and `.preview_scoped_sql()`; the unscoped form takes `&ctx` at the end
(`.run::<T>(&ctx)`, `.run_in_tx::<T>(&mut tx, &ctx)`). The read policy and soft-delete scope apply before grouping;
`run_in_tx` shares the caller's snapshot; rows are ordered by the group columns; `.group_by([])` is one row for the whole
table. An empty `.select` or a duplicate output name is a `Validation` error. **Not there:** grouping by an
expression, schema-declared row types, REST, RPC and every generated client (the rest of #1446 is open); column
names are pushed unquoted like the other aggregates.

**`HAVING`** *(unreleased on main, cratestack#1539)*. `.having(cond)` keeps the groups satisfying `cond`, built from
the same `agg::*` expressions as the select list and compared with `.eq / .ne / .lt / .lte / .gt / .gte`
(source `crates/cratestack-sqlx/src/query/read/aggregate_having.rs`; test `crates/cratestack-pg/tests/grouped_aggregates.rs`,
verbatim shapes):

```rust
use cratestack::{HavingExpr, agg};
grouped().select([agg::count_all()]).having(agg::count_all().gt(1)).run().await?;
grouped().select([agg::count_all()]).having(agg::count_all().gte(1))
    .having(agg::sum(job::amount()).gt(i64::MAX)).run().await?;       // repeated .having ANDs
grouped().select([agg::count_all()])
    .having(HavingExpr::any([agg::count_all().gt(1), agg::min(job::dueAt()).eq(30)])).run().await?;
agg::count_all().filter(job::dueAt().lt(20)).eq(1)                    // FILTER carries over
```

`HavingExpr::all([..])` is AND, `HavingExpr::any([..])` is OR. The compared value is **always a bind parameter**. `HAVING`
runs after the read policy and the soft-delete scope, so a group is judged only on rows the caller may read. The
aggregate in a condition need not be selected, and it works with `.group_by([])`.

**On SQLite** *(unreleased on main, cratestack#1539)*: `cratestack-rusqlite` has the same builder (`agg`, `HavingExpr`,
`.filter`, `.alias`, `.having`; source `crates/cratestack-rusqlite/src/delegate/aggregate_group.rs`, `aggregate_expr.rs`;
test `crates/cratestack-rusqlite/tests/grouped_aggregates.rs`). It is **synchronous**, `group_by` takes column names
(`.group_by(["kind"])`), `agg::sum("amount")` takes a name or a `FieldRef`, and the rows decode through
`FromRusqliteRow`: `.run::<T>()?` or `.run_in_tx::<T>(&conn)?` on the caller's connection. There is no read policy in
the embedded layer (only the soft-delete scope applies), and no `.as_text()` / `WideInt` (sums are `i64` or `f64`).

### Transaction options, savepoints, retry and `set_local` *(unreleased on main, cratestack#1534 and #1533, Postgres only)*

Server-side Rust, on `db.transaction(..)`'s `Tx`; no REST, RPC or client surface; nothing added to `cratestack-rusqlite`
(`with_connection` gives the `rusqlite::Connection`, which already has `transaction()` and `savepoint()`). Source
`crates/cratestack-sqlx/src/tx_options.rs`, `tx_savepoint.rs`, `tx_retry.rs`, `set_local.rs`; tests
`crates/cratestack-pg/tests/tx_options.rs`, `set_local.rs`.

```rust
use cratestack::{Isolation, RetryPolicy, TxOptions};
db.transaction_with_retry(
    TxOptions::new().isolation(Isolation::Serializable).lock_timeout(Duration::from_millis(250)),
    RetryPolicy::serialization_failures(4),
    async |tx| {
        tx.set_local("a24.status_role", "settlement").await?;      // transaction-local, bound parameters
        tx.savepoint(async |sp| { /* refusable unit */ Ok::<_, CratestackError>(()) }).await.ok();
        Ok::<_, CratestackError>(())
    },
).await?;
```

- **`db.transaction_with(TxOptions, async |tx| ..)`** (also on the `@isolation` handle). `TxOptions::new()` then
  `.isolation(level)` (`Isolation` is an alias of `TransactionIsolation`), `.read_only()` (a write fails `25006`),
  `.lock_timeout(Duration)` (`55P03`), `.statement_timeout(Duration)` (`57014`), `.expect_isolation(level)`. The level and
  mode are one `SET TRANSACTION` after `BEGIN`; the timeouts are `set_config(.., true)`, reset by `COMMIT` / `ROLLBACK`,
  so a pooled connection never carries them. Timeouts round up to whole ms, `ZERO` = no limit, over `i32::MAX` ms is
  `Validation`; `.isolation(a)` with `.expect_isolation(b)`, `a != b`, is `Validation`.
- **Level assertion:** `.expect_isolation(level)`, `tx.isolation_level()` and `tx.assert_isolation(level)` fail with
  `CratestackError::Internal` naming both levels (a 500). There is no dedicated variant.
- **Inside an `@isolation` procedure** `transaction_with` is a savepoint: only `.expect_isolation(..)` is accepted;
  any other option is an `Internal` error, not a no-op; `transaction_with_retry` with more than one attempt is
  `Internal` (the procedure has its own retry).
- **`tx.savepoint(async |sp| ..)`**: `SAVEPOINT`; `RELEASE` on `Ok`; on `Err` `ROLLBACK TO`, the error returned, the
  outer transaction still usable. It nests. A body that swallows a failed statement and returns `Ok` gets the `25P02`
  from `RELEASE`. Dropping the future mid-body leaves the savepoint open: roll the transaction back.
- **`db.transaction_with_retry(options, policy, async |tx| ..)`** re-runs the whole transaction (a `COMMIT` failure
  included) while the SQLSTATE is in the policy. `RetryPolicy::serialization_failures(n)` = `40001` / `40P01`,
  `RetryPolicy::on(n, ["55P03", ..])`, `RetryPolicy::none()`; attempts clamp to `1..=10`
  (`MAX_ATTEMPTS_CEILING`), linear backoff `backoff * attempt` (default 10 ms, `.backoff(Duration)`), no jitter. The
  SQLSTATE is read from the typed error, never its text (the untyped `Database(String)` is matched for the two classic
  codes only). **The body runs once per attempt:** keep object-store, HTTP and message sends out of it (before the call
  or after `Ok`); an outbox row in the database is fine. There is no post-commit hook yet.
- **`tx.set_local(name, value)`**: `SELECT set_config($1, $2, true)` on the transaction's connection, so a trigger or SQL
  function reading `current_setting('a24.status_role', true)` sees it; discarded at `COMMIT` / `ROLLBACK`. The name is
  validated first (ASCII letters, digits, `_`, dot-separated parts, no part starting with a digit, at most 128 chars):
  anything else is `BadRequest` before a round trip (stricter than Postgres on purpose). The value is text; a bad value
  for a built-in setting is Postgres' own error. After the transaction a custom setting can read back as `''` not NULL:
  treat `''` as unset. **Not there:** the schema-declared `tx.call_fn(..)` SQL function call (rest of #1451).

### Bulk writes and null-safe filters *(unreleased on main, cratestack#1535, refs #1450)*

`update_many()` / `delete_many()` keep their write policy, soft-delete scope, `@version`, `@@audit` and `@@emit`. New,
Postgres (source `crates/cratestack-sqlx/src/query/write/update_many.rs`, `delete_many.rs`, `bulk_bound.rs`,
`crates/cratestack-sql/src/values/set_expr.rs`; test `crates/cratestack-pg/tests/bulk_writes.rs`):

```rust
db.item().update_many().where_(item::id().in_([1_i64, 2, 3]))
    .set_expr(item::attempts(), item::attempts() + 1)
    .set_expr(item::score(), ValueExpr::greatest([ValueExpr::column(item::score()), ValueExpr::bind(15_i64)]))
    .run(&ctx).await?;                       // BatchSummary { total, ok, err }
db.item().delete_many().where_(..).order_by(item::id().asc()).limit(500).run(&ctx).await?;
```

- **`.set_expr(column, ValueExpr)`**, repeatable, combinable with `.set(input)`: `attempts() + 1`, `attempts() - n`,
  `ValueExpr::{greatest, least, coalesce}([..])`, `ValueExpr::array_append(array, element)` (scalar element only), `ValueExpr::array_cat(array, other)` *(unreleased on main, after 0.24.0, cratestack#1569, refs #1448, #1450)*,
  leaves `ValueExpr::column(f)` / `ValueExpr::bind(v)`. Literals are binds; the right side reads the pre-update row; a
  column set twice is a `Validation` error; `@version` still bumps.
- **`.order_by(..).limit(n)`** on both: `WHERE pk IN (SELECT pk FROM t WHERE <filters> AND <policy> ORDER BY .. LIMIT n)`.
  An ordering without a limit, or `n < 1`, is `Validation`; a filter is still required. **No row locks**: two concurrent
  bounded writers can pick the same rows; use `claim()` when they must not.
- **Null-safe equality (Postgres and SQLite):** `field.is_not_distinct_from(v)` (`IS NOT DISTINCT FROM`, SQLite `IS`),
  `FilterOp::IsNotDistinctFrom`, `FilterExpr::row_not_distinct_from(sql_values)` and
  `.where_row_not_distinct_from(values)` on the bulk builders. `field.eq(SqlValue::NullString)` matches nothing;
  `is_not_distinct_from(SqlValue::NullString)` matches NULLs. On the read builders too, see the next section.
- **Not there:** `set_expr` / `.order_by` / `.limit` on the SQLite delegates, and any REST, RPC or client form of the
  bulk builders (rest of #1450). The `col = ANY($1)` array bind now exists as `FieldRef::any_of`, see "Array columns".

### `latest_per`, `distinct_on`, `where_latest`, `after_tuple` *(unreleased on main, cratestack#1537, refs #1447; Postgres only)*

On `db.<model>().find_many()` (and `.bind(ctx).find_many()`), run with `.run_in_tx(&mut tx)` to share the caller's
snapshot. Source `crates/cratestack-sqlx/src/query/read/shaped_find_many.rs`, `shaped_run.rs`; test
`crates/cratestack-pg/tests/relation_reads.rs`:

```rust
db.shape_transition().bind(ctx).find_many()
    .latest_per(t::subjectId(), t::seq())                     // newest row per subject
    .where_latest(t::status().eq("pending").into())           // filter over the winners
    .run_in_tx(&mut tx).await?;
db.shape_transition().bind(ctx).find_many()
    .after_tuple([t::stamp().column_name(), t::id().column_name()],
                 [stamp.into_sql_value(), id.into_sql_value()], SortDirection::Asc)  // (stamp, id) > ($1, $2)
    .limit(50).run().await?;
```

- `.latest_per(parent, by)`: largest `by`, ties by primary key descending. `.distinct_on([cols])` + `.order_by(..)`: first row
  per group, rows ordered by `cols`. The first of `latest_per` / `distinct_on` / `after_tuple` switches to
  `ShapedFindMany` (`ScopedShapedFindMany`); `.shaped()` does it explicitly.
- The read policy and soft-delete scope are in the `WHERE`, before `DISTINCT ON`: a hidden or tombstoned newer row never
  shadows the winner. `.where_(..)` picks the competing rows; `.where_latest(..)` filters the winners and needs
  `latest_per` / `distinct_on` first (else `Validation`).
- `.after_tuple(cols, values, direction)`: one row-value bound, `<` for `Desc`; ordered by the columns unless
  `.order_by(..)`. Column/value count mismatch or a `NULL` value is `Validation`.
- A `.lock(..)` / `.for_update()` before the switch is refused (`BadRequest`) when built or run.
- Already there, not new: anti-join is `FilterExpr::relation_none(..)`; `= ANY(array)` is `FieldRef::in_(..)` (and `FieldRef::any_of(..)` with one array bind *(unreleased on main, after 0.24.0, cratestack#1569, refs #1448, #1450)*).
- **Not there:** the parent-joined `latest_child(..)` form, REST / RPC / clients, SQLite (rest of #1447).
- *(Unreleased on main, after 0.24.0, cratestack#1564, refs #1450, #1447.)* Postgres tests now cover `relation_none` applying the related model's read scope
  and soft delete (`crates/cratestack-pg/tests/relation_none_scope.rs`) and `entry_id` bounds pruning partitions in `latest_per` /
  `where_latest`, checked with `EXPLAIN` (`partition_pruning.rs`). The behaviour was already there.

### Null-safe row match on `find_unique` / `find_many`, and `COLLATE "C"` ordering *(unreleased on main, after 0.24.0, cratestack#1564, refs #1450, #1447)*

Server-side Rust builders only (`cratestack-sqlx`, re-exported by `cratestack-pg`): **nothing here is a request parameter or a
generated-client call**, so REST, RPC and every generated client are unchanged, and no wire `orderBy` can carry a collation.
Test `crates/cratestack-pg/tests/read_row_match.rs`:

```rust
db.row_match().bind(ctx).find_unique(1)
    .where_row_not_distinct_from(values)          // Vec<SqlColumnValue>; a NULL value matches a NULL column
    .run().await?;                                // None when the row exists but differs
db.row_match().bind(ctx).find_many()
    .order_by(row_match::label().asc().collate(Collation::C))   // ORDER BY label COLLATE "C" ASC
    .run().await?;
```

- **`where_row_not_distinct_from(values)`** on `find_unique` and `find_many` (and the `.bind(ctx)` forms): the whole-row null-safe match
  `update_many` / `delete_many` have. **`find_unique` also gets `.where_(filter)` and `.where_expr(filter_expr)`**, `AND`ed with the
  primary key; a row with the id that fails them reads as `None`. The **read policy and soft-delete scope still apply** (the filters
  are `AND`ed with them: an exact match never bypasses the policy) and the filters carry through `.select(..)`. The projected
  `find_many` has no such method: use `.where_expr(FilterExpr::row_not_distinct_from(..))`. The embedded SQLite delegates have
  `.where_expr(..)` and no `where_row_not_distinct_from` method.
- **`OrderClause::collate(Collation::C)`** renders `col COLLATE "C" ASC` on Postgres and `COLLATE BINARY` on the embedded SQLite
  backend (same byte order); it applies to column and relation-scalar sort keys, and a distance sort key ignores it. `Collation` is a
  **closed enum** (one variant), so no collation name is ever caller text. `OrderClause` gained a public `collation: Option<Collation>`
  field: a struct-literal construction must add `collation: None` (`FieldRef::asc` / `desc` and `OrderClause::column` do it).
  The test skips its comparison against the column's own collation when the database lacks the ICU collation `und-x-icu`.
- Not done: `latest_child(..)`. The `= ANY(array)` bullet of #1450 shipped as `FieldRef::any_of` with array columns, see "Array columns".

## Trusted proxy and client IP

```rust
router.layer(Extension(
    TrustedProxyConfig::trusting([net])
        .max_hops(2)
        .forwarded_header(ForwardedHeader::XForwardedFor)
))
```

The default, with nothing configured, is `client_ip: None`. **Headers are never
trusted by default and nothing is guessed.**

Four hazards, all found by adversarial review and all fixed — worth knowing
because they are the shape of the mistake if you reimplement any of this:

1. **Exactly one header is ever honoured**, selected by `ForwardedHeader`,
   defaulting to `X-Forwarded-For`, never falling through. The first
   implementation checked RFC 7239 `Forwarded` first — and since real proxies set
   `X-Forwarded-For` and never touch `Forwarded`, a `Forwarded` header at the
   origin is entirely attacker-authored and was never hop-counted.
2. **Hop values are validated as IPs.** Otherwise `666.666.666.666` lands in the
   audit trail verbatim.
3. **Duplicate headers are concatenated in wire order.** `HeaderMap::get` returns
   only the first, so a proxy appending its hop as a second header line was
   silently dropped in favour of whatever the attacker sent first.
4. **Hops are counted right-to-left**, from the end nearest the trusted proxy.
   The left end is exactly what an untrusted client controls.

The likely operator mistake: applying `TrustedProxyConfig` **without**
`into_make_service_with_connect_info` silently degrades `client_ip` to `None`
forever. A once-per-process warning now fires for that.

Forwarded headers are never a substitute for `ConnectInfo` in the rate limiter or
the idempotency fingerprint.

## Pagination

`@@paged` is bare, and **duplicates are rejected** (unlike `@@audit` and
`@@soft_delete`). It changes only the list route.

```json
{ "items": [], "totalCount": 0,
  "pageInfo": { "limit": 50, "offset": 0, "hasNextPage": false, "hasPreviousPage": false } }
```

`MAX_LIST_LIMIT` is **1000**, applies to every list route paged or not, on both
transports, and has **no per-model override**. Omitting `limit` defaults it to
the cap, not to unbounded.

`totalCount` costs a second `COUNT(*)` that reuses the page query's exact filters
and policy scope — a divergence there would let a caller learn the size of a
result set policy does not let them read.

### Cursor (keyset) pagination *(since 0.19.4, cratestack#1304)*

Offset paging skips or repeats rows when inserts land between page fetches. For **append-only or live
tables** (ledgers, feeds, history, infinite scroll) use a cursor; keep offset when the UI needs "page N".
Additive: `limit`/`offset`, `Page<T>`, `PageInput` are unchanged.

```
GET /transactions?cursor=&limit=20&sort=-postedAt          first page
GET /transactions?cursor=<pageInfo.nextCursor>&limit=20&sort=-postedAt
```

- `@@paged` models only (REST `?cursor=`; RPC `model.<M>.list` with `cursor` in the input). An empty
  `cursor=` is the first page. `pageInfo.nextCursor` appears only when more rows remain, and
  `hasNextPage` mirrors it. `totalCount` is the full filtered count.
- Use a **stable `sort`**. The primary key is appended as a tiebreaker; no `sort` means order by id.
  `NULLS LAST`.
- `nextCursor` is opaque, unsigned, at most 2048 chars, valid only for the same effective sort, and
  **not** bound to filters. The keyset bound is `AND`ed with the filters and the read policy, so a forged
  cursor cannot expose hidden rows.
- 400 (`invalid_argument` on RPC): any bad cursor; `cursor` with `offset`; `cursor` on a non-`@@paged`
  model; a relation-path sort; a repeated sort field; a Boolean, enum or JSON sort column.
- `cursor` is now a **reserved query key**. Subscription feeds reject it. MCP does not expose it.
- Procedures: `CursorPageInput` (arg) and `CursorPage<T>` (return). `args.page.resolve(max)` gives
  `(limit, Option<&str>)`; fetch `limit + 1` rows, then
  `CursorPage::from_rows(rows, limit, |last| encode_cursor(&order, &[Some(..), ..]))`;
  `decode_cursor(raw, &order, n)` reads one back. Test: `crates/cratestack-pg/tests/cursor_page_procedure.rs`.
- Small source break: `RpcListInput` has a new `cursor` field, so exhaustive struct literals need
  `cursor: None`.

## Size bounds

2 MiB request body (matching axum's own implicit `Bytes` default, so the explicit
limit was provably a no-op on upgrade), 8 MiB in-process response rebuffer, 1000
batch frames.

**Change it only through the `body_limit_bytes` parameter of `router()` /
`rpc_router()`.** Re-layering `DefaultBodyLimit` on the returned router does
nothing in *either* direction — loosening is ignored and tightening is ignored —
because axum applies layers bottom-to-top and the innermost restriction wins,
which is structurally always CrateStack's own.

## Multi-tenancy

**`@@unique_per_tenant` is not a real attribute.** Its only appearances in the
codebase are tests asserting that it is refused. Use a composite unique:
`@@unique([tenantId, name])`.

`@default(auth().tenantId)` — dotted paths work — fills a column on create.
**It does not enforce tenant isolation.** Reads, updates and deletes are scoped
only by `@@allow` / `@@deny` predicates. A model with an auth-defaulted tenant
column and no tenant predicate in its read policy is fully cross-tenant readable.

Resolution order matters and is deliberate: an **anonymous** caller with a
missing auth field gets `Forbidden` (403) *before* the required-ness check runs,
so the error cannot leak which auth claim the schema expects. An authenticated
caller missing a required auth field gets a `Validation` error regardless of
whether the model field is nullable — a required auth field silently resolving to
NULL was a real policy bypass, because SQL's `NULL != X` is NULL, not true.

## Computed fields

`@computed` and `@computed(params: T?)` — see `cratestack-schema` for the
authoring rules. Runtime facts that matter here:

- **Params now have full REST/RPC parity.** REST uses
  `?computedParams=<URL-encoded JSON object>`; RPC carries
  `computedParams: Option<String>` on `RpcListInput` and on a dedicated
  `RpcGetInput`. It is a raw JSON *string*, not a nested value, for three real
  reasons — CBOR `Option::None` corruption on round trip, surviving the batch
  re-encode, and reusing the REST validator byte-for-byte.
- Malformed JSON, unknown top-level keys, keys naming a param-less field, or
  params for a field excluded by `?fields=` are all **422** on both transports.
- **Only top-level keys are validated before the database is touched**, unless the
  params `type` carries a validator (`@length`, `@range`, …): then its value is decoded
  and validated before any database read, over REST and RPC, and a bad value is **422**
  naming the path (`field 'computedParams.proxyUrl.width' exceeds maximum 4000`)
  *(since 0.15.4, ADR 0019 D5)*. Otherwise decoding a key's value happens at
  response-serialisation time, after rows are fetched.
- **Unknown keys *inside* a params object are silently ignored** — plain serde,
  not `deny_unknown_fields`.
- **Create/update/delete commit the write before resolvers run.** A resolver
  error always describes a failed *response* for a write that already happened.
- The Rust client's `computed_params` is **positional** — adding a model's first
  parameterised computed field changes `get(id, headers)` into
  `get(id, computed_params, headers)` and breaks call sites. Dart and TypeScript
  are additive.
- Computed fields never appear in event payloads, are a parse error on `@stream`
  items, and are a compile error under `include_embedded_schema!`.
- **A procedure output sent `@server_only` fields on 0.8.11–0.12.0**
  (GHSA-ch54-jqw2-vpp5, fixed *since 0.13.0*). When a procedure returned a model
  with a `@computed` field — directly, as `T?`, `T[]`, `Page<T>`, or inside a
  `type` — the generated `compose_<owner>_value` built the response field by
  field, bypassing serde's skip, and included every `@server_only` field. Model
  get/list, `?fields=`, `?include=` and events were never affected. After
  upgrading, a response `IdempotencyLayer` stored before the upgrade still
  carries the value until its TTL expires: clear the idempotency store. Treat
  the values as disclosed and rotate credentials among them.
- For an `@isolation` procedure *(since 0.14.1)*, the output's resolvers run inside
  its transaction and re-run on retry — see "Transaction isolation".

## Array columns *(unreleased on main, after 0.24.0, cratestack#1569, refs #1448, #1450)*

Postgres only, scalar elements only (`String`, `Cuid`, `Int`, `BigInt`, `Float`, `Boolean`, `Uuid`, `DateTime`; the
schema rules are in `cratestack-schema`). A list field is a `NOT NULL` array column; an empty list is `'{}'`. From
`crates/cratestack-pg/tests/array_columns.rs` (fixture `tests/fixtures/array_columns.cstack`, model `ArRow`):

```rust
db.ar_row().find_many().where_(ar_row::tags().has("t2"));                    // $1 = ANY(tags)
db.ar_row().find_many().where_(ar_row::id().any_of([1_i64, 3, 99]));         // id = ANY($1), one array bind
ValueExpr::array_append(ar_row::tags(), "one")                               // in set_expr
ValueExpr::array_cat(ar_row::counts(), ValueExpr::bind(vec![7_i64, 8]))      // array_cat(counts, $1)
```

- **Binds:** `SqlValue::Array(SqlArray)`; `Vec<T>` is `IntoSqlValue` for each element type. Create and update inputs
  carry the list, and a given list **replaces** the column.
- **`FieldRef::any_of(values)`** works on a scalar column (`uuid`, `bigint`, `text`; an empty list matches nothing) and
  is the array-bind form of `in_`. **`FieldRef<M, Vec<T>>::has(element)`** tests membership of one element.
- **REST and RPC:** `?<field>__has=x` (for example `?tags__has=x`). The typed `FindMany` `where` of the Rust,
  TypeScript and Dart clients leaves a list field out (`eq` / `in` / `lt` would compare whole arrays), so `has` is
  reachable through the REST/RPC query only, not as a typed client filter. A client-only schema with a scalar list
  field loses it from `where` too. The list does ride on the model and the inputs in all three clients.
- **Migrations:** DDL is `{base}[] NOT NULL`. Postgres introspection reads a `NOT NULL` array back as the list; a
  nullable array (and `int4[]`) stays unmapped, not guessed.
- **SQLite refuses it:** every list field on a `sqlite` datasource is a schema error, and `any_of` reaching a SQLite
  delegate through `where_` fails with the binder's error instead of panicking
  (`crates/cratestack-rusqlite/tests/array_filters_refused.rs`).
- **Not shipped:** arrays of enum, `Decimal`, `Bytes` or `Json`; a nullable array column; 16/32-bit integers and
  `Json`-as-`jsonb` verification (rest of #1448).

## Composite primary keys

`@@id([a, b])` requires at least two distinct scalar fields, is mutually
exclusive with any field-level `@id`, and rejects `@readonly`, `@server_only`,
`@version` and `@computed` members.

**Where it compiles** *(unreleased on main, after 0.24.0, cratestack#1565, refs #1449)*: `include_server_schema!(.., db = Postgres)` with a generated `<Model>Key` and typed
builders (see `cratestack-server`, "Composite primary keys"), and `include_embedded_schema!` *(unreleased on main, after 0.24.0, cratestack#1571, refs #1449)* with `find_unique` (also projected), `update`, `delete`
and `upsert` on SQLite (see `cratestack-embedded`). `db = None`,
`include_client_schema!` and the CLI generators still reject it with a message pointing at issue #1449; through 0.24.0
all of them did. A composite model has no REST routes, RPC ops or client methods. The DDL emitters collect every
flagged column into one `PRIMARY KEY (a, b)` clause on both backends.

Do not confuse this with composite **conflict targets** for upsert, which work
today on both backends.
