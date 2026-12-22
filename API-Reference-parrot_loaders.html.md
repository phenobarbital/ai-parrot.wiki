# parrot_loaders.html

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-loaders/src/parrot_loaders/html.py)

## Alias `HTMLFile`

Re-exported from [`parrot_loaders.files.html.HTMLFile`](API-Reference-parrot_loaders.files.html).

## Class `HTMLLoader`

Loader for HTML files to convert into Parrot Documents.

Processes HTML files, extracts relevant content, converts to Markdown,
and associates metadata with each document.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `PurePath` |  |  |
| `tokenizer` | `Callable[..., Any]` | `None` |  |
| `text_splitter` | `Callable[..., Any]` | `None` |  |
| `source_type` | `str` | `'html'` |  |
| `language` | `str` | `'eng'` |  |
| `chunk_size` | `int` | `1024` |  |
| `chunk_overlap` | `int` | `10` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extensions` | `List[str]` |  |
| `elements` | `list` |  |
