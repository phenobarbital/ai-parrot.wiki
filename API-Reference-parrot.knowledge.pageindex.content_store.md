# parrot.knowledge.pageindex.content_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/pageindex/content_store.py)

Per-node markdown content store for PageIndex trees.

Each PageIndex node references markdown content stored alongside the
tree JSON in a sibling directory::

    <storage_dir>/
        <tree_name>.json          ← INDEX (lean ToC tree)
        <tree_name>/              ← CONTENT (one .md per node)
            0000.md
            0001.md
            …

The store fronts disk reads with a bounded LRU cache keyed by
``(tree_name, node_id)`` so repeated retrieval of the same node is
served from memory. Cache entries are evicted on save/delete so writers
and readers never observe stale content.

This module deliberately uses only the standard library — file I/O is
fast enough for the access patterns PageIndex exercises, and wrapping
small reads in async would add noise without benefit.

## Class `NodeContentStore`

On-disk per-node markdown content store with a bounded LRU cache.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage_dir` | `str \| Path` |  | Directory that contains tree JSON files and the sibling ``<tree_name>/`` content directories. Created if it does not exist. |
| `cache_size` | `int` | `256` | Maximum number of ``(tree_name, node_id)`` entries held in memory. |

### Method `NodeContentStore.save`

Persist ``markdown`` for ``node_id`` under ``tree_name``.

`save(tree_name: str, node_id: str, markdown: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `node_id` | `str` |  |  |
| `markdown` | `str` |  |  |

### Method `NodeContentStore.load`

Return the markdown for ``node_id`` or ``None`` if missing.

`load(tree_name: str, node_id: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `node_id` | `str` |  |  |

Returns: `Optional[str]`

### Method `NodeContentStore.has`

Return whether the sidecar markdown file for ``node_id`` exists.

`has(tree_name: str, node_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `node_id` | `str` |  |  |

Returns: `bool`

### Method `NodeContentStore.delete_node`

Remove the sidecar for ``node_id``. Returns ``True`` if removed.

`delete_node(tree_name: str, node_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `node_id` | `str` |  |  |

Returns: `bool`

### Method `NodeContentStore.delete_tree`

Remove every sidecar for ``tree_name``; return file count removed.

Also evicts every cache entry belonging to that tree.

`delete_tree(tree_name: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `int`

### Method `NodeContentStore.rename_tree`

Move all content and evict source/destination cache entries.

`rename_tree(src: str, dst: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `str` |  |  |
| `dst` | `str` |  |  |

Returns: `bool` — False when the source directory is absent; True after moving it.

Raises:

- `ValueError` — A name is invalid.
- `FileExistsError` — Destination directory already exists.

### Method `NodeContentStore.list_node_ids`

Return node ids that currently have a sidecar on disk, sorted.

`list_node_ids(tree_name: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `list[str]`

### Method `NodeContentStore.loader_for`

Return a closure ``node_id -> Optional[str]`` for ``tree_name``.

Hand this to :class:`HybridPageIndexSearch` (via the new
``content_loader`` constructor parameter) so the engine can read
per-node markdown without taking a hard dependency on this store.

The returned closure accepts both plain ``node_id`` values
(``"0042"``) and **flattened concept_id** values (``"controls--nist-ir-4"``).
When a caller passes a flattened concept_id, the closure attempts to
load that key directly; it falls back to treating the argument as a
plain ``node_id`` only when the first attempt returns ``None``.

This dual-key behaviour supports the OKF migration transition period
where some sidecars have already been renamed to
``<flattened_concept_id>.md`` while others remain keyed by
``node_id``.

`loader_for(tree_name: str) -> Callable[[str], Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `Callable[[str], Optional[str]]`

## Attribute `logger`
