# parrot.knowledge.graphindex.persist_sqlite

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/graphindex/persist_sqlite.py)

SQLite persistence backend for GraphIndex (FEAT-240).

Provides a per-tenant SQLite artefact as an alternative to ArangoDB.
Features WAL journal mode, a ``files`` table for incremental staleness
tracking, ``nodes``/``edges`` tables, and a ``nodes_fts`` FTS5/BM25
virtual table for lexical search.

Public API mirrors ``ArangoPersistence``:
- ``persist_graph(ctx, nodes, edges)`` — full persist with schema creation
- ``replace_document_slice(ctx, document_uri, nodes, edges)`` — atomic DELETE+INSERT
- ``is_stale(ctx, source_uri, mtime, sha1)`` — incremental staleness check

## Alias `AssertionMeta`

Re-exported from [`parrot.knowledge.graphindex.schema.AssertionMeta`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `AttributeValue`

Re-exported from [`parrot.knowledge.graphindex.crossing.AttributeValue`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `CommitReceipt`

Re-exported from [`parrot.knowledge.graphindex.schema.CommitReceipt`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `EntityHit`

Re-exported from [`parrot.knowledge.graphindex.crossing.EntityHit`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `EntityPage`

Re-exported from [`parrot.knowledge.graphindex.crossing.EntityPage`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `EntityQuery`

Re-exported from [`parrot.knowledge.graphindex.crossing.EntityQuery`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `GraphUpdate`

Re-exported from [`parrot.knowledge.graphindex.schema.GraphUpdate`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `SQLitePersistence`

Per-tenant SQLite persistence backend for GraphIndex.

Creates one ``<tenant_id>.db`` file per tenant inside ``db_dir``.
The schema is initialised automatically on first access.

The public API matches ``ArangoPersistence`` so the builder can
use either backend via dependency injection.  Additionally exposes
``is_stale()`` for incremental build support.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `db_dir` | `Path` |  | Directory where tenant ``.db`` files are stored.  Will be created if it does not exist. |

### Method `SQLitePersistence.persist_graph`

Persist all nodes and edges for a tenant graph.

Applies dated upserts so an older source cannot replace a newer row.
The FTS5 index and ``files`` table are also updated.

`persist_graph(ctx: TenantContext, nodes: list[UniversalNode], edges: list[UniversalEdge]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `nodes` | `list[UniversalNode]` |  | All graph nodes to persist. |
| `edges` | `list[UniversalEdge]` |  | All graph edges to persist. |

Returns: `dict[str, Any]` — ``{"nodes_persisted": N, "edges_persisted": M}``

### Method `SQLitePersistence.replace_document_slice`

Atomically replace all nodes/edges for a single document.

Deletes nodes and owned edges absent from the replacement slice, then
dated-upserts the supplied items. Canonical nodes
(``source_uri`` starting with ``odoo-model://``) are NEVER deleted
even if their ``source_uri`` is passed as ``document_uri``.

The entire operation is wrapped in a single transaction for
atomicity.

`replace_document_slice(ctx: TenantContext, document_uri: str, nodes: list[UniversalNode], edges: list[UniversalEdge]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `document_uri` | `str` |  | URI of the document to replace. |
| `nodes` | `list[UniversalNode]` |  | Replacement nodes (may include canonical nodes). |
| `edges` | `list[UniversalEdge]` |  | Replacement edges. |

Returns: `dict[str, Any]` — ``{"nodes_replaced": N, "edges_replaced": M}``

### Method `SQLitePersistence.close`

No-op: connections are opened per call.

`close() -> None`

### Method `SQLitePersistence.file_hashes`

Return every ``(source_uri, sha1)`` from the ``files`` table, sorted by ``source_uri``.

`file_hashes(ctx: TenantContext) -> list[tuple[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |

Returns: `list[tuple[str, str]]` — The sorted pairs; empty when the tenant database does not exist yet.

### Method `SQLitePersistence.is_stale`

Check whether a source file needs re-extraction.

Returns ``False`` (not stale) when the stored ``mtime`` matches
and the stored ``sha1`` matches the supplied values.  Returns
``True`` (stale) when the file has not been indexed before, the
``mtime`` has changed, or the ``sha1`` differs.

`is_stale(ctx: TenantContext, source_uri: str, mtime: float, sha1: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `source_uri` | `str` |  | The file's source URI as stored in the ``files`` table. |
| `mtime` | `float` |  | Current filesystem modification time. |
| `sha1` | `str` |  | SHA-1 hex digest of the current file content. |

Returns: `bool` — ``True`` if the file should be re-extracted; ``False`` if the stored snapshot is still valid.

### Method `SQLitePersistence.find_by_entities`

Return the nodes that satisfy every part of ``query``, newest first, with the exact total.

`find_by_entities(ctx: TenantContext, query: EntityQuery) -> EntityPage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. An unknown tenant reads as an empty page. |
| `query` | `EntityQuery` |  | The validated request. Every value travels as a parameter, attribute names included. |

Returns: `EntityPage`

Raises:

- `ValueError` — When ``query.cursor`` is not valid.

### Method `SQLitePersistence.load_graph`

Load and rehydrate the full tenant graph as schema models.

Rows with enum values unknown to this code version are skipped
with a warning instead of raising, so an older library can still
open a database written by a newer one.

`load_graph(ctx: TenantContext) -> tuple[list[UniversalNode], list[UniversalEdge]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |

Returns: `tuple[list[UniversalNode], list[UniversalEdge]]` — ``(nodes, edges)`` lists of validated models. Empty lists when the database does not exist yet.

### Method `SQLitePersistence.apply_update`

Apply a :class:`GraphUpdate` in one audited transaction.

Captures the pre-image of every touched row into
``graph_commit_items`` (enabling :meth:`revert_commit`), upserts
nodes and edges, deletes ``removed_edges``, refreshes the FTS
rows for exactly the written nodes (never the whole index), and
records the commit with its full payload snapshot.

`apply_update(ctx: TenantContext, update: GraphUpdate) -> CommitReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `update` | `GraphUpdate` |  | The validated update batch to apply. |

Returns: `CommitReceipt` — class:`CommitReceipt` describing the recorded commit.

### Method `SQLitePersistence.get_commit`

Return a recorded commit with its payload and items.

`get_commit(ctx: TenantContext, commit_id: str) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `commit_id` | `str` |  | The commit to fetch. |

Returns: `Optional[dict[str, Any]]` — A dict with the commit row, decoded ``payload`` and its ``items``, or ``None`` when unknown.

### Method `SQLitePersistence.list_commits`

List recorded commits, newest first.

`list_commits(ctx: TenantContext, run_id: Optional[str] = None, agent_id: Optional[str] = None, limit: int = 50) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `run_id` | `Optional[str]` | `None` | Optional filter on the producing run. |
| `agent_id` | `Optional[str]` | `None` | Optional filter on the producing agent. |
| `limit` | `int` | `50` | Maximum rows returned. |

Returns: `list[dict[str, Any]]` — Commit rows (payload omitted for brevity) as dicts.

### Method `SQLitePersistence.revert_commit`

Restore the pre-images captured by a commit.

Rows that had a pre-image are restored to it; rows created by the
commit (no pre-image) are deleted. The revert is refused when a
LATER commit touched any of the same item keys — reverting would
silently clobber the newer write.

`revert_commit(ctx: TenantContext, commit_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `commit_id` | `str` |  | The commit to revert. |

Returns: `dict[str, Any]` — ``{"status": "reverted", ...}`` on success or ``{"error": ...}`` on refusal/unknown commit.

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `decode_cursor`

Re-exported from [`parrot.knowledge.graphindex.crossing.decode_cursor`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `edge_key`

Re-exported from [`parrot.knowledge.graphindex.protocols.edge_key`](API-Reference-parrot.knowledge.graphindex.protocols).

## Alias `encode_cursor`

Re-exported from [`parrot.knowledge.graphindex.crossing.encode_cursor`](API-Reference-parrot.knowledge.graphindex.crossing).

## Attribute `logger`
