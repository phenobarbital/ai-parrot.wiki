# parrot.auth.oauth2.device_code

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/auth/oauth2/device_code.py)

Generic RFC 8628 device-authorization client engine (FEAT-774 M8).

## Attribute `DEVICE_CODE_GRANT`

## Class `DeviceAuthorization`

RFC 8628 §3.2 device authorization response.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `device_code` | `str` |  |  |
| `user_code` | `str` |  |  |
| `verification_uri` | `str` |  |  |
| `verification_uri_complete` | `Optional[str]` | `None` |  |
| `expires_in` | `int` |  |  |
| `interval` | `int` | `5` |  |

## Class `DeviceCodeError`

Terminal device-code authorization outcome.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `message` | `str` | `''` |  |

## Attribute `SLOW_DOWN_INCREMENT_S`

## Attribute `WELL_KNOWN_AS_PATH`

## Function `discover_authorization_server`

GET authorization-server metadata for ``issuer``.

`discover_authorization_server(session: aiohttp.ClientSession, issuer: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  | Open HTTP client session. |
| `issuer` | `str` |  | Authorization-server issuer URL. |

Returns: `Dict[str, Any]` — The authorization-server metadata document.

Raises:

- `DeviceCodeError` — The metadata endpoint cannot supply a JSON object.

## Attribute `logger`

## Function `make_pkce_pair`

Return ``(code_verifier, S256 code_challenge)``.

`make_pkce_pair() -> Tuple[str, str]`

Returns: `Tuple[str, str]`

## Function `poll_device_token`

Poll until approved, increasing the wait after ``slow_down``.

`poll_device_token(session: aiohttp.ClientSession, token_url: str, *, client_id: str, authorization: DeviceAuthorization, code_verifier: Optional[str] = None, timeout_s: Optional[int] = None, on_wait: Optional[Callable[[int], None]] = None, client_secret: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `token_url` | `str` |  |  |
| `client_id` | `str` |  |  |
| `authorization` | `DeviceAuthorization` |  |  |
| `code_verifier` | `Optional[str]` | `None` |  |
| `timeout_s` | `Optional[int]` | `None` |  |
| `on_wait` | `Optional[Callable[[int], None]]` | `None` |  |
| `client_secret` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

## Function `request_device_authorization`

POST a device authorization request (RFC 8628 §3.1).

`request_device_authorization(session: aiohttp.ClientSession, url: str, *, client_id: str, scopes: Sequence[str], code_challenge: Optional[str] = None, client_secret: Optional[str] = None) -> DeviceAuthorization`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `url` | `str` |  |  |
| `client_id` | `str` |  |  |
| `scopes` | `Sequence[str]` |  |  |
| `code_challenge` | `Optional[str]` | `None` |  |
| `client_secret` | `Optional[str]` | `None` |  |

Returns: `DeviceAuthorization`

## Function `request_device_token`

Run one token poll and classify its RFC 8628 outcome.

`request_device_token(session: aiohttp.ClientSession, token_url: str, *, client_id: str, device_code: str, code_verifier: Optional[str] = None, client_secret: Optional[str] = None) -> Tuple[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `token_url` | `str` |  |  |
| `client_id` | `str` |  |  |
| `device_code` | `str` |  |  |
| `code_verifier` | `Optional[str]` | `None` |  |
| `client_secret` | `Optional[str]` | `None` |  |

Returns: `Tuple[str, Dict[str, Any]]`
