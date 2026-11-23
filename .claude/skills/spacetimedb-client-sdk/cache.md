# The client cache: a local replica of the subscribed rows

The official SDKs (TypeScript, Rust, C#) all keep a **client cache**: one
in-memory table per server table, holding every row that any live
subscription currently matches. The cache is what turns a stream of
insert/delete batches into the API users expect: `conn.db.user.iter()`,
`conn.db.user.id.find(42)`, and per-table `onInsert` / `onDelete` /
`onUpdate(old, new)` callbacks.

This page is distilled from the upstream source, not from the Gleam
reference (which has no cache). File pointers are in "Sources" at the end.

## What the cache is for

Without a cache, a client can only hand users the raw batches. With one, it
can offer:

- **Synchronous reads.** `count`, `iter`, `find` by a unique column,
  `filter` by an indexed column. No round-trip to the server, no
  callbacks.
- **Updates as updates.** On the wire, changing a row is a delete of the old
  row plus an insert of the new one, in the same message. The cache pairs
  them up by primary key and reports `Update(old, new)`.
- **Overlapping subscriptions, deduplicated.** Two query sets that both
  match a row each deliver it. The cache counts deliveries, so the user sees
  one `Insert`, and a `Delete` only when the *last* subscription holding the
  row lets go of it.
- **Reconnect without flicker.** After an outage, the cache can be
  reconciled against fresh snapshots so that users only see the rows that
  actually changed (see "Reconnect reconciliation").

## Where it lives

The cache must **outlive the socket**. Reconciliation after a reconnect
needs the old rows, so the cache sits on the connection owner, next to the
token and the subscription list (see [client.md](client.md)), and not on
the per-connection socket.

The cache also changes the routing. A cache-less client routes rows **per
subscription**: a typed dispatcher per `subscribe_query`. A caching client
routes rows **per table**: every row for `user`, whichever query set it came
from, goes into the `user` table cache. So the decoder, the primary-key
projection and the indexes belong to the *table*, and are registered once
at build time from generated code (the Rust SDK's codegen emits a
`register_tables`; the TS SDK builds its tables from the generated
`remoteModule.tables`). A subscription becomes nothing more than a set of
SQL strings with an id and lifecycle callbacks.

## Data model

```
ClientCache = Map<TableName, TableCache>

TableCache  = {
  rows:    Map<RowKey, (row: Row, count: u32)>
  indexes: unique and btree indexes over `rows` (derived)
  is_event: bool
}

RowKey      = the primary-key value       if the table has a primary key
            | the row's raw BSATN bytes   otherwise
```

**`count`** is the number of times this row is currently being delivered,
which is how many query sets (and overlapping queries) hold it. Rust calls
it `ref_count`, C# calls it multiplicity. Its whole job is to make
overlapping subscriptions behave.

**Choosing `RowKey`:**

- TS and C# key by the **primary key** when there is one, and by the whole
  row otherwise (TS uses the row's BSATN bytes as base64, C# uses the
  decoded row with structural equality).
- Rust always keys by **BSATN bytes**, then pairs deletes with inserts by
  primary key as a separate step after applying.
- Either works. Keying by primary key makes update detection a lookup.
  Keying by bytes gives you hashing and equality for free on row types that
  don't have them (floats, nested sums), and you already have per-row byte
  strings from the protocol layer's row splitting (see
  [protocol.md](protocol.md)). **Recommendation:** primary key when the
  schema has one, raw bytes otherwise. If your language's maps need
  primitive keys, convert the primary key to a comparable primitive, as TS
  does with `AlgebraicType.intoMapKey`.

The primary key comes from the V10 schema's `Tables[*].primary_key` (a list
of column indices; see [codegen.md](codegen.md)). Views can be cached too:
Rust codegen pairs a view's updates by the primary key of its return
columns, if it declares one.

## The invariant you can lean on

The server sends one delete for every insert it sent, per query set. If a
row is in three query sets' results and a transaction deletes it, the
`TransactionUpdate` carries three deletes for it, one in each set's
`QuerySetUpdate`. So:

