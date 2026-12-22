# parrot.tools.databasequery.sources.postgres

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/databasequery/sources/postgres.py)

PostgreSQL database source for DatabaseToolkit.

Implements ``AbstractDatabaseSource`` for PostgreSQL using the asyncdb ``pg`` driver.
Queries ``information_schema`` for metadata discovery.
Inherits SQL validation from the base class via ``sqlglot_dialect = "postgres"``.

Part of FEAT-062 — DatabaseToolkit.

## Alias `AbstractDatabaseSource`

Re-exported from [`parrot.tools.databasequery.base.AbstractDatabaseSource`](API-Reference-parrot.tools.databasequery.base).

## Alias `ColumnMeta`

Re-exported from [`parrot.tools.databasequery.base.ColumnMeta`](API-Reference-parrot.tools.databasequery.base).

## Alias `MetadataResult`

Re-exported from [`parrot.tools.databasequery.base.MetadataResult`](API-Reference-parrot.tools.databasequery.base).

## Class `PostgresSource`

PostgreSQL database source.

Uses the asyncdb ``pg`` driver. Validates queries with the
``postgres`` sqlglot dialect. Discovers schema via ``information_schema``.

### Method `PostgresSource.get_default_credentials`

Return default PostgreSQL credentials from environment variables.

Delegates to ``parrot.interfaces.database.get_default_credentials("pg")``
which reads ``PG_HOST``, ``PG_PORT``, ``PG_DATABASE``, ``PG_USER``,
``PG_PWD``/``PG_PASSWORD`` from navconfig, and optionally includes a
``dsn`` key from ``querysource.conf.default_dsn``.

`get_default_credentials() -> dict[str, Any]`

Returns: `dict[str, Any]` — Dict with PostgreSQL connection parameters. May include ``host``, ``port``, ``database``, ``user``, ``password``, and ``dsn`` keys. Empty dict if no credentials are configured.

### Method `PostgresSource.get_metadata`

Discover PostgreSQL schema via information_schema.

`get_metadata(credentials: dict[str, Any], tables: list[str] | None = None) -> MetadataResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials (``dsn`` or ``params``). |
| `tables` | `list[str] \| None` | `None` | Optional list of specific table names to inspect. Accepts plain names (``'users'``) or schema-qualified names (``'public.users'``).  When omitted, returns metadata for up to ``MAX_UNFILTERED_TABLES`` tables/views. |

Returns: `MetadataResult` — MetadataResult with table and column metadata.

### Method `PostgresSource.query`

Execute a SQL query and return all results.

`query(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> QueryResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | SQL query string. |
| `params` | `dict[str, Any] \| None` | `None` | Optional query parameters (positional or named). |

Returns: `QueryResult` — QueryResult with rows and execution metadata.

### Method `PostgresSource.query_row`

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
