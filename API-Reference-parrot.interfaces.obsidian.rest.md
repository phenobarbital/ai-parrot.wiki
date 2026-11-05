# parrot.interfaces.obsidian.rest

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/interfaces/obsidian/rest.py)

Obsidian *Local REST API* community-plugin backend (aiohttp).

Talks to a running Obsidian instance with the `Local REST API
<https://github.com/coddingtonbear/obsidian-local-rest-api>`_ plugin
enabled. Route mapping:

* ``GET /vault/`` and ``GET /vault/{folder}/`` — directory listings
* ``GET/PUT/DELETE /vault/{path}`` — note read/write/delete
* ``POST /search/simple/?query=…`` — plugin-side simple search

The plugin serves HTTPS with a self-signed certificate on
``https://127.0.0.1:27124`` by default, hence ``verify_ssl=False`` as the
default for this localhost-only integration. Listings carry no
size/mtime, so :meth:`stat` degrades to existence + name (``mtime=None``).

## Alias `CANVAS_SUFFIX`

Re-exported from [`parrot.interfaces.obsidian.models.CANVAS_SUFFIX`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `NOTE_SUFFIX`

Re-exported from [`parrot.interfaces.obsidian.models.NOTE_SUFFIX`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `ObsidianVaultInterface`

Re-exported from [`parrot.interfaces.obsidian.abstract.ObsidianVaultInterface`](API-Reference-parrot.interfaces.obsidian.abstract).

## Class `RestVaultBackend`

Vault access through the Obsidian Local REST API plugin.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str` | `'https://127.0.0.1:27124'` | Root URL of the Local REST API plugin. |
| `api_key` | `str` | `''` | Bearer token configured in the plugin settings. |
| `vault_name` | `Optional[str]` | `None` | Logical vault name for node IDs and reports. |
| `verify_ssl` | `bool` | `False` | Verify the plugin's TLS certificate (it ships self-signed, so this defaults to False; localhost only). |
| `timeout` | `float` | `30.0` | Total request timeout in seconds. |

### Method `RestVaultBackend.open`

Create the aiohttp session.

`open() -> None`

### Method `RestVaultBackend.close`

Close the aiohttp session and drop the cached index.

`close() -> None`

### Method `RestVaultBackend.list_files`

`list_files(folder: Optional[str] = None, recursive: bool = True, suffixes: Optional[frozenset[str]] = None) -> list[VaultFileInfo]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `Optional[str]` | `None` |  |
| `recursive` | `bool` | `True` |  |
| `suffixes` | `Optional[frozenset[str]]` | `None` |  |

Returns: `list[VaultFileInfo]`

### Method `RestVaultBackend.read_note`

`read_note(path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `str`

### Method `RestVaultBackend.write_note`

`write_note(path: str, content: str, *, overwrite: bool = True) -> VaultFileInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `content` | `str` |  |  |
| `overwrite` | `bool` | `True` |  |

Returns: `VaultFileInfo`

### Method `RestVaultBackend.delete_note`

`delete_note(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

### Method `RestVaultBackend.note_exists`

`note_exists(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

### Method `RestVaultBackend.stat`

`stat(path: str) -> VaultFileInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `VaultFileInfo`

### Method `RestVaultBackend.search`

`search(query: str, limit: int = 20) -> list[VaultSearchHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `limit` | `int` | `20` |  |

Returns: `list[VaultSearchHit]`

## Alias `VaultAccessError`

Re-exported from [`parrot.interfaces.obsidian.abstract.VaultAccessError`](API-Reference-parrot.interfaces.obsidian.abstract).

## Alias `VaultFileInfo`

Re-exported from [`parrot.interfaces.obsidian.models.VaultFileInfo`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `VaultSearchHit`

Re-exported from [`parrot.interfaces.obsidian.models.VaultSearchHit`](API-Reference-parrot.interfaces.obsidian.models).
