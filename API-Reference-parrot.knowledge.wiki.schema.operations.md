# parrot.knowledge.wiki.schema.operations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/schema/operations.py)

Framework-free schema-plane operations (FEAT-540 M3).

## Alias `OperationResult`

Re-exported from [`parrot.knowledge.wiki.operations.OperationResult`](API-Reference-parrot.knowledge.wiki.operations).

## Class `SchemaLookupInput`

Arguments for ``wiki_schema_lookup``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` |  | table:<origin>/<schema>.<table>, bare <origin>:<schema>.<table>, or <schema>.<table> |

## Class `SchemaNeighborsInput`

Arguments for ``wiki_schema_neighbors``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` |  | Table reference (same forms as lookup) |
| `depth` | `int` | `1` |  |

## Class `SchemaSearchInput`

Arguments for ``wiki_schema_search``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Words to match in table names, column names and comments |
| `limit` | `int` | `20` |  |

## Class `SchemaSourcesInput`

Arguments for ``wiki_schema_sources``.

## Function `op_schema_lookup`

Look up one schema table without database introspection.

`op_schema_lookup(store: Any, params: SchemaLookupInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
| `params` | `SchemaLookupInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_schema_neighbors`

Return foreign-key paths from a table.

`op_schema_neighbors(store: Any, params: SchemaNeighborsInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
| `params` | `SchemaNeighborsInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_schema_search`

Search stored schema records.

`op_schema_search(store: Any, params: SchemaSearchInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
| `params` | `SchemaSearchInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_schema_sources`

List configured schema sources without resolving their DSNs.

`op_schema_sources(store: Any, params: SchemaSourcesInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
| `params` | `SchemaSourcesInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`
