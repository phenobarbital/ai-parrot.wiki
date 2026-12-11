# parrot.knowledge.wiki.schema.graph_runtime

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/schema/graph_runtime.py)

Authorized retrieval, SQL validation, and graph query execution.

## Alias `BigQueryGraphAdapter`

Re-exported from [`parrot.knowledge.wiki.schema.graph_adapters.BigQueryGraphAdapter`](API-Reference-parrot.knowledge.wiki.schema.graph_adapters).

## Alias `ColumnRef`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ColumnRef`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ConnectionSpec`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ConnectionSpec`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ExecutionResult`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ExecutionResult`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphAccess`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphAccess`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphContext`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphContext`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphError`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphError`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphLimits`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphLimits`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Class `GraphQueryRuntime`

Single fail-closed boundary for graph retrieval, validation, and execution.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `SchemaStore` |  |  |
| `connections` | `tuple[ConnectionSpec, ...]` |  |  |
| `limits` | `GraphLimits` |  |  |
| `access_provider` | `Callable[[], Awaitable[GraphAccess]]` |  |  |

### Method `GraphQueryRuntime.context`

Reauthorize a filtered snapshot; never build a graph on first use.

`context(request: RetrievalRequest) -> GraphContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `RetrievalRequest` |  |  |

Returns: `GraphContext`

### Method `GraphQueryRuntime.describe`

Reauthorize structure and return no sampled data.

`describe(table_id: str) -> TableNode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table_id` | `str` |  |  |

Returns: `TableNode`

### Method `GraphQueryRuntime.validate`

Return an informational report; execution always repeats every check.

`validate(request: QueryRequest) -> ValidationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `QueryRequest` |  |  |

Returns: `ValidationReport`

### Method `GraphQueryRuntime.execute`

Revalidate policy and freshness before execution and before releasing rows.

`execute(request: QueryRequest) -> ExecutionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `QueryRequest` |  |  |

Returns: `ExecutionResult`

### Method `GraphQueryRuntime.close`

Stop admitting work, close every owned adapter, and keep uncertain-job evidence retryable.

`close() -> None`

## Alias `GraphRetriever`

Re-exported from [`parrot.knowledge.wiki.schema.graph_retrieval.GraphRetriever`](API-Reference-parrot.knowledge.wiki.schema.graph_retrieval).

## Alias `GraphSnapshot`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphSnapshot`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `PgGraphAdapter`

Re-exported from [`parrot.knowledge.wiki.schema.graph_adapters.PgGraphAdapter`](API-Reference-parrot.knowledge.wiki.schema.graph_adapters).

## Alias `QueryRequest`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.QueryRequest`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `RelationRecord`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.RelationRecord`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `RetrievalRequest`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.RetrievalRequest`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `SchemaStore`

Re-exported from [`parrot.knowledge.wiki.schema.store.SchemaStore`](API-Reference-parrot.knowledge.wiki.schema.store).

## Alias `SqlAnalysis`

Re-exported from [`parrot.security.sql_analysis.SqlAnalysis`](API-Reference-parrot.security.sql_analysis).

## Alias `SqlAnalysisError`

Re-exported from [`parrot.security.sql_analysis.SqlAnalysisError`](API-Reference-parrot.security.sql_analysis).

## Alias `TableNode`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.TableNode`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ValidationReport`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ValidationReport`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `analyze_sql`

Re-exported from [`parrot.security.sql_analysis.analyze_sql`](API-Reference-parrot.security.sql_analysis).

## Alias `decode_table_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.decode_table_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `encode_column_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.encode_column_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `encode_table_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.encode_table_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).
