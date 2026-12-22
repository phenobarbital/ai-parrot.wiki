# parrot.bots.database.toolkits.influx

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/database/toolkits/influx.py)

InfluxDBToolkit — InfluxDB Flux query support.

Inherits directly from ``DatabaseToolkit`` (not ``SQLToolkit``) since
InfluxDB uses Flux query language, not SQL.

## Alias `CatalogAccessDenied`

Re-exported from [`parrot.datacatalog.models.CatalogAccessDenied`](API-Reference-parrot.datacatalog.models).

## Alias `DatabaseToolkit`

Re-exported from [`parrot.bots.database.toolkits.base.DatabaseToolkit`](API-Reference-parrot.bots.database.toolkits.base).

## Class `InfluxDBToolkit`

InfluxDB toolkit with Flux query language support.

Exposes measurement search, Flux query generation/execution, and
bucket exploration as LLM-callable tools.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  |  |
| `org` | `str` | `'default'` |  |
| `allowed_schemas` | `Optional[List[str]]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `exclude_tools` | `tuple[str, ...]` |  |

### Method `InfluxDBToolkit.search_schema`

Search for InfluxDB measurements matching the search term.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`search_schema(search_term: str, schema_name: Optional[str] = None, limit: int = 10) -> List[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_term` | `str` |  | Measurement name pattern. |
| `schema_name` | `Optional[str]` | `None` | Bucket name (optional). |
| `limit` | `int` | `10` | Maximum results. |

Returns: `List[TableMetadata]` — List of ``TableMetadata`` representing measurements.

Raises:

- `CatalogAccessDenied` — If ``data_catalog`` is not ``TRUSTED_INTERNAL``.

### Method `InfluxDBToolkit.execute_query`

Execute a Flux query.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`execute_query(query: str, limit: int = 1000, timeout: int = 30) -> QueryExecutionResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Flux query string. |
| `limit` | `int` | `1000` | Maximum rows. |
| `timeout` | `int` | `30` | Timeout in seconds. |

Returns: `QueryExecutionResponse` — ``QueryExecutionResponse`` with results.

Raises:

- `CatalogAccessDenied` — If ``data_catalog`` is not ``TRUSTED_INTERNAL``.

### Method `InfluxDBToolkit.search_measurements`

Search for InfluxDB measurements matching *search_term*.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`search_measurements(search_term: str, bucket: Optional[str] = None, limit: int = 10) -> List[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_term` | `str` |  | Pattern to match measurement names. |
| `bucket` | `Optional[str]` | `None` | Restrict to a specific bucket. |
| `limit` | `int` | `10` | Maximum results. |

Returns: `List[TableMetadata]` — List of ``TableMetadata`` representing measurements.

Raises:

- `CatalogAccessDenied` — If ``data_catalog`` is not ``TRUSTED_INTERNAL``.

### Method `InfluxDBToolkit.generate_flux_query`

Generate context for Flux query generation.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`generate_flux_query(natural_language: str, bucket: Optional[str] = None, measurement: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `natural_language` | `str` |  | User's question in plain English. |
| `bucket` | `Optional[str]` | `None` | Target bucket. |
| `measurement` | `Optional[str]` | `None` | Target measurement. |

Returns: `str` — Context string for Flux query generation.

Raises:

- `CatalogAccessDenied` — If ``data_catalog`` is not ``TRUSTED_INTERNAL``.

### Method `InfluxDBToolkit.execute_flux_query`

Execute a Flux query and return results.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`execute_flux_query(query: str, limit: int = 1000, timeout: int = 30) -> QueryExecutionResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Flux query string. |
| `limit` | `int` | `1000` | Max rows. |
| `timeout` | `int` | `30` | Timeout seconds. |

Returns: `QueryExecutionResponse` — ``QueryExecutionResponse``.

Raises:

- `CatalogAccessDenied` — If ``data_catalog`` is not ``TRUSTED_INTERNAL``.

### Method `InfluxDBToolkit.explore_buckets`

List available InfluxDB buckets.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`explore_buckets() -> List[str]`

Returns: `List[str]` — List of bucket names.

Raises:

- `CatalogAccessDenied` — If ``data_catalog`` is not ``TRUSTED_INTERNAL``.

## Alias `QueryExecutionResponse`

Re-exported from [`parrot.bots.database.models.QueryExecutionResponse`](API-Reference-parrot.bots.database.models).

## Alias `TableMetadata`

Re-exported from [`parrot.bots.database.models.TableMetadata`](API-Reference-parrot.bots.database.models).
