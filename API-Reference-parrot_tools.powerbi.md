# parrot_tools.powerbi

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/powerbi.py)

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Alias `ExportStoreUnavailable`

Re-exported from [`parrot_tools._exports.ExportStoreUnavailable`](ref:parrot_tools._exports).

## Alias `ExportsToStoreMixin`

Re-exported from [`parrot_tools._exports.ExportsToStoreMixin`](ref:parrot_tools._exports).

## Attribute `PBI_SCOPE`

## Attribute `POWERBI_BASE_URL`

## Class `PowerBIDatasetClient`

Client for executing DAX queries against a Power BI dataset.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_id` | `str` |  |  |
| `table_names` | `List[str]` |  |  |
| `group_id` | `Optional[str]` | `None` |  |
| `token` | `Optional[str]` | `None` |  |
| `credential` | `Optional[Any]` | `None` |  |
| `impersonated_user_name` | `Optional[str]` | `None` |  |
| `sample_rows_in_table_info` | `int` | `1` |  |
| `max_attempts` | `int` | `5` |  |
| `base_backoff` | `float` | `0.5` |  |
| `max_backoff` | `float` | `10.0` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `request_url` | `str` |  |

### Method `PowerBIDatasetClient.run`

`run(command: str, timeout: int = 30) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  |  |
| `timeout` | `int` | `30` |  |

Returns: `Dict[str, Any]`

### Method `PowerBIDatasetClient.arun`

`arun(command: str, timeout: int = 30) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  |  |
| `timeout` | `int` | `30` |  |

Returns: `Dict[str, Any]`

### Method `PowerBIDatasetClient.get_table_info`

`get_table_info(tables: Optional[Union[str, List[str]]] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tables` | `Optional[Union[str, List[str]]]` | `None` |  |

Returns: `str`

### Method `PowerBIDatasetClient.aget_table_info`

`aget_table_info(tables: Optional[Union[str, List[str]]] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tables` | `Optional[Union[str, List[str]]]` | `None` |  |

Returns: `str`

## Class `PowerBIQueryArgs`

Arguments for PowerBIQueryTool.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `command` | `Optional[str]` |  |

## Class `PowerBIQueryTool`

Tool for executing DAX queries against a Power BI dataset.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `artifact_store` | `Any` | `None` |  |
| `**kwargs` |  | `{}` |  |

## Class `PowerBITableInfoArgs`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tables` | `Optional[Union[str, List[str]]]` |  |

## Class `PowerBITableInfoTool`

Tool for previewing table info (sample rows) from a Power BI dataset.

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
