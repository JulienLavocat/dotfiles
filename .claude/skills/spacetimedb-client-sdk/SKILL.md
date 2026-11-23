---
name: spacetimedb-client-sdk
description: Build a SpacetimeDB client SDK / client library in a new language from scratch, targeting the v2 WebSocket protocol (`v2.bsatn.spacetimedb`). Covers the layers to build and the order to build them in — a BSATN codec with decoder/encoder combinators, the v2 wire protocol (frame compression, every client→server and server→client message with exact byte layouts), a connection manager (subscriptions, reducer/procedure/one-off-query calls, reconnect with subscription replay, token persistence and identity), a client cache (ref-counted local replica of subscribed rows, primary-key update pairing, onInsert/onUpdate/onDelete callbacks, indexes, reconnect reconciliation via SubscribeBatch), and a bindings generator that reads the V10 module schema from `spacetime describe --json` — plus the hermetic and live-server test strategy. Client-only — server modules are out of scope. Use when writing or extending a SpacetimeDB client for a language that has no official SDK (Gleam, Elixir, OCaml, Haskell, Zig, Swift, Kotlin, …), when porting one, or when debugging BSATN/protocol framing against a real server.
---

# Building a SpacetimeDB Client SDK

A language-agnostic recipe for writing a **full-featured SpacetimeDB client
library**, distilled from a working Gleam implementation
(`~/Work/OpenSource/gleam-spacetimedb`, ~4.7k lines of source, ~230 hermetic
tests, plus a live-server suite). Everything here was verified against a real
server and the upstream Rust source; where the upstream *docs* disagree with
the *wire*, this says so.

The reference for what an officially-supported client looks like from the
*user's* side is a TypeScript/Svelte project at
`~/Work/Study/escape-the-moon` (`src/lib/Connection.svelte` for the builder
and token handling, `src/module_bindings/` for the generated code). Use it to
calibrate the surface you're aiming for; the sections below say where a new
SDK should match it and where it can legitimately differ.

## Scope

**In scope — a complete client:**

- A **BSATN** codec: every primitive, strings, bytes, arrays, options,
  products, sums, plus decoder/encoder *combinators* so generated code is
  compositional rather than hand-spliced bytes. → [bsatn.md](bsatn.md)
- The **v2 protocol**: WebSocket handshake, per-frame compression byte, all
  six client messages and all nine server messages. → [protocol.md](protocol.md)
- A **client**: builder API, subscriptions (declared up front *and* added or
  dropped at runtime), reducer calls, procedure calls, one-off SQL queries,
  reconnect with exponential backoff that restores subscriptions, and a
  server-issued token that survives reconnects and can be persisted across
  runs. → [client.md](client.md)
- A **client cache**: the local replica of every subscribed row, one table
  per server table, with per-row reference counts so overlapping
  subscriptions deduplicate, primary-key pairing that turns delete+insert
  into `Update(old, new)`, per-table `on_insert`/`on_update`/`on_delete`,
  synchronous reads and index lookups, and reconciliation after a
  reconnect so users see only real changes. → [cache.md](cache.md)
- A **bindings generator** reading the V10 `RawModuleDefV10` JSON: row
  records, decoders, encoders, enums, nested named products, and one typed
  call wrapper per client-callable reducer and procedure. → [codegen.md](codegen.md)
- **Tests** that pin the wire format without a server and prove the whole
  stack against a real one. → [testing.md](testing.md)

**Out of scope, deliberately:** writing server modules. This is the client
half only. The one exception is a tiny *fixture* module (one table, one
reducer, one seeded row) that the integration tests publish so there is
something to talk to.

**Not in the Gleam reference implementation:** the client cache. It
delivers whole batches to a per-subscription `on_change` instead.
[cache.md](cache.md) is therefore distilled from the official Rust,
TypeScript and C# SDKs rather than from the reference, and where it says
"upstream does X" it names the file. Treat the cache as a core layer. The
reference's cache-less dispatch is the fallback, not the target.

## The mental model

SpacetimeDB is a database that is also the backend. A client opens one
WebSocket, subscribes to SQL `SELECT`s, and the server streams the matching
rows — an initial snapshot, then every later insert and delete — as BSATN, a
compact positional binary encoding. Writes go through *reducers*
(transactional functions in the module) and *procedures* (non-transactional);
a reducer's own row changes come back **inside its reply**, not as a separate
message. Every client request carries a client-chosen `request_id` and the
reply echoes it; every subscription carries a client-chosen `query_set_id`
that the server names in every update for it.

Four runtime layers, plus a build-time generator:

```
client      connection owner + socket, builder API, calls, subscriptions, reconnect
cache       per-table replica: ref-counted rows, update pairing, indexes, row callbacks
protocol    v2 frames: compression byte, message tags, struct layouts, row-list splitting
bsatn       byte-level codec + combinators

codegen     schema JSON -> source (a pure function; its OUTPUT uses bsatn + cache + client)
```

