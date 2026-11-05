# parrot_tools.doc_converter

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/doc_converter.py)

DocumentConverterTool - Convert documents to JSON/Markdown via Docling.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Class `DocumentConverterTool`

Convert documents (PDF, DOCX, PPTX) to structured JSON or Markdown using Docling.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url_only` | `bool` | `False` | PA-14 host switch (forced through the PA-9 hook): ``source`` must be an http(s) URL and is downloaded by the tool itself (through the egress guard); a local path is refused and never read. |
| `**kwargs` | `Any` | `{}` |  |

## Class `DocumentConverterToolArgs`

Arguments for DocumentConverterTool.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `source` | `str` |  |
| `output_format` | `Literal['json', 'markdown']` |  |
| `max_num_pages` | `Optional[int]` |  |
| `do_ocr` | `bool` |  |
| `use_tesseract` | `bool` |  |
| `do_table_structure` | `bool` |  |

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
