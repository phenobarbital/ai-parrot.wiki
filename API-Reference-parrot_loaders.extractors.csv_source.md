# parrot_loaders.extractors.csv_source

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-loaders/src/parrot_loaders/extractors/csv_source.py)

CSV data source for structured record extraction.

## Class `CSVDataSource`

Extract structured records from CSV files.

### Method `CSVDataSource.extract`

Read CSV and return each row as an ExtractedRecord.

`extract(fields: list[str] | None = None, filters: dict[str, Any] | None = None) -> ExtractionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fields` | `list[str] \| None` | `None` | Optional field projection (only these columns returned). |
| `filters` | `dict[str, Any] \| None` | `None` | Optional key-value filters applied in-memory. |

Returns: `ExtractionResult` — ExtractionResult with CSV rows as records.

### Method `CSVDataSource.list_fields`

Read only the header row to get column names.

`list_fields() -> list[str]`

Returns: `list[str]` — List of column header strings.

## Alias `ExtractDataSource`

Re-exported from [`parrot_loaders.extractors.base.ExtractDataSource`](API-Reference-parrot_loaders.extractors.base).

## Alias `ExtractionResult`

Re-exported from [`parrot_loaders.extractors.base.ExtractionResult`](API-Reference-parrot_loaders.extractors.base).
