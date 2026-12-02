# parrot_tools.csv_export

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/csv_export.py)

CSV Export Tool - Export DataFrames and structured data to CSV format.

This tool provides functionality to export pandas DataFrames, lists of dictionaries,
or JSON data to CSV files with various formatting options.

## Alias `AbstractDocumentTool`

Re-exported from [`parrot_tools.document.AbstractDocumentTool`](API-Reference-parrot_tools.document).

## Class `CSVExportArgs`

Arguments schema for CSV export.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `content` | `Union[pd.DataFrame, List[Dict[str, Any]], str]` |  |
| `delimiter` | `str` |  |
| `encoding` | `str` |  |
| `include_header` | `bool` |  |
| `include_index` | `bool` |  |
| `quoting` | `Literal['minimal', 'all', 'none', 'nonnumeric']` |  |
| `quote_char` | `str` |  |
| `escape_char` | `Optional[str]` |  |
| `date_format` | `Optional[str]` |  |
| `float_format` | `Optional[str]` |  |
| `na_rep` | `str` |  |
| `columns` | `Optional[List[str]]` |  |
| `line_terminator` | `Optional[str]` |  |

### Method `CSVExportArgs.validate_content`

Validate that content is not empty.

`validate_content(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `CSVExportArgs.validate_delimiter`

Validate delimiter is a single character.

`validate_delimiter(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `CSVExportArgs.validate_quote_char`

Validate quote_char is a single character.

`validate_quote_char(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

## Class `CSVExportTool`

CSV Export Tool for exporting structured data to CSV files.

This tool exports pandas DataFrames, lists of dictionaries, or JSON data
to CSV files with configurable formatting options.

Features:
- Export DataFrames to CSV with custom delimiters
- Support for various encodings (UTF-8, Latin-1, etc.)
- Configurable quoting behavior
- Date and float formatting options
- Column selection and filtering
- Missing value representation
- BOM support for Excel compatibility

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `default_encoding` | `str` | `'utf-8'` | Default file encoding |
| `default_delimiter` | `str` | `','` | Default field delimiter |
| `add_bom` | `bool` | `False` | Whether to add BOM for Excel compatibility by default |
| `artifact_store` | `Any` | `None` | Server-managed artifact store (exports are published there when set) |
| `**kwargs` |  | `{}` | Additional arguments for AbstractDocumentTool |

### Method `CSVExportTool.export_dataframe`

Convenience method to directly export a DataFrame.

`export_dataframe(dataframe: pd.DataFrame, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataframe` | `pd.DataFrame` |  | DataFrame to export |
| `**kwargs` |  | `{}` | Additional arguments for _execute |

Returns: `Dict[str, Any]` — Dictionary with export results

### Method `CSVExportTool.export_data`

Convenience method to export various data formats.

`export_data(data: Union[List[Dict], pd.DataFrame, str], **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Union[List[Dict], pd.DataFrame, str]` |  | Data to export (DataFrame, list of dicts, or JSON string) |
| `**kwargs` |  | `{}` | Additional arguments for _execute |

Returns: `Dict[str, Any]` — Dictionary with export results

### Method `CSVExportTool.export_to_tsv`

Export data to TSV (Tab-Separated Values) format.

`export_to_tsv(data: Union[List[Dict], pd.DataFrame, str], **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Union[List[Dict], pd.DataFrame, str]` |  | Data to export |
| `**kwargs` |  | `{}` | Additional arguments for _execute |

Returns: `Dict[str, Any]` — Dictionary with export results

### Method `CSVExportTool.export_for_excel`

Export data to CSV with Excel-compatible settings.

Uses UTF-8 with BOM and semicolon delimiter for European Excel.

`export_for_excel(data: Union[List[Dict], pd.DataFrame, str], **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Union[List[Dict], pd.DataFrame, str]` |  | Data to export |
| `**kwargs` |  | `{}` | Additional arguments for _execute |

Returns: `Dict[str, Any]` — Dictionary with export results

### Method `CSVExportTool.quick_export`

Quick export method that returns just the file path.

`quick_export(data: Union[pd.DataFrame, List[Dict], str], filename: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Union[pd.DataFrame, List[Dict], str]` |  | Data to export |
| `filename` | `Optional[str]` | `None` | Optional filename |

Returns: `str` — Path to the created file

### Method `CSVExportTool.get_format_info`

Get information about supported CSV options.

`get_format_info() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `DataFrameToCSVTool`

Simplified CSV tool focused on DataFrame export.

This is a convenience wrapper around CSVExportTool for users who
primarily need to export DataFrames without complex configuration.

### Method `DataFrameToCSVTool.simple_export`

Simple export method with minimal options.

`simple_export(data: Union[pd.DataFrame, List[Dict], str], filename: Optional[str] = None, delimiter: str = ',') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Union[pd.DataFrame, List[Dict], str]` |  | Data to export |
| `filename` | `Optional[str]` | `None` | Optional filename |
| `delimiter` | `str` | `','` | Field delimiter (default: comma) |

Returns: `str` — Path to the created file

## Alias `DocumentGenerationArgs`

Re-exported from [`parrot_tools.document.DocumentGenerationArgs`](API-Reference-parrot_tools.document).
