# parrot.auth.oauth2_base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/auth/oauth2_base.py)

Generic OAuth 2.0 / PKCE manager for AI-Parrot toolkits.

Provides :class:`AbstractOAuth2Manager`, a reusable parallel of
:class:`parrot.auth.jira_oauth.JiraOAuthManager` from which any provider
(Office365, GitHub, Slack, …) can inherit. Concrete subclasses only need
to implement the four provider-specific hooks
(``_exchange_code``, ``_refresh_request``, ``_discover_identity``,
``_build_token_set``); the base class handles:

- Authorization URL generation with CSRF state nonces and optional PKCE
  ``code_verifier`` / ``code_challenge``.
- Token persistence in two layers: navigator-session vault (encrypted,
  long-lived) as source of truth + Redis (TTL-bounded) as hot cache.
- Distributed-lock-protected refresh so concurrent requests do not race
  on rotating refresh tokens.
- aiohttp setup/cleanup wiring.

The Jira-specific manager intentionally stays untouched (decision from
the planning phase) — this module is a parallel surface.

## Class `AbstractOAuth2Manager`

OAuth 2.0 lifecycle manager — provider-agnostic base.

Subclasses must set the following class attributes:

- ``provider_id``: short, unique string (``"o365"``, ``"github"``, …).
- ``authorization_url``: the provider's consent URL.
- ``token_url``: the provider's token endpoint.
- ``default_scopes``: scopes to request by default.
- ``token_set_cls``: subclass of :class:`AbstractOAuth2TokenSet`.

And implement the four hooks:

- :meth:`_exchange_code` — code + verifier → raw token JSON.
- :meth:`_refresh_request` — refresh_token → raw token JSON.
- :meth:`_discover_identity` — access_token → identity dict.
- :meth:`_build_token_set` — raw token JSON + identity → token set.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  |  |
| `redirect_uri` | `str` |  |  |
| `client_secret` | `Optional[str]` | `None` |  |
| `app` | `Optional[web.Application]` | `None` |  |
| `redis_url` | `Optional[str]` | `None` |  |
| `redis_client` | `Any` | `None` |  |
| `scopes` | `Optional[List[str]]` | `None` |  |
| `http_session` | `Optional[aiohttp.ClientSession]` | `None` |  |
| `credential_store` | `Optional[CredentialStore]` | `None` |  |
| `event_publisher` | `Optional[ConnectionEventPublisher]` | `None` |  |
| `callback_path` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `provider_id` | `str` |  |
| `authorization_url` | `str` |  |
| `token_url` | `str` |  |
| `default_scopes` | `List[str]` |  |
| `token_set_cls` | `Type[AbstractOAuth2TokenSet]` |  |
| `use_pkce` | `bool` |  |
| `require_client_secret` | `bool` |  |
| `scopes` | `List[str]` |  |

### Method `AbstractOAuth2Manager.bind_credential_store`

Late-bind a durable credential store after application startup.

Managers are constructed before navigator-auth publishes ``app["authdb"]``,
so the store chosen at construction is the generic default. The server's
startup hook calls this once the durable store can be built.

`bind_credential_store(store: CredentialStore, *, force: bool = False) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `CredentialStore` |  | The credential store to use from now on. |
| `force` | `bool` | `False` | Replace the store even when the caller supplied one explicitly. |

Returns: `bool` — ``True`` if the store was replaced, ``False`` if it was kept.

### Method `AbstractOAuth2Manager.setup`

Wire this manager into the aiohttp app passed at construction.

Idempotent. Stores the manager at
``app[f'oauth2_manager_{provider_id}']``, appends startup/cleanup
signals, and mounts ``GET {callback_path}`` via
:func:`parrot.auth.oauth2_routes.setup_oauth2_routes`.

`setup() -> None`

### Method `AbstractOAuth2Manager.principal_lock`

Serialize operations for one provider and principal; never nest.

`principal_lock(user_id: str) -> AsyncIterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |

Returns: `AsyncIterator[None]`

### Method `AbstractOAuth2Manager.aclose`

Close the underlying aiohttp session if this manager owns it.

`aclose() -> None`

### Method `AbstractOAuth2Manager.create_authorization_url`

Generate a provider consent URL with a CSRF state nonce.

Stores a Redis record under ``oauth2:{provider}:nonce:<nonce>`` with
a 10-minute TTL. The record carries ``channel``, ``user_id``, the
caller-supplied ``extra_state`` payload, and (if PKCE is enabled)
the ``code_verifier`` so the callback can complete the exchange.

