# parrot.cli.connect

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/cli/connect.py)

`parrot connect` / `connections` / `disconnect` (FEAT-774 M6).

## Alias `CachedConnection`

Re-exported from [`parrot.auth.oauth2.local_cache.CachedConnection`](API-Reference-parrot.auth.oauth2.local_cache).

## Class `ConnectFailed`

A connect attempt ended without a connection (one-line reason).

## Alias `ConnectionCache`

Re-exported from [`parrot.auth.oauth2.local_cache.ConnectionCache`](API-Reference-parrot.auth.oauth2.local_cache).

## Alias `LoginStore`

Re-exported from [`parrot.cli.login.LoginStore`](API-Reference-parrot.cli.login).

## Alias `NotLoggedIn`

Re-exported from [`parrot.auth.oauth2.remote_client.NotLoggedIn`](API-Reference-parrot.auth.oauth2.remote_client).

## Alias `ServerConnectionsClient`

Re-exported from [`parrot.auth.oauth2.remote_client.ServerConnectionsClient`](API-Reference-parrot.auth.oauth2.remote_client).

## Function `connect`

Connect PROVIDER for the current CLI login.

`connect(provider: str, scopes: Optional[str], no_browser: bool, paste: bool, device: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |
| `scopes` | `Optional[str]` |  |  |
| `no_browser` | `bool` |  |  |
| `paste` | `bool` |  |  |
| `device` | `bool` |  |  |

## Function `connections`

List provider connections for the current CLI login.

`connections() -> None`

## Function `disconnect`

Disconnect PROVIDER and remove its locally cached token.

`disconnect(provider: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |

## Attribute `logger`

## Alias `open_connection_cache`

Re-exported from [`parrot.auth.oauth2.local_cache.open_connection_cache`](API-Reference-parrot.auth.oauth2.local_cache).

## Alias `parse_pasted_redirect`

Re-exported from [`parrot.auth.oauth2.paste.parse_pasted_redirect`](API-Reference-parrot.auth.oauth2.paste).

## Function `run_connect`

Connect a provider and pull its access token into the encrypted cache.

`run_connect(client: ServerConnectionsClient, cache: ConnectionCache, provider: str, *, scopes: Optional[List[str]], open_browser: bool, paste: bool, device: bool, prompt: Callable[[str], str], echo: Callable[[str], None], poll_interval_s: float = 2.0) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `ServerConnectionsClient` |  |  |
| `cache` | `ConnectionCache` |  |  |
| `provider` | `str` |  |  |
| `scopes` | `Optional[List[str]]` |  |  |
| `open_browser` | `bool` |  |  |
| `paste` | `bool` |  |  |
| `device` | `bool` |  |  |
| `prompt` | `Callable[[str], str]` |  |  |
| `echo` | `Callable[[str], None]` |  |  |
| `poll_interval_s` | `float` | `2.0` |  |

Returns: `Dict[str, Any]`
