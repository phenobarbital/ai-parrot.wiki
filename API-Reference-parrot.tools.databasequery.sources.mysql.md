# parrot.tools.databasequery.sources.mysql

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/tools/databasequery/sources/mysql.py)

MySQL database source for DatabaseToolkit.

Implements ``AbstractDatabaseSource`` for MySQL/MariaDB using the asyncdb ``mysql``
driver. Queries ``information_schema`` for metadata discovery.
Inherits SQL validation from the base class via ``sqlglot_dialect = "mysql"``.

Part of FEAT-062 — DatabaseToolkit.

## Alias `AbstractDatabaseSource`

Re-exported from [`parrot.tools.databasequery.base.AbstractDatabaseSource`](API-Reference-parrot.tools.databasequery.base).

## Alias `ColumnMeta`

Re-exported from [`parrot.tools.databasequery.base.ColumnMeta`](API-Reference-parrot.tools.databasequery.base).

## Alias `MetadataResult`

Re-exported from [`parrot.tools.databasequery.base.MetadataResult`](API-Reference-parrot.tools.databasequery.base).

## Class `MySQLSource`

MySQL/MariaDB database source.

Uses the asyncdb ``mysql`` driver. Validates queries with the
``mysql`` sqlglot dialect. Discovers schema via ``information_schema``.

### Method `MySQLSource.get_default_credentials`

Return default MySQL credentials from environment variables.

Reads ``MYSQL_HOST``, ``MYSQL_PORT``, ``MYSQL_DATABASE``,
``MYSQL_USER``, ``MYSQL_PASSWORD`` from navconfig via the
expanded interface function.

`get_default_credentials() -> dict[str, Any]`

Returns: `dict[str, Any]` — Dict with MySQL connection parameters, or empty dict if no env vars are configured.

### Method `MySQLSource.get_metadata`

Discover MySQL schema via information_schema.

`get_metadata(credentials: dict[str, Any], tables: list[str] | None = None) -> MetadataResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `tables` | `list[str] \| None` | `None` | Optional list of specific table names to inspect. |

Returns: `MetadataResult` — MetadataResult with table and column metadata.

### Method `MySQLSource.query`

Execute a SQL query and return all results.

`query(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> QueryResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | SQL query string. |
| `params` | `dict[str, Any] \| None` | `None` | Optional query parameters. |

Returns: `QueryResult` — QueryResult with rows and execution metadata.

### Method `MySQLSource.query_row`

Execute a SQL query and return the first row.

`query_row(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> RowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | SQL query string. |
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