> Count **every** occurrence of a row in a message, across all query sets
> and all `TableUpdate`s for the table (there can be several per table, as
> [protocol.md](protocol.md) notes), and the counts will balance.

A delete for a key that isn't in the cache, or one that would take a count
below zero, means the client has desynchronised. The SDKs disagree on how
loudly to say so: Rust panics (`unreachable!`), C# throws (`PseudoThrow`),
and TS logs and carries on. Surface it as an internal error. Reconnecting
is a reasonable recovery, because reconciliation rebuilds the cache from
fresh snapshots.

## Applying one message

This works the same way whether the rows came from a `SubscribeApplied`, a
`TransactionUpdate`, a `ReducerResult`, an `UnsubscribeApplied` or a replay
batch. Write it as one pure function:

```
apply(cache, table_ops, mode) -> (cache', [RowEvent])
RowEvent = Insert(table, row) | Delete(table, row) | Update(table, old, new)
```

1. **Decode the whole message first.** Flatten every query set's tables
   into per-table lists of `(op, key, row)`, merging across query sets.
   Don't touch the cache until everything decodes. A message that fails
   halfway would otherwise leave the cache half-applied. This is the
   cache-wide version of client.md's "decode both halves of a `Changed`
   before emitting either".
2. **Aggregate per key**: `ins` = number of inserts, `del` = number of
   deletes, plus the inserted row value (every insert of a key in one
   message is the same row, because all query sets are evaluated against
   the same database state).
3. **Classify each key by its count before and after**, where
   `before = count or 0` and `after = before + ins - del`:

   | before | after | Event | Cache |
   | --- | --- | --- | --- |
   | 0 | > 0 | `Insert(new)` | add `(new, after)` |
   | > 0 | 0 | `Delete(old)` | remove |
   | > 0 | > 0, primary-key table, `new` differs | `Update(old, new)` | `(new, after)` |
   | > 0 | > 0, otherwise | none | adjust count |
   | 0 | 0 | none | none |
   | any | < 0 | **desync error** | — |

   Notes on the rows:
   - In a **primary-key table**, a key with both inserts and deletes is an
     update. `ins - del` is usually 0, but can be anything when the update
     also moves the row into or out of some query sets' results. TS does
     exactly this (`refCountDelta = refCount - deleteCount`).
   - In a **table without a primary key**, the same key on both sides means
     byte-identical rows, so nothing happened. This is real, not
     theoretical. The Rust source gives the case: subscriptions to
     `r JOIN s` and `r JOIN t`, and a transaction that deletes a `t` row
     and inserts an `s` row, deliver `[delete r0, insert r0]` together.
   - Rust achieves the same result by applying all inserts before all
     deletes. If you process ops one by one, keep that order, or you'll
     delete a row that the same message re-inserts.
