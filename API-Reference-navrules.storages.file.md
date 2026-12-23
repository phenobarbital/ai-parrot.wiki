# navrules.storages.file

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/navrules/src/navrules/storages/file.py)

FileStorage: JSON file source of rule definitions (stdlib only).

## Alias `AbstractStorage`

Re-exported from [`navrules.storages.abstract.AbstractStorage`](API-Reference-navrules.storages.abstract).

## Class `FileStorage`

Loads a JSON list of definition dicts from a file.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Union[str, PurePath]` |  | Path to a JSON file containing a list of spec dicts. |

### Method `FileStorage.load`

`load() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

## Alias `StorageError`

Re-exported from [`navrules.storages.abstract.StorageError`](API-Reference-navrules.storages.abstract).
