# parrot.knowledge.wiki.ledger.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/store.py)

LedgerStore — SQLiteWikiStore specialization for the SDD work ledger.

Implements the ledger_state table and composable write transactions per
spec §3 Module 5. Delegates all actual transaction/begin/commit/rollback
and busy-timeout handling to FEAT-557's SQLiteWikiStore._write().

## Class `LedgerCursorInvalid`

Persisted cursor fields are incomplete or invalid.

## Class `LedgerStore`

SQLiteWikiStore specialisation for ledger.db: ledger_state table + composable write transactions.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `db_path` | `str` |  | Path to the ledger database file. |
| `wiki_name` | `str` | `''` | Optional wiki name. |
| `read_only` | `bool` | `False` | Whether to open in read-only mode. |
| `sqlite_policy` | `Optional[SQLitePragmaPolicy]` | `None` | SQLite connection policy from FEAT-557. |
| `persistent_writer` | `bool` | `False` | Whether to maintain a persistent writer connection. |

### Method `LedgerStore.ledger_transaction`

Yield a connection inside FEAT-557's `_write(operation)`; creates `ledger_state` on first use.

Propagates WikiStoreBusy unchanged.

`ledger_transaction(operation: str) -> AsyncIterator[aiosqlite.Connection]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | `str` |  | Logical name of the write operation. |

Returns: `AsyncIterator[aiosqlite.Connection]`

### Method `LedgerStore.read_cursor`

Return one coherent cursor; propagate real database and I/O failures.

`read_cursor() -> tuple[int, str | None]`

Returns: `tuple[int, str | None]` — Tuple of (byte_offset, last_event_id) where byte_offset is the cursor position and last_event_id is the ID of the last processed event, or None if no state exists.

### Method `LedgerStore.read_cursor_in`

Read the supplied transaction without owning its lifecycle.

`read_cursor_in(conn: aiosqlite.Connection) -> tuple[int, str | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `aiosqlite.Connection` |  | An open SQLite connection, optionally inside a write transaction. |

Returns: `tuple[int, str | None]` — The persisted byte offset and last event identifier, or the empty cursor.

Raises:

- `LedgerCursorInvalid` — The persisted cursor is partial or has invalid values.
- `sqlite3.Error` — The schema or storage could not be read.

### Method `LedgerStore.upsert_pages_in`

Delegate to _upsert_pages_conn on the caller's transaction.

`upsert_pages_in(conn: aiosqlite.Connection, pages: list[WikiPageRecord]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `aiosqlite.Connection` |  | Active connection within a transaction. |
| `pages` | `list[WikiPageRecord]` |  | Pages to upsert. |

### Method `LedgerStore.add_edges_in`

Delegate to _insert_edges_conn on the caller's transaction.

`add_edges_in(conn: aiosqlite.Connection, edges: list[tuple]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `aiosqlite.Connection` |  | Active connection within a transaction. |
| `edges` | `list[tuple]` |  | Edges to insert. |

## Alias `SQLitePragmaPolicy`

Re-exported from [`parrot.knowledge.wiki.store.SQLitePragmaPolicy`](API-Reference-parrot.knowledge.wiki.store).

## Alias `SQLiteWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.SQLiteWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `logger`
