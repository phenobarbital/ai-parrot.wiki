# parrot_loaders.doc_converter

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-loaders/src/parrot_loaders/doc_converter.py)

DocumentConverterLoader - Load documents via Docling into Document objects.

## Class `DocumentConverterLoader`

Load PDF, DOCX, and PPTX files using Docling and return Document objects.

Converts documents to markdown internally, then builds ``Document`` objects
using the same helpers as :class:`AbstractLoader`.

Supports local paths and URLs — Docling handles both natively.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Optional[Union[str, Path, List[Union[str, Path]]]]` | `None` |  |
| `tokenizer` | `Union[str, Callable]` | `None` |  |
| `text_splitter` | `Union[str, Callable]` | `None` |  |
| `source_type` | `str` | `'file'` |  |
| `do_ocr` | `bool` | `False` |  |
| `use_tesseract` | `bool` | `False` |  |
| `do_table_structure` | `bool` | `True` |  |
| `do_cell_matching` | `bool` | `True` |  |
| `max_num_pages` | `int` | `100` |  |
| `max_file_size` | `int` | `20971520` |  |
| `artifacts_path` | `Optional[str]` | `None` |  |
| `use_sections` | `bool` | `False` |  |
| `min_section_length` | `int` | `50` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extensions` | `List[str]` |  |
