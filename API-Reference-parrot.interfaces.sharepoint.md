# parrot.interfaces.sharepoint

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/interfaces/sharepoint.py)

## Alias `O365Client`

Re-exported from [`parrot.interfaces.o365.O365Client`](API-Reference-parrot.interfaces.o365).

## Alias `SHAREPOINT_APP_ID`

Re-exported from [`parrot.conf.SHAREPOINT_APP_ID`](API-Reference-parrot.conf).

## Alias `SHAREPOINT_APP_SECRET`

Re-exported from [`parrot.conf.SHAREPOINT_APP_SECRET`](API-Reference-parrot.conf).

## Alias `SHAREPOINT_TENANT_ID`

Re-exported from [`parrot.conf.SHAREPOINT_TENANT_ID`](API-Reference-parrot.conf).

## Alias `SHAREPOINT_TENANT_NAME`

Re-exported from [`parrot.conf.SHAREPOINT_TENANT_NAME`](API-Reference-parrot.conf).

## Class `SharepointClient`

SharePoint Client - Migrated to Microsoft Graph SDK

Uses Microsoft Graph SDK for all SharePoint operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `directory` | `Optional[str]` |  |
| `filename` | `Optional[str]` |  |

### Method `SharepointClient.get_context`

Backwards compatibility method.
Returns the Graph client instead of office365 context.

`get_context(url: str, *args)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `*args` |  | `()` |  |

### Method `SharepointClient.connection`

Establish SharePoint connection using the migrated O365Client.

This replaces the old office365-rest-python-client authentication
with Microsoft Graph SDK authentication.

`connection()`

### Method `SharepointClient.verify_sharepoint_access`

Verify SharePoint-specific access and cache site/drive info.

`verify_sharepoint_access()`

### Method `SharepointClient.upload_files`

Upload files to SharePoint using Microsoft Graph API.

This replaces the old office365-rest-python-client upload method.

`upload_files(filenames: Optional[List[Union[Path, PurePath, str]]] = None, destination: Optional[str] = None, destination_filenames: Optional[List[str]] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filenames` | `Optional[List[Union[Path, PurePath, str]]]` | `None` |  |
| `destination` | `Optional[str]` | `None` |  |
| `destination_filenames` | `Optional[List[str]]` | `None` |  |

Returns: `List[Dict[str, Any]]`

### Method `SharepointClient.test_permissions`

Test SharePoint permissions using Microsoft Graph API.

This replaces the old office365-rest-python-client permission test.

`test_permissions() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `SharepointClient.upload_folder`

Upload an entire folder to SharePoint using Microsoft Graph API.

`upload_folder(local_folder: PurePath, destination: str = None, destination_filenames: Optional[List[str]] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `local_folder` | `PurePath` |  | Local folder path to upload |
| `destination` | `str` | `None` |  |
| `destination_filenames` | `Optional[List[str]]` | `None` |  |

### Method `SharepointClient.create_subscription`

Create webhook subscription using Graph API.

`create_subscription(library_id: str, webhook_url: str, client_state: str = 'secret_string', expiration_days: int = 1) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `library_id` | `str` |  |  |
| `webhook_url` | `str` |  |  |
| `client_state` | `str` | `'secret_string'` |  |
| `expiration_days` | `int` | `1` |  |

Returns: `dict`

### Method `SharepointClient.get_library_id`

Get library ID using Graph API.

`get_library_id(absolute_url: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `absolute_url` | `str` |  |  |

Returns: `str`

### Method `SharepointClient.close`

Clean up resources.

`close()`

### Method `SharepointClient.download_found_files`

Download all items in 'found' (from file_search) into local self.directory.
Uses aiofiles for writing and httpx (downloadUrl) for streaming.
If self._filenames is provided and its length matches len(found),
files are renamed accordingly; otherwise warn and keep original names.

Returns: List[{"filename": <local_path>, "download_url": <url or "">}]

`download_found_files(found: List[Dict[str, Any]]) -> List[Dict[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `found` | `List[Dict[str, Any]]` |  |  |

Returns: `List[Dict[str, str]]`

### Method `SharepointClient.file_search`

Search for files with Graph API (when safe) and recursive fallback starting at the target folder.
Logs every tested file during recursion. Does not raise on desired-name count mismatches.

`file_search() -> List[Dict[str, Any]]`

Returns: `List[Dict[str, Any]]`

### Method `SharepointClient.file_lookup`

Resolve exact files (no search) into 'destinations' items.
Robustly handles extra leading path segments like 'TROC/...'
and resolves the file under the resolved parent folder ID.

`file_lookup(files: Optional[List[Dict[str, str]]] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `Optional[List[Dict[str, str]]]` | `None` |  |

Returns: `List[Dict[str, Any]]`

### Method `SharepointClient.debug_root_structure`

Quick debug to see what's actually at the root of this SharePoint site.

`debug_root_structure()`
