# parrot.knowledge.wiki.schema.graph_adapters

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/schema/graph_adapters.py)

Bounded PostgreSQL and BigQuery transport adapters for graph snapshots.

Both adapters accept a governed :class:`QueryRequest` whose parameters appear as
``:name`` placeholders and normalize them on the SQLGlot AST (``$N`` for
PostgreSQL, ``@name`` for BigQuery). Authorization happens before this boundary;
freshness, source kind and engine budgets are enforced here again and fail closed.

## Class `BigQueryGraphAdapter`

Use GoogleClient BigQuery v2 calls with explicit job and result budgets.

Freshness is preflight plus postflight over ``tables.get``; BigQuery offers no
atomic precondition, so a DDL change fully reverted between checks is invisible.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection` | `ConnectionSpec` |  |  |
| `limits` | `GraphLimits` |  |  |

### Method `BigQueryGraphAdapter.scan`

Enumerate configured datasets through paginated raw BigQuery responses.

A targeted scan never claims a complete dataset, so it cannot prove deletions.

`scan(targets: tuple[TableRef, ...] | None = None) -> CatalogScan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `targets` | `tuple[TableRef, ...] \| None` | `None` |  |

Returns: `CatalogScan`

### Method `BigQueryGraphAdapter.execute`

Preflight, dry-run, recheck, submit one named job, read pages and postflight.

`execute(request: QueryRequest, expected: GraphSnapshot) -> ExecutionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `QueryRequest` |  |  |
| `expected` | `GraphSnapshot` |  |  |

Returns: `ExecutionResult`

### Method `BigQueryGraphAdapter.sample`

Sample only explicit scalar columns after exact host grants.

`sample(snapshot: GraphSnapshot, policy: SamplePolicy, access: GraphAccess) -> dict[str, list[dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `GraphSnapshot` |  |  |
| `policy` | `SamplePolicy` |  |  |
| `access` | `GraphAccess` |  |  |

Returns: `dict[str, list[dict[str, Any]]]`

### Method `BigQueryGraphAdapter.close`

Cancel owned jobs and close the client.

`close() -> None`

Raises:

- `GraphError` — ``cancel_unconfirmed`` while a job's final state is unknown;
the client is retained and calling ``close`` again retries.

## Alias `CatalogScan`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.CatalogScan`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ColumnFact`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ColumnFact`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ColumnRef`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ColumnRef`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ConnectionSpec`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ConnectionSpec`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `Evidence`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.Evidence`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ExecutionResult`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ExecutionResult`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `FacetStatus`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.FacetStatus`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphAccess`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphAccess`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphError`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphError`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphLimits`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphLimits`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphSnapshot`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphSnapshot`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Class `PgGraphAdapter`

Compose ``PostgresToolkit`` privately for bounded graph operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection` | `ConnectionSpec` |  |  |
| `limits` | `GraphLimits` |  |  |

### Method `PgGraphAdapter.scan`

Enumerate configured schemas with bounded keyset pagination and facets.

A targeted scan never claims a complete schema, so it cannot prove deletions.

`scan(targets: tuple[TableRef, ...] | None = None) -> CatalogScan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `targets` | `tuple[TableRef, ...] \| None` | `None` |  |

Returns: `CatalogScan`

### Method `PgGraphAdapter.execute`

Execute a governed query in one read-only transaction between two freshness checks.

`execute(request: QueryRequest, expected: GraphSnapshot) -> ExecutionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `QueryRequest` |  |  |
| `expected` | `GraphSnapshot` |  |  |

Returns: `ExecutionResult`

### Method `PgGraphAdapter.sample`

Return only explicitly granted scalar columns, or perform no I/O when disabled.

`sample(snapshot: GraphSnapshot, policy: SamplePolicy, access: GraphAccess) -> dict[str, list[dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `GraphSnapshot` |  |  |
| `policy` | `SamplePolicy` |  |  |
| `access` | `GraphAccess` |  |  |

Returns: `dict[str, list[dict[str, Any]]]`

### Method `PgGraphAdapter.close`

Release only the privately composed toolkit; repeated calls are safe.

`close() -> None`

## Alias `PostgresToolkit`

Re-exported from [`parrot.bots.database.toolkits.postgres.PostgresToolkit`](API-Reference-parrot.bots.database.toolkits.postgres).

## Alias `QueryRequest`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.QueryRequest`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `RelationRecord`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.RelationRecord`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `SamplePolicy`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.SamplePolicy`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `TRUSTED_INTERNAL`

Re-exported from [`parrot.datacatalog.models.TRUSTED_INTERNAL`](API-Reference-parrot.datacatalog.models).

## Alias `TableNode`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.TableNode`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `TableRef`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.TableRef`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `encode_column_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.encode_column_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `encode_table_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.encode_table_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `is_cte_reference`

Re-exported from [`parrot.utils.sql_cte.is_cte_reference`](API-Reference-parrot.utils.sql_cte).
