# parrot.bots.flows.core.storage.backends.documentdb

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/flows/core/storage/backends/documentdb.py)

DocumentDbResultStorage — default backend wrapping DocumentDb (FEAT-147).

Preserves today's behaviour exactly: each ``save()`` opens a fresh
``async with DocumentDb()`` context and calls ``db.write()``.

## Alias `DocumentDb`

Re-exported from [`parrot.interfaces.documentdb.DocumentDb`](API-Reference-parrot.interfaces.documentdb).

## Class `DocumentDbResultStorage`

Default backend — preserves the legacy DocumentDB write path.

Each ``save()`` call opens a fresh ``async with DocumentDb()`` context,
matching the existing fire-and-forget semantics. ``close()`` is a no-op
because the connection lifecycle is owned per-write.

### Method `DocumentDbResultStorage.save`

Persist a document to DocumentDB.

A ``record_id`` (UUID string) is generated when the document doesn't
already carry one, so ``get()``/``delete()`` have a stable identifier
to query on (MongoDB's auto-generated ``_id`` is stripped by
``find_documents()`` and never exposed to callers — see FEAT-307).

`save(collection: str, document: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Target MongoDB collection name. |
| `document` | `dict[str, Any]` |  | Execution result document. |

### Method `DocumentDbResultStorage.fetch`

Return all documents in *collection* whose ``execution_id`` matches.

`fetch(collection: str, execution_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Target MongoDB collection name. |
| `execution_id` | `str` |  | Crew-level execution id to filter by. |

Returns: `list[dict[str, Any]]` — List of matching documents; empty list when nothing matches.

Raises:

- `Exception` — Connection/query errors are logged then re-raised —
unlike ``save()``, read failures must not be silently
swallowed into an empty result.

### Method `DocumentDbResultStorage.close`

No-op — connection lifecycle is per-write in this backend.

`close() -> None`

### Method `DocumentDbResultStorage.list`

List execution documents ordered by ``timestamp DESC``.

Motor's cursor (via ``find_documents()``) doesn't support ``skip`` in
this wrapper, so pagination is done by over-fetching ``limit + offset``
rows and slicing in-memory.

`list(collection: str, filters: Optional[dict[str, Any]] = None, limit: int = 20, offset: int = 0) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Target MongoDB collection name. |
| `filters` | `Optional[dict[str, Any]]` | `None` | Optional filters — see :meth:`_build_query`. |
| `limit` | `int` | `20` | Maximum number of documents to return. |
| `offset` | `int` | `0` | Number of documents to skip (pagination). |

Returns: `list[dict[str, Any]]` — A list of execution documents, newest first. Empty list on error or when no documents match.

### Method `DocumentDbResultStorage.get`

Retrieve a single execution document by its ``record_id``.

`get(collection: str, record_id: str) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Target MongoDB collection name. |
| `record_id` | `str` |  | UUID string assigned to the document during ``save()``. |

Returns: `Optional[dict[str, Any]]` — The execution document, or ``None`` if not found or on error.

### Method `DocumentDbResultStorage.delete`

Delete a single execution document by its ``record_id``.

`delete(collection: str, record_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Target MongoDB collection name. |
| `record_id` | `str` |  | UUID string assigned to the document during ``save()``. |

Returns: `bool` — ``True`` if a document was deleted, ``False`` otherwise (including on error).

### Method `DocumentDbResultStorage.count`

Count execution documents matching the given filters.

No native count method exists on the ``DocumentDb`` wrapper, so this
fetches matching documents via ``find_documents()`` (unbounded) and
counts the result list.

`count(collection: str, filters: Optional[dict[str, Any]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Target MongoDB collection name. |
| `filters` | `Optional[dict[str, Any]]` | `None` | Optional filters — see :meth:`_build_query`. |

Returns: `int` — The number of matching documents, or ``0`` on error.

## Alias `ResultStorage`

Re-exported from [`parrot.bots.flows.core.storage.backends.base.ResultStorage`](API-Reference-parrot.bots.flows.core.storage.backends.base).
