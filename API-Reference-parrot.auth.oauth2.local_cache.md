# parrot.auth.oauth2.local_cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/auth/oauth2/local_cache.py)

AES-GCM local cache of provider access tokens + remote resolver (FEAT-774 M4). Never stores refresh tokens.

## Class `CachedConnection`

Locally cached provider access token metadata.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |
| `access_token` | `str` |  |  |
| `expires_at` | `float` |  |  |
| `scopes` | `List[str]` |  |  |
| `account_id` | `str` | `''` |  |
| `pulled_at` | `float` |  |  |

## Class `ConnectionCache`

Encrypted JSON map provider → CachedConnection at ``path`` (0600).

Reads accept only a regular, non-symlink file owned by the current user with no group/other
permission bits. Writes hold an exclusive ``flock`` on the 0600 sidecar ``<path>.lock`` across
the whole read-modify-write, so concurrent processes (REPL, ``mcp-local``) never lose an entry.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `key` | `bytes` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `lock_path` | `Path` | Return the sidecar lock path held across read-modify-write cycles. |

### Method `ConnectionCache.get`

Return a provider entry when it is present in the encrypted cache.

`get(provider: str) -> Optional[CachedConnection]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |

Returns: `Optional[CachedConnection]`

### Method `ConnectionCache.put`

Store or replace one provider's access-token entry.

`put(entry: CachedConnection) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `CachedConnection` |  |  |

### Method `ConnectionCache.delete`

Delete one provider, or the whole file when ``provider`` is None.

`delete(provider: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `Optional[str]` | `None` |  |

## Alias `CredentialBroker`

Re-exported from [`parrot.auth.broker.core.CredentialBroker`](API-Reference-parrot.auth.broker.core).

## Alias `CredentialResolver`

Re-exported from [`parrot.auth.credentials.CredentialResolver`](API-Reference-parrot.auth.credentials).

## Alias `LoginStore`

Re-exported from [`parrot.cli.login.LoginStore`](API-Reference-parrot.cli.login).

## Alias `NotConnected`

Re-exported from [`parrot.auth.oauth2.remote_client.NotConnected`](API-Reference-parrot.auth.oauth2.remote_client).

## Class `RemoteConnectionResolver`

Answer from cache, otherwise pull a token from the server once per provider.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |
| `cache` | `ConnectionCache` |  |  |
| `client` | `ServerConnectionsClient` |  |  |
| `skew_s` | `int` | `60` |  |

### Method `RemoteConnectionResolver.resolve`

Return a fresh access token, or ``None`` when the provider is disconnected.

`resolve(channel: str, user_id: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `Optional[str]`

### Method `RemoteConnectionResolver.get_auth_url`

Start the server-owned authorization flow and return its URL.

`get_auth_url(channel: str, user_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `str`

## Alias `ServerConnectionsClient`

Re-exported from [`parrot.auth.oauth2.remote_client.ServerConnectionsClient`](API-Reference-parrot.auth.oauth2.remote_client).

## Function `build_cli_broker`

Register an OAuth2 remote resolver for every declared provider.

`build_cli_broker(store: LoginStore, providers: Iterable[str], *, client: Optional[ServerConnectionsClient] = None) -> CredentialBroker`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `LoginStore` |  |  |
| `providers` | `Iterable[str]` |  |  |
| `client` | `Optional[ServerConnectionsClient]` | `None` |  |

Returns: `CredentialBroker`

## Attribute `logger`

## Function `open_connection_cache`

Build a cache next to the login file using its per-login cache key.

`open_connection_cache(store: LoginStore) -> ConnectionCache`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `LoginStore` |  |  |

Returns: `ConnectionCache`
