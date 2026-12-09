# Domain errors: the full reference *(unreleased on main)*

> **Unreleased on main.** Nothing here is in a published release (the latest the framework has
> cut is 0.23.1). Verified against the framework source at `crates/cratestack-core/src/error/domain.rs`,
> `domain/validate.rs`, `domain/wire.rs`, `rpc/codes.rs`, `crates/cratestack-axum/src/domain_error.rs`
> and the client runtimes, and the tests `crates/cratestack-core/src/error/tests_domain.rs`,
> `crates/cratestack-api/tests/domain_errors_{rest,rpc}.rs`,
> `crates/cratestack-client-rust/src/domain_error/tests.rs`,
> `crates/cratestack-client-typescript/tests/domain_error.rs` and
> `crates/cratestack-client-dart/tests/domain_error.rs` (behaviour in
> `tests/fixtures/domain_error_{rest,rpc}_test.dart`).

A `DomainError` is an application's own error: a 4xx or 5xx status and a body in the shape its
clients already parse (a proxied upstream's error body, a `problem+json`). REST answers it raw;
every other transport carries it in a `domainError` member. Use it instead of `CratestackError`
when the **body** is the contract. When only a stable code is needed, `with_details(json!({"code":
..}))` *(since 0.23.1)* on an ordinary variant is enough and keeps the envelope.

## Construction

```rust
use cratestack::{CratestackError, DomainError};   // every facade re-exports cratestack_core::*

let error: CratestackError = DomainError::json(410, "window_closed", body)   // body: impl Into<Vec<u8>>
    .and_then(|e| e.with_header("Retry-After", "120"))
    .expect("a valid domain error")
    .into_error();
```

| Call | Refuses with `DomainErrorInvalid::…` |
| --- | --- |
| `DomainError::new(status, code, content_type, body)` | `Status(u16)`: not 400..=599. `Code`: not 1..=128 bytes of `A-Z a-z 0-9 _ . : -`. `ContentType`: not printable ASCII, no non-empty `type/subtype` before any `;`, or over 255 bytes. `BodyTooLarge { limit }`: over `MAX_DOMAIN_ERROR_BODY_BYTES` (64 KiB). `BodyNotUtf8`. |
| `DomainError::json(status, code, body)` | `new` with `application/json`. |
| `.with_header(name, value)` | `Header(name)`: an invalid name; a reserved name (`content-type`, `content-length`, `transfer-encoding`, `connection`, `keep-alive`, `upgrade`, `te`, `trailer`, `proxy-connection`, `cratestack-domain-error`); a value with anything but printable ASCII and tab. Names are stored lower-cased, in order. |
| `.into_error()` | Never fails. There is **no** `From<DomainError> for CratestackError`. |

`DomainErrorInvalid` is `#[non_exhaustive]`. Nothing is truncated or replaced.

Accessors: `status()` (`http::StatusCode`), `code()`, `content_type()`, `body()` (`&str`),
`body_bytes()`, `headers()` (`&[(String, String)]`), `public_message()`; `to_member()`,
`from_member(&Value)`, `from_http_parts(..)`, `from_http_headers(..)`.

## Through `CratestackError`

| | Answer |
| --- | --- |
| `error.domain_error()` | `Some(&DomainError)` for `CratestackError::Domain` |
| `status_code()` | the domain error's status |
| `code()` | `"DOMAIN_ERROR"` (the application's code is `DomainError::code()`) |
| `public_message()` | the reason phrase (`"Gone"`); `"error"` for a status with none |
| `detail()` | the application's code only |
| `cratestack::rpc::rpc_code(&error)` | `rpc_code_for_status(status)` |
| `with_details(..)` | ignored, the error comes back unchanged |
| `is_idempotency_replayable()` | `true` |

`rpc_code_for_status`: 401 `unauthenticated`, 403 `permission_denied`, 404 and 410 `not_found`,
409 `conflict`, 412 and 428 `failed_precondition`, 429 `resource_exhausted`, 503 and 504
`unavailable`, other 4xx `invalid_argument`, anything else `internal`.

## On the wire

| Path | What goes out | Extra headers |
| --- | --- | --- |
| REST procedure / route answer | status, `Content-Type` and body byte for byte, `cratestack-domain-error: <code>`; no envelope, **no content negotiation** (`Accept` ignored) | yes |
| REST `@stream` (cbor-seq), before the stream starts | as REST | yes |
| `/rpc/{op}` unary | status; `RpcErrorBody` in the negotiated codec: `code` from the status, `message` the reason phrase, `domainError` member; **no** marker header | yes |
| `/rpc/batch` frame | the frame's `RpcErrorBody` with the member | no |
| stream / subscription terminal error (SSE, cbor-seq tag 48900, WebSocket, WebTransport) | `RpcErrorBody` with the member | no |
| subscription refused at open (REST or RPC) | `RpcErrorBody` **JSON** with the member, the domain status (`encode_subscribe_error`) | **no** |
| MCP `isError` | the REST envelope (`code: "DOMAIN_ERROR"`) with the member | n/a |
| a CrateStack middleware layer answering a domain error | REST path: raw; `/rpc/*` path: `RpcErrorBody` with the member | yes |

The member: `"domainError": {"status": 410, "code": "...", "contentType": "...", "body": "..."}`
(`DOMAIN_ERROR_MEMBER`). `body` is one string, never re-serialised. Headers are not in it.
`AuthRefusal::with_member("domainError", ..)` is ignored, so a refusal cannot forge one.

**A refused subscription open is not raw.** A REST `@stream` procedure refused before it starts gets
the REST answer (`crates/cratestack-axum/src/transport/encode_sequence.rs`). A subscription open, REST
or RPC, goes through `encode_subscribe_error`: JSON `RpcErrorBody` with the domain status and the
member, no extra headers, no marker (pinned by `a_domain_refusal_keeps_its_status_and_member` in
`crates/cratestack-axum/src/rpc/subscribe_error.rs`).

**CORS:** a cross-origin browser reads `cratestack-domain-error` only with
`Access-Control-Expose-Headers: Cratestack-Domain-Error`. CrateStack does not set it for you.

## In the clients

| Client | REST | RPC | Subscriptions |
| --- | --- | --- | --- |
| Rust | `ClientError::Domain(DomainError)`: the marker first, then an envelope's member | `RpcClientError::Domain(DomainError)`, unary and batch frames | `ClientError::Domain` from an `err` frame; `RpcClientError::from` keeps it `Domain` |
| TypeScript | `CratestackHttpError.domain`; `domainErrorOf(e)` reads this class only | `CratestackRpcError.domain`, `CratestackRpcStreamError.domain`; `domainErrorOf(e)` also reads a batch frame's plain `error` body | `CratestackSubscriptionError.domain` (refusal and `err` frame); not read by `domainErrorOf` |
| Dart | `CratestackRestException.domainError` (marker plus `rawBody`, else the envelope member); `rawBody` holds the bytes as received | `CratestackRpcException.domainError`, `RpcErrorBody.domainError` (unary, batch frame, stream's final error) | `CratestackSubscriptionException.domainError`; new `CratestackSubscriptionException.fromBody(body, {status, message})` |

- Rust `domain_error()` on `ClientError` and `RpcClientError` returns `Option<&DomainError>`. Over
  FFI (`RuntimeErrorWire`) it is `code: Remote`, `http_status`, `remote_code`, `remote_body` (exact
  bytes). With no `Content-Type` the Rust REST reader uses `application/octet-stream`.
- TypeScript `CratestackDomainError` is `{status, code, contentType, body}` (frozen); both runtimes
  export `DOMAIN_ERROR_HEADER`. Dart has `cratestackDomainErrorHeader`.
- A malformed member (status outside 400..=599, a wrong type) reads as no domain error; Rust also
  applies `DomainError::new`'s code, content-type and size checks. A marked Dart REST body that is
  not UTF-8 is not a domain error.
- Dart, related: a socket `err` frame whose `code` is not a string reads as `unknown` instead of
  throwing a `TypeError`.

## Logs, idempotency, limits

- `Display`: `"<status> <code>"` (`CratestackError`: `domain error <status> <code>`; `ClientError` /
  `RpcClientError`: `remote domain error <status> <code>`). `Debug`: status, code, content type,
  `body_len`, header **names**. Never the body or a header value. Dart `toString()` shows status
  and code only. Log the body yourself if you must.
- `IdempotencyLayer` records it like any 4xx/5xx; a retry under the same key replays status,
  headers and body byte for byte without running the handler (`domain_errors_rest.rs`).
- Limits: UTF-8 text only, 64 KiB; extra headers on REST and RPC unary only; the Rust client's
  `@stream` pump decodes no tag-48900 item, so a domain error there (like any error) is a codec
  error. TypeScript and Dart read it.
