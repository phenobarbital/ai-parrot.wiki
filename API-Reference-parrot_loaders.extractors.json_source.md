# parrot_loaders.extractors.json_source

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-loaders/src/parrot_loaders/extractors/json_source.py)

JSON data source for structured record extraction.

## Alias `ExtractDataSource`

Re-exported from [`parrot_loaders.extractors.base.ExtractDataSource`](API-Reference-parrot_loaders.extractors.base).

## Alias `ExtractionResult`

Re-exported from [`parrot_loaders.extractors.base.ExtractionResult`](API-Reference-parrot_loaders.extractors.base).

## Class `JSONDataSource`

Extract structured records from JSON files or arrays.

### Method `JSONDataSource.extract`

Parse JSON and extract records from the configured path.

`extract(fields: list[str] | None = None, filters: dict[str, Any] | None = None) -> ExtractionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fields` | `list[str] \| None` | `None` | Optional field projection. |
| `filters` | `dict[str, Any] \| None` | `None` | Optional key-value filters applied in-memory. |

Returns: `ExtractionResult` — ExtractionResult with JSON records.

### Method `JSONDataSource.list_fields`

Load first record and return its keys.

`list_fields() -> list[str]`

Returns: `list[str]` — List of field names from the first record.
