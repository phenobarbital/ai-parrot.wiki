# parrot.interfaces.o365

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/interfaces/o365.py)

## Alias `CredentialsInterface`

Re-exported from [`parrot.interfaces.credentials.CredentialsInterface`](API-Reference-parrot.interfaces.credentials).

## Class `MSALCacheTokenCredential`

TokenCredential that uses an MSAL client application with a serialized cache.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `ClientApplication` |  |  |
| `scopes` | `List[str]` |  |  |
| `account` |  | `None` |  |
| `logger` |  | `None` |  |

### Method `MSALCacheTokenCredential.get_token`

`get_token(*scopes, **kwargs) -> AccessToken`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*scopes` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AccessToken`

## Class `MSALTokenCredential`

Custom TokenCredential that uses MSAL tokens for azure-identity compatibility.
This allows us to use MSAL-acquired tokens with the Graph SDK.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msal_app` |  |  |  |
| `scopes` | `List[str]` |  |  |
| `username` | `str` | `None` |  |
| `password` | `str` | `None` |  |

### Method `MSALTokenCredential.get_token`

Get token using MSAL.

`get_token(*scopes, **kwargs) -> AccessToken`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*scopes` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AccessToken`

## Class `O365Client`

O365Client - Migrated to Microsoft Graph SDK

Overview

    The O365Client class is an abstract base class for managing connections to Office 365 services
    using the official Microsoft Graph SDK. It handles authentication, credential processing,
    and provides methods for obtaining the Graph client. It uses Azure Identity for authentication
    and Microsoft Graph SDK for context management.

.. table:: Properties
:widths: auto

    +------------------+----------+--------------------------------------------------------------------------------------------------+
    | Name             | Required | Description                                                                                      |
    +------------------+----------+--------------------------------------------------------------------------------------------------+
    | url              |   No     | The base URL for the Office 365 service.                                                         |
    +------------------+----------+--------------------------------------------------------------------------------------------------+
    | tenant           |   Yes    | The tenant ID for the Office 365 service.                                                        |
    +------------------+----------+--------------------------------------------------------------------------------------------------+
    | site             |   No     | The site URL for the Office 365 service.                                                         |
    +------------------+----------+--------------------------------------------------------------------------------------------------+
    | credential       |   Yes    | The Azure Identity credential object.                                                            |
    +------------------+----------+--------------------------------------------------------------------------------------------------+
    | graph_client     |   Yes    | The Microsoft Graph SDK client object.                                                           |
    +------------------+----------+--------------------------------------------------------------------------------------------------+
    | credentials      |   Yes    | A dictionary containing the credentials for authentication.                                      |
    +------------------+----------+--------------------------------------------------------------------------------------------------+

Return

    The methods in this class manage the authentication and connection setup for Office 365 services,
    providing an abstract base for subclasses to implement specific service interactions.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `url` | `Optional[str]` |  |
| `tenant_id` | `Optional[str]` |  |
| `tenant` | `Optional[str]` |  |
| `site` | `Optional[str]` |  |
| `auth_mode` | `Optional[str]` |  |
| `auth_context` | `Any` |  |
| `context` | `Any` |  |
| `graph_client` | `GraphServiceClient` | Get the Graph client, creating it if necessary. |
| `access_token` | `Optional[str]` | Get current access token for backwards compatibility. |
| `is_app_only` | `bool` | Return True when running with application (client credentials) permissions. |

### Method `O365Client.get_context`

Return the Graph client for the given URL.

`get_context(url: str, *args)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `*args` |  | `()` |  |

### Method `O365Client.run_in_executor`

Calling any blocking process in an executor.

`run_in_executor(fn, *args, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fn` |  |  |  |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `O365Client.processing_credentials`

Process credentials using the inherited CredentialsInterface.

`processing_credentials()`

### Method `O365Client.set_auth_mode`

Persist the authentication mode used to acquire tokens.

