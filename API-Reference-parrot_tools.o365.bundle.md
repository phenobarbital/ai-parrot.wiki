# parrot_tools.o365.bundle

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/o365/bundle.py)

SharePoint and OneDrive Toolkits for AI-Parrot

Toolkit wrappers for SharePoint and OneDrive file management tools.

## Class `Office365FileManagementToolkit`

Complete Office365 file management toolkit (SharePoint + OneDrive).

This toolkit bundles both SharePoint and OneDrive tools for
comprehensive file management across Office365.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  | Azure AD application client ID |
| `client_secret` | `Optional[str]` | `None` | Azure AD application client secret |
| `tenant_id` | `str` | `None` | Azure AD tenant ID |
| `default_auth_mode` | `str` | `O365AuthMode.DIRECT` | Default authentication mode |
| `scopes` | `Optional[List[str]]` | `None` | Custom Graph API scopes |
| `enable_sharepoint` | `bool` | `True` | Enable SharePoint tools |
| `enable_onedrive` | `bool` | `True` | Enable OneDrive tools |
| `**kwargs` |  | `{}` | Additional arguments |

### Method `Office365FileManagementToolkit.get_tools`

Get all toolkit tools.

`get_tools() -> List[Any]`

Returns: `List[Any]`

### Method `Office365FileManagementToolkit.get_tool_by_name`

Get a specific tool by name.

`get_tool_by_name(name: str) -> Optional[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Optional[Any]`

### Method `Office365FileManagementToolkit.get_sharepoint_tools`

Get only SharePoint tools.

`get_sharepoint_tools() -> List[Any]`

Returns: `List[Any]`

### Method `Office365FileManagementToolkit.get_onedrive_tools`

Get only OneDrive tools.

`get_onedrive_tools() -> List[Any]`

Returns: `List[Any]`

### Method `Office365FileManagementToolkit.cleanup`

Clean up all tool resources.

`cleanup()`

## Class `OneDriveToolkit`

OneDrive file management toolkit for AI-Parrot agents.

This toolkit provides comprehensive OneDrive integration:
- List files in folders
- Search for files
- Download files
- Upload files
- Track drive changes since a delta cursor

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  | Azure AD application client ID |
| `client_secret` | `Optional[str]` | `None` | Azure AD application client secret |
| `tenant_id` | `str` | `None` | Azure AD tenant ID |
| `default_auth_mode` | `str` | `O365AuthMode.DIRECT` | Default authentication mode |
| `scopes` | `Optional[List[str]]` | `None` | Custom Graph API scopes |
| `**kwargs` |  | `{}` | Additional arguments |

### Method `OneDriveToolkit.get_tools`

Get all toolkit tools.

`get_tools() -> List[Any]`

Returns: `List[Any]`

### Method `OneDriveToolkit.get_tool_by_name`

Get a specific tool by name.

`get_tool_by_name(name: str) -> Optional[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Optional[Any]`

### Method `OneDriveToolkit.cleanup`

Clean up all tool resources.

`cleanup()`

## Class `SharePointToolkit`

SharePoint file management toolkit for AI-Parrot agents.

This toolkit provides comprehensive SharePoint integration:
- List files in document libraries
- Search for files
- Download files
- Upload files
- Track library changes since a delta cursor

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  | Azure AD application client ID |
| `client_secret` | `Optional[str]` | `None` | Azure AD application client secret |
| `tenant_id` | `str` | `None` | Azure AD tenant ID |
| `default_auth_mode` | `str` | `O365AuthMode.DIRECT` | Default authentication mode |
| `scopes` | `Optional[List[str]]` | `None` | Custom Graph API scopes |
| `**kwargs` |  | `{}` | Additional arguments |

### Method `SharePointToolkit.get_tools`

Get all toolkit tools.

`get_tools() -> List[Any]`

Returns: `List[Any]`

### Method `SharePointToolkit.get_tool_by_name`

Get a specific tool by name.

`get_tool_by_name(name: str) -> Optional[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Optional[Any]`

### Method `SharePointToolkit.cleanup`

Clean up all tool resources.

`cleanup()`

## Function `create_file_management_toolkit`

Factory function to create a complete file management toolkit.

`create_file_management_toolkit(client_id: str, client_secret: str, tenant_id: str, **kwargs) -> Office365FileManagementToolkit`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  | Azure AD application client ID |
| `client_secret` | `str` |  | Azure AD application client secret |
| `tenant_id` | `str` |  | Azure AD tenant ID |
| `**kwargs` |  | `{}` | Additional toolkit arguments |

Returns: `Office365FileManagementToolkit` — Configured Office365FileManagementToolkit instance

## Function `create_onedrive_toolkit`

Factory function to create a OneDrive toolkit.

`create_onedrive_toolkit(client_id: str, client_secret: str, tenant_id: str, **kwargs) -> OneDriveToolkit`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  | Azure AD application client ID |
| `client_secret` | `str` |  | Azure AD application client secret |
| `tenant_id` | `str` |  | Azure AD tenant ID |
| `**kwargs` |  | `{}` | Additional toolkit arguments |

Returns: `OneDriveToolkit` — Configured OneDriveToolkit instance

## Function `create_sharepoint_toolkit`

Factory function to create a SharePoint toolkit.

`create_sharepoint_toolkit(client_id: str, client_secret: str, tenant_id: str, **kwargs) -> SharePointToolkit`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  | Azure AD application client ID |
| `client_secret` | `str` |  | Azure AD application client secret |
| `tenant_id` | `str` |  | Azure AD tenant ID |
| `**kwargs` |  | `{}` | Additional toolkit arguments |

Returns: `SharePointToolkit` — Configured SharePointToolkit instance