The cache is a pure data structure that the client owns and feeds. It sees
only decoded rows grouped by table, never sockets. Build bottom-up and test
each layer before starting the next. The codec can be finished and
property-tested in an afternoon with no server. The protocol layer can be
pinned against hex fixtures. The cache is pure functions over
`(cache, ops)`. Only the client needs a socket, and only the end-to-end
check needs SpacetimeDB running.

## Build order and definition of done

1. **BSATN codec.** Primitives (all widths, LE), string/bytes/list with `u32`
   length prefixes, `u8`-tagged sums, options (`some` = tag **0**), products
   as bare concatenation. A `Decoder<T>` that returns `(value, rest)`; a
   `run_exact` that demands all bytes consumed; `decode_rows` returning the
   failing row's index. Encoders as `T -> bytes` with `concat`, `contramap`,
   `encode_sum`. **Done when** `decode(encode(x)) == x` holds under a
   property test that hits `0`, `1`, `-1`, `2^(n-1)`, `2^n - 1` for every
   width. (Beware 32-bit PRNGs — build wide random ints from 30-bit chunks.)
2. **Protocol.** `decode_frame`: strip compression byte (0 none / 1 brotli /
   2 gzip), inflate, decode `ServerMessage` by `u8` tag 0..8, unknown tag →
   `Unhandled(tag)` *not* an error. Encoders for client tags 0..5. Split
   `BsatnRowList` into per-row byte strings here. **Done when** captured
   frames decode and a hand-built `Subscribe` matches the expected hex.
3. **Cache.** `apply(cache, table_ops, mode) -> (cache, row_events)` over
   `Map<RowKey, (row, count)>` per table, where the key is the primary key
   or the row's bytes. Classify each key by its count before and after.
   Maintain indexes deletes-first. Emit events only after every table is
   applied. Add snapshot-delete reconciliation. Use hand-written table
   definitions until codegen exists. **Done when** the hermetic cases in
   [cache.md](cache.md) pass: overlap, primary-key update, the join
   delete+insert, event tables, reconciliation.
4. **Client.** A long-lived *connection owner* holding token, subscription
   list, `query_set_id` and `request_id` counters, pending-call registry and
   backoff state; a per-connection *socket* holding the routing table. See
   [client.md](client.md) for the ordering rules — they are the whole
   difficulty. **Done when** the live checks in [testing.md](testing.md)
   pass: seed row delivered, token round-trips to the same identity, a cut
   connection comes back subscribed with no spurious row events, a
   reducer's rows reach the cache before its reply, add/unsubscribe at
   runtime behaves.
5. **Codegen.** Parse `spacetime describe --json` (V10 sections), build a
   small schema model, resolve refs, emit records + decoders + encoders +
   call wrappers + the table registry the cache needs (primary key, unique
   and btree indexes, `is_event`). Fatal on unsupported types unless `--skip`. Output must be
   *formatter-stable*. **Done when** goldens generated from captured
   fixtures match byte-for-byte, the generated types round-trip, and an
   end-to-end check regenerates from the live server's schema and finds the
   committed file identical.

## The things that bite

Each is expanded in the reference files; this is the list to keep open.

1. **`Option` is `some` = tag 0, `none` = tag 1.** Result is `ok` = 0, `err`
   = 1. Not the other way round.
2. **Products have no framing at all** — no length, no field count, no names.
   So `Identity`, `ConnectionId`, `Timestamp`, `TimeDuration`, `Uuid` (all
   single-field products with magic `__x__` field names) are just their
   inner integer on the wire: 32, 16, 8, 8, 16 LE bytes respectively.
3. **Timestamps are microseconds**, whatever the `v2.rs` doc comments say.
4. **A reducer that returns unit answers `ReducerOutcome::Ok` with an empty
   `ret_value`**, not the distinct `OkEmpty` variant. Handle both; let the
   return decoder run on zero bytes.
5. **`ProcedureResult`'s fields are status, timestamp, duration, request_id**
   — the id comes *last*, unlike every other reply.
6. **The first byte of every server frame is a compression tag**, and small
   frames arrive uncompressed even when you asked for Brotli. Compression is
   permission, not promise.
7. **Query-parameter spellings are exact and fail as HTTP 400 before the
   upgrade**: `compression=None|Brotli|Gzip`, `confirmed=true|false`. Omit
   `confirmed` entirely to track the server's default. Don't bother with
   `light` — the v2 send path never reads it.
8. **Subscriptions belong to the connection owner, not the socket**, and so
   does the cache. Subscriptions are replayed on reconnect. Ids are
   client-chosen and per-connection, so the reference reuses the old ids,
   while the official SDKs allocate fresh ones and rebind the handles. Both
   are legal. Never reuse an id within one connection.
9. **A reducer's row changes are inside `ReducerResult`.** Apply them to the
   cache exactly like a `TransactionUpdate`, and fire their row callbacks,
   *before* running the caller's result callback. Procedure results carry no rows. One-off
   query rows must *not* go through table routing — nobody subscribed.
10. **Callbacks run on the client's own thread/process.** Any blocking API
    (read token, add subscription) round-trips to that same owner, so
    calling it from inside a callback deadlocks. Document it loudly; make
    calls callback-only and let users build blocking wrappers. Cache reads
    are the exception users will need: pass the post-apply cache in the
    callback's context rather than making reads a round-trip.
