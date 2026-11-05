# parrot_tools.metadata

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/metadata.py)

Metadata tool for describing DataFrame schemas to the LLM.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Class `MetadataTool`

Expose DataFrame metadata with comprehensive EDA capabilities.

Provides:
- DataFrame schemas (columns, dtypes, shapes)
- EDA summaries (row counts, column types, missing values, memory usage)
- Sample rows for quick data inspection
- Detailed column statistics (optional)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata` | `Optional[Dict[str, Dict[str, Any]]]` | `None` | Pre-computed metadata dictionary |
| `alias_map` | `Optional[Dict[str, str]]` | `None` | Mapping of DataFrame names to standardized aliases (df1, df2, etc.) |
| `dataframes` | `Optional[Dict[str, pd.DataFrame]]` | `None` | Reference to actual DataFrames for dynamic EDA generation |
| `**kwargs` |  | `{}` | Additional tool configuration |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `metadata` | `Dict[str, Dict[str, Any]]` |  |
| `alias_map` | `Dict[str, str]` |  |
| `dataframes` | `Dict[str, pd.DataFrame]` |  |

### Method `MetadataTool.update_metadata`

Update the internal metadata dictionary, alias map, and dataframes.

`update_metadata(metadata: Dict[str, Dict[str, Any]], alias_map: Optional[Dict[str, str]] = None, dataframes: Optional[Dict[str, pd.DataFrame]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata` | `Dict[str, Dict[str, Any]]` |  | New metadata dictionary |
| `alias_map` | `Optional[Dict[str, str]]` | `None` | New alias mapping |
| `dataframes` | `Optional[Dict[str, pd.DataFrame]]` | `None` | New DataFrame references |

## Class `MetadataToolArgs`

Arguments for the MetadataTool.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dataframe` | `Optional[str]` |  |
| `include_eda` | `bool` |  |
| `include_samples` | `bool` |  |
| `include_column_stats` | `bool` |  |
| `column` | `str \| None` |  |

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
