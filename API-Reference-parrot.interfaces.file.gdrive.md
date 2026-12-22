# parrot.interfaces.file.gdrive

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/interfaces/file/gdrive.py)

FileManagerInterface over Google Drive v3 (My Drive folders and shared drives) — FEAT-608.

## Alias `BatchItemResult`

Re-exported from [`parrot.interfaces.file.batch.BatchItemResult`](API-Reference-parrot.interfaces.file.batch).

## Alias `BatchSummary`

Re-exported from [`parrot.interfaces.file.batch.BatchSummary`](API-Reference-parrot.interfaces.file.batch).

## Attribute `ConflictBehavior`

## Alias `DriveEntry`

Re-exported from [`parrot.interfaces.file.entries.DriveEntry`](API-Reference-parrot.interfaces.file.entries).

## Class `GoogleDriveFileManager`

FileManagerInterface over one Google Drive root (My Drive folder or shared drive).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root_id` | `Optional[str]` | `None` |  |
| `root_path` | `str` | `''` |  |
| `shared_drive_id` | `Optional[str]` | `None` |  |
| `prefix` | `str` | `''` |  |
| `credentials` | `Optional[Union[str, Dict[str, Any], Path]]` | `None` |  |
| `auth_mode` | `GoogleAuthModeLiteral` | `'service_account'` |  |
| `scopes` | `Optional[Union[str, List[str]]]` | `None` |  |
| `user_creds_cache_file` | `Optional[Union[str, Path]]` | `None` |  |
| `interactive_login_kwargs` | `Optional[Dict[str, Any]]` | `None` |  |
| `conflict_behavior` | `ConflictBehavior` | `'replace'` |  |
| `permanent_delete` | `bool` | `False` |  |
| `max_concurrency` | `Optional[int]` | `None` |  |
| `max_retries` | `Optional[int]` | `None` |  |
| `chunk_size` | `Optional[int]` | `None` |  |
| `small_file_threshold` | `Optional[int]` | `None` |  |
| `serving_max_bytes` | `Optional[int]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `RESUMABLE_URL` | `str` |  |
| `client` | `'GoogleClient'` |  |
| `drive` | `'DriveClient'` |  |
| `root_id` | `str` |  |

### Method `GoogleDriveFileManager.connect`

`connect() -> 'GoogleDriveFileManager'`

Returns: `'GoogleDriveFileManager'`

### Method `GoogleDriveFileManager.adopt_client`

