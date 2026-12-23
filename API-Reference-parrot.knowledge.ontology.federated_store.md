# parrot.knowledge.ontology.federated_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/ontology/federated_store.py)

Layered federation over ontology graph planes (FEAT-1008, spec Module 2).

## Alias `DynamicQuery`

Re-exported from [`parrot.knowledge.ontology.contracts.DynamicQuery`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `ExternalEndpointEdgeStore`

Re-exported from [`parrot.knowledge.ontology.contracts.ExternalEndpointEdgeStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Class `FederatedGraphStore`

Layered view over graph planes. Rules: spec §2 Overview table.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `planes` | `Mapping[str, PlaneDef]` |  |  |
| `strict_collections` | `Collection[str]` | `()` |  |
| `database_template` | `str \| None` | `None` |  |
| `stores` | `Mapping[str, GraphDocumentStore] \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dialect` | `str` | The dialect every plane shares. |
| `last_skipped` | `list[PlaneSkip]` | Optional planes omitted by the most recent read on this task. |

### Method `FederatedGraphStore.scoped`

Return a federation over one plane.

`scoped(plane: str) -> 'FederatedGraphStore'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane` | `str` |  | Declared graph-plane name. |

Returns: `'FederatedGraphStore'` — A federation containing only ``plane``.

Raises:

- `KeyError` — If ``plane`` is unknown.

### Method `FederatedGraphStore.writable_scope`

Return a federation over the writable plane alone.

Seeding reads back what it wrote, so it must not see other planes' documents or markers.

`writable_scope() -> 'FederatedGraphStore'`

Returns: `'FederatedGraphStore'`

Raises:

- `PlaneReadOnlyError` — If no plane is writable.

### Method `FederatedGraphStore.read_scope`

Group several reads so ``last_skipped`` accumulates the skips of all of them.

`read_scope() -> Iterator[None]`

Returns: `Iterator[None]`

### Method `FederatedGraphStore.initialize_tenant`

Initialize the writable plane for a tenant.

`initialize_tenant(ctx: TenantContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |

### Method `FederatedGraphStore.ensure_collection`

Ensure a collection on the writable plane.

`ensure_collection(ctx: TenantContext, name: str, edge: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `name` | `str` |  |  |
| `edge` | `bool` | `False` |  |

### Method `FederatedGraphStore.upsert_nodes`

Upsert nodes on the writable plane.

`upsert_nodes(ctx: TenantContext, collection: str, nodes: list[dict[str, Any]], key_field: str) -> UpsertResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `nodes` | `list[dict[str, Any]]` |  |  |
| `key_field` | `str` |  |  |

Returns: `UpsertResult`

### Method `FederatedGraphStore.create_edges`

Validate endpoints through the layered view, then write once to the writable plane.

Every ``_from``/``_to`` id must resolve to an active document somewhere in the
federation before anything is written. Endpoints the writable plane does not hold
(including ids of collections it does not own) form ``external_endpoint_ids``;
when that set is empty the writer's ordinary ``create_edges`` runs, otherwise the
writer must be an ``ExternalEndpointEdgeStore`` and is called exactly once.
Endpoint verification and insertion are not a cross-plane transaction.

`create_edges(ctx: TenantContext, edge_collection: str, edges: list[dict[str, Any]]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `edge_collection` | `str` |  |  |
| `edges` | `list[dict[str, Any]]` |  |  |

Returns: `int`

### Method `FederatedGraphStore.get_all_nodes`

Return active winner documents ordered by id.

`get_all_nodes(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `FederatedGraphStore.soft_delete_nodes`

Soft-delete nodes on the writable plane.

`soft_delete_nodes(ctx: TenantContext, collection: str, keys: list[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `keys` | `list[str]` |  |  |

### Method `FederatedGraphStore.get_document`

Return the highest-precedence active document by key.

`get_document(ctx: TenantContext, collection: str, key: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `key` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `FederatedGraphStore.upsert_document`

Upsert one document on the writable plane.

`upsert_document(ctx: TenantContext, collection: str, doc: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `doc` | `dict[str, Any]` |  |  |

### Method `FederatedGraphStore.insert_document`

Insert one document on the writable plane.

`insert_document(ctx: TenantContext, collection: str, doc: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `doc` | `dict[str, Any]` |  |  |

### Method `FederatedGraphStore.remove_document`

Remove one document from the writable plane.

`remove_document(ctx: TenantContext, collection: str, key: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `key` | `str` |  |  |

Returns: `bool`

### Method `FederatedGraphStore.query_documents`

Query winner documents with backend predicates and global ordering.

`query_documents(ctx: TenantContext, collection: str, filters: dict[str, Any] | None = None, sort_desc: str | None = None, limit: int | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `filters` | `dict[str, Any] \| None` | `None` |  |
| `sort_desc` | `str \| None` | `None` |  |
| `limit` | `int \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `FederatedGraphStore.get_all_edges`

Return the deduplicated union of an edge collection.

`get_all_edges(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `FederatedGraphStore.edges_incident`

Return the deduplicated union of edges incident to a node.

`edges_incident(ctx: TenantContext, collection: str, node_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `node_id` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `FederatedGraphStore.remove_edge_by_triple`

Remove one edge triple from the writable plane.

`remove_edge_by_triple(ctx: TenantContext, collection: str, source_id: str, target_id: str, kind: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `source_id` | `str` |  |  |
| `target_id` | `str` |  |  |
| `kind` | `str` |  |  |

Returns: `bool`

### Method `FederatedGraphStore.get_document_by_id`

Return the active document addressed by its full ``collection/key`` id.

Owners of the id's collection are checked top-down; strict collections check
every owner before answering.

`get_document_by_id(ctx: TenantContext, doc_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `doc_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `FederatedGraphStore.find_by_field`

Find winner documents whose ``field`` equals ``value``, ordered by ``_id``.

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

### Method `FederatedGraphStore.search_by_name`

Find winner documents containing ``needle``, shortest field value first.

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

### Method `FederatedGraphStore.execute_pattern`

Run a traversal pattern on one plane — never mixing rows from two planes.

A pinned ``pattern.plane`` runs only there; otherwise graph planes are tried
top-down and the first non-empty result wins.

`execute_pattern(ctx: TenantContext, pattern: TraversalPattern, params: Mapping[str, Any], collection_binds: Mapping[str, str] | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `pattern` | `TraversalPattern` |  |  |
| `params` | `Mapping[str, Any]` |  |  |
| `collection_binds` | `Mapping[str, str] \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `FederatedGraphStore.execute_query`

Execute a dynamic query on the first plane returning rows — never mixed.

`execute_query(ctx: TenantContext, query: DynamicQuery) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `query` | `DynamicQuery` |  |  |

Returns: `list[dict[str, Any]]`

### Method `FederatedGraphStore.is_reachable`

Return whether ``target_id`` is reachable from ``start_id`` across planes.

One breadth-first search over the federated ``edges_incident`` union; a node
expands only while ``get_document_by_id`` resolves it to an active document,
so an absent or inactive node can never bridge a path. A zero-hop match does
not count: a node is not reachable from itself.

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

## Alias `GraphDocumentStore`

Re-exported from [`parrot.knowledge.ontology.contracts.GraphDocumentStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `OntologyTraversalStore`

Re-exported from [`parrot.knowledge.ontology.contracts.OntologyTraversalStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `PlaneDef`

Re-exported from [`parrot.knowledge.ontology.schema.PlaneDef`](API-Reference-parrot.knowledge.ontology.schema).

## Class `PlaneReadOnlyError`

A write reached a federation with no writable plane, or a collection outside it.

## Class `PlaneSkip`

An optional plane omitted from the last read, and why (spec §2 Data Models).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `owner` | `str` |  |  |
| `reason` | `Literal['unbuilt', 'unreachable', 'invalid']` |  |  |
| `detail` | `str` | `''` |  |
| `hint` | `str` | `''` |  |

## Class `PlaneUnavailableError`

A required plane, or an owner of a strict collection, could not be read.

## Alias `QueryDialectMismatch`

Re-exported from [`parrot.knowledge.ontology.exceptions.QueryDialectMismatch`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `QueryValidationError`

Re-exported from [`parrot.knowledge.ontology.exceptions.QueryValidationError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPattern`

Re-exported from [`parrot.knowledge.ontology.schema.TraversalPattern`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPatternUnavailable`

Re-exported from [`parrot.knowledge.ontology.exceptions.TraversalPatternUnavailable`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `UpsertResult`

Re-exported from [`parrot.knowledge.ontology.contracts.UpsertResult`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `create_ontology_graph_store`

Re-exported from [`parrot.knowledge.ontology.contracts.create_ontology_graph_store`](API-Reference-parrot.knowledge.ontology.contracts).
