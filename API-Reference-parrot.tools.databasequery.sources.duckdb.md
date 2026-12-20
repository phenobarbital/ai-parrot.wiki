# parrot.tools.databasequery.sources.duckdb

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/databasequery/sources/duckdb.py)

DuckDB database source for DatabaseToolkit.

Implements ``AbstractDatabaseSource`` for DuckDB embedded analytical database
using the ``duckdb`` Python API in a worker thread. Queries
``information_schema.columns`` for metadata discovery. Supports both in-process
(file) and in-memory modes. Inherits SQL validation from the base class via
``sqlglot_dialect = "duckdb"``.

Part of FEAT-062 — DatabaseToolkit.

## Alias `AbstractDatabaseSource`

Re-exported from [`parrot.tools.databasequery.base.AbstractDatabaseSource`](API-Reference-parrot.tools.databasequery.base).

## Alias `ColumnMeta`

Re-exported from [`parrot.tools.databasequery.base.ColumnMeta`](API-Reference-parrot.tools.databasequery.base).

## Class `DuckDBSource`

DuckDB embedded analytical database source.

Runs the synchronous ``duckdb`` Python API in a worker thread. Validates
queries with the ``duckdb`` sqlglot dialect. Supports file-based and
in-memory operation. Discovers schema via information_schema.columns.

### Method `DuckDBSource.get_default_credentials`

Return default DuckDB credentials.

`get_default_credentials() -> dict[str, Any]`

Returns: `dict[str, Any]` — Empty dict (DuckDB defaults to in-memory database).

### Method `DuckDBSource.get_metadata`

Discover DuckDB schema via information_schema.columns.

`get_metadata(credentials: dict[str, Any], tables: list[str] | None = None) -> MetadataResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials (``database`` for file path). |
| `tables` | `list[str] \| None` | `None` | Optional list of specific table names to inspect. |

Returns: `MetadataResult` — MetadataResult with table and column metadata.

### Method `DuckDBSource.query`

Execute a DuckDB SQL query and return all results.

`query(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> QueryResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | DuckDB SQL query string. |
| `params` | `dict[str, Any] \| None` | `None` | Optional query parameters. |

Returns: `QueryResult` — QueryResult with rows and execution metadata.

### Method `DuckDBSource.query_row`

Execute a DuckDB SQL query and return the first row.

`query_row(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> RowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | DuckDB SQL query string. |
| `params` | `dict[str, Any] \| None` | `None` | Optional query parameters. |

Returns: `RowResult` — RowResult with a single row or found=False.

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
