# parrot.interfaces.obsidian.local

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/interfaces/obsidian/local.py)

Direct-filesystem Obsidian vault backend.

All blocking file I/O runs in ``asyncio.to_thread``. Every user-supplied
path passes the :meth:`LocalVaultBackend._resolve` sandbox guard — the
resolved path must stay under the vault root (same discipline as
``FileManagerToolkit``'s sandboxed local manager).

## Alias `CANVAS_SUFFIX`

Re-exported from [`parrot.interfaces.obsidian.models.CANVAS_SUFFIX`](API-Reference-parrot.interfaces.obsidian.models).

## Class `LocalVaultBackend`

Filesystem access to an Obsidian vault directory.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vault_path` | `str \| Path` |  | Directory of the vault (must exist). |
| `vault_name` | `Optional[str]` | `None` | Logical vault name; defaults to the directory name. |

### Method `LocalVaultBackend.list_files`

`list_files(folder: Optional[str] = None, recursive: bool = True, suffixes: Optional[frozenset[str]] = None) -> list[VaultFileInfo]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `Optional[str]` | `None` |  |
| `recursive` | `bool` | `True` |  |
| `suffixes` | `Optional[frozenset[str]]` | `None` |  |

Returns: `list[VaultFileInfo]`

### Method `LocalVaultBackend.read_note`

`read_note(path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `str`

### Method `LocalVaultBackend.write_note`

`write_note(path: str, content: str, *, overwrite: bool = True) -> VaultFileInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `content` | `str` |  |  |
| `overwrite` | `bool` | `True` |  |

Returns: `VaultFileInfo`

### Method `LocalVaultBackend.delete_note`

`delete_note(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

### Method `LocalVaultBackend.note_exists`

`note_exists(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

### Method `LocalVaultBackend.stat`

`stat(path: str) -> VaultFileInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `VaultFileInfo`

### Method `LocalVaultBackend.search`

Keyword scan over titles, aliases, tags and bodies.

Deliberately simple (linear scan, Semaphore-bounded reads): the
FTS5-backed wikitoolkit vault plane is the scalable search path.

`search(query: str, limit: int = 20) -> list[VaultSearchHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `limit` | `int` | `20` |  |

Returns: `list[VaultSearchHit]`

## Alias `NOTE_SUFFIX`

Re-exported from [`parrot.interfaces.obsidian.models.NOTE_SUFFIX`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `ObsidianVaultInterface`

Re-exported from [`parrot.interfaces.obsidian.abstract.ObsidianVaultInterface`](API-Reference-parrot.interfaces.obsidian.abstract).

## Alias `VaultFileInfo`

Re-exported from [`parrot.interfaces.obsidian.models.VaultFileInfo`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `VaultSearchHit`

Re-exported from [`parrot.interfaces.obsidian.models.VaultSearchHit`](API-Reference-parrot.interfaces.obsidian.models).
