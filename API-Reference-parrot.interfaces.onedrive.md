# parrot.interfaces.onedrive

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/onedrive.py)

## Alias `O365Client`

Re-exported from [`parrot.interfaces.o365.O365Client`](API-Reference-parrot.interfaces.o365).

## Class `OneDriveClient`

OneDrive Client - Migrated to Microsoft Graph SDK

Uses Microsoft Graph SDK for all OneDrive operations.

Interface for Managing connections to OneDrive resources.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `directory` | `Optional[str]` |  |
| `filename` | `Optional[str]` |  |

### Method `OneDriveClient.connection`

Establish OneDrive connection using the migrated O365Client.

This replaces the old office365-rest-python-client authentication
with Microsoft Graph SDK authentication.

`connection()`

### Method `OneDriveClient.verify_onedrive_access`

Verify OneDrive access and cache drive info.

`verify_onedrive_access()`

### Method `OneDriveClient.file_list`

List files in a given OneDrive folder using Microsoft Graph API.

`file_list(folder_path: str = None) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder_path` | `str` | `None` |  |

Returns: `List[dict]`

### Method `OneDriveClient.file_search`

Search for files in OneDrive matching the search query using Microsoft Graph API.

`file_search(search_query: str) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_query` | `str` |  |  |

Returns: `List[dict]`

### Method `OneDriveClient.file_download`

Download a file from OneDrive by item ID using Microsoft Graph API.

`file_download(item_id: str, destination: Path) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `item_id` | `str` |  |  |
| `destination` | `Path` |  |  |

Returns: `str`

### Method `OneDriveClient.download_files`

Download multiple files from OneDrive using Microsoft Graph API.

`download_files(items: List[dict], destination_folder: Path) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `List[dict]` |  |  |
| `destination_folder` | `Path` |  |  |

Returns: `List[str]`

### Method `OneDriveClient.folder_download`

Download a folder and its contents from OneDrive using Microsoft Graph API.

`folder_download(folder_id: str, destination_folder: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder_id` | `str` |  |  |
| `destination_folder` | `Path` |  |  |

Returns: `bool`

### Method `OneDriveClient.file_delete`

Delete a file or folder in OneDrive by item ID using Microsoft Graph API.

`file_delete(item_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `item_id` | `str` |  |  |

Returns: `bool`

### Method `OneDriveClient.upload_file`

Upload a single file to OneDrive using Microsoft Graph API.

`upload_file(file_path: Path, destination_folder: str = None) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_path` | `Path` |  |  |
| `destination_folder` | `str` | `None` |  |

Returns: `dict`

### Method `OneDriveClient.upload_files`

Upload multiple files to OneDrive using Microsoft Graph API.

`upload_files(files: List[Path], destination_folder: str = None) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `List[Path]` |  |  |
| `destination_folder` | `str` | `None` |  |

Returns: `List[dict]`

### Method `OneDriveClient.upload_folder`

Upload a local folder and its contents to OneDrive using Microsoft Graph API.

`upload_folder(local_folder: Path, destination_folder: str = None) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `local_folder` | `Path` |  |  |
| `destination_folder` | `str` | `None` |  |

Returns: `List[dict]`

### Method `OneDriveClient.download_excel_file`

Download an Excel file from OneDrive by item ID using Microsoft Graph API.
If `as_pandas` is True, return as a pandas DataFrame.
If `as_pandas` is False, save to the destination path.

`download_excel_file(item_id: str, destination: Path = None, as_pandas: bool = False)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `item_id` | `str` |  |  |
| `destination` | `Path` | `None` |  |
| `as_pandas` | `bool` | `False` |  |

### Method `OneDriveClient.upload_dataframe_as_excel`

Upload a pandas DataFrame as an Excel file to OneDrive using Microsoft Graph API.

`upload_dataframe_as_excel(df: pd.DataFrame, file_name: str, destination_folder: str = None) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |
| `file_name` | `str` |  |  |
| `destination_folder` | `str` | `None` |  |

Returns: `dict`

### Method `OneDriveClient.test_permissions`

Test OneDrive permissions using Microsoft Graph API.

`test_permissions() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `OneDriveClient.close`

Clean up resources.

`close()`
