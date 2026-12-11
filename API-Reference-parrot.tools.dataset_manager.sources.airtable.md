# parrot.tools.dataset_manager.sources.airtable

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/tools/dataset_manager/sources/airtable.py)

Airtable DataSource implementation.

## Class `AirtableSource`

Datasource backed by an Airtable table.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_id` | `str` |  |  |
| `table` | `str` |  |  |
| `api_key` | `Optional[str]` | `None` |  |
| `view` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `cache_key` | `str` |  |

### Method `AirtableSource.describe`

`describe() -> str`

Returns: `str`

### Method `AirtableSource.prefetch_schema`

`prefetch_schema() -> Dict[str, str]`

Returns: `Dict[str, str]`

### Method `AirtableSource.fetch`

`fetch(max_records: Optional[int] = None, **params) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_records` | `Optional[int]` | `None` |  |
| `**params` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `DataSource`

Re-exported from [`parrot.tools.dataset_manager.sources.base.DataSource`](API-Reference-parrot.tools.dataset_manager.sources.base).
