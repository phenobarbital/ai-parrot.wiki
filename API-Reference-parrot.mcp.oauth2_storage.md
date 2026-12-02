# parrot.mcp.oauth2_storage

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/mcp/oauth2_storage.py)

VaultMCPTokenStorage — adapter bridging MCP SDK's TokenStorage protocol to
AI-Parrot's :class:`~parrot.mcp.oauth.VaultTokenStore`.

The MCP SDK expects a ``TokenStorage`` implementation for persisting OAuth2
tokens and client registration information; this adapter delegates all
storage operations to the encrypted Vault infrastructure already used by the
rest of the platform.

## Class `VaultMCPTokenStorage`

MCP SDK ``TokenStorage`` adapter backed by AI-Parrot's Vault.

Bridges the MCP SDK ``TokenStorage`` protocol to
:class:`~parrot.mcp.oauth.VaultTokenStore` for encrypted token
persistence.  A separate vault credential name is used for client
registration information vs. access tokens.

Degrades gracefully when the Vault is unavailable: operations log a
warning and return ``None`` / no-op instead of raising exceptions,
so the in-memory token state remains usable during the current session.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Caller's user identifier (scopes token storage per user). |
| `server_name` | `str` |  | MCP server slug (e.g. ``"netsuite"``). |
| `vault_store` | `Optional[VaultTokenStore]` | `None` | Optional :class:`~parrot.mcp.oauth.VaultTokenStore` instance.  A default instance is created when ``None``. |

### Method `VaultMCPTokenStorage.get_tokens`

Retrieve stored OAuth2 tokens from the Vault.

`get_tokens() -> OAuthToken | None`

Returns: `OAuthToken | None` — class:`mcp.shared.auth.OAuthToken` if tokens are stored, ``None`` if absent or vault is unavailable.

### Method `VaultMCPTokenStorage.set_tokens`

Persist OAuth2 tokens to the Vault.

`set_tokens(tokens: OAuthToken) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tokens` | `OAuthToken` |  | :class:`mcp.shared.auth.OAuthToken` to store. |

### Method `VaultMCPTokenStorage.get_client_info`

Retrieve stored OAuth2 client registration data from the Vault.

`get_client_info() -> OAuthClientInformationFull | None`

Returns: `OAuthClientInformationFull | None` — class:`mcp.shared.auth.OAuthClientInformationFull` if stored, ``None`` if absent or vault unavailable.

### Method `VaultMCPTokenStorage.set_client_info`

Persist OAuth2 client registration data to the Vault.

Uses a separate vault credential key from the access tokens so they
can be updated independently.

`set_client_info(client_info: OAuthClientInformationFull) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_info` | `OAuthClientInformationFull` |  | :class:`mcp.shared.auth.OAuthClientInformationFull` to store. |

## Alias `VaultTokenStore`

Re-exported from [`parrot.mcp.oauth.VaultTokenStore`](API-Reference-parrot.mcp.oauth).
