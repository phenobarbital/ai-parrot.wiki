# parrot.auth.oauth2.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/auth/oauth2/service.py)

IntegrationsService — orchestration layer for the OAuth2 integration flows.

Provides principal-scoped listing and status, channel-neutral connect and
credential persistence, and disconnect orchestration.

All origin validation is performed here (not in the handler) so that it is
covered by service-level unit tests.

PBAC convention
---------------
When the ``abac`` PDP is absent from the request (or when this service is called
without a request), the service fails **closed** for the integrations surface
(overrides the general fail-open convention in ``AgentTalk._check_pbac_agent_access``).
This was resolved as the correct behaviour for FEAT-144 Q-B.

## Alias `AuthRequiredPayload`

Re-exported from [`parrot.auth.credentials.AuthRequiredPayload`](API-Reference-parrot.auth.credentials).

## Alias `ConnectInitResponse`

Re-exported from [`parrot.auth.oauth2.models.ConnectInitResponse`](API-Reference-parrot.auth.oauth2.models).

## Alias `ConnectionAuthorizer`

Re-exported from [`parrot.auth.oauth2.authorization.ConnectionAuthorizer`](API-Reference-parrot.auth.oauth2.authorization).

## Alias `DisconnectResponse`

Re-exported from [`parrot.auth.oauth2.models.DisconnectResponse`](API-Reference-parrot.auth.oauth2.models).

## Alias `IntegrationDescriptor`

Re-exported from [`parrot.auth.oauth2.models.IntegrationDescriptor`](API-Reference-parrot.auth.oauth2.models).

## Class `IntegrationsService`

Orchestrates OAuth2 provider registry, persistence, and PBAC checks.

All public methods are coroutines. Instantiate once per request: the
service memoizes the ``VaultTokenSync`` used to probe stored tokens, so one
listing loads each user's vault only once.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vault_token_sync` | `Any` | `None` | Optional pre-built token reader (tests / callers that already hold one). |
| `authorizer` | `Optional[ConnectionAuthorizer]` | `None` |  |

### Method `IntegrationsService.list_for_principal`

Return one PBAC-filtered descriptor per registered provider.

`list_for_principal(user_id: str, request: Any = None, *, principal: Optional[Principal] = None, permission_context: Optional['PermissionContext'] = None) -> List[IntegrationDescriptor]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Navigator user identifier. |
| `request` | `Any` | `None` | Optional aiohttp request used for PBAC evaluation. When ``None`` or when ``abac`` is absent, the service fails closed and returns an empty list. |
| `principal` | `Optional[Principal]` | `None` | Bound platform principal for request-independent authorization. |
| `permission_context` | `Optional['PermissionContext']` | `None` |  |

Returns: `List[IntegrationDescriptor]` — List of :class:`~parrot.integrations.oauth2.models.IntegrationDescriptor` instances, one per allowed provider.

### Method `IntegrationsService.list_for_user`

Return principal connections for an agent-scoped compatibility route.

`list_for_user(user_id: str, agent_id: str, request: Any = None) -> List[IntegrationDescriptor]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Navigator user identifier. |
| `agent_id` | `str` |  | Ignored legacy agent identifier. |
| `request` | `Any` | `None` | Optional aiohttp request used for PBAC evaluation. |

Returns: `List[IntegrationDescriptor]` — The principal-scoped integration descriptors.

### Method `IntegrationsService.start_connect`

Authorize and initialize a channel-neutral OAuth2 connection.

`start_connect(user_id: str, provider_id: str, return_origin: Optional[str] = None, *, channel: str = _WEB_CHANNEL, principal: Optional[Principal] = None, scopes: Optional[List[str]] = None, request: Any = None, extra_state: Optional[Dict[str, Any]] = None, permission_context: Optional['PermissionContext'] = None) -> ConnectInitResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Navigator user identifier. |
| `provider_id` | `str` |  | Provider identifier, e.g. ``"jira"``. |
| `return_origin` | `Optional[str]` | `None` | Web popup origin, validated only for web requests. |
| `channel` | `str` | `_WEB_CHANNEL` | Originating channel. |
| `principal` | `Optional[Principal]` | `None` | Bound platform principal. Required outside web. |
| `scopes` | `Optional[List[str]]` | `None` | Requested scopes for PBAC context and response. |
| `request` | `Any` | `None` | aiohttp request used for PBAC evaluation. |
| `extra_state` | `Optional[Dict[str, Any]]` | `None` | Additional signed state fields. |
| `permission_context` | `Optional['PermissionContext']` | `None` |  |

Returns: `ConnectInitResponse` — class:`~parrot.integrations.oauth2.models.ConnectInitResponse` with the authorization URL, opaque state nonce, and scopes.

Raises:

- `ValueError` — If ``return_origin`` is not in the allowed origins list.
- `ValueError` — If ``provider_id`` is not registered.

### Method `IntegrationsService.status`

Return the PBAC-filtered descriptor for one provider.

`status(user_id: str, provider_id: str, request: Any = None, *, principal: Optional[Principal] = None, permission_context: Optional['PermissionContext'] = None) -> IntegrationDescriptor`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider_id` | `str` |  |  |
| `request` | `Any` | `None` |  |
| `principal` | `Optional[Principal]` | `None` |  |
| `permission_context` | `Optional['PermissionContext']` | `None` |  |

