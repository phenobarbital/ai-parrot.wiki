# parrot.cli.login

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/cli/login.py)

`parrot login` / `logout` and the 0600 login file (FEAT-774 M1). Never logs token material.

## Attribute `CACHE_FILENAME`

## Attribute `DEFAULT_CLIENT_ID`

## Attribute `DEFAULT_LOGIN_PATH`

## Attribute `DEFAULT_SCOPES`

## Alias `DeviceCodeError`

Re-exported from [`parrot.auth.oauth2.device_code.DeviceCodeError`](API-Reference-parrot.auth.oauth2.device_code).

## Class `LoginExpired`

The refresh token was rejected (invalid_grant); run `parrot login` again.

## Class `LoginFileError`

Login file unreadable, wrong owner/mode, or a symlink (fail closed).

## Class `LoginPrerequisiteError`

navigator-auth is missing the device endpoint or the `parrot-cli` client (AC-2).

## Class `LoginRecord`

Contents of ~/.parrot/login.json (0600). Never logged.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `server_url` | `str` |  |  |
| `client_id` | `str` | `DEFAULT_CLIENT_ID` |  |
| `access_token` | `str` |  |  |
| `refresh_token` | `Optional[str]` | `None` |  |
| `token_type` | `str` | `'Bearer'` |  |
| `expires_at` | `float` |  |  |
| `scopes` | `List[str]` |  |  |
| `user_id` | `str` |  |  |
| `email` | `Optional[str]` | `None` |  |
| `tenant_id` | `Optional[str]` | `None` |  |
| `roles` | `List[str]` |  |  |
| `cache_key` | `str` |  |  |
| `issued_at` | `float` |  |  |

## Class `LoginStore`

Atomic, locked, 0600 store for one login record.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Optional[Path]` | `None` | Login file path; defaults to ``PARROT_LOGIN_FILE`` or ``~/.parrot/login.json``. |
| `expected_uid` | `Optional[int]` | `None` | Required owner for every load when reading another user's record. |
| `read_only` | `bool` | `False` | Never write, lock or delete anything next to the login file. A process reading another user's login (agentd) must never touch that user's directory. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `cache_path` | `Path` | Return the connection-cache path adjacent to the login file. |
| `lock_path` | `Path` | Return the sidecar lock path used across atomic replacements. |

### Method `LoginStore.for_uid`

``pwd.getpwuid(uid).pw_dir / .parrot/login.json`` owned by ``uid`` (agentd, TASK-4979).

`for_uid(uid: int, *, read_only: bool = False) -> 'LoginStore'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uid` | `int` |  |  |
| `read_only` | `bool` | `False` |  |

Returns: `'LoginStore'`

### Method `LoginStore.load_optional`

Load a valid login record, or return ``None`` when the file is absent.

`load_optional(*, expected_uid: Optional[int] = None) -> Optional[LoginRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expected_uid` | `Optional[int]` | `None` | Required file owner when loading another user's record; defaults to the store's own ``expected_uid``. |

Returns: `Optional[LoginRecord]` — The validated login record, or ``None`` when the path does not exist.

Raises:

- `LoginFileError` — The path is unsafe, unreadable, or contains invalid data.

### Method `LoginStore.save`

Atomically write a login record under the lock file with mode 0600.

`save(record: LoginRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `LoginRecord` |  |  |

### Method `LoginStore.delete`

Remove the login file; return whether a file was deleted.

`delete() -> bool`

Returns: `bool`

## Alias `discover_authorization_server`

Re-exported from [`parrot.auth.oauth2.device_code.discover_authorization_server`](API-Reference-parrot.auth.oauth2.device_code).

## Function `is_insecure_remote_http`

Return whether ``url`` is plaintext ``http://`` to a non-loopback host.

Bearer tokens sent to such a URL cross the network unencrypted.

`is_insecure_remote_http(url: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | Server base URL. |

Returns: `bool` — True for ``http://`` URLs whose host is not loopback; False otherwise.

## Attribute `logger`

## Function `login`

Log in with the RFC 8628 device grant and store ~/.parrot/login.json (0600).

`login(server: str, client_id: str, scopes: Optional[str], no_browser: bool, allow_insecure_http: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server` | `str` |  |  |
| `client_id` | `str` |  |  |
| `scopes` | `Optional[str]` |  |  |
| `no_browser` | `bool` |  |  |
| `allow_insecure_http` | `bool` |  |  |

## Function `logout`

Revoke the login (best effort) and delete the login file and the connection cache.

`logout() -> None`

## Alias `make_pkce_pair`

Re-exported from [`parrot.auth.oauth2.device_code.make_pkce_pair`](API-Reference-parrot.auth.oauth2.device_code).

## Function `metadata_endpoint`

Return a metadata endpoint URL, requiring it to share the ``server`` origin.

`metadata_endpoint(meta: Dict[str, Any], key: str, server: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `meta` | `Dict[str, Any]` |  | Authorization-server metadata document. |
| `key` | `str` |  | Endpoint field name (e.g. ``token_endpoint``). |
| `server` | `str` |  | The server base URL the login was issued against. |

Returns: `Optional[str]` — The endpoint URL, or ``None`` when the field is absent or empty.

Raises:

- `DeviceCodeError` — The endpoint points at a different origin than ``server``.

## Alias `poll_device_token`

Re-exported from [`parrot.auth.oauth2.device_code.poll_device_token`](API-Reference-parrot.auth.oauth2.device_code).

## Function `refresh_login`

Refresh a login and preserve a rotated refresh token.

`refresh_login(record: LoginRecord, session: aiohttp.ClientSession) -> LoginRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `LoginRecord` |  | Existing login record with a refresh token. |
| `session` | `aiohttp.ClientSession` |  | Open HTTP client session. |

Returns: `LoginRecord` — A copy of the record containing the refreshed token values.

Raises:

- `LoginExpired` — The record has no refresh token or the server rejects it.
- `DeviceCodeError` — Discovery or the refresh response is invalid.

## Alias `request_device_authorization`

Re-exported from [`parrot.auth.oauth2.device_code.request_device_authorization`](API-Reference-parrot.auth.oauth2.device_code).

## Function `whoami`

Print the Navigator identity behind the current login.

`whoami() -> None`
