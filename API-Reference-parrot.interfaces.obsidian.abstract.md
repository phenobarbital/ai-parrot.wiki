# parrot.interfaces.obsidian.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/interfaces/obsidian/abstract.py)

Backend-agnostic async access to an Obsidian vault.

``ObsidianVaultInterface`` defines the primitive operations every backend
must provide (list/read/write/delete/stat/search) and layers the shared
conveniences on top: parsed-note access (:meth:`get_note`), async iteration
(:meth:`iter_notes`) and a cached :class:`VaultIndex`
(:meth:`build_index`).

## Alias `CANVAS_SUFFIX`

Re-exported from [`parrot.interfaces.obsidian.models.CANVAS_SUFFIX`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `DEFAULT_SKIP_PATTERNS`

Re-exported from [`parrot.interfaces.obsidian.models.DEFAULT_SKIP_PATTERNS`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `NOTE_SUFFIX`

Re-exported from [`parrot.interfaces.obsidian.models.NOTE_SUFFIX`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `ObsidianCanvas`

Re-exported from [`parrot.interfaces.obsidian.models.ObsidianCanvas`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `ObsidianNote`

Re-exported from [`parrot.interfaces.obsidian.models.ObsidianNote`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `ObsidianNoteParser`

Re-exported from [`parrot.interfaces.obsidian.parser.ObsidianNoteParser`](API-Reference-parrot.interfaces.obsidian.parser).

## Class `ObsidianVaultInterface`

Abstract async interface over an Obsidian vault.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vault_name` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `vault_name` | `str` |  |
| `skip_patterns` | `frozenset[str]` |  |

### Method `ObsidianVaultInterface.open`

Acquire backend resources (sessions, handles). Default: no-op.

`open() -> None`

### Method `ObsidianVaultInterface.close`

Release backend resources. Default: drops the cached index.

`close() -> None`

### Method `ObsidianVaultInterface.list_files`

List vault files.

`list_files(folder: Optional[str] = None, recursive: bool = True, suffixes: Optional[frozenset[str]] = None) -> list[VaultFileInfo]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `Optional[str]` | `None` | Vault-relative folder to list; None for the vault root. |
| `recursive` | `bool` | `True` | Descend into subfolders. |
| `suffixes` | `Optional[frozenset[str]]` | `None` | Restrict to these suffixes (e.g. ``{".md"}``); None lists notes and canvas files. |

Returns: `list[VaultFileInfo]` — File descriptors, skip patterns already applied.

### Method `ObsidianVaultInterface.read_note`

Read a note's raw text (frontmatter included).

`read_note(path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Vault-relative path (``.md`` optional). |

Returns: `str` — Full file text.

Raises:

- `FileNotFoundError` — If the note does not exist.

### Method `ObsidianVaultInterface.write_note`

Create or replace a note.

`write_note(path: str, content: str, *, overwrite: bool = True) -> VaultFileInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Vault-relative path (``.md`` appended when missing). |
| `content` | `str` |  | Full new file text. |
| `overwrite` | `bool` | `True` | When False, refuse to replace an existing note. |

Returns: `VaultFileInfo` — Descriptor of the written file.

Raises:

- `FileExistsError` — If the note exists and ``overwrite`` is False.

### Method `ObsidianVaultInterface.delete_note`

Delete a note. Returns True when a file was removed.

`delete_note(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

### Method `ObsidianVaultInterface.note_exists`

Whether a note exists at the vault-relative path.

`note_exists(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

### Method `ObsidianVaultInterface.stat`

File descriptor for one vault path.

`stat(path: str) -> VaultFileInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `VaultFileInfo`

Raises:

- `FileNotFoundError` — If the path does not exist.

### Method `ObsidianVaultInterface.search`

Backend-native text search over the vault.

`search(query: str, limit: int = 20) -> list[VaultSearchHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search terms. |
| `limit` | `int` | `20` | Maximum hits. |

Returns: `list[VaultSearchHit]` — Hits sorted by descending score.

### Method `ObsidianVaultInterface.normalize_note_path`

Normalize a user-supplied path to a POSIX ``.md`` path.

`normalize_note_path(path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `str`

### Method `ObsidianVaultInterface.get_note`

Read and parse one note into an :class:`ObsidianNote`.

`get_note(path: str) -> ObsidianNote`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `ObsidianNote`

### Method `ObsidianVaultInterface.get_canvas`

Read and parse one ``.canvas`` file.

`get_canvas(path: str) -> ObsidianCanvas`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `ObsidianCanvas`

### Method `ObsidianVaultInterface.iter_notes`

Iterate parsed notes, skipping unreadable files with a warning.

`iter_notes(folder: Optional[str] = None) -> AsyncIterator[ObsidianNote]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `Optional[str]` | `None` |  |

Returns: `AsyncIterator[ObsidianNote]`

### Method `ObsidianVaultInterface.load_notes`

Read and parse all notes concurrently (Semaphore-bounded).

`load_notes(folder: Optional[str] = None, concurrency: int = 8) -> list[ObsidianNote]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `Optional[str]` | `None` |  |
| `concurrency` | `int` | `8` |  |

Returns: `list[ObsidianNote]`

### Method `ObsidianVaultInterface.build_index`

Build (or return the cached) :class:`VaultIndex`.

`build_index(force: bool = False) -> VaultIndex`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `force` | `bool` | `False` | Rebuild even when a cached index exists. |

Returns: `VaultIndex` — The vault-wide link/tag/alias index.

### Method `ObsidianVaultInterface.invalidate_index`

Drop the cached index (call after any note mutation).

`invalidate_index() -> None`

## Class `VaultAccessError`

Raised for vault access failures (missing note, backend errors).

## Alias `VaultFileInfo`

Re-exported from [`parrot.interfaces.obsidian.models.VaultFileInfo`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `VaultIndex`

Re-exported from [`parrot.interfaces.obsidian.index.VaultIndex`](API-Reference-parrot.interfaces.obsidian.index).

## Alias `VaultSearchHit`

Re-exported from [`parrot.interfaces.obsidian.models.VaultSearchHit`](API-Reference-parrot.interfaces.obsidian.models).

## Alias `parse_canvas`

Re-exported from [`parrot.interfaces.obsidian.parser.parse_canvas`](API-Reference-parrot.interfaces.obsidian.parser).
