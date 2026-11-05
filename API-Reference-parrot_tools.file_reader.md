# parrot_tools.file_reader

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/file_reader.py)

FileReaderTool implementation for reading various file formats.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Class `FileReaderTool`

Tool that reads a file and returns its textual representation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

## Class `FileReaderToolArgs`

Arguments for :class:`FileReaderTool`.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `file_path` | `str` |  |
| `encoding` | `Optional[str]` |  |
| `sheet_name` | `Optional[str]` |  |
