# parrot_loaders.files.text

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-loaders/src/parrot_loaders/files/text.py)

## Alias `FilePlugin`

Re-exported from [`parrot_loaders.files.abstract.FilePlugin`](API-Reference-parrot_loaders.files.abstract).

## Class `TextFile`

A class to handle text files asynchronously.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to the text file. |
| `encoding` | `str` | `'utf-8'` | File encoding (default: utf-8) |

### Method `TextFile.open`

Asynchronously open the text file.

`open()`

### Method `TextFile.close`

Asynchronously close the text file.

`close()`

### Method `TextFile.read`

Asynchronously read the content of the text file.

`read() -> str`

Returns: `str` — Content of the text file as a string.