Returns: `IntegrationDescriptor`

### Method `IntegrationsService.disconnect`

Revoke and delete one provider connection for a principal.

`disconnect(user_id: str, provider_id: str, request: Any = None, *, channel: str = _WEB_CHANNEL, principal: Optional[Principal] = None, permission_context: Optional['PermissionContext'] = None) -> DisconnectResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Navigator user identifier. |
| `provider_id` | `str` |  | Provider identifier, e.g. ``"jira"``. |
| `request` | `Any` | `None` | aiohttp request used for PBAC evaluation. |
| `channel` | `str` | `_WEB_CHANNEL` |  |
| `principal` | `Optional[Principal]` | `None` | Bound platform principal for request-independent authorization. |
| `permission_context` | `Optional['PermissionContext']` | `None` |  |

Returns: `DisconnectResponse` — class:`~parrot.integrations.oauth2.models.DisconnectResponse` with ``disconnected=True``.

### Method `IntegrationsService.persist_credential`

Upsert a ``users_integrations`` row from any provider's token set.

Called from the web-channel branch of both Jira and the generic
OAuth2 callback after a successful authorization code exchange.

`persist_credential(user_id: str, provider_id: str, token_set: Any, *, channel: str, canonical_identity: Optional[str] = None) -> UsersIntegrationRow`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Navigator user identifier. |
| `provider_id` | `str` |  | Provider identifier (``"jira"``, ``"o365"``, …). |
| `token_set` | `Any` |  | Provider-specific token set (duck-typed). Must expose ``account_id``, ``display_name``, ``email``, ``scopes``. Optional Jira-only fields (``cloud_id``, ``site_url``) are read with ``getattr`` and forwarded when present. |
| `channel` | `str` |  | Channel that completed or used the connection. |
| `canonical_identity` | `Optional[str]` | `None` | Stable cross-channel identity when known. |

Returns: `UsersIntegrationRow` — class:`~parrot.integrations.oauth2.models.UsersIntegrationRow` that was persisted.

### Method `IntegrationsService.whoami`

Return the Navigator identity of the authenticated caller (CLI `parrot whoami`, M2 resolver).

`whoami(user_id: str, request: Any = None) -> WhoAmI`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `request` | `Any` | `None` |  |

Returns: `WhoAmI`

### Method `IntegrationsService.pull_access_token`

Vend the provider access token for ``user_id`` (PBAC integration:use, fail closed, audited).

`pull_access_token(user_id: str, provider_id: str, request: Any = None) -> PulledToken`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider_id` | `str` |  |  |
| `request` | `Any` | `None` |  |

Returns: `PulledToken`

### Method `IntegrationsService.complete_connect`

Paste fallback (S10): verify the nonce belongs to ``user_id``, then exchange + persist.

`complete_connect(user_id: str, provider_id: str, *, code: str, state: str, channel: str, request: Any = None) -> IntegrationDescriptor`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider_id` | `str` |  |  |
| `code` | `str` |  |  |
| `state` | `str` |  |  |
| `channel` | `str` |  |  |
| `request` | `Any` | `None` |  |

Returns: `IntegrationDescriptor`

### Method `IntegrationsService.device_start`

Start a provider RFC 8628 grant while retaining the device code server-side.

`device_start(user_id: str, provider_id: str, *, principal: Principal, request: Any = None, scopes: Optional[List[str]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider_id` | `str` |  |  |
| `principal` | `Principal` |  |  |
| `request` | `Any` | `None` |  |
| `scopes` | `Optional[List[str]]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `IntegrationsService.device_poll`

Poll one device grant and persist its completed credential for its owner.

`device_poll(user_id: str, provider_id: str, *, handle: str, request: Any = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider_id` | `str` |  |  |
| `handle` | `str` |  |  |
| `request` | `Any` | `None` |  |

Returns: `Dict[str, Any]`

## Alias `NotConnected`

Re-exported from [`parrot.auth.oauth2.models.NotConnected`](API-Reference-parrot.auth.oauth2.models).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `PulledToken`

Re-exported from [`parrot.auth.oauth2.models.PulledToken`](API-Reference-parrot.auth.oauth2.models).

## Alias `UsersIntegrationRow`

Re-exported from [`parrot.auth.oauth2.models.UsersIntegrationRow`](API-Reference-parrot.auth.oauth2.models).

## Alias `WhoAmI`

Re-exported from [`parrot.auth.oauth2.models.WhoAmI`](API-Reference-parrot.auth.oauth2.models).

## Alias `delete_users_integration`

Re-exported from [`parrot.auth.oauth2.persistence.delete_users_integration`](API-Reference-parrot.auth.oauth2.persistence).

## Alias `get_users_integration`

Re-exported from [`parrot.auth.oauth2.persistence.get_users_integration`](API-Reference-parrot.auth.oauth2.persistence).

## Alias `list_users_integrations`

Re-exported from [`parrot.auth.oauth2.persistence.list_users_integrations`](API-Reference-parrot.auth.oauth2.persistence).

## Attribute `logger`

## Alias `upsert_users_integration`

Re-exported from [`parrot.auth.oauth2.persistence.upsert_users_integration`](API-Reference-parrot.auth.oauth2.persistence).
