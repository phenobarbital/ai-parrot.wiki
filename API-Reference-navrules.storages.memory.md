# navrules.storages.memory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/navrules/src/navrules/storages/memory.py)

MemoryStorage: in-memory definitions (tests, embedded configs).

## Alias `AbstractStorage`

Re-exported from [`navrules.storages.abstract.AbstractStorage`](API-Reference-navrules.storages.abstract).

## Class `MemoryStorage`

Serves a pre-built list of definition dicts.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definitions` | `Sequence[dict[str, Any]]` |  |  |

### Method `MemoryStorage.load`

`load() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`