`create_authorization_url(channel: str, user_id: str, extra_state: Optional[Dict[str, Any]] = None, *, principal: Optional[Principal] = None, scopes: Optional[List[str]] = None) -> Tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | Originating channel for the connection. |
| `user_id` | `str` |  | Channel-local user identifier. |
| `extra_state` | `Optional[Dict[str, Any]]` | `None` | Additional state preserved for the callback. |
| `principal` | `Optional[Principal]` | `None` | Bound platform principal for the connection. |
| `scopes` | `Optional[List[str]]` | `None` | Per-call consent scopes. When omitted, use manager defaults. |

Returns: `Tuple[str, str]` — ``(url, nonce)`` — the authorization URL and the state nonce.

### Method `AbstractOAuth2Manager.authorization_url_extra_params`

Provider hook for adding extra query params (e.g. ``prompt=consent``).

Default returns an empty dict; subclasses override as needed.

`authorization_url_extra_params() -> Dict[str, str]`

Returns: `Dict[str, str]`

### Method `AbstractOAuth2Manager.handle_callback`

Validate state, exchange code for tokens, persist, return token+state.

`handle_callback(code: str, state: str) -> Tuple[AbstractOAuth2TokenSet, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  | Authorization code from the provider. |
| `state` | `str` |  | CSRF nonce that was sent in the authorization URL. |

Returns: `Tuple[AbstractOAuth2TokenSet, Dict[str, Any]]` — ``(token_set, state_payload)``.

Raises:

- `ValueError` — If the nonce is missing/expired or the exchange fails.

### Method `AbstractOAuth2Manager.get_valid_token`

Return a principal's valid token from cache, store, or legacy storage.

`get_valid_token(channel: str, user_id: str, *, channel_user_id: Optional[str] = None) -> Optional[AbstractOAuth2TokenSet]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |
| `channel_user_id` | `Optional[str]` | `None` |  |

Returns: `Optional[AbstractOAuth2TokenSet]`

### Method `AbstractOAuth2Manager.is_connected`

Cheap connectivity check — does not call the provider.

`is_connected(channel: str, user_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `bool`

### Method `AbstractOAuth2Manager.revoke`

Revoke remotely best effort, delete all local copies, then publish.

`revoke(channel: str, user_id: str, *, channel_user_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |
| `channel_user_id` | `Optional[str]` | `None` |  |

## Class `AbstractOAuth2TokenSet`

Provider-agnostic OAuth 2.0 token set.

Subclasses extend with provider-specific identity fields
(e.g. ``tenant_id``, ``cloud_id``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `access_token` | `str` |  |  |
| `refresh_token` | `str` | `''` |  |
| `expires_at` | `float` | `0.0` |  |
| `scopes` | `List[str]` |  |  |
| `granted_at` | `float` | `0.0` |  |
| `last_refreshed_at` | `float` | `0.0` |  |
| `account_id` | `str` | `''` |  |
| `display_name` | `str` | `''` |  |
| `email` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_expired` | `bool` | Return ``True`` if the access token is at/past expiry (with leeway). |

## Alias `ConnectionEventPublisher`

Re-exported from [`parrot.auth.oauth2.events.ConnectionEventPublisher`](API-Reference-parrot.auth.oauth2.events).

## Class `CredentialPersistenceError`

The durable credential write failed; the operation must not report success.

## Class `CredentialStore`

Durable owner of an OAuth2 grant.

### Method `CredentialStore.load`

`load(user_id: str, provider: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `CredentialStore.save`

`save(user_id: str, provider: str, payload: Dict[str, Any], *, minted: bool, principal: Optional[Principal], state_payload: Optional[Dict[str, Any]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider` | `str` |  |  |
| `payload` | `Dict[str, Any]` |  |  |
| `minted` | `bool` |  |  |
| `principal` | `Optional[Principal]` |  |  |
| `state_payload` | `Optional[Dict[str, Any]]` |  |  |

### Method `CredentialStore.delete`

`delete(user_id: str, provider: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider` | `str` |  |  |

## Class `InvalidGrantError`

Provider rejected the refresh token; the grant is revoked locally.

## Alias `OAUTH2_LEGACY_KEYS_UNTIL`

Re-exported from [`parrot.conf.OAUTH2_LEGACY_KEYS_UNTIL`](API-Reference-parrot.conf).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Class `RefreshTransientError`

A transient refresh failure occurred; the grant is kept.

## Class `VaultUtilsCredentialStore`

Default store over vault helpers using a principal-scoped name.

### Method `VaultUtilsCredentialStore.load`

Load a credential, returning ``None`` when it is absent.

`load(user_id: str, provider: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `VaultUtilsCredentialStore.save`

Save a credential; metadata arguments support richer injected stores.

`save(user_id: str, provider: str, payload: Dict[str, Any], *, minted: bool, principal: Optional[Principal], state_payload: Optional[Dict[str, Any]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider` | `str` |  |  |
| `payload` | `Dict[str, Any]` |  |  |
| `minted` | `bool` |  |  |
| `principal` | `Optional[Principal]` |  |  |
| `state_payload` | `Optional[Dict[str, Any]]` |  |  |

### Method `VaultUtilsCredentialStore.delete`

Delete a credential.

`delete(user_id: str, provider: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider` | `str` |  |  |

## Alias `delete_vault_credential`

Re-exported from [`parrot.security.vault_utils.delete_vault_credential`](API-Reference-parrot.security.vault_utils).

## Attribute `logger`

## Alias `resolve_principal`

Re-exported from [`parrot.auth.principal.resolve_principal`](API-Reference-parrot.auth.principal).

## Alias `retrieve_vault_credential`

Re-exported from [`parrot.security.vault_utils.retrieve_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `store_vault_credential`

Re-exported from [`parrot.security.vault_utils.store_vault_credential`](API-Reference-parrot.security.vault_utils).
