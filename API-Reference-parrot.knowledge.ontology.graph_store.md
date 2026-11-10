# parrot.knowledge.ontology.graph_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/ontology/graph_store.py)

ArangoDB wrapper for ontology graph operations.

Provides tenant-isolated graph operations: database/collection initialization,
AQL traversals, node upsert, and edge creation. Uses ``asyncdb.AsyncDB``
for all database operations, consistent with ``parrot.stores.arango``.

## Class `ArangoOntologyGraphStore`

ArangoDB wrapper for ontology graph operations.

The store does NOT own the ArangoDB connection — it receives a client
(``asyncdb.AsyncDB``) from the connection pool.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `arango_client` | `Any` | `None` | An ``asyncdb.AsyncDB`` instance configured for ArangoDB. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dialect` | `str` |  |

### Method `ArangoOntologyGraphStore.initialize_tenant`

Create the ArangoDB database and all collections for a tenant.

Idempotent — safe to call multiple times. Creates:
    1. Database (if not exists)
    2. Vertex collections for each entity
    3. Edge collections for each relation
    4. Named graph linking vertex/edge collections
    5. Indexes for key_field on each vertex collection
    6. Declared ArangoSearch views (``ctx.ontology.search_views``,
       FEAT-449 R15)

`initialize_tenant(ctx: TenantContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context with ontology and database name. |

### Method `ArangoOntologyGraphStore.is_reachable`

Return whether ``target_id`` is reachable from ``start_id``.

`is_reachable(ctx: TenantContext, start_id: str, target_id: str, *, edge_collection: str, max_depth: int, direction: str = 'outbound') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `start_id` | `str` |  | Full document id the traversal starts from. |
| `target_id` | `str` |  | Full document id to reach. |
| `edge_collection` | `str` |  | Edge collection to traverse. |
| `max_depth` | `int` |  | Maximum traversal depth. |
| `direction` | `str` | `'outbound'` | ``outbound``, ``inbound`` or ``any``. |

Returns: `bool` — True when at least one path reaches the target.

Raises:

- `ValueError` — If ``direction`` is unsupported or ``max_depth`` < 1.

### Method `ArangoOntologyGraphStore.get_document_by_id`

Return the document addressed by its full ``collection/key`` id.

`get_document_by_id(ctx: TenantContext, doc_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `doc_id` | `str` |  | Full document identifier. |

Returns: `dict[str, Any] | None` — The document, or ``None`` when absent.

### Method `ArangoOntologyGraphStore.find_by_field`

Find documents whose ``field`` equals ``value``.

`find_by_field(ctx: TenantContext, collection: str, field: str, value: Any, *, filters: Mapping[str, Any] | None = None, limit: int = 2) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection to search. |
| `field` | `str` |  | Attribute compared for equality. |
| `value` | `Any` |  | Value to match. |
| `filters` | `Mapping[str, Any] \| None` | `None` | Extra equality filters. |
| `limit` | `int` | `2` | Maximum number of rows. |

Returns: `list[dict[str, Any]]` — Matching documents.

### Method `ArangoOntologyGraphStore.search_by_name`

Find documents whose ``field`` contains ``needle`` (case-insensitive).

`search_by_name(ctx: TenantContext, collection: str, needle: str, *, field: str = 'name', filters: Mapping[str, Any] | None = None, limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection to search. |
| `needle` | `str` |  | Substring to look for. |
| `field` | `str` | `'name'` | Attribute searched. |
| `filters` | `Mapping[str, Any] \| None` | `None` | Extra equality filters. |
| `limit` | `int` | `10` | Maximum number of rows. |

Returns: `list[dict[str, Any]]` — Matching documents, shortest ``field`` first.

### Method `ArangoOntologyGraphStore.execute_pattern`

Run a traversal pattern using its AQL template.

The ``aql`` entry of ``query_templates`` wins; otherwise the implicit
``query_template`` (AQL by convention) is used.

`execute_pattern(ctx: TenantContext, pattern: TraversalPattern, params: Mapping[str, Any], collection_binds: Mapping[str, str] | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `pattern` | `TraversalPattern` |  | The traversal pattern. |
| `params` | `Mapping[str, Any]` |  | Bind variables. |
| `collection_binds` | `Mapping[str, str] \| None` | `None` | ``@@collection`` resolutions. |

Returns: `list[dict[str, Any]]` — Result documents.

Raises:

- `TraversalPatternUnavailable` — If the pattern has no AQL template.

### Method `ArangoOntologyGraphStore.execute_query`

Execute a dynamic query bound to the AQL dialect.

`execute_query(ctx: TenantContext, query: DynamicQuery) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `query` | `DynamicQuery` |  | The dialect-bound query. |

Returns: `list[dict[str, Any]]` — Result documents.

Raises:

- `QueryDialectMismatch` — If ``query.dialect`` is not ``aql``.

### Method `ArangoOntologyGraphStore.upsert_nodes`

Upsert nodes into a vertex collection.

Uses ArangoDB's native UPSERT for atomicity. Each node is matched
by its ``key_field`` value.

`upsert_nodes(ctx: TenantContext, collection: str, nodes: list[dict[str, Any]], key_field: str) -> UpsertResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Vertex collection name. |
| `nodes` | `list[dict[str, Any]]` |  | List of node documents to upsert. |
| `key_field` | `str` |  | Field used as the unique identifier. |

Returns: `UpsertResult` — UpsertResult with counts of inserted, updated, unchanged.

### Method `ArangoOntologyGraphStore.create_edges`

Create edges in an edge collection.

Each edge dict must contain ``_from`` and ``_to`` (full document IDs).
Duplicates are skipped (upsert on _from + _to composite).

`create_edges(ctx: TenantContext, edge_collection: str, edges: list[dict[str, Any]]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `edge_collection` | `str` |  | Edge collection name. |
| `edges` | `list[dict[str, Any]]` |  | List of edge documents with ``_from`` and ``_to``. |

Returns: `int` — Number of edges created.

### Method `ArangoOntologyGraphStore.get_all_nodes`

Retrieve all active nodes from a vertex collection.

`get_all_nodes(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Vertex collection name. |

Returns: `list[dict[str, Any]]` — List of node documents (only active ones).

### Method `ArangoOntologyGraphStore.soft_delete_nodes`

Mark nodes as inactive (soft delete).

Sets ``_active: false`` on matching nodes. Does not remove the
documents — preserves audit trail.

`soft_delete_nodes(ctx: TenantContext, collection: str, keys: list[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Vertex collection name. |
| `keys` | `list[str]` |  | List of ``_key`` values to soft-delete. |

### Method `ArangoOntologyGraphStore.ensure_collection`

Create a collection when it does not exist (idempotent).

Mirrors ``initialize_tenant``'s creation pattern for a single
collection; logs and swallows failures like its siblings so a
pre-existing collection or race never breaks the caller.

`ensure_collection(ctx: TenantContext, name: str, edge: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `name` | `str` |  | Collection name. |
| `edge` | `bool` | `False` | Create as an edge collection when ``True``. |

### Method `ArangoOntologyGraphStore.get_document`

Fetch one document by ``_key``.

`get_document(ctx: TenantContext, collection: str, key: str) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `key` | `str` |  | The ``_key`` value. |

Returns: `Optional[dict[str, Any]]` — The document dict, or ``None`` when absent.

### Method `ArangoOntologyGraphStore.upsert_document`

Insert or fully replace one document by its ``_key``.

`upsert_document(ctx: TenantContext, collection: str, doc: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `doc` | `dict[str, Any]` |  | Document body; must include ``_key``. |

### Method `ArangoOntologyGraphStore.insert_document`

Insert one document (auto ``_key`` when absent).

`insert_document(ctx: TenantContext, collection: str, doc: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `doc` | `dict[str, Any]` |  | Document body. |

### Method `ArangoOntologyGraphStore.remove_document`

Hard-remove one document by ``_key``.

`remove_document(ctx: TenantContext, collection: str, key: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `key` | `str` |  | The ``_key`` value. |

Returns: `bool` — ``True`` when a document was removed.

### Method `ArangoOntologyGraphStore.query_documents`

Query documents by ANDed equality filters.

`query_documents(ctx: TenantContext, collection: str, filters: Optional[dict[str, Any]] = None, sort_desc: Optional[str] = None, limit: Optional[int] = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Collection name. |
| `filters` | `Optional[dict[str, Any]]` | `None` | ``{field: value}`` equality filters (ANDed). Field names must be plain identifiers — they are interpolated into the AQL; values are always bound. |
| `sort_desc` | `Optional[str]` | `None` | Optional field to sort by, descending. |
| `limit` | `Optional[int]` | `None` | Optional maximum rows. |

Returns: `list[dict[str, Any]]` — Matching document dicts.

### Method `ArangoOntologyGraphStore.get_all_edges`

Retrieve every edge document from an edge collection.

`get_all_edges(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Edge collection name. |

Returns: `list[dict[str, Any]]` — Edge document dicts (empty on failure — read parity with ``get_all_nodes``).

### Method `ArangoOntologyGraphStore.edges_incident`

Edges in a collection touching a node (either direction).

`edges_incident(ctx: TenantContext, collection: str, node_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Edge collection name. |
| `node_id` | `str` |  | The node's ``node_id``. |

Returns: `list[dict[str, Any]]` — Matching edge document dicts.

### Method `ArangoOntologyGraphStore.remove_edge_by_triple`

Hard-remove edge(s) matching a ``(source, target, kind)`` triple.

`remove_edge_by_triple(ctx: TenantContext, collection: str, source_id: str, target_id: str, kind: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `collection` | `str` |  | Edge collection name. |
| `source_id` | `str` |  | Tail ``node_id``. |
| `target_id` | `str` |  | Head ``node_id``. |
| `kind` | `str` |  | Edge kind string. |

Returns: `bool` — ``True`` when at least one edge was removed.

## Alias `DynamicQuery`

Re-exported from [`parrot.knowledge.ontology.contracts.DynamicQuery`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `GraphDocumentStore`

Re-exported from [`parrot.knowledge.ontology.contracts.GraphDocumentStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `OntologyTraversalStore`

Re-exported from [`parrot.knowledge.ontology.contracts.OntologyTraversalStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `QueryDialectMismatch`

Re-exported from [`parrot.knowledge.ontology.exceptions.QueryDialectMismatch`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPattern`

Re-exported from [`parrot.knowledge.ontology.schema.TraversalPattern`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPatternUnavailable`

Re-exported from [`parrot.knowledge.ontology.exceptions.TraversalPatternUnavailable`](API-Reference-parrot.knowledge.ontology.exceptions).

## Class `UpsertResult`

Result of a batch upsert operation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `inserted` | `int` | `0` |  |
| `updated` | `int` | `0` |  |
| `unchanged` | `int` | `0` |  |

## Attribute `logger`

## Alias `merge_link_field`

Re-exported from [`parrot.knowledge.ontology.schema.merge_link_field`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `view_properties_match`

Re-exported from [`parrot.knowledge.ontology.schema.view_properties_match`](API-Reference-parrot.knowledge.ontology.schema).
