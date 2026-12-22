# parrot.bots.flows.core.storage.backends.postgres

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/flows/core/storage/backends/postgres.py)

PostgresResultStorage — Postgres backend for crew/flow execution results (FEAT-147).

One row per execution in a ``jsonb``-payload table; idempotent DDL on first write.

## Alias `CREW_RESULT_STORAGE_PG_DSN`

Re-exported from [`parrot.conf.CREW_RESULT_STORAGE_PG_DSN`](API-Reference-parrot.conf).

## Class `PostgresResultStorage`

Persist crew/flow execution results to Postgres (one row per execution).

On first ``save()`` per table the backend issues idempotent DDL
(``CREATE TABLE IF NOT EXISTS`` + two indexes). Subsequent saves for the
same table skip the DDL (in-process cache on ``self._initialised``).

The ``collection`` argument selects the table name and is validated
against ``^[a-z_][a-z0-9_]*$`` before any SQL is issued to prevent
injection.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `Optional[str]` | `None` | PostgreSQL DSN; defaults to ``CREW_RESULT_STORAGE_PG_DSN``. |

### Method `PostgresResultStorage.save`

Insert one execution record into the target table.

`save(collection: str, document: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Table name (validated against safe-name regex). |
| `document` | `dict[str, Any]` |  | Execution result document. |

### Method `PostgresResultStorage.fetch`

Return all rows in *collection* whose ``execution_id`` matches.

Named columns are merged with the ``payload`` jsonb blob to
reconstruct the original document shape.

`fetch(collection: str, execution_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Table name (validated against safe-name regex). |
| `execution_id` | `str` |  | Crew-level execution id to filter by. |

Returns: `list[dict[str, Any]]` — List of reconstructed documents; empty list when nothing matches.

Raises:

- `Exception` — Connection/query errors are logged then re-raised —
unlike ``save()``, read failures must not be silently
swallowed into an empty result.

### Method `PostgresResultStorage.close`

Release the Postgres connection. Safe to call multiple times.

`close() -> None`

### Method `PostgresResultStorage.list`

List execution documents ordered by ``timestamp DESC``.

`list(collection: str, filters: Optional[dict[str, Any]] = None, limit: int = 20, offset: int = 0) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Table name (validated against safe-name regex). |
| `filters` | `Optional[dict[str, Any]]` | `None` | Optional filters — see :meth:`_build_where`. |
| `limit` | `int` | `20` | Maximum number of rows to return. |
| `offset` | `int` | `0` | Number of rows to skip (pagination). |

Returns: `list[dict[str, Any]]` — A list of execution documents, newest first. Empty list on error or when no rows match.

### Method `PostgresResultStorage.get`

Retrieve a single execution document by its record id.

`get(collection: str, record_id: str) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Table name (validated against safe-name regex). |
| `record_id` | `str` |  | UUID of the record, as a string. |

Returns: `Optional[dict[str, Any]]` — The execution document, or ``None`` if not found or on error.

### Method `PostgresResultStorage.delete`

Delete a single execution document by its record id.

`delete(collection: str, record_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Table name (validated against safe-name regex). |
| `record_id` | `str` |  | UUID of the record, as a string. |

Returns: `bool` — ``True`` if a row was deleted, ``False`` otherwise (including on error, so callers see a uniform "nothing happened" signal).

### Method `PostgresResultStorage.count`

Count execution documents matching the given filters.

`count(collection: str, filters: Optional[dict[str, Any]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Table name (validated against safe-name regex). |
| `filters` | `Optional[dict[str, Any]]` | `None` | Optional filters — see :meth:`_build_where`. |

Returns: `int` — The number of matching rows, or ``0`` on error.

## Alias `ResultStorage`

Re-exported from [`parrot.bots.flows.core.storage.backends.base.ResultStorage`](API-Reference-parrot.bots.flows.core.storage.backends.base).
