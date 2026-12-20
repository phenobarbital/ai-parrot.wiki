# parrot_loaders.pdfmark

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-loaders/src/parrot_loaders/pdfmark.py)

## Alias `BasePDF`

Re-exported from [`parrot_loaders.basepdf.BasePDF`](API-Reference-parrot_loaders.basepdf).

## Attribute `MARKITDOWN_AVAILABLE`

## Attribute `MarkItDown`

## Class `PDFMarkdownLoader`

Loader for PDF files converted content to markdown.

This loader supports multiple backends for PDF to markdown conversion:
1. MarkItDown (Microsoft's universal document converter)
2. pymupdf4llm (PyMuPDF's markdown converter)
3. Fallback manual conversion using PyMuPDF

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Union[str, PurePath, List[PurePath]]` |  |  |
| `tokenizer` | `Callable[..., Any]` | `None` |  |
| `text_splitter` | `Callable[..., Any]` | `None` |  |
| `source_type` | `str` | `'pdf'` |  |
| `language` | `str` | `'eng'` |  |
| `markdown_backend` | `str` | `'auto'` |  |
| `chunk_size` | `int` | `2048` |  |
| `chunk_overlap` | `int` | `200` |  |
| `preserve_tables` | `bool` | `True` |  |
| `extract_images` | `bool` | `False` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extensions` | `List[str]` |  |

### Method `PDFMarkdownLoader.get_supported_backends`

Get list of available conversion backends.

`get_supported_backends() -> List[str]`

Returns: `List[str]`

## Attribute `PYMUPDF4LLM_AVAILABLE`

## Attribute `logger`
