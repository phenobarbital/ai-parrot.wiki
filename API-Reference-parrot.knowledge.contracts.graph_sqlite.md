# parrot.knowledge.contracts.graph_sqlite

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/contracts/graph_sqlite.py)

Async SQLite projection for the contracts ontology.

Stores the loader's documents and typed edges without a database server.
Only the ten named contracts patterns are supported: AQL is never executed
or translated. Lexical search uses SQLite FTS5 (English Porter stemming),
so scores need not match ArangoSearch. The catalog remains authoritative.

## Class `SQLiteContractGraphStore`

Contracts document/edge projection in a tenant-isolated SQLite file.

Connections are scoped to each operation, so no background connection
survives shutdown. This is intentionally not a general AQL backend.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str \| Path` |  | Persistent database file; parent directories are created on open. |

### Method `SQLiteContractGraphStore.initialize_tenant`

Ensure the shared schema exists; every operation binds the tenant.

`initialize_tenant(ctx: TenantContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |

### Method `SQLiteContractGraphStore.upsert_nodes`

Atomically merge and reactivate a batch, retaining stable document IDs.

`upsert_nodes(ctx: TenantContext, collection: str, nodes: list[dict[str, Any]], key_field: str) -> UpsertResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `nodes` | `list[dict[str, Any]]` |  |  |
| `key_field` | `str` |  |  |

Returns: `UpsertResult`

### Method `SQLiteContractGraphStore.get_all_nodes`

Read non-deleted nodes, including catalog-inactive documents for reconciliation.

`get_all_nodes(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `SQLiteContractGraphStore.soft_delete_nodes`

Preserve documents while excluding them from retrieval and publication reads.

`soft_delete_nodes(ctx: TenantContext, collection: str, keys: list[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `keys` | `list[str]` |  |  |

### Method `SQLiteContractGraphStore.create_edges`

Insert typed edges idempotently; property changes are reconciled by the loader.

`create_edges(ctx: TenantContext, collection: str, edges: list[dict[str, Any]]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `edges` | `list[dict[str, Any]]` |  |  |

Returns: `int`

### Method `SQLiteContractGraphStore.get_all_edges`

Read the tenant's edges for reconciliation and publication verification.

`get_all_edges(ctx: TenantContext, collection: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `SQLiteContractGraphStore.edges_incident`

Read incoming and outgoing edges when retracting a contract.

`edges_incident(ctx: TenantContext, collection: str, node_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `node_id` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `SQLiteContractGraphStore.remove_edge_by_triple`

Remove only the specified tenant's typed edge.

`remove_edge_by_triple(ctx: TenantContext, collection: str, source_id: str, target_id: str, kind: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `collection` | `str` |  |  |
| `source_id` | `str` |  |  |
| `target_id` | `str` |  |  |
| `kind` | `str` |  |  |

Returns: `bool`

### Method `SQLiteContractGraphStore.execute_pattern`

Execute a declared contracts pattern with static SQL and bound values.

Authorization and catalog revision validation remain the caller's
responsibility, as for the Arango store. Custom collection remapping
and undeclared patterns are rejected rather than silently ignored.

`execute_pattern(ctx: TenantContext, pattern: TraversalPattern, params: Mapping[str, Any], collection_binds: Mapping[str, str] | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  |  |
| `pattern` | `TraversalPattern` |  |  |
| `params` | `Mapping[str, Any]` |  |  |
| `collection_binds` | `Mapping[str, str] \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPattern`

Re-exported from [`parrot.knowledge.ontology.schema.TraversalPattern`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPatternUnavailable`

Re-exported from [`parrot.knowledge.ontology.exceptions.TraversalPatternUnavailable`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `UpsertResult`

Re-exported from [`parrot.knowledge.ontology.graph_store.UpsertResult`](API-Reference-parrot.knowledge.ontology.graph_store).
