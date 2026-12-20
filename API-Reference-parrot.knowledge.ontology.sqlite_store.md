# parrot.knowledge.ontology.sqlite_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/ontology/sqlite_store.py)

Tenant-isolated SQLite ontology instance graph.

Concrete ``GraphDocumentStore`` + ``OntologyTraversalStore`` backend that
keeps every tenant's instance graph in one SQLite file per tenant under a
configured root directory. Documents and edges are stored as JSON payloads
in ``_documents`` / ``_edges`` and exposed through the active-only views
``documents`` / ``edges`` that dynamic queries are validated against.

Design rules (FEAT-998 M1):
    - One file per tenant: ``<root>/<sha256(tenant_id UTF-8)>.sqlite``.
    - No connections at import or construction time; every operation opens
      its own ``aiosqlite`` connection (WAL, ``foreign_keys=ON``,
      ``busy_timeout=5000``) and always closes it.
    - Write batches run in a single transaction and roll back on any error
      or cancellation.
    - Dynamic queries are read-only: AST-validated, executed on a
      read-only, query-only connection with a 2s progress-handler deadline
      and a 1000-row cap.

## Alias `DynamicQuery`

Re-exported from [`parrot.knowledge.ontology.contracts.DynamicQuery`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `ExternalEndpointEdgeStore`

Re-exported from [`parrot.knowledge.ontology.contracts.ExternalEndpointEdgeStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `GraphDocumentStore`

Re-exported from [`parrot.knowledge.ontology.contracts.GraphDocumentStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `OntologyTraversalStore`

Re-exported from [`parrot.knowledge.ontology.contracts.OntologyTraversalStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `QueryDialectMismatch`

Re-exported from [`parrot.knowledge.ontology.exceptions.QueryDialectMismatch`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `QueryValidationError`

Re-exported from [`parrot.knowledge.ontology.exceptions.QueryValidationError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Attribute `SCHEMA_VERSION`

## Class `SQLiteOntologyGraphStore`

Async, transactional, tenant-isolated SQLite ontology graph store.

Implements the full ``GraphDocumentStore`` and ``OntologyTraversalStore``
contracts against one SQLite file per tenant. The store never touches
``ctx.arango_db`` and opens no connection at import or construction
time — every public method opens (and always closes) its own
``aiosqlite`` connection.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| str` |  | Directory that holds the per-tenant SQLite files. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dialect` | `str` |  |

### Method `SQLiteOntologyGraphStore.initialize_tenant`

Create the tenant database schema idempotently.

Creates the metadata/collection/document/edge tables and the
active-only ``documents``/``edges`` views, then records the original
metadata (tenant id and schema version). Existing tenants keep their
original metadata; files with an unknown ``schema_version`` are
rejected.

`initialize_tenant(ctx: TenantContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context; only ``tenant_id`` is used (never ``ctx.arango_db``). |

Raises:

- `ValueError` — On empty tenant ids, symlink paths, path escapes, or
an unknown existing schema version.

### Method `SQLiteOntologyGraphStore.ensure_collection`

Register a vertex or edge collection for the tenant (idempotent).

`ensure_collection(ctx: TenantContext, name: str, edge: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `name` | `str` |  | Collection name (plain identifier). |
| `edge` | `bool` | `False` | Register as an edge collection when ``True``. |

Raises:

- `ValueError` — If the name is invalid or already registered with a
different kind — an existing collection is never converted.

### Method `SQLiteOntologyGraphStore.upsert_nodes`

Upsert nodes into a vertex collection as one atomic batch.

Existing rows are merged (new fields win) and reactivated; new rows
are inserted with ``_key`` taken from ``key_field``. Any failure or
cancellation rolls the whole batch back.

`upsert_nodes(ctx: TenantContext, collection: str, nodes: list[dict[str, Any]], key_field: str) -> UpsertResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Vertex collection name. |
| `nodes` | `list[dict[str, Any]]` |  | Node documents; each must carry ``key_field``. |
| `key_field` | `str` |  | Unique key attribute (plain identifier). |

Returns: `UpsertResult` — Inserted/updated/unchanged counts.

Raises:

- `ValueError` — On invalid identifiers, unknown collections, or a
node missing its key — after a full rollback.

### Method `SQLiteOntologyGraphStore.get_all_nodes`

Return every active node in a vertex collection, ordered by ``_id``.

`get_all_nodes(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Vertex collection name. |

Returns: `list[dict[str, Any]]` — Active node documents with reserved keys restored.

### Method `SQLiteOntologyGraphStore.soft_delete_nodes`

Mark nodes inactive without destroying their data.

`soft_delete_nodes(ctx: TenantContext, collection: str, keys: list[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Vertex collection name. |
| `keys` | `list[str]` |  | ``_key`` values to mark inactive. |

### Method `SQLiteOntologyGraphStore.get_document`

Return the active document addressed by ``collection``/``key``.

`get_document(ctx: TenantContext, collection: str, key: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `key` | `str` |  | The ``_key`` value. |

Returns: `dict[str, Any] | None` — The document, or ``None`` when absent or inactive.

### Method `SQLiteOntologyGraphStore.upsert_document`

Upsert one document by its ``_key`` with the batch merge rules.

`upsert_document(ctx: TenantContext, collection: str, doc: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `doc` | `dict[str, Any]` |  | Document body; must include ``_key``. |

Raises:

- `ValueError` — If the document has no usable ``_key``.

### Method `SQLiteOntologyGraphStore.insert_document`

Insert one document, rejecting duplicates and invalid bodies.

`insert_document(ctx: TenantContext, collection: str, doc: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `doc` | `dict[str, Any]` |  | Document body; must include ``_key``. |

Raises:

- `ValueError` — If the document is invalid or the ``_key`` already
exists in the collection.

### Method `SQLiteOntologyGraphStore.remove_document`

Physically remove one document and its incident edges atomically.

`remove_document(ctx: TenantContext, collection: str, key: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `key` | `str` |  | The ``_key`` value. |

Returns: `bool` — ``True`` when a document was removed.

### Method `SQLiteOntologyGraphStore.query_documents`

Query active documents by ANDed equality filters.

Field and sort names are validated as plain identifiers; values are
always bound parameters.

`query_documents(ctx: TenantContext, collection: str, filters: dict[str, Any] | None = None, sort_desc: str | None = None, limit: int | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `filters` | `dict[str, Any] \| None` | `None` | ``{field: value}`` equality filters (ANDed). |
| `sort_desc` | `str \| None` | `None` | Optional field to sort by, descending. |
| `limit` | `int \| None` | `None` | Optional maximum rows. |

Returns: `list[dict[str, Any]]` — Matching active documents ordered by ``_id`` (or by ``sort_desc`` descending when given).

### Method `SQLiteOntologyGraphStore.create_edges`

Create edges as one atomic batch.

The ``(collection, _from, _to, kind)`` triple is unique — repeats
(inside the batch or against existing rows) are skipped. Both
endpoints must exist as documents of this tenant.

`create_edges(ctx: TenantContext, edge_collection: str, edges: list[dict[str, Any]]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `edge_collection` | `str` |  | Edge collection name. |
| `edges` | `list[dict[str, Any]]` |  | Edge documents with ``_from`` and ``_to`` full ids. |

Returns: `int` — Number of edges actually created.

Raises:

- `ValueError` — On invalid collections, missing endpoints, or edges
without ``_from``/``_to`` — after a full rollback.

### Method `SQLiteOntologyGraphStore.create_edges_with_external_endpoints`

Create edges as one atomic batch, forgiving a missing local row only for the listed ids.

`create_edges_with_external_endpoints(ctx: TenantContext, edge_collection: str, edges: list[dict[str, Any]], *, external_endpoint_ids: frozenset[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `edge_collection` | `str` |  |  |
| `edges` | `list[dict[str, Any]]` |  |  |
| `external_endpoint_ids` | `frozenset[str]` |  |  |

Returns: `int`

### Method `SQLiteOntologyGraphStore.get_all_edges`

Return every physical edge of a collection, including inactive ones.

`get_all_edges(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Edge collection name. |

Returns: `list[dict[str, Any]]` — Edge documents ordered by ``_id`` with their stored ``_active``.

### Method `SQLiteOntologyGraphStore.edges_incident`

Return edges entering or leaving ``node_id`` (either direction).

`edges_incident(ctx: TenantContext, collection: str, node_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Edge collection name. |
| `node_id` | `str` |  | Full document id of the node. |

Returns: `list[dict[str, Any]]` — Incident edge documents ordered by ``_id``.

### Method `SQLiteOntologyGraphStore.remove_edge_by_triple`

Remove exclusively the edge matching a ``(source, target, kind)`` triple.

`remove_edge_by_triple(ctx: TenantContext, collection: str, source_id: str, target_id: str, kind: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Edge collection name. |
| `source_id` | `str` |  | Tail document id. |
| `target_id` | `str` |  | Head document id. |
| `kind` | `str` |  | Edge kind string. |

Returns: `bool` — ``True`` when at least one edge was removed.

### Method `SQLiteOntologyGraphStore.is_reachable`

Return whether ``target_id`` is reachable from ``start_id``.

Runs a parameterized recursive CTE over active edges and active
nodes; cycles are cut by a visited-path guard and the depth is
bounded to 1–10.

`is_reachable(ctx: TenantContext, start_id: str, target_id: str, *, edge_collection: str, max_depth: int, direction: str = 'outbound') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `start_id` | `str` |  | Full document id the traversal starts from. |
| `target_id` | `str` |  | Full document id to reach. |
| `edge_collection` | `str` |  | Edge collection to traverse. |
| `max_depth` | `int` |  | Maximum traversal depth (1–10). |
| `direction` | `str` | `'outbound'` | ``outbound``, ``inbound`` or ``any``. |

Returns: `bool` — True when at least one path of 1..``max_depth`` hops reaches the target.

Raises:

- `ValueError` — On unsupported direction or out-of-range depth.

### Method `SQLiteOntologyGraphStore.get_document_by_id`

Return the active document addressed by its full ``collection/key`` id.

`get_document_by_id(ctx: TenantContext, doc_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `doc_id` | `str` |  | Full document identifier. |

Returns: `dict[str, Any] | None` — The document, or ``None`` when absent or inactive.

Raises:

- `ValueError` — If ``doc_id`` is not a valid ``collection/key`` pair.

### Method `SQLiteOntologyGraphStore.find_by_field`

Find active documents whose ``field`` equals ``value``.

`find_by_field(ctx: TenantContext, collection: str, field: str, value: Any, *, filters: Mapping[str, Any] | None = None, limit: int = 2) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection to search. |
| `field` | `str` |  | Attribute compared for equality (plain identifier). |
| `value` | `Any` |  | Value to match (bound parameter). |
| `filters` | `Mapping[str, Any] \| None` | `None` | Extra equality filters. |
| `limit` | `int` | `2` | Maximum number of rows. |

Returns: `list[dict[str, Any]]` — Matching documents ordered by ``_id``.

### Method `SQLiteOntologyGraphStore.search_by_name`

Find active documents whose ``field`` contains ``needle`` (case-insensitive).

``%`` and ``_`` inside ``needle`` are treated as literal characters
(escaped with ``\`` and matched with ``ESCAPE '\'``).

`search_by_name(ctx: TenantContext, collection: str, needle: str, *, field: str = 'name', filters: Mapping[str, Any] | None = None, limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection to search. |
| `needle` | `str` |  | Substring to look for. |
| `field` | `str` | `'name'` | Attribute searched (plain identifier). |
| `filters` | `Mapping[str, Any] \| None` | `None` | Extra equality filters. |
| `limit` | `int` | `10` | Maximum number of rows. |

Returns: `list[dict[str, Any]]` — Matching documents, shortest ``field`` value first.

### Method `SQLiteOntologyGraphStore.execute_pattern`

Run a traversal pattern declared for the SQLite dialect.

Only patterns with an explicit ``query_templates['sqlite']`` entry
are executed — the implicit AQL ``query_template`` is never run
against SQLite.

`execute_pattern(ctx: TenantContext, pattern: TraversalPattern, params: Mapping[str, Any], collection_binds: Mapping[str, str] | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `pattern` | `TraversalPattern` |  | The traversal pattern. |
| `params` | `Mapping[str, Any]` |  | Bind variables. |
| `collection_binds` | `Mapping[str, str] \| None` | `None` | ``@collection`` resolutions. |

Returns: `list[dict[str, Any]]` — Result rows.

Raises:

- `TraversalPatternUnavailable` — If the pattern declares no SQLite
template.

### Method `SQLiteOntologyGraphStore.execute_query`

Execute a dynamic query bound to the SQLite dialect.

`execute_query(ctx: TenantContext, query: DynamicQuery) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `query` | `DynamicQuery` |  | The dialect-bound query. |

Returns: `list[dict[str, Any]]` — Result rows.

Raises:

- `QueryDialectMismatch` — If ``query.dialect`` is not ``sqlite``.
- `QueryValidationError` — If the query text fails AST validation or
exceeds the execution limits.

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Class `TenantNotInitializedError`

The tenant's SQLite file does not exist; a ValueError for older callers, a FileNotFoundError for planes.

## Alias `TraversalPattern`

Re-exported from [`parrot.knowledge.ontology.schema.TraversalPattern`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPatternUnavailable`

Re-exported from [`parrot.knowledge.ontology.exceptions.TraversalPatternUnavailable`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `UpsertResult`

Re-exported from [`parrot.knowledge.ontology.contracts.UpsertResult`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `validate_sqlite_query`

Re-exported from [`parrot.knowledge.ontology.sqlite_validation.validate_sqlite_query`](API-Reference-parrot.knowledge.ontology.sqlite_validation).
