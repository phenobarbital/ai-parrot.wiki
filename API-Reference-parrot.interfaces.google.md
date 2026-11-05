# parrot.interfaces.google

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/interfaces/google.py)

Google Services Client for AI-Parrot.

Simplified async-only implementation using aiogoogle.
Provides unified interface for Google services with credential management
and environment variable replacement.

## Class `CalendarClient`

A live, authenticated Google Calendar v3 client wrapper.

Thin wrapper over :meth:`GoogleClient.execute_api_call`'s existing
per-call aiogoogle discovery/auth pattern — promoted from the bare
``{'service': 'calendar', 'version': ...}`` config dict
``get_calendar_client()`` used to return. Exposes a stable, direct
async interface for calendar operations instead of requiring every
caller to re-thread ``execute_api_call``'s ``service_name``/``api_name``/
``method_chain`` triple.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `google_client` | `'GoogleClient'` |  | The authenticated :class:`GoogleClient` whose ``execute_api_call`` plumbing (auth, scopes, discovery) is reused for every calendar operation. |
| `version` | `str` | `'v3'` | Calendar API version (default ``'v3'``). |

### Method `CalendarClient.insert_event`

Insert a new event. Returns the raw Calendar v3 event resource.

`insert_event(calendar_id: str, body: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `calendar_id` | `str` |  |  |
| `body` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

### Method `CalendarClient.list_events`

List events. ``**kwargs`` forwards Calendar v3 list params
(``timeMin``, ``timeMax``, etc.). Returns the raw list response.

`list_events(calendar_id: str, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `calendar_id` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

### Method `CalendarClient.patch_event`

Partially update an event (PATCH semantics — unset fields in
*body* are left untouched). Returns the raw updated event resource.

`patch_event(calendar_id: str, event_id: str, body: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `calendar_id` | `str` |  |  |
| `event_id` | `str` |  |  |
| `body` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Alias `ConfigError`

Re-exported from [`parrot.exceptions.ConfigError`](API-Reference-parrot.exceptions).

## Class `CredentialsInterface`

Mixin for processing credentials with environment variable replacement.

Handles ${VAR_NAME} patterns in credential dictionaries.

### Method `CredentialsInterface.processing_credentials`

Process credentials dictionary and replace environment variables.

Replaces ${VAR_NAME} patterns with values from environment variables.
Works with both navconfig and os.environ.

`processing_credentials() -> None`

## Attribute `DEFAULT_SCOPES`

## Class `DriveClient`

A live Google Drive v3 client over one ``Aiogoogle`` session (FEAT-608).

Unlike :class:`CalendarClient` it keeps the session and the discovered API open between
calls: ``open()`` once, then every method is one authorised request; ``close()`` releases it.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `google_client` | `'GoogleClient'` |  |  |
| `version` | `str` | `'v3'` |  |
| `supports_all_drives` | `bool` | `True` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `api` | `Any` | The discovered GoogleAPI (raises RuntimeError before ``open()``). |

### Method `DriveClient.open`

Create the ``Aiogoogle`` session and discover the Drive API; idempotent.

`open() -> 'DriveClient'`

Returns: `'DriveClient'`

### Method `DriveClient.close`

Release the session if open; idempotent.

`close() -> None`

### Method `DriveClient.execute`

``as_service_account`` when ``google_client.using_service_account()`` else ``as_user``.

`execute(request: Any, *, full_res: bool = False, raise_for_status: bool = True) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Any` |  |  |
| `full_res` | `bool` | `False` |  |
| `raise_for_status` | `bool` | `True` |  |

Returns: `Any`

### Method `DriveClient.send_raw`

Authorise and send a hand-built ``aiogoogle.models.Request`` (resumable session + chunk PUTs).

`send_raw(request: Request, *, full_res: bool = True, raise_for_status: bool = True) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Request` |  |  |
| `full_res` | `bool` | `True` |  |
| `raise_for_status` | `bool` | `True` |  |

Returns: `Any`

### Method `DriveClient.files_list`

``files.list`` with snake_case kwargs mapped to Drive params.

`files_list(*, q: str, fields: str, page_size: int = 1000, page_token: Optional[str] = None, order_by: Optional[str] = None, drive_id: Optional[str] = None, **params: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `q` | `str` |  |  |
| `fields` | `str` |  |  |
| `page_size` | `int` | `1000` |  |
| `page_token` | `Optional[str]` | `None` |  |
| `order_by` | `Optional[str]` | `None` |  |
| `drive_id` | `Optional[str]` | `None` |  |
| `**params` | `Any` | `{}` |  |

Returns: `Dict[str, Any]`

### Method `DriveClient.files_get`

``files.get`` metadata.

`files_get(file_id: str, *, fields: str, **params: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_id` | `str` |  |  |
| `fields` | `str` |  |  |
| `**params` | `Any` | `{}` |  |

Returns: `Dict[str, Any]`

### Method `DriveClient.files_create`

``files.create`` (metadata only, or multipart upload via ``upload_file`` / ``pipe_from``).

`files_create(metadata: Dict[str, Any], *, fields: str, upload_file: Optional[str] = None, pipe_from: Any = None, content_type: Optional[str] = None, **params: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata` | `Dict[str, Any]` |  |  |
| `fields` | `str` |  |  |
| `upload_file` | `Optional[str]` | `None` |  |
| `pipe_from` | `Any` | `None` |  |
| `content_type` | `Optional[str]` | `None` |  |
| `**params` | `Any` | `{}` |  |

Returns: `Dict[str, Any]`

### Method `DriveClient.files_update`

``files.update``: metadata patch, parent move and/or content replacement.

`files_update(file_id: str, metadata: Optional[Dict[str, Any]] = None, *, fields: str, add_parents: Optional[str] = None, remove_parents: Optional[str] = None, upload_file: Optional[str] = None, pipe_from: Any = None, content_type: Optional[str] = None, **params: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_id` | `str` |  |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |
| `fields` | `str` |  |  |
| `add_parents` | `Optional[str]` | `None` |  |
| `remove_parents` | `Optional[str]` | `None` |  |
| `upload_file` | `Optional[str]` | `None` |  |
| `pipe_from` | `Any` | `None` |  |
| `content_type` | `Optional[str]` | `None` |  |
| `**params` | `Any` | `{}` |  |

Returns: `Dict[str, Any]`

### Method `DriveClient.files_copy`

``files.copy``.

`files_copy(file_id: str, metadata: Dict[str, Any], *, fields: str, **params: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_id` | `str` |  |  |
| `metadata` | `Dict[str, Any]` |  |  |
| `fields` | `str` |  |  |
| `**params` | `Any` | `{}` |  |

Returns: `Dict[str, Any]`

### Method `DriveClient.files_delete`

``files.delete`` (permanent).

`files_delete(file_id: str, **params: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_id` | `str` |  |  |
| `**params` | `Any` | `{}` |  |

### Method `DriveClient.files_download`

``files.get(alt="media")`` streamed to ``download_file`` or ``pipe_to``.

`files_download(file_id: str, *, download_file: Optional[str] = None, pipe_to: Any = None, **params: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_id` | `str` |  |  |
| `download_file` | `Optional[str]` | `None` |  |
| `pipe_to` | `Any` | `None` |  |
| `**params` | `Any` | `{}` |  |

### Method `DriveClient.permissions_create`

``permissions.create``.

`permissions_create(file_id: str, body: Dict[str, Any], *, send_notification_email: bool = False, **params: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_id` | `str` |  |  |
| `body` | `Dict[str, Any]` |  |  |
| `send_notification_email` | `bool` | `False` |  |
| `**params` | `Any` | `{}` |  |

Returns: `Dict[str, Any]`

## Alias `GOOGLE_CREDENTIALS_FILE`

Re-exported from [`parrot.conf.GOOGLE_CREDENTIALS_FILE`](API-Reference-parrot.conf).

## Class `GoogleClient`

Google Services Client for AI-Parrot.

Async-only implementation using aiogoogle for:
- Google Drive (file management)
- Google Sheets (spreadsheets)
- Google Docs (documents)
- Google Calendar (events)
- Google Cloud Storage (buckets)
- Gmail (email)
- Google Custom Search

Features:
- Service account and user credentials support
- Environment variable replacement in credentials
- Full async/await support via aiogoogle
- OAuth2 interactive login support (framework ready)
- Credential caching

Authentication Methods:
1. Service Account (recommended for server apps):
   - Use JSON key file
   - Use JSON string
   - Use dictionary

2. User Credentials (OAuth2):
   - Interactive browser login (TODO: implement)
   - Cached credentials

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `Optional[Union[str, dict, Path]]` | `None` | Credentials (file path, dict, "user" for OAuth) |
| `scopes` | `Optional[Union[List[str], str]]` | `None` | Service scopes (e.g., ["drive", "sheets"] or "all") |
| `user_creds_cache_file` | `Optional[Union[str, Path]]` | `None` |  |
| `**kwargs` |  | `{}` | Additional arguments |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `credentials_file` | `Optional[PurePath]` |  |
| `credentials_str` | `Optional[str]` |  |
| `credentials_dict` | `Optional[dict]` |  |
| `auth_type` | `str` |  |
| `redis_url` | `str` |  |
| `redis` | `Optional[aioredis.Redis]` |  |
| `user_creds_ttl` | `int` |  |
| `scopes` | `List[str]` |  |
| `user_creds_cache_file` | `Optional[Path]` |  |
| `active_credentials` | `Optional[Union[ServiceAccountCreds, UserCreds]]` | Return whichever credential set is currently active. |
| `credentials_source` | `Optional[str]` | Return the source the client used to obtain credentials. |
| `is_authenticated` | `bool` | Expose authentication status for callers. |

### Method `GoogleClient.load_cached_user_credentials`

Public helper for loading cached user credentials.

`load_cached_user_credentials() -> bool`

Returns: `bool`

### Method `GoogleClient.set_credentials`

Public helper to update credentials after initialization.

`set_credentials(credentials: Optional[Union[str, dict, Path]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `Optional[Union[str, dict, Path]]` |  |  |

### Method `GoogleClient.aiogoogle_credentials`

Return ``{"service_account_creds": ..., "user_creds": ...}`` for ``Aiogoogle(...)`` (FEAT-608).

`aiogoogle_credentials() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

Raises:

- `RuntimeError` — when the client has not been initialised.

### Method `GoogleClient.using_service_account`

Return True if the client is configured for service-account credentials.

`using_service_account() -> bool`

Returns: `bool`

### Method `GoogleClient.using_user_credentials`

Return True if the client is configured for end-user OAuth credentials.

`using_user_credentials() -> bool`

Returns: `bool`

### Method `GoogleClient.initialize`

Initialize the client and authenticate.

`initialize() -> GoogleClient`

Returns: `GoogleClient` — Self for method chaining

### Method `GoogleClient.execute_api_call`

Execute a Google API call.

`execute_api_call(service_name: str, api_name: str, method_chain: str, version: str = None, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service_name` | `str` |  | Service name (drive, sheets, docs, calendar, storage, gmail) |
| `api_name` | `str` |  | API resource name (e.g., 'files', 'spreadsheets', 'events') |
| `method_chain` | `str` |  | Method to call (e.g., 'list', 'get', 'create') |
| `version` | `str` | `None` | API version (defaults based on service) |
| `**kwargs` |  | `{}` | Method parameters |

Returns: `Any` — API response

### Method `GoogleClient.get_drive_client`

Return a not-yet-opened :class:`DriveClient` bound to this client (FEAT-608; was a config dict).

`get_drive_client(version: str = 'v3') -> 'DriveClient'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'v3'` | Drive API version (default ``'v3'``). |

Returns: `'DriveClient'`

### Method `GoogleClient.get_sheets_client`

Get Google Sheets client config.

`get_sheets_client(version: str = 'v4') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'v4'` |  |

Returns: `Dict[str, Any]`

### Method `GoogleClient.get_docs_client`

Get Google Docs client config.

`get_docs_client(version: str = 'v1') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'v1'` |  |

Returns: `Dict[str, Any]`

### Method `GoogleClient.get_calendar_client`

Get a usable Google Calendar v3 client.

Promoted from returning a bare ``{'service': ..., 'version': ...}``
config dict (pre-FEAT-453) to a live :class:`CalendarClient` wrapper
that reuses this client's existing ``execute_api_call`` auth/scope
plumbing (aiogoogle discovery + service-account/user-creds dispatch)
for every calendar operation.

`get_calendar_client(version: str = 'v3') -> 'CalendarClient'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'v3'` | Calendar API version (default ``'v3'``). |

Returns: `'CalendarClient'` — class:`CalendarClient` bound to this :class:`GoogleClient`.

### Method `GoogleClient.get_storage_client`

Get Google Cloud Storage client config.

`get_storage_client(version: str = 'v1') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'v1'` |  |

Returns: `Dict[str, Any]`

### Method `GoogleClient.get_gmail_client`

Get Gmail client config.

`get_gmail_client(version: str = 'v1') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'v1'` |  |

Returns: `Dict[str, Any]`

### Method `GoogleClient.search`

Perform a Google Custom Search.

`search(query: str, cse_id: Optional[str] = None, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search query |
| `cse_id` | `Optional[str]` | `None` | Custom Search Engine ID |
| `**kwargs` |  | `{}` | Additional search parameters |

Returns: `Dict[str, Any]` — Search results

### Method `GoogleClient.interactive_login`

Perform interactive OAuth2 login for user credentials.

This opens a browser for the user to authenticate.

`interactive_login(scopes: Optional[Union[List[str], str]] = None, port: int = 5050, redirect_uri: Optional[str] = None, open_browser: bool = True, browser: str = 'system', login_callback: Optional[Callable[[str], Optional[bool]]] = None, timeout: int = 300) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scopes` | `Optional[Union[List[str], str]]` | `None` | Scopes to request (defaults to self.scopes) |
| `port` | `int` | `5050` | Local server port for OAuth redirect |
| `redirect_uri` | `Optional[str]` | `None` | Custom redirect URI |
| `open_browser` | `bool` | `True` | When True, launch a Playwright browser to complete login |
| `browser` | `str` | `'system'` |  |
| `login_callback` | `Optional[Callable[[str], Optional[bool]]]` | `None` | Optional callback invoked with the authorization URL |
| `timeout` | `int` | `300` | Seconds to wait for the authentication flow to complete |

Returns: `Dict[str, Any]`

### Method `GoogleClient.close`

Clean up resources.

`close() -> None`

### Method `GoogleClient.ensure_interactive_session`

Ensure we have usable user creds in memory; load from Redis/file cache if possible.

`ensure_interactive_session(scopes: Optional[Union[List[str], str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scopes` | `Optional[Union[List[str], str]]` | `None` |  |

## Alias `REDIS_HISTORY_URL`

Re-exported from [`parrot.conf.REDIS_HISTORY_URL`](API-Reference-parrot.conf).

## Function `create_google_client`

Factory function to create a GoogleClient.

`create_google_client(credentials: Optional[Union[str, dict, Path]] = None, scopes: Optional[Union[List[str], str]] = None, **kwargs) -> GoogleClient`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `Optional[Union[str, dict, Path]]` | `None` | Credentials specification |
| `scopes` | `Optional[Union[List[str], str]]` | `None` | Service scopes |
| `**kwargs` |  | `{}` | Additional GoogleClient arguments |

Returns: `GoogleClient` — GoogleClient instance
