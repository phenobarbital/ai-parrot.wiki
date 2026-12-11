# parrot.interfaces.file.session

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/interfaces/file/session.py)

Per-session, sandboxed file store addressed by opaque handles.

## Attribute `BLOB_SUFFIX`

## Attribute `MANIFEST_SUFFIX`

## Class `MissingBlob`

The manifest entry exists but its blob does not.

## Alias `OUTPUT_DIR`

Re-exported from [`parrot.conf.OUTPUT_DIR`](API-Reference-parrot.conf).

## Class `OutsideSandbox`

The handle resolved outside its session root (traversal or symlink).

## Attribute `SESSION_FILES_WARN_BYTES`

## Class `SessionFileError`

Base for every store refusal; ``code`` is the stable, matchable signal.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `code` | `str` |  |

## Class `SessionFileRecord`

Manifest entry for one stored session file.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `file_id` | `str` |  | Opaque, URL-safe handle |
| `session_id` | `str` |  |  |
| `filename` | `str` |  | Sanitized original name, for display and Jira |
| `mime_type` | `str` |  | Advisory only — never sent to Jira |
| `size` | `int` |  |  |
| `origin` | `Literal['upload', 'remote', 'generated']` |  |  |
| `created_at` | `datetime` |  |  |

## Class `SessionFileStore`

Sandboxed, manifest-backed per-session file store.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Optional[Path]` | `None` |  |

### Method `SessionFileStore.session_root`

Return a canonical, created root for *session_id*.

`session_root(session_id: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

Returns: `Path`

Raises:

- `ValueError` — If *session_id* is empty, dot-only, or contains a path separator.

### Method `SessionFileStore.resolve`

Resolve a handle to its record and a verified-contained blob path.

`resolve(session_id: str, file_id: str) -> tuple[SessionFileRecord, Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `file_id` | `str` |  |  |

Returns: `tuple[SessionFileRecord, Path]`

Raises:

- `UnknownHandle` — If the manifest does not exist for *file_id*.
- `OutsideSandbox` — If a manifest or blob path leaves the session root.
- `MissingBlob` — If the manifest exists but the blob does not.

### Method `SessionFileStore.put_bytes`

Store *data* under a fresh handle; return its manifest record.

Writes the blob and manifest through temporary files so a partial write
never yields a resolvable handle.

`put_bytes(session_id: str, filename: str, data: bytes, *, origin: str = 'upload') -> SessionFileRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `filename` | `str` |  |  |
| `data` | `bytes` |  |  |
| `origin` | `str` | `'upload'` |  |

Returns: `SessionFileRecord`

### Method `SessionFileStore.put_path`

Copy *source* into the session root under a fresh handle.

`put_path(session_id: str, source: Path, *, filename: Optional[str] = None, origin: str = 'generated') -> SessionFileRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `source` | `Path` |  |  |
| `filename` | `Optional[str]` | `None` |  |
| `origin` | `str` | `'generated'` |  |

Returns: `SessionFileRecord`

### Method `SessionFileStore.list_files`

Return every record in the session, newest first.

`list_files(session_id: str) -> list[SessionFileRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

Returns: `list[SessionFileRecord]`

### Method `SessionFileStore.usage_bytes`

Return the manifest-recorded total bytes stored for the session.

`usage_bytes(session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

Returns: `int`

## Class `UnknownHandle`

No manifest entry for this file_id in this session.

## Attribute `logger`
