# parrot.tools.databasequery.sources.oracle

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/tools/databasequery/sources/oracle.py)

Oracle database source for DatabaseToolkit.

Implements ``AbstractDatabaseSource`` for Oracle Database using the asyncdb
``oracle`` driver. Queries ``ALL_TAB_COLUMNS`` for metadata discovery.
Inherits SQL validation from the base class via ``sqlglot_dialect = "oracle"``.

Part of FEAT-062 — DatabaseToolkit.

## Alias `AbstractDatabaseSource`

Re-exported from [`parrot.tools.databasequery.base.AbstractDatabaseSource`](API-Reference-parrot.tools.databasequery.base).

## Alias `ColumnMeta`

Re-exported from [`parrot.tools.databasequery.base.ColumnMeta`](API-Reference-parrot.tools.databasequery.base).

## Alias `MetadataResult`

Re-exported from [`parrot.tools.databasequery.base.MetadataResult`](API-Reference-parrot.tools.databasequery.base).

## Class `OracleSource`

Oracle Database source.

Uses the asyncdb ``oracle`` driver. Validates queries with the
``oracle`` sqlglot dialect. Discovers schema via ALL_TAB_COLUMNS.

### Method `OracleSource.get_default_credentials`

Return default Oracle credentials from environment variables.

Reads ``ORACLE_HOST``, ``ORACLE_PORT``, ``ORACLE_SERVICE_NAME``,
``ORACLE_USER``, ``ORACLE_PASSWORD`` from navconfig via the
expanded interface function.

`get_default_credentials() -> dict[str, Any]`

Returns: `dict[str, Any]` — Dict with Oracle connection parameters, or empty dict if no env vars are configured.

### Method `OracleSource.get_metadata`

Discover Oracle schema via ALL_TAB_COLUMNS.

`get_metadata(credentials: dict[str, Any], tables: list[str] | None = None) -> MetadataResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials (``schema`` key for owner). |
| `tables` | `list[str] \| None` | `None` | Optional list of specific table names to inspect. |

Returns: `MetadataResult` — MetadataResult with table and column metadata.

### Method `OracleSource.query`

Execute an Oracle SQL query and return all results.

`query(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> QueryResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | Oracle SQL query string. |
| `params` | `dict[str, Any] \| None` | `None` | Optional query parameters (named bind variables). |

Returns: `QueryResult` — QueryResult with rows and execution metadata.

### Method `OracleSource.query_row`

Execute an Oracle SQL query and return the first row.

`query_row(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> RowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | Oracle SQL query string. |
| `params` | `dict[str, Any] \| None` | `None` | Optional query parameters. |

Returns: `RowResult` — RowResult with a single row or found=False.

## Alias `QueryResult`

Re-exported from [`parrot.tools.databasequery.base.QueryResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `RowResult`

Re-exported from [`parrot.tools.databasequery.base.RowResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `TableMeta`

Re-exported from [`parrot.tools.databasequery.base.TableMeta`](API-Reference-parrot.tools.databasequery.base).

## Alias `register_source`

Re-exported from [`parrot.tools.databasequery.sources.register_source`](API-Reference-parrot.tools.databasequery.sources).
