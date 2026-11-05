# parrot_tools.edareport

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/edareport.py)

EDA Report Tool - Comprehensive profiling using ydata_profiling (formerly pandas_profiling).

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Class `EdaReportArgs`

Arguments schema for EDA Report generation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dataframe` | `Any` |  | Pandas DataFrame to profile and analyze |
| `filename` | `Optional[str]` | `None` | Optional filename to save the EDA report (without extension) |
| `title` | `str` | `'EDA Profiling Report'` | Title for the profiling report |
| `df_name` | `str` | `'DataFrame'` | Name to use for the dataset in the report |
| `minimal` | `bool` | `False` | Set to True for faster, less detailed reports |
| `explorative` | `bool` | `True` | Set to True for detailed explorative analysis with correlations and interactions |
| `sample_size` | `Optional[int]` | `None` | Limit analysis to a sample of the data (None for full dataset) |
| `dark_mode` | `bool` | `False` | Enable dark mode theme for the report |
| `orange_mode` | `bool` | `False` | Enable orange theme for the report |
| `correlations` | `bool` | `True` | Include correlation analysis |
| `missing_diagrams` | `bool` | `True` | Include missing value diagrams |
| `duplicates` | `bool` | `True` | Include duplicate analysis |
| `interactions` | `bool` | `True` | Include variable interactions analysis |

## Class `EdaReportPresets`

Predefined configuration presets for different use cases.

## Class `EdaReportTool`

Tool for generating comprehensive EDA reports using ydata_profiling.

This tool creates detailed profiling reports with statistics, visualizations,
correlations, missing value analysis, and data quality insights.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `return_direct` | `bool` |  |

### Method `EdaReportTool.apply_preset`

Apply a configuration preset.

`apply_preset(preset_name: str, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `preset_name` | `str` |  | Name of the preset ('quick', 'comprehensive', 'correlation', 'quality') |
| `**kwargs` |  | `{}` | Additional arguments to override preset settings |

Returns: `Dict[str, Any]` — Combined configuration dictionary
