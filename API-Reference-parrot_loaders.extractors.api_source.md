# parrot_loaders.extractors.api_source

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-loaders/src/parrot_loaders/extractors/api_source.py)

REST API data source for structured record extraction.

## Class `APIDataSource`

Base class for REST API data extraction.

Subclass this for specific APIs (Workday, Jira, etc.). Handles pagination,
authentication, and rate limiting.

### Method `APIDataSource.extract`

Paginated extraction from the API.

`extract(fields: list[str] | None = None, filters: dict[str, Any] | None = None) -> ExtractionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fields` | `list[str] \| None` | `None` | Optional field projection (applied post-fetch). |
| `filters` | `dict[str, Any] \| None` | `None` | Optional filters (passed to _build_request). |

Returns: `ExtractionResult` — ExtractionResult with all paginated records.

### Method `APIDataSource.list_fields`

Fetch first page and return keys from first record.

`list_fields() -> list[str]`

Returns: `list[str]` — List of field names from first record.

## Alias `ExtractDataSource`

Re-exported from [`parrot_loaders.extractors.base.ExtractDataSource`](API-Reference-parrot_loaders.extractors.base).

## Alias `ExtractionResult`

Re-exported from [`parrot_loaders.extractors.base.ExtractionResult`](API-Reference-parrot_loaders.extractors.base).
