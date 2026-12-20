# parrot.knowledge.ontology.contracts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/ontology/contracts.py)

Backend-neutral ontology graph-store contracts (FEAT-540 M8).

## Class `DynamicQuery`

A dialect-bound query text with its bind parameters.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dialect` | `str` |  |  |
| `text` | `str` |  |  |
| `bind_vars` | `dict[str, Any]` |  |  |
| `collection_binds` | `dict[str, str]` |  |  |

## Class `ExternalEndpointEdgeStore`

Opt-in writer capability for edges whose external endpoints a federation verified (FEAT-1008).

Not part of GraphDocumentStore or OntologyTraversalStore: existing backends need not implement it
for local-edge writes.

### Method `ExternalEndpointEdgeStore.create_edges_with_external_endpoints`

Atomically create edges, accepting the explicitly verified external endpoints.

The caller has resolved these ids through the federation. Every endpoint not in this set must
pass the backend's ordinary local-existence check. No placeholder vertices are inserted.
Collection, shape, duplicate and rollback rules remain those of create_edges. This is a
trusted writer capability, not a YAML bypass.

`create_edges_with_external_endpoints(ctx: TenantContext, edge_collection: str, edges: list[dict[str, Any]], *, external_endpoint_ids: frozenset[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `edge_collection` | `str` |  |  |
| `edges` | `list[dict[str, Any]]` |  |  |
| `external_endpoint_ids` | `frozenset[str]` |  |  |

Returns: `int`

## Class `GraphDocumentStore`

Collection, document, and edge CRUD needed by GraphIndex persistence.

### Method `GraphDocumentStore.initialize_tenant`

Initialize the storage required for a tenant.

`initialize_tenant(ctx: TenantContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |

### Method `GraphDocumentStore.ensure_collection`

Ensure a vertex or edge collection exists.

`ensure_collection(ctx: TenantContext, name: str, edge: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `name` | `str` |  |  |
| `edge` | `bool` | `False` |  |

### Method `GraphDocumentStore.upsert_nodes`

Upsert nodes into a vertex collection.

`upsert_nodes(ctx: TenantContext, collection: str, nodes: list[dict[str, Any]], key_field: str) -> UpsertResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `nodes` | `list[dict[str, Any]]` |  |  |
| `key_field` | `str` |  |  |

Returns: `UpsertResult`

### Method `GraphDocumentStore.create_edges`

Create edges in an edge collection.

`create_edges(ctx: TenantContext, edge_collection: str, edges: list[dict[str, Any]]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `edge_collection` | `str` |  |  |
| `edges` | `list[dict[str, Any]]` |  |  |

Returns: `int`

### Method `GraphDocumentStore.get_all_nodes`

Return all active nodes in a collection.

`get_all_nodes(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `GraphDocumentStore.soft_delete_nodes`

Soft-delete nodes identified by their keys.

`soft_delete_nodes(ctx: TenantContext, collection: str, keys: list[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `keys` | `list[str]` |  |  |

### Method `GraphDocumentStore.get_document`

Return a document by key when it exists.

`get_document(ctx: TenantContext, collection: str, key: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `key` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `GraphDocumentStore.upsert_document`

Upsert one document by key.

`upsert_document(ctx: TenantContext, collection: str, doc: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `doc` | `dict[str, Any]` |  |  |

### Method `GraphDocumentStore.insert_document`

Insert one document.

`insert_document(ctx: TenantContext, collection: str, doc: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `doc` | `dict[str, Any]` |  |  |

### Method `GraphDocumentStore.remove_document`

Remove one document by key.

`remove_document(ctx: TenantContext, collection: str, key: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `key` | `str` |  |  |

Returns: `bool`

### Method `GraphDocumentStore.query_documents`

Query documents with optional equality filters.

`query_documents(ctx: TenantContext, collection: str, filters: dict[str, Any] | None = None, sort_desc: str | None = None, limit: int | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `filters` | `dict[str, Any] \| None` | `None` |  |
| `sort_desc` | `str \| None` | `None` |  |
| `limit` | `int \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `GraphDocumentStore.get_all_edges`

Return every edge in a collection.

`get_all_edges(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `GraphDocumentStore.edges_incident`

Return edges incident to a node.

`edges_incident(ctx: TenantContext, collection: str, node_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `node_id` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `GraphDocumentStore.remove_edge_by_triple`

Remove edges matching a source, target, and kind triple.

`remove_edge_by_triple(ctx: TenantContext, collection: str, source_id: str, target_id: str, kind: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `source_id` | `str` |  |  |
| `target_id` | `str` |  |  |
| `kind` | `str` |  |  |

Returns: `bool`

## Class `OntologyTraversalStore`

Backend-neutral traversal surface for ontology callers.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dialect` | `str` |  |

### Method `OntologyTraversalStore.is_reachable`

Return whether a typed traversal reaches a target.

`is_reachable(ctx: TenantContext, start_id: str, target_id: str, *, edge_collection: str, max_depth: int, direction: str = 'outbound') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `start_id` | `str` |  |  |
| `target_id` | `str` |  |  |
| `edge_collection` | `str` |  |  |
| `max_depth` | `int` |  |  |
| `direction` | `str` | `'outbound'` |  |

Returns: `bool`

### Method `OntologyTraversalStore.get_document_by_id`

Return a document addressed by its full identifier.

`get_document_by_id(ctx: TenantContext, doc_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `doc_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `OntologyTraversalStore.find_by_field`

Find documents by exact field value.

`find_by_field(ctx: TenantContext, collection: str, field: str, value: Any, *, filters: Mapping[str, Any] | None = None, limit: int = 2) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `field` | `str` |  |  |
| `value` | `Any` |  |  |
| `filters` | `Mapping[str, Any] \| None` | `None` |  |
| `limit` | `int` | `2` |  |

Returns: `list[dict[str, Any]]`

### Method `OntologyTraversalStore.search_by_name`

Find documents by case-insensitive name containment.

`search_by_name(ctx: TenantContext, collection: str, needle: str, *, field: str = 'name', filters: Mapping[str, Any] | None = None, limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `needle` | `str` |  |  |
| `field` | `str` | `'name'` |  |
| `filters` | `Mapping[str, Any] \| None` | `None` |  |
| `limit` | `int` | `10` |  |

Returns: `list[dict[str, Any]]`

### Method `OntologyTraversalStore.execute_pattern`

Run a traversal pattern declared for this store dialect.

`execute_pattern(ctx: TenantContext, pattern: TraversalPattern, params: Mapping[str, Any], collection_binds: Mapping[str, str] | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `pattern` | `TraversalPattern` |  |  |
| `params` | `Mapping[str, Any]` |  |  |
| `collection_binds` | `Mapping[str, str] \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `OntologyTraversalStore.execute_query`

Execute a dialect-bound dynamic query.

`execute_query(ctx: TenantContext, query: DynamicQuery) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `query` | `DynamicQuery` |  |  |

Returns: `list[dict[str, Any]]`

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPattern`

Re-exported from [`parrot.knowledge.ontology.schema.TraversalPattern`](API-Reference-parrot.knowledge.ontology.schema).

## Class `UpsertResult`

Result of a batch upsert operation, independent of the database backend.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `inserted` | `int` | `0` |  |
| `updated` | `int` | `0` |  |
| `unchanged` | `int` | `0` |  |

## Function `create_ontology_graph_store`

Create an ontology graph store from the registered backend name.

The built-in federated, SQLite and ArangoDB stores are imported only when
requested so importing the contracts does not load optional database
dependencies.

`create_ontology_graph_store(backend: str, **options: Any) -> GraphDocumentStore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str` |  | Registered backend name, ``"federated"``, ``"sqlite"``, or ``"arangodb"``. |
| `**options` | `Any` | `{}` | Backend constructor keyword arguments (``"federated"`` takes ``planes``, ``strict_collections``, ``database_template`` and ``stores``). |

Returns: `GraphDocumentStore` — The requested graph document store.

Raises:

- `ValueError` — If ``backend`` is not registered.

## Function `register_ontology_backend`

Register or replace an ontology graph-store backend factory.

`register_ontology_backend(name: str, factory: Callable[..., GraphDocumentStore]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Backend name selected by callers. |
| `factory` | `Callable[..., GraphDocumentStore]` |  | Callable that constructs the selected graph document store. |
