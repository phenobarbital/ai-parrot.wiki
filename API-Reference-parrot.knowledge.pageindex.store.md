# parrot.knowledge.pageindex.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/pageindex/store.py)

On-disk JSON persistence for PageIndex trees.

Each tree is stored as ``<storage_dir>/<tree_name>.json`` and is written
atomically (temp file in the same directory followed by ``os.replace``)
so a crash mid-write cannot leave a half-written tree on disk.

## Class `JSONTreeStore`

File-system backed registry of PageIndex trees.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage_dir` | `str \| Path` |  | Directory that will hold one ``<name>.json`` file per tree. Created if missing. |

### Method `JSONTreeStore.list_names`

Return tree names currently present on disk, sorted.

`list_names() -> list[str]`

Returns: `list[str]`

### Method `JSONTreeStore.exists`

`exists(tree_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `bool`

### Method `JSONTreeStore.load`

Load a tree dict. Raises ``FileNotFoundError`` if absent.

`load(tree_name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `JSONTreeStore.save`

Atomically persist a tree to disk and return its signature.

Strips reserved keys like ``_node_markdown`` before serialising —
per-node markdown lives in :class:`NodeContentStore`, not inside
the ToC tree. Defensive: the toolkit pops it before calling here.

`save(tree_name: str, tree: dict[str, Any]) -> tuple[int, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `tree` | `dict[str, Any]` |  |  |

Returns: `tuple[int, int]`

### Method `JSONTreeStore.signature`

Return ``(st_mtime_ns, st_size)`` of the tree JSON, or ``None`` when it is missing.

`signature(tree_name: str) -> tuple[int, int] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `tuple[int, int] | None`

### Method `JSONTreeStore.read_generation`

Return ``tree["generation"]["id"]``, or ``None`` for a missing, legacy or malformed tree.

`read_generation(tree_name: str) -> Optional[int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `Optional[int]`

### Method `JSONTreeStore.delete`

`delete(tree_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `bool`

### Method `JSONTreeStore.rename`

Move a tree JSON without overwriting another tree.

`rename(src: str, dst: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `str` |  |  |
| `dst` | `str` |  |  |

Raises:

- `ValueError` — A name is invalid.
- `FileNotFoundError` — Source JSON does not exist.
- `FileExistsError` — Destination already exists.

## Attribute `logger`
