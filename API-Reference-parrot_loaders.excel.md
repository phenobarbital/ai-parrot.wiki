# parrot_loaders.excel

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-loaders/src/parrot_loaders/excel.py)

## Class `ExcelLoader`

Excel loader that converts an Excel workbook (or DataFrame) into Documents.

Supports two output modes:

- ``output_mode="sheet"`` (default): one Document per non-empty sheet,
  using ``ExcelStructureAnalyzer`` for structural context (table detection,
  structural summaries, markdown rendering).
- ``output_mode="row"`` (legacy): one Document per row per sheet — the
  original behaviour preserved for backward compatibility.

Works for ``.xlsx`` / ``.xlsm`` / ``.xls`` files.  Also accepts a
``pandas.DataFrame`` (always falls back to row mode).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Optional[Union[str, PurePath, List[PurePath]]]` | `None` |  |
| `tokenizer` | `Union[str, Callable]` | `None` |  |
| `text_splitter` | `Union[str, Callable]` | `None` |  |
| `source_type` | `str` | `'file'` |  |
| `sheets` | `Optional[Union[str, int, List[Union[str, int]]]]` | `None` |  |
| `header` | `Union[int, List[int], None]` | `0` |  |
| `usecols` | `Optional[Union[str, List[Union[int, str]]]]` | `None` |  |
| `drop_empty_rows` | `bool` | `True` |  |
| `max_rows` | `Optional[int]` | `None` |  |
| `date_format` | `str` | `'%Y-%m-%d'` |  |
| `output_format` | `Literal['markdown', 'plain', 'json']` | `'markdown'` |  |
| `min_row_length` | `int` | `1` |  |
| `title_column` | `Optional[str]` | `None` |  |
| `output_mode` | `Literal['sheet', 'row']` | `'sheet'` |  |
| `max_rows_per_table` | `int` | `200` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extensions` | `List[str]` |  |