`adopt_client(client: 'GoogleClient') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `'GoogleClient'` |  |  |

### Method `GoogleDriveFileManager.close`

`close() -> None`

### Method `GoogleDriveFileManager.list_files`

List matching non-folder children of ``path`` across all pages.

`list_files(path: str = '', pattern: str = '*') -> List[FileMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` | `''` |  |
| `pattern` | `str` | `'*'` |  |

Returns: `List[FileMetadata]`

### Method `GoogleDriveFileManager.list_entries`

List all direct children of ``path``, including folders, across all pages.

`list_entries(path: str = '') -> List[DriveEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` | `''` |  |

Returns: `List[DriveEntry]`

### Method `GoogleDriveFileManager.exists`

Return whether a file or folder resolves beneath the manager root.

`exists(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

### Method `GoogleDriveFileManager.get_file_metadata`

Return metadata for the file or folder at ``path``.

`get_file_metadata(path: str) -> FileMetadata`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `FileMetadata`

### Method `GoogleDriveFileManager.find_entries`

Recursively find files beneath ``prefix`` using Drive and client-side filters.

`find_entries(keywords: Optional[Union[str, List[str]]] = None, extension: Optional[str] = None, prefix: Optional[str] = None) -> List[DriveEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `keywords` | `Optional[Union[str, List[str]]]` | `None` |  |
| `extension` | `Optional[str]` | `None` |  |
| `prefix` | `Optional[str]` | `None` |  |

Returns: `List[DriveEntry]`

### Method `GoogleDriveFileManager.find_files`

Return metadata for every matching non-folder entry.

`find_files(keywords=None, extension=None, prefix=None) -> List[FileMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `keywords` |  | `None` |  |
| `extension` |  | `None` |  |
| `prefix` |  | `None` |  |

Returns: `List[FileMetadata]`

### Method `GoogleDriveFileManager.download_file`

Download a non-workspace file to a local path or writable binary stream.

`download_file(source: str, destination: Union[Path, BinaryIO]) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |
| `destination` | `Union[Path, BinaryIO]` |  |  |

Returns: `Path`

### Method `GoogleDriveFileManager.upload_file`

Upload ``source`` to ``destination``, routing by size and applying ``conflict_behavior``.

`upload_file(source: Union[BinaryIO, Path], destination: str) -> FileMetadata`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Union[BinaryIO, Path]` |  |  |
| `destination` | `str` |  |  |

Returns: `FileMetadata`

### Method `GoogleDriveFileManager.create_file`

Create (or replace per ``conflict_behavior``) a file with ``content``.

`create_file(path: str, content: bytes) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `content` | `bytes` |  |  |

Returns: `bool`

### Method `GoogleDriveFileManager.upload_file_from_bytes`

Upload raw bytes and return the item's ``webViewLink`` (S3 parity).

`upload_file_from_bytes(file_obj: bytes, destination_key: str, content_type: str = 'application/octet-stream') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_obj` | `bytes` |  |  |
| `destination_key` | `str` |  |  |
| `content_type` | `str` | `'application/octet-stream'` |  |

Returns: `str`

### Method `GoogleDriveFileManager.copy_file`

Copy a Drive file synchronously without retrying the non-idempotent operation.

`copy_file(source: str, destination: str) -> FileMetadata`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |
| `destination` | `str` |  |  |

Returns: `FileMetadata`

### Method `GoogleDriveFileManager.delete_file`

Trash a file by default, permanently deleting it when configured.

`delete_file(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

### Method `GoogleDriveFileManager.create_folder`

Create a folder and every missing parent under the configured root.

`create_folder(folder_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder_name` | `str` |  |  |

### Method `GoogleDriveFileManager.remove_folder`

Trash or permanently delete a folder and its contents.

`remove_folder(folder_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder_name` | `str` |  |  |

### Method `GoogleDriveFileManager.rename_file`

Rename and/or move a file within the configured Drive root.

`rename_file(old_file_name: str, new_file_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `old_file_name` | `str` |  |  |
| `new_file_name` | `str` |  |  |

### Method `GoogleDriveFileManager.rename_folder`

Rename and/or move a folder within the configured Drive root.

`rename_folder(old_folder_name: str, new_folder_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `old_folder_name` | `str` |  |  |
| `new_folder_name` | `str` |  |  |

### Method `GoogleDriveFileManager.create_sharing_link`

Create a Drive permission and return the item's ``webViewLink`` without retrying.

`create_sharing_link(path: str, *, scope: ShareScope = 'user', role: ShareRole = 'reader', email_address: Optional[str] = None, domain: Optional[str] = None, expiry: int = 0) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `scope` | `ShareScope` | `'user'` |  |
| `role` | `ShareRole` | `'reader'` |  |
| `email_address` | `Optional[str]` | `None` |  |
| `domain` | `Optional[str]` | `None` |  |
| `expiry` | `int` | `0` |  |

Returns: `str`

### Method `GoogleDriveFileManager.get_file_url`

Return ``webViewLink`` without changing permissions; ``expiry`` is ignored.

`get_file_url(path: str, expiry: int = 3600) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `expiry` | `int` | `3600` |  |

Returns: `str`

### Method `GoogleDriveFileManager.upload_files`

Upload many items; per-item results in input order; never raises per item (AC8).

`upload_files(items: Sequence[Tuple[Union[Path, BinaryIO, bytes], str]]) -> List[BatchItemResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `Sequence[Tuple[Union[Path, BinaryIO, bytes], str]]` |  |  |

Returns: `List[BatchItemResult]`

### Method `GoogleDriveFileManager.download_files`

Download many items; per-item results in input order; never raises per item (AC8).

`download_files(items: Sequence[Tuple[str, Union[Path, BinaryIO]]]) -> List[BatchItemResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `Sequence[Tuple[str, Union[Path, BinaryIO]]]` |  |  |

Returns: `List[BatchItemResult]`

### Method `GoogleDriveFileManager.setup`

Mount a size-guarded FileServingExtension (413 above ``serving_max_bytes``).

`setup(app: Any, route: str = 'gdrive', base_url: Optional[str] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
| `route` | `str` | `'gdrive'` |  |
| `base_url` | `Optional[str]` | `None` |  |

Returns: `Any`

### Method `GoogleDriveFileManager.handle_file`

`handle_file(request: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Any` |  |  |

Returns: `Any`

## Class `GoogleDriveFileManagerError`

Base error for Google Drive file-manager failures, with an optional status code.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
| `status_code` | `Optional[int]` | `None` |  |

## Attribute `ShareRole`

## Attribute `ShareScope`
