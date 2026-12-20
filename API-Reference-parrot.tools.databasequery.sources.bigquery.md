# parrot.tools.databasequery.sources.bigquery

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/databasequery/sources/bigquery.py)

BigQuery database source for DatabaseToolkit.

Implements ``AbstractDatabaseSource`` for Google BigQuery using the asyncdb
``bigquery`` driver. Queries ``INFORMATION_SCHEMA.COLUMNS`` for metadata.
Inherits SQL validation from the base class via ``sqlglot_dialect = "bigquery"``.

Part of FEAT-062 — DatabaseToolkit.

## Alias `AbstractDatabaseSource`

Re-exported from [`parrot.tools.databasequery.base.AbstractDatabaseSource`](API-Reference-parrot.tools.databasequery.base).

## Class `BigQuerySource`

Google BigQuery database source.

Uses the asyncdb ``bigquery`` driver. Validates queries with the
``bigquery`` sqlglot dialect. Discovers schema via INFORMATION_SCHEMA.

### Method `BigQuerySource.get_default_credentials`

Return default BigQuery credentials from environment variables.

Reads ``BIGQUERY_CREDENTIALS``/``BIGQUERY_CREDENTIALS_PATH`` and
``BIGQUERY_PROJECT_ID`` from navconfig via the expanded interface.

`get_default_credentials() -> dict[str, Any]`

Returns: `dict[str, Any]` — Dict with ``credentials`` (Path) and ``project_id`` keys, or empty dict if no env vars are configured.

### Method `BigQuerySource.get_metadata`

Discover BigQuery schema via INFORMATION_SCHEMA.COLUMNS.

`get_metadata(credentials: dict[str, Any], tables: list[str] | None = None) -> MetadataResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials (project, dataset, etc.). |
| `tables` | `list[str] \| None` | `None` | Optional list of specific table names to inspect. |

Returns: `MetadataResult` — MetadataResult with table and column metadata.

### Method `BigQuerySource.query`

Execute a BigQuery SQL query and return all results.

`query(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> QueryResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | BigQuery SQL query string. |
| `params` | `dict[str, Any] \| None` | `None` | Optional query parameters. |

Returns: `QueryResult` — QueryResult with rows and execution metadata.

### Method `BigQuerySource.query_row`

Execute a BigQuery SQL query and return the first row.

`query_row(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> RowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | BigQuery SQL query string. |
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
