# parrot.handlers.print_pdf

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/print_pdf.py)

PrintPDFHandler — Convert HTML to PDF via HTTP.

Provides a simple utility endpoint that accepts an HTML body and returns
a PDF binary response using weasyprint.

## Class `PrintPDFHandler`

Converts HTML to PDF and returns the PDF as a binary response.

### Method `PrintPDFHandler.post_init`

`post_init(*args: Any, **kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `PrintPDFHandler.post`

Accept HTML body and return a PDF binary response.

`post() -> web.Response`

Returns: `web.Response`
