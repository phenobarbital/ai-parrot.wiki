# parrot.tools.databasequery.sources.influx

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/tools/databasequery/sources/influx.py)

InfluxDB time-series database source for DatabaseToolkit.

Implements ``AbstractDatabaseSource`` for InfluxDB using the asyncdb ``influx``
driver with Flux query language. Overrides ``validate_query()`` with Flux
pattern-based validation. Discovers schema by listing buckets and field keys.

Part of FEAT-062 — DatabaseToolkit.

## Alias `AbstractDatabaseSource`

Re-exported from [`parrot.tools.databasequery.base.AbstractDatabaseSource`](API-Reference-parrot.tools.databasequery.base).

## Alias `ColumnMeta`

Re-exported from [`parrot.tools.databasequery.base.ColumnMeta`](API-Reference-parrot.tools.databasequery.base).

## Class `InfluxSource`

InfluxDB time-series database source.

Uses Flux query language (InfluxDB v2+). Validates queries by checking
for the required ``from(bucket:...)`` clause. Discovers schema by
listing buckets and field keys.

### Method `InfluxSource.get_default_credentials`

Return default InfluxDB credentials from environment variables.

Reads ``INFLUX_HOST``, ``INFLUX_PORT``, ``INFLUX_DATABASE``,
``INFLUX_USERNAME``, ``INFLUX_PASSWORD``, ``INFLUX_ORG`` from
navconfig, and ``INFLUX_TOKEN`` from ``querysource.conf`` (with
navconfig fallback) via the expanded interface function.

`get_default_credentials() -> dict[str, Any]`

Returns: `dict[str, Any]` — Dict with InfluxDB connection parameters, or empty dict if no env vars are configured.

### Method `InfluxSource.test_connection`

Test InfluxDB connectivity using the ``buckets()`` Flux query.

Overrides the base class ``SELECT 1`` default because InfluxDB uses
Flux, not SQL. Executes ``buckets()`` — a lightweight Flux system
query — to verify connectivity.

`test_connection(credentials: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials (token, org, url). |

Returns: `bool` — ``True`` if the ``buckets()`` query succeeds, ``False`` on any exception. Never raises.

### Method `InfluxSource.validate_query`

Validate a Flux query string.

A valid Flux query must contain a ``from(bucket:...)`` clause.
This is a lightweight pattern-match validation (no full Flux parser).

`validate_query(query: str) -> ValidationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Flux query string. |

Returns: `ValidationResult` — ValidationResult with dialect ``"flux"``.

### Method `InfluxSource.get_metadata`

Discover InfluxDB schema: buckets as tables, field keys as columns.

Uses Flux ``buckets()`` to list buckets and ``schema.fieldKeys()``
to discover field keys for each bucket.

`get_metadata(credentials: dict[str, Any], tables: list[str] | None = None) -> MetadataResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials (token, org, url). |
| `tables` | `list[str] \| None` | `None` | Optional list of bucket names to inspect. |

Returns: `MetadataResult` — MetadataResult with buckets as TableMeta and field keys as ColumnMeta.

### Method `InfluxSource.query`

Execute a Flux query and return all results.

`query(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> QueryResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials (token, org, url). |
| `sql` | `str` |  | Flux query string. |
| `params` | `dict[str, Any] \| None` | `None` | Ignored (Flux queries are self-contained). |

Returns: `QueryResult` — QueryResult with records and execution metadata.

### Method `InfluxSource.query_row`

Execute a Flux query and return the first record.

`query_row(credentials: dict[str, Any], sql: str, params: dict[str, Any] | None = None) -> RowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict[str, Any]` |  | Connection credentials. |
| `sql` | `str` |  | Flux query string. |
| `params` | `dict[str, Any] \| None` | `None` | Ignored for Flux queries. |

Returns: `RowResult` — RowResult with the first record or found=False.

## Alias `MetadataResult`

Re-exported from [`parrot.tools.databasequery.base.MetadataResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `QueryResult`

Re-exported from [`parrot.tools.databasequery.base.QueryResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `RowResult`

Re-exported from [`parrot.tools.databasequery.base.RowResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `TableMeta`

Re-exported from [`parrot.tools.databasequery.base.TableMeta`](API-Reference-parrot.tools.databasequery.base).

## Alias `ValidationResult`

Re-exported from [`parrot.tools.databasequery.base.ValidationResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `register_source`

Re-exported from [`parrot.tools.databasequery.sources.register_source`](API-Reference-parrot.tools.databasequery.sources).
