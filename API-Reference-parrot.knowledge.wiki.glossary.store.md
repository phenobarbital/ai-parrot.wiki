# parrot.knowledge.wiki.glossary.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/store.py)

SQLite store for one glossary plane (FEAT-917).

## Class `GlossaryStore`

SQLiteWikiStore specialisation for glossary.db: adds the glossary_gaps table.

### Method `GlossaryStore.unbuilt`

Return a read-only handle for a plane that does not exist yet, creating nothing.

The base constructor refuses a missing read-only database, so it runs against an existing
file (no side effects in read-only mode) and the path is repointed afterwards.

`unbuilt(db_path: Path) -> 'GlossaryStore'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `db_path` | `Path` |  |  |

Returns: `'GlossaryStore'`

### Method `GlossaryStore.glossary_transaction`

Yield a connection inside ``_write(operation)`` and create glossary_gaps.

`glossary_transaction(operation: str) -> AsyncIterator[aiosqlite.Connection]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | `str` |  |  |

Returns: `AsyncIterator[aiosqlite.Connection]`

### Method `GlossaryStore.write_term`

Upsert a page and replace its outgoing glossary edges atomically.

`write_term(page: WikiPageRecord, edges: list[tuple]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `WikiPageRecord` |  |  |
| `edges` | `list[tuple]` |  |  |

### Method `GlossaryStore.write_term_conn`

Upsert a page and replace its outgoing glossary edges on an open write transaction.

`write_term_conn(conn: aiosqlite.Connection, page: WikiPageRecord, edges: list[tuple]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `aiosqlite.Connection` |  |  |
| `page` | `WikiPageRecord` |  |  |
| `edges` | `list[tuple]` |  |  |

### Method `GlossaryStore.read_terms`

Read term pages and their attributes over a single connection.

`read_terms(concept_ids: Sequence[str] | None = None) -> list[TermRow]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_ids` | `Sequence[str] \| None` | `None` | Only these ids, or every term when ``None``. |

Returns: `list[TermRow]` — ``(page, attrs)`` pairs, most recently updated first.

### Method `GlossaryStore.read_terms_conn`

Read term pages and their attributes on an open connection (read or write).

`read_terms_conn(conn: aiosqlite.Connection, concept_ids: Sequence[str] | None = None) -> list[TermRow]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `aiosqlite.Connection` |  | Connection from ``_read()`` or ``glossary_transaction()``. |
| `concept_ids` | `Sequence[str] \| None` | `None` | Only these ids, or every term when ``None``. |

Returns: `list[TermRow]` — ``(page, attrs)`` pairs, most recently updated first.

## Alias `REL_DEFINES`

Re-exported from [`parrot.knowledge.wiki.glossary.models.REL_DEFINES`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `REL_RELATED`

Re-exported from [`parrot.knowledge.wiki.glossary.models.REL_RELATED`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `SQLiteWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.SQLiteWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `TERM_CATEGORY`

Re-exported from [`parrot.knowledge.wiki.glossary.models.TERM_CATEGORY`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Attribute `TermRow`

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).