4. **Maintain the indexes.** Remove the deleted rows and the old side of
   each update first, then add the inserted rows and the new side. The
   other order trips unique-index collisions whenever an update keeps its
   unique value (Rust and C# both call this out).
5. **Fire the row callbacks only after every table in the message has been
   applied** (step 6 below). A callback that reads another table must see
   the state after the transaction, not halfway through it. All three SDKs
   do this: Rust applies everything under the cache lock and releases it
   before invoking; TS collects closures and runs them at the end; C# runs
   `PreApply` → `Apply` → `PostApply` across all tables.
6. Within a message, callback order between tables and kinds is not part of
   any contract, and upstream varies (Rust per table: inserts, deletes,
   updates; C#: inserts, updates, deletes). Pick one and document it.

C# adds an **`OnBeforeDelete`** phase (`PreApply`), which fires for every
row about to be removed while the cache still holds it. It's optional, and
cheap to add if your apply step already computes the deletes up front.

## Which messages touch the cache

| Message | Cache effect | Callback order |
| --- | --- | --- |
| `SubscribeApplied` | rows → inserts | apply → subscription `on_applied` → row callbacks |
| `TransactionUpdate` | apply | row callbacks |
| `ReducerResult` `Ok` | apply its `transaction_update` | row callbacks → the call's `on_result` |
| `ReducerResult` other | none | `on_result` |
| `UnsubscribeApplied` | `rows` (if present) → deletes | apply → subscription `on_end` → row callbacks |
| `SubscriptionError` | see below | `on_error` |
| `SubscribeBatchApplied` | reconciliation (below) | apply → `on_applied` / `on_error` per set → row callbacks |
| `OneOffQueryResult` | **never**: nobody subscribed to these rows | `on_result` |
| `ProcedureResult` | none: procedures carry no rows | `on_result` |

TS and Rust both run `on_applied` *before* the snapshot's `onInsert`
callbacks, but *after* the cache is populated. So an `on_applied` handler
can already read the rows. Match that for parity.

**Event tables** (`is_event`, delivered as `TableUpdateRows::EventTable`)
are never stored. Each event row fires an `Insert` callback and nothing
else: no count, no index, no delete later. All three SDKs do this.

## Unsubscribe needs `SendDroppedRows`

With a cache, **always unsubscribe with `UnsubscribeFlags::SendDroppedRows`
(1)**. Rust, TS and C# all do. The server then returns, in
`UnsubscribeApplied.rows`, exactly the rows that this query set held, and
you apply them as deletes. The counts take care of rows that other
subscriptions still hold.

With `Default` flags, `rows` is `None`, and the cache has no way to work
out which rows belonged to the dropped set. They stay in the cache, and
reads return them indefinitely. Keep applying `TransactionUpdate`s for the
set until `UnsubscribeApplied` arrives: the dropped-rows list is computed
against the state at that point.

## `SubscriptionError` after a set was applied

`SubscriptionError` with `request_id: Some(_)` means the set never applied,
so there is nothing to remove. With `request_id: None`, a set that *was*
applied has failed later, and its rows are in the cache. Unlike
`UnsubscribeApplied`, no list of rows to drop comes with the error.

- **TS disconnects** ("Since we don't know how to remove the relevant rows
  from our table cache, we need to kill the connection"). With automatic
  reconnect, reconciliation then rebuilds the cache.
- **Rust drops the handle and leaves the rows**, so the cache goes stale.
  Don't copy this.
- **Better, if you can afford the memory:** per-query-set membership. For
  each query set, keep a multiset of the `(table, RowKey)` pairs it
  currently holds, updated alongside the counts. A late error, or a set
  dropped locally, can then be applied as synthetic deletes. TS has a
  `TODO: When we have per-query storage` for exactly this. It costs one key
  per row per set, which is often acceptable.

## Reconnect reconciliation

After a reconnect, the cache still holds the old connection's rows, and the
fresh snapshots may differ from them: rows changed, vanished or appeared
during the outage. Neither naive fix works:

- **Clear and reload.** Every row fires `Delete`, then fires `Insert`
  again. UIs flicker, and users act on deletes that never happened.
- **Keep the cache and apply the snapshots as inserts.** Every count
  doubles, so rows can never be deleted again.

TS and C# (on master as of 03/11/2026) both reconcile, in the same way:

1. **Check the identity.** On the reconnect's `InitialConnection`, compare
   the identity with the previous connection's. If it differs, stop
   (`IdentityChangedError` in TS): the cache holds another identity's
   data, and retrying cannot fix that.
2. **Resubscribe everything in one `SubscribeBatch`** (client tag 5; see
   [protocol.md](protocol.md)), including any subscriptions added while
   disconnected. The server evaluates every set at **one transaction
   offset** and sends **no `TransactionUpdate` until the reply**, so the
   snapshots are mutually consistent and nothing interleaves with them.
   Individual `Subscribe` frames give neither guarantee.
3. **On `SubscribeBatchApplied`** (server tag 8), check that `request_id`
   matches and that the result ids are exactly the ids you sent. Anything
   else is a protocol error. Then build **one combined update**:
   - **snapshot deletes**: for every cached row, `count` deletes (TS
     `snapshotDeleteOperations`, C# `AddSnapshotDeletes`), plus
   - **inserts** from every `Applied(rows)` outcome,

   and run it through `apply` in **reconcile mode**: a key on both sides
   whose new row *equals* the old one adjusts its count and fires
   **nothing** (TS `skipIdenticalUpdates`). In reconcile mode TS uses the
   per-key aggregation even for tables without a primary key, so identical
   byte-keyed rows cancel out.
4. A set whose outcome is `Error(msg)` is dropped and gets `on_error`.
   The others get `on_applied`. Then the row callbacks fire.

The user sees exactly the difference between before and after the outage:
`Insert` for new rows, `Delete` for vanished ones, `Update` for changed
ones, and nothing for the rest. Counts come out right, including for
overlapping subscriptions; TS pins this in
`tests/table_cache_reconnect.test.ts`.

**Query-set ids on replay.** TS and C# allocate **fresh** ids for the
replay batch and rebind each handle (`rebindQuerySetId`). This skill's
client design replays under the **same** ids instead (see
[client.md](client.md)). `v2.rs` scopes ids to one connection, so both are
legal. Whichever you choose, `subscription_id(handle)` must return the
current id.

**Servers without `SubscribeBatch`.** It was added to v2 relatively
recently, so check that your target server has it. Against an older
server, there is no consistent way to reconcile separate `Subscribe`
replies. The safe fallback is clear-and-reload: apply snapshot deletes
(firing `Delete`s), then subscribe as normal. Document the flicker. (This
fallback is my own suggestion; upstream has no fallback path.)

## The read API

Generated per table, from the schema's indexes and constraints:

```
db.<table>.count() -> u64
db.<table>.iter()  -> rows
db.<table>.<unique_col>.find(value) -> Option<Row>        // primary key and unique constraints
db.<table>.<btree_idx>.filter(prefix..., last | Range) -> rows
db.<table>.on_insert(cb) / on_delete(cb) / remove_on_*(id)
db.<table>.on_update(cb)                                    // primary-key tables only
```

- **Unique `find`**: Rust and C# keep a real `Map<Col, Row>` per unique
  index. TS scans the whole table (a `TODO` in the source). Build the map:
  `find` by primary key is the commonest read there is.
- **BTree `filter`**: TS mirrors the server's semantics. Every column but
  the last supplied one is matched for equality, the last can be a
  `Range { from, to }` with `included | excluded | unbounded` bounds, and
  any unsupplied trailing columns are unconstrained. A scan is an
  acceptable first version.
- A table index is unique when a `unique` constraint covers exactly the
  same columns (that is how TS decides).
- **`on_update` exists only for primary-key tables** (Rust:
  `TableWithPrimaryKey`). Without a key there is no way to say which
  delete pairs with which insert.

## Reads from inside callbacks: the threading contract, revisited

client.md says that no blocking API may be called from inside a callback,
because callbacks run on the owner. Users will want to read the cache from
inside `on_insert`, and making reads blocking round-trips to the owner
would deadlock there. Options:

- **Pass the cache in the callback context.** `ctx.db` is the cache
  *after* the message was applied. In a language with persistent
  (immutable) maps this is just a value, and it is cheap to share. This
  fits Gleam, Elixir, OCaml and Haskell, and it is the recommendation.
- **Shared concurrent storage**, e.g. an ETS table on the BEAM, written by
  the owner and readable from anywhere. Then reads never block, but a
  reader on another process can see the cache halfway through a message,
  unless you swap in whole tables.
- **A lock released before callbacks run**, as in Rust:
  `apply_to_client_cache` runs inside a short lock scope, and the callbacks
  run after it is dropped. Any callback that *mutates*
  (subscribe, register a callback, call a reducer) is queued as a
  `PendingMutation` and processed after the current message, so nothing
  re-enters.

Whichever you pick: **a callback registered or removed during dispatch
takes effect from the next message.** Take a snapshot of the callback list
when dispatch starts.

## What codegen must emit for the cache

Add a **table registry** to the generated bindings (see
[codegen.md](codegen.md)): one entry per table or view, keyed by **wire
name** (from `ExplicitNames`):

```
TableDef = { wire_name, decode_row, primary_key: Option<Row -> Key>,
             unique_indexes: [(accessor, Row -> Key)],
             btree_indexes:  [(accessor, [column projections])],
             is_event }
```

Register them with the cache at `build()`, before any subscription can
deliver rows (Rust asserts this: "Cannot add a unique constraint to a
populated table"). Then generate the typed `db.<table>` handles over it. A
row for a table that isn't in the registry is a codegen/schema mismatch:
report it, and don't invent an untyped table.

## Testing the cache

Everything above is a pure function of `(cache, ops, mode)`, so it can be
tested exhaustively without a server. At minimum, cover:

- **Overlap:** two sets insert the same row → one `Insert`, count 2.
  Unsubscribe one (dropped rows contain it) → no event. Unsubscribe the
  other → `Delete`.
- **Primary-key update:** delete-old plus insert-new → `Update(old, new)`,
  never `Delete` + `Insert`. The unique index then finds the new row only.
- **An update that moves between sets:** one insert, two deletes on a
  count-2 row → `Update`, count 1.
- **No primary key, identical delete and insert in one message** (the join
  case) → no events, count unchanged.
- **Event table:** `Insert` callback fires, `count()` stays 0.
- **Consistency across tables:** a callback for table A that reads table B
  sees B's post-message state.
- **Reducer ordering:** row callbacks run before the reducer's `on_result`.
- **Reconciliation:** unchanged → nothing; changed → `Update`; vanished →
  `Delete`; new → `Insert`; overlapping counts preserved. Also: a mismatched
  `SubscribeBatchApplied` is a protocol error, and a failed set gets
  `on_error` and loses its rows.
- **Desync:** a delete of an absent key is reported, not swallowed.

Upstream's `crates/bindings-typescript/tests/table_cache.test.ts` (~760
lines) is a good source of further cases to port.

## Sources

Checkout: `~/Work/Clients/SpacetimeDB/SpacetimeDB` (paths are relative to
it).

| What | Where |
| --- | --- |
| Rust cache: byte-keyed rows, `ref_count`, inserts-before-deletes, the join example, update pairing by primary key, unique indexes | `sdks/rust/src/client_cache.rs` |
| Rust: apply under lock, then callbacks; deferred `PendingMutation`s; `on_applied` before row callbacks | `sdks/rust/src/db_connection.rs` (`process_message`, `apply_update`) |
| Rust codegen: `apply_diff_to_table(...).with_updates_by_pk(...)`, event tables, views | `crates/codegen/src/rust.rs` (`apply_to_client_cache`) |
| TS cache: primary-key-or-bytes `rowId`, per-key counts, `snapshotDeleteOperations`, `skipIdenticalUpdates`, index views | `crates/bindings-typescript/src/sdk/table_cache.ts` |
| TS: `rowId` derivation, `SendDroppedRows`, replay batch, late `SubscriptionError` → disconnect, identity check | `crates/bindings-typescript/src/sdk/db_connection_impl.ts` |
| C# cache: `MultiDictionary` multiplicities, value-change detection, `PreApply`/`Apply`/`PostApply`, `OnBeforeDelete`, `AddSnapshotDeletes` | `sdks/csharp/src/MultiDictionary.cs`, `sdks/csharp/src/Table.cs`, `sdks/csharp/src/SpacetimeDBClient.cs` (`ApplyReplayBatch`) |
| `SubscribeBatch` / `SubscribeBatchApplied` semantics, `SendDroppedRows` | `crates/client-api-messages/src/websocket/v2.rs` |
| Cache test cases | `crates/bindings-typescript/tests/table_cache*.test.ts` |
