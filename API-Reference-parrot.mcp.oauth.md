# parrot.mcp.oauth

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/mcp/oauth.py)

## Class `InMemoryTokenStore`

Simple in-memory token store (not persistent).

### Method `InMemoryTokenStore.get`

`get(user_id, server_name)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` |  |  |  |
| `server_name` |  |  |  |

### Method `InMemoryTokenStore.set`

`set(user_id, server_name, token)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` |  |  |  |
| `server_name` |  |  |  |
| `token` |  |  |  |

### Method `InMemoryTokenStore.delete`

`delete(user_id, server_name)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` |  |  |  |
| `server_name` |  |  |  |

## Class `NetSuiteM2MAuth`

OAuth2 Client Credentials (M2M) for NetSuite using certificate-based JWT assertion.

NetSuite M2M requires a signed JWT as the ``client_assertion`` when
requesting an access token. The JWT is signed with the private key whose
matching X.509 certificate was uploaded to the NetSuite Integration Record.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  | OAuth2 client ID from the NetSuite integration record. |
| `certificate_id` | `str` |  | Certificate ID shown in NetSuite after uploading the public certificate. |
| `private_key_path` | `str` |  | Path to the PEM-encoded RSA private key file. |
| `account_id` | `str` |  | NetSuite account ID (e.g. ``"4984231"``). |
| `token_url` | `str \| None` | `None` | NetSuite token endpoint. Built automatically when ``None``. |
| `scopes` | `list[str] \| None` | `None` | OAuth2 scopes (default ``["mcp"]``). |
| `token_store` | `TokenStore \| None` | `None` | Optional :class:`TokenStore` for persisting tokens. |

### Method `NetSuiteM2MAuth.ensure_token`

Obtain or refresh an access token via Client Credentials grant.

`ensure_token(user_id: str = 'm2m') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` | `'m2m'` |  |

Returns: `str`

### Method `NetSuiteM2MAuth.token_supplier`

Synchronous hook called by the HTTP transport before each request.

`token_supplier() -> str | None`

Returns: `str | None`

## Class `RedisTokenStore`

Redis-based token store.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` |  |  |  |

### Method `RedisTokenStore.get`

`get(user_id, server_name)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` |  |  |  |
| `server_name` |  |  |  |

### Method `RedisTokenStore.set`

`set(user_id, server_name, token)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` |  |  |  |
| `server_name` |  |  |  |
| `token` |  |  |  |

### Method `RedisTokenStore.delete`

`delete(user_id, server_name)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` |  |  |  |
| `server_name` |  |  |  |

## Class `TokenStore`

Abstract token store interface.

### Method `TokenStore.get`

`get(user_id: str, server_name: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `server_name` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `TokenStore.set`

`set(user_id: str, server_name: str, token: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `server_name` | `str` |  |  |
| `token` | `Dict[str, Any]` |  |  |

### Method `TokenStore.delete`

`delete(user_id: str, server_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `server_name` | `str` |  |  |

## Class `VaultTokenStore`

Vault-backed token store that encrypts OAuth tokens using AES-GCM.

Persists tokens in the DocumentDB Vault (via vault_utils) so they survive
agent restarts. Falls back gracefully when the credential is not found or
vault keys are unavailable.

The credential name follows the pattern ``mcp_oauth_{server_name}_{user_id}``.

### Method `VaultTokenStore.get`

Retrieve a stored OAuth token from the Vault.

`get(user_id: str, server_name: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner's user identifier. |
| `server_name` | `str` |  | MCP server slug. |

Returns: `Optional[Dict[str, Any]]` — Decrypted token dict, or ``None`` if not found or vault unavailable.

### Method `VaultTokenStore.set`

Encrypt and persist an OAuth token in the Vault.

Degrades gracefully when vault keys are unavailable: logs a warning
and returns without raising so the in-memory token remains usable.

`set(user_id: str, server_name: str, token: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner's user identifier. |
| `server_name` | `str` |  | MCP server slug. |
| `token` | `Dict[str, Any]` |  | Token dict to store (e.g. access_token, refresh_token, expires_at). |

### Method `VaultTokenStore.delete`

Remove a stored OAuth token from the Vault.

Tolerates a missing credential (already deleted) and vault
unavailability — both are logged at warning level without raising.

`delete(user_id: str, server_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner's user identifier. |
| `server_name` | `str` |  | MCP server slug. |

## Alias `delete_vault_credential`

Re-exported from [`parrot.security.vault_utils.delete_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `retrieve_vault_credential`

Re-exported from [`parrot.security.vault_utils.retrieve_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `store_vault_credential`

Re-exported from [`parrot.security.vault_utils.store_vault_credential`](API-Reference-parrot.security.vault_utils).