`set_auth_mode(auth_mode: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `auth_mode` | `Optional[str]` |  |  |

### Method `O365Client.get_user_context`

Return the appropriate user request builder for Graph operations.

`get_user_context(user_id: Optional[str] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Optional[str]` | `None` |  |

### Method `O365Client.connection`

Establish connection to Office 365 services using Microsoft Graph SDK.

This method replaces the old office365-rest-python-client based authentication
with modern Azure Identity + Microsoft Graph SDK approach.

`connection()`

### Method `O365Client.user_auth`

Authenticate using username and password with Microsoft Graph SDK.

This method is maintained for backwards compatibility but now uses
Azure Identity UsernamePasswordCredential internally.

`user_auth(username: str, password: str, scopes: Optional[List[str]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `username` | `str` |  | User's username/email |
| `password` | `str` |  | User's password |
| `scopes` | `Optional[List[str]]` | `None` | List of scopes to request |

Returns: `Dict[str, Any]` — Token information (for compatibility)

### Method `O365Client.acquire_token`

Acquire token using client credentials with Microsoft Graph SDK.

This method is maintained for backwards compatibility but now uses
Azure Identity ClientSecretCredential internally.

`acquire_token(scopes: Optional[List[str]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scopes` | `Optional[List[str]]` | `None` | List of scopes to request |

Returns: `Dict[str, Any]` — Token information (for compatibility)

### Method `O365Client.acquire_token_on_behalf_of`

Acquire token using On-Behalf-Of flow with Microsoft Graph SDK.

This is a new method that supports the OnBehalfOfCredential flow.

`acquire_token_on_behalf_of(user_assertion: str, scopes: Optional[List[str]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_assertion` | `str` |  | The user assertion (JWT token) |
| `scopes` | `Optional[List[str]]` | `None` | List of scopes to request |

Returns: `Dict[str, Any]` — Token information

### Method `O365Client.get_me`

Get current user information.

`get_me()`

### Method `O365Client.get_organization`

Get organization information.

`get_organization()`

### Method `O365Client.get_sites`

Get SharePoint sites.

`get_sites()`

### Method `O365Client.get_drives`

Get OneDrive/SharePoint drives.

`get_drives()`

### Method `O365Client.close`

Clean up resources.

`close()`

### Method `O365Client.interactive_login`

Perform interactive login supporting both public and confidential clients.

- If client_secret is provided: Uses device code flow (confidential client)
- If no client_secret: Uses interactive browser flow (public client)

`interactive_login(scopes: Optional[List[str]] = None, redirect_uri: str = 'http://localhost', open_browser: bool = True, login_callback: Optional[Callable[[str], Optional[bool]]] = None, device_flow_callback: Optional[Callable[[Dict[str, Any]], None]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scopes` | `Optional[List[str]]` | `None` | Requested permission scopes. |
| `redirect_uri` | `str` | `'http://localhost'` | Redirect URI to use for interactive login. |
| `open_browser` | `bool` | `True` | When False, suppress automatic browser launch. |
| `login_callback` | `Optional[Callable[[str], Optional[bool]]]` | `None` | Optional callback invoked with the interactive login URL when ``open_browser`` is False. Should return ``False`` to prevent the default browser launch behaviour. |
| `device_flow_callback` | `Optional[Callable[[Dict[str, Any]], None]]` | `None` | Optional callback invoked with the device flow payload when running the device code flow. |

Returns: `Dict[str, Any]`

### Method `O365Client.ensure_interactive_session`

Ensure an interactive session (with cached refresh tokens) exists.
Supports both public and confidential clients.

`ensure_interactive_session(scopes: Optional[List[str]] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scopes` | `Optional[List[str]]` | `None` |  |

## Alias `O365_CLIENT_ID`

Re-exported from [`parrot.conf.O365_CLIENT_ID`](API-Reference-parrot.conf).

## Alias `O365_CLIENT_SECRET`

Re-exported from [`parrot.conf.O365_CLIENT_SECRET`](API-Reference-parrot.conf).

## Alias `O365_TENANT_ID`

Re-exported from [`parrot.conf.O365_TENANT_ID`](API-Reference-parrot.conf).

## Alias `REDIS_HISTORY_URL`

Re-exported from [`parrot.conf.REDIS_HISTORY_URL`](API-Reference-parrot.conf).

## Alias `SHAREPOINT_TENANT_NAME`

Re-exported from [`parrot.conf.SHAREPOINT_TENANT_NAME`](API-Reference-parrot.conf).

## Attribute `TOKEN_CACHE_TTL_SECONDS`
