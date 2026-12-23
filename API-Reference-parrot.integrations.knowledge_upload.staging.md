# parrot.integrations.knowledge_upload.staging

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/knowledge_upload/staging.py)

Private staging of uploaded bytes with guaranteed deletion (AC5).

## Attribute `logger`

## Function `safe_filename`

Return a safe basename or raise ``ValueError`` when it is empty.

`safe_filename(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `str`

## Function `staged_file`

Write data to a private staging file and remove it when the context exits.

`staged_file(directory: Path, filename: str, data: bytes) -> AsyncIterator[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `directory` | `Path` |  |  |
| `filename` | `str` |  |  |
| `data` | `bytes` |  |  |

Returns: `AsyncIterator[Path]`

## Function `sweep_staging`

Delete leftover regular files from a crashed run and return their count.

`sweep_staging(directory: Path) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `directory` | `Path` |  |  |

Returns: `int`
