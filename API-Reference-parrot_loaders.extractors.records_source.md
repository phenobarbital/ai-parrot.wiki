# parrot_loaders.extractors.records_source

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-loaders/src/parrot_loaders/extractors/records_source.py)

In-memory records data source for structured record extraction.

## Alias `ExtractDataSource`

Re-exported from [`parrot_loaders.extractors.base.ExtractDataSource`](API-Reference-parrot_loaders.extractors.base).

## Alias `ExtractionResult`

Re-exported from [`parrot_loaders.extractors.base.ExtractionResult`](API-Reference-parrot_loaders.extractors.base).

## Class `RecordsDataSource`

Wrap an in-memory list[dict] as a data source.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Human-readable name for logging and reporting. |
| `records` | `list[dict[str, Any]] \| None` | `None` | The in-memory records to serve. |
| `config` | `dict[str, Any] \| None` | `None` | Optional source-specific configuration. |

### Method `RecordsDataSource.extract`

Return the in-memory records, optionally filtered/projected.

`extract(fields: list[str] | None = None, filters: dict[str, Any] | None = None) -> ExtractionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fields` | `list[str] \| None` | `None` | Optional field projection. |
| `filters` | `dict[str, Any] \| None` | `None` | Optional key-value filters. |

Returns: `ExtractionResult` — ExtractionResult wrapping the in-memory records.

### Method `RecordsDataSource.list_fields`

Return keys from first record, or empty list.

`list_fields() -> list[str]`

Returns: `list[str]` — List of field names.