11. **Count every occurrence of a row.** The same row arrives once per query
    set that matches it, and the server later sends one delete per insert.
    A cache that treats rows as a set rather than counting them will delete
    rows that another subscription still holds.
12. **Unsubscribe with `SendDroppedRows` once you have a cache.** With
    `Default` flags, `UnsubscribeApplied.rows` is `None`, and the dropped
    set's rows stay in the cache indefinitely.
13. **Never fire a row callback mid-message.** Apply every table in the
    message first, so a callback reading another table sees the state
    after the transaction.

## Parity targets: what an official SDK exposes

From the TypeScript SDK 2.x as used in `escape-the-moon`:

```ts
const conn = DbConnection.builder()
  .withUri('ws://localhost:3000').withDatabaseName('spacecards')
  .withToken(localStorage.getItem(TOKEN_KEY) ?? undefined)
  .onConnect((conn, identity, token) => localStorage.setItem(TOKEN_KEY, token))
  .onConnectError((ctx, err) => { /* clear a rejected token, reload */ })
  .build();
conn.subscriptionBuilder().onApplied(() => ...).subscribe([tables.user, 'SELECT * FROM message']);
conn.db.user.onInsert((ctx, row) => ...); conn.db.user.onDelete(...); conn.db.user.onUpdate((ctx, old, new) => ...);
conn.reducers.addRecord({ data }).catch(...);     // promise per call
```

Match these **semantics**: builder → connection; token handed to `onConnect`
and persisted by the app; per-table typed callbacks; typed reducer call per
generated wrapper; subscriptions that can be added after connect and carry a
handle; a client cache with synchronous reads (`conn.db.user.iter()`,
`.id.find(…)`) and `onUpdate` for primary-key tables (see
[cache.md](cache.md)). The Gleam reference stops short of this: it uses
whole-batch `on_change(Initial | Changed(inserts, deletes))` per
subscription. That is a usable fallback, but it is not parity. Generated
names: the TS SDK converts
`snake_case` columns to `camelCase`; do whatever your language's formatter
wants, but take **wire names** from the schema's `ExplicitNames` section, not
from the source name.

One lesson from that project worth copying into any SDK's docs: a stored
token the server no longer recognises (the database was recreated in dev)
fails the handshake with a 401 / "Failed to verify token" **every** time until
something clears it. Give users a way to tell a rejected token from a
server-down error so their app can drop the token and reconnect anonymous
rather than spin.

## Sources of truth

Check these, not memory, when in doubt. A checkout lives at
`~/Work/Clients/SpacetimeDB/SpacetimeDB`. The official SDKs are worth
reading as well as the protocol crates: `sdks/rust/`,
`crates/bindings-typescript/src/sdk/`, `sdks/csharp/src/`.

| What | Where |
| --- | --- |
| Client/server message enums and struct field order | `crates/client-api-messages/src/websocket/v2.rs` |
| `Compression` spellings, `BsatnRowList`, `RowSizeHint`, `QuerySetId` | `crates/client-api-messages/src/websocket/common.rs` |
| `Option`/`Result` tag order | `crates/sats/src/algebraic_type.rs` (`option`, `result`) |
| Special-type field names and widths | `crates/sats/src/{timestamp,time_duration,uuid}.rs`, `crates/lib/src/{identity,connection_id}.rs` |
| Subscribe route, query params, `confirmed` default | `crates/client-api/src/routes/subscribe.rs` |
| BSATN spec (also copied into the reference repo's `docs/00300-bsatn.md`) | `docs/` in upstream |
| Client cache: ref counts, update pairing, reconciliation | `sdks/rust/src/client_cache.rs`, `crates/bindings-typescript/src/sdk/table_cache.ts`, `sdks/csharp/src/MultiDictionary.cs` (full list in [cache.md](cache.md)) |

**Variant tags are source positions in the Rust enums.** They are positional
and brittle by design; re-check them when upstream bumps. The first tag
upstream appends is the first one your `Unhandled(tag)` will see — which is
why unknown tags must be reported, never fatal.

## Reference files

- [bsatn.md](bsatn.md) — wire format table, decoder/encoder combinator
  design, special types, run helpers, property-test generators.
- [protocol.md](protocol.md) — handshake, compression byte, every message
  with byte layout, row-list splitting, the traps.
- [client.md](client.md) — owner/socket split, subscription lifecycle,
  dispatch paths, call registry, reconnect, token/identity, events and
  errors, threading contract.
- [cache.md](cache.md) — row keys and ref counts, the apply algorithm,
  which messages touch the cache, `SendDroppedRows`, late subscription
  errors, reconnect reconciliation via `SubscribeBatch`, read API and
  indexes, reads from callbacks, codegen's table registry, test cases.
- [codegen.md](codegen.md) — V10 JSON shape, schema model, resolution rules,
  what to emit for each kind of thing, naming, `--skip`, formatter stability.
- [testing.md](testing.md) — hermetic seams, goldens, roundtrip properties,
  the live harness (port program, stdin teardown, TCP proxy for cuts), check
  ordering.
