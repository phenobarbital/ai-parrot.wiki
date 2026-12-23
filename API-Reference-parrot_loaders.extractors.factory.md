# parrot_loaders.extractors.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-loaders/src/parrot_loaders/extractors/factory.py)

Factory for resolving source names to ExtractDataSource implementations.

## Alias `CSVDataSource`

Re-exported from [`parrot_loaders.extractors.csv_source.CSVDataSource`](API-Reference-parrot_loaders.extractors.csv_source).

## Class `DataSourceFactory`

Resolve source names to ExtractDataSource implementations.

Built-in types: csv, json, sql, records.
Custom API sources can be registered via ``register_api_source()``.

### Method `DataSourceFactory.register_api_source`

Register a custom API data source implementation.

`register_api_source(name: str, source_cls: type[ExtractDataSource]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Source type name (e.g. "workday", "jira"). |
| `source_cls` | `type[ExtractDataSource]` |  | ExtractDataSource subclass to use. |

### Method `DataSourceFactory.get`

Resolve a source name to an ExtractDataSource instance.

`get(source_name: str, source_config: dict[str, Any] | None = None) -> ExtractDataSource`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_name` | `str` |  | Name of the data source. |
| `source_config` | `dict[str, Any] \| None` | `None` | Configuration dict for the source. The ``type`` key determines which implementation to use; falls back to ``source_name`` if ``type`` is not present. |

Returns: `ExtractDataSource` — An instantiated ExtractDataSource.

Raises:

- `UnknownDataSourceError` — If the source type cannot be resolved.

## Alias `ExtractDataSource`

Re-exported from [`parrot_loaders.extractors.base.ExtractDataSource`](API-Reference-parrot_loaders.extractors.base).

## Alias `JSONDataSource`

Re-exported from [`parrot_loaders.extractors.json_source.JSONDataSource`](API-Reference-parrot_loaders.extractors.json_source).

## Alias `RecordsDataSource`

Re-exported from [`parrot_loaders.extractors.records_source.RecordsDataSource`](API-Reference-parrot_loaders.extractors.records_source).

## Alias `SQLDataSource`

Re-exported from [`parrot_loaders.extractors.sql_source.SQLDataSource`](API-Reference-parrot_loaders.extractors.sql_source).
