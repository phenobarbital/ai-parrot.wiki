# parrot.tools.databasequery.sources.clickhouse

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/databasequery/sources/clickhouse.py)

ClickHouse database source for DatabaseToolkit.

Implements ``AbstractDatabaseSource`` for ClickHouse OLAP database using the
asyncdb ``clickhouse`` driver. Queries ``system.columns`` for metadata discovery.
Inherits SQL validation from the base class via ``sqlglot_dialect = "clickhouse"``.

Part of FEAT-062 — DatabaseToolkit.

## Alias `AbstractDatabaseSource`

Re-exported from [`parrot.tools.databasequery.base.AbstractDatabaseSource`](API-Reference-parrot.tools.databasequery.base).

## Class `ClickHouseSource`

ClickHouse OLAP database source.

Uses the asyncdb ``clickhouse`` driver. Validates queries with the
``clickhouse`` sqlglot dialect. Discovers schema via system.columns.

### Method `ClickHouseSource.get_default_credentials`

Return default ClickHouse credentials from environment variables.

Reads ``CLICKHOUSE_HOST``, ``CLICKHOUSE_PORT``, ``CLICKHOUSE_DATABASE``,
``CLICKHOUSE_USER``, ``CLICKHOUSE_PASSWORD`` from navconfig via the
expanded interface function.

`get_default_credentials() -> dict[str, Any]`

Returns: `dict[str, Any]` — Dict with ClickHouse connection parameters, or empty dict if no env vars are configured.

### Method `ClickHouseSource.get_metadata`

Discover ClickHouse schema via system.columns.

`get_metadata(credentials: dict[str, Any], tables: list[str] | None = None) -> MetadataResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials (``database`` key for DB name). |
| `tables` | `list[str] \| None` | `None` | Optional list of specific table names to inspect. |

Returns: `MetadataResult` — MetadataResult with table and column metadata.

### Method `ClickHouseSource.query`

Execute a ClickHouse SQL query and return all results.

`query(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> QueryResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | ClickHouse SQL query string. |
| `params` | `dict[str, Any] \| None` | `None` | Optional query parameters. |

Returns: `QueryResult` — QueryResult with rows and execution metadata.

### Method `ClickHouseSource.query_row`

Execute a ClickHouse SQL query and return the first row.

`query_row(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> RowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | ClickHouse SQL query string. |
| `params` | `dict[str, Any] \| None` | `None` | Optional query parameters. |

Returns: `RowResult` — RowResult with a single row or found=False.

## Alias `ColumnMeta`

Re-exported from [`parrot.tools.databasequery.base.ColumnMeta`](API-Reference-parrot.tools.databasequery.base).

## Alias `MetadataResult`

Re-exported from [`parrot.tools.databasequery.base.MetadataResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `QueryResult`

Re-exported from [`parrot.tools.databasequery.base.QueryResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `RowResult`

Re-exported from [`parrot.tools.databasequery.base.RowResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `TableMeta`

Re-exported from [`parrot.tools.databasequery.base.TableMeta`](API-Reference-parrot.tools.databasequery.base).

## Alias `register_source`

Re-exported from [`parrot.tools.databasequery.sources.register_source`](API-Reference-parrot.tools.databasequery.sources).
