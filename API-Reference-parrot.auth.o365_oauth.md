# parrot.auth.o365_oauth

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/auth/o365_oauth.py)

Office 365 (Microsoft Graph) OAuth 2.0 manager with PKCE.

Concrete :class:`parrot.auth.oauth2_base.AbstractOAuth2Manager` for
Microsoft Identity Platform delegated (3LO) auth, supporting both
personal and work/school accounts.

The manager talks directly to ``https://login.microsoftonline.com`` and
``https://graph.microsoft.com`` — it does not depend on MSAL, since the
abstract base already handles the moving parts (PKCE, nonces, refresh
locks, vault persistence). The Graph SDK is only used by the toolkit
when calling actual API endpoints.

## Alias `AbstractOAuth2Manager`

Re-exported from [`parrot.auth.oauth2_base.AbstractOAuth2Manager`](API-Reference-parrot.auth.oauth2_base).

## Alias `AbstractOAuth2TokenSet`

Re-exported from [`parrot.auth.oauth2_base.AbstractOAuth2TokenSet`](API-Reference-parrot.auth.oauth2_base).

## Alias `CredentialPersistenceError`

Re-exported from [`parrot.auth.oauth2_base.CredentialPersistenceError`](API-Reference-parrot.auth.oauth2_base).

## Attribute `DEFAULT_O365_SCOPES`

Type: `List[str]`

## Alias `InvalidGrantError`

Re-exported from [`parrot.auth.oauth2_base.InvalidGrantError`](API-Reference-parrot.auth.oauth2_base).

## Class `O365OAuthManager`

Microsoft Identity Platform OAuth 2.0 (PKCE + client_secret).

The authorization and token endpoints embed the tenant ID; pass
``"common"`` to support both personal and work accounts in one app
registration. ``handle_callback`` resolves user identity via
``GET https://graph.microsoft.com/v1.0/me`` and stores the result on
:class:`O365TokenSet`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  |  |
| `client_secret` | `str` |  |  |
| `redirect_uri` | `str` |  |  |
| `tenant_id` | `str` | `'common'` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `provider_id` | `str` |  |
| `default_scopes` | `List[str]` |  |
| `token_set_cls` | `ClassVar` |  |
| `use_pkce` | `bool` |  |
| `require_client_secret` | `bool` |  |
| `GRAPH_ME_URL` | `str` |  |

### Method `O365OAuthManager.authorization_url_extra_params`

Force consent prompt and request the account selection screen.

``prompt=select_account`` lets the user pick a different tenant if
they have several Microsoft accounts. ``access_type=offline`` is
Microsoft's documented way to ensure a refresh_token comes back.

`authorization_url_extra_params() -> Dict[str, str]`

Returns: `Dict[str, str]`

### Method `O365OAuthManager.refresh_access_token`

Public, stateless Entra refresh: exchange a refresh_token for a new token dict.

Reused by the device-code resolver (FEAT-266) so it can silently
refresh an expired Entra token via the same code path the 3LO flow
already uses, without depending on the private :meth:`_refresh_request`
hook. Does NOT persist the new token — the caller is responsible for
persisting to its own canonical store (e.g. ``VaultTokenSync``).

`refresh_access_token(refresh_token: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `refresh_token` | `str` |  | The Entra refresh token to exchange. |

Returns: `Dict[str, Any]` — The raw JSON token response (``access_token``, ``refresh_token``, ``expires_in``, ``scope``, …).

Raises:

- `InvalidGrantError` — When Microsoft returns ``invalid_grant``.
- `RefreshTransientError` — For network errors, rate limits, and 5xx responses.
- `RuntimeError` — For other OAuth failures.

### Method `O365OAuthManager.store_device_grant`

Persist a freshly minted device-code token response as the principal's single O365 record.

`store_device_grant(principal: Principal, payload: Dict[str, Any], *, channel: str) -> O365TokenSet`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  |  |
| `payload` | `Dict[str, Any]` |  |  |
| `channel` | `str` |  |  |

Returns: `O365TokenSet`

Raises:

- `CredentialPersistenceError` — durable write failed (no Redis key is written).
- `ValueError` — identity discovery failed or ``payload`` has no access token.

### Method `O365OAuthManager.migrate_legacy_device_grant`

Convert one legacy ``o365:*`` dict (absolute ``expires_at``); ``None`` when a current record already wins.

`migrate_legacy_device_grant(principal: Principal, legacy: Dict[str, Any], *, channel: str) -> Optional[O365TokenSet]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  |  |
| `legacy` | `Dict[str, Any]` |  |  |
| `channel` | `str` |  |  |

Returns: `Optional[O365TokenSet]`

Raises:

- `InvalidGrantError` — legacy refresh token is dead (caller falls back to the device flow; legacy kept).
- `RefreshTransientError` — transient refresh/discovery failure (retryable; legacy kept).
- `CredentialPersistenceError` — durable write failed (legacy kept).

### Method `O365OAuthManager.legacy_migration_allowed`

``False`` once the principal disconnected o365: its legacy grant must never be re-imported.

`legacy_migration_allowed(user_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |

Returns: `bool`

### Method `O365OAuthManager.revoke`

Tombstone legacy migration for this principal, then revoke as the base class does.

The tombstone is written first: ``migrate_legacy_device_grant`` re-checks it under
``principal_lock``, so a concurrent migration can never re-import the legacy grant between
the delete and the tombstone. If the revoke itself then fails the tombstone stays (fail closed).

`revoke(channel: str, user_id: str, *, channel_user_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |
| `channel_user_id` | `Optional[str]` | `None` |  |

## Class `O365TokenSet`

Office 365 token set extension.

Adds Microsoft Graph identity fields populated from ``/me``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tenant_id` | `str` |  |
| `user_principal_name` | `str` |  |
| `id_token` | `Optional[str]` |  |
| `grant_origin` | `Literal['authorization_code', 'device_code']` |  |

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `RefreshTransientError`

Re-exported from [`parrot.auth.oauth2_base.RefreshTransientError`](API-Reference-parrot.auth.oauth2_base).

## Attribute `logger`
