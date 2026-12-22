# parrot.tools.dataset_manager.sources.smartsheet

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/tools/dataset_manager/sources/smartsheet.py)

Smartsheet DataSource implementation.

## Alias `DataSource`

Re-exported from [`parrot.tools.dataset_manager.sources.base.DataSource`](API-Reference-parrot.tools.dataset_manager.sources.base).

## Class `SmartsheetSource`

Datasource backed by a Smartsheet sheet.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sheet_id` | `str` |  |  |
| `access_token` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `cache_key` | `str` |  |

### Method `SmartsheetSource.describe`

`describe() -> str`

Returns: `str`

### Method `SmartsheetSource.prefetch_schema`

`prefetch_schema() -> Dict[str, str]`

Returns: `Dict[str, str]`

### Method `SmartsheetSource.fetch`

`fetch(**params) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**params` |  | `{}` |  |

Returns: `pd.DataFrame`
