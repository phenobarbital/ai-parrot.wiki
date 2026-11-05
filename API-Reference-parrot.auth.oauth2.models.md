# parrot.auth.oauth2.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/auth/oauth2/models.py)

Pydantic wire models for the OAuth2 integration layer.

These models represent the data contracts between:
- the HTTP API (``IntegrationsHandler``) and its callers,
- the ``AgentTalk`` envelope response, and
- the DocumentDB persistence layer (``UsersIntegrationRow``).

## Class `AuthRequiredEnvelope`

Single-body response returned by ``AgentTalk`` when a tool raises
``AuthorizationRequired``.

The frontend detects ``type == "auth_required"`` and renders a
``ConnectIntegrationPill`` inline in the chat.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['auth_required']` | `'auth_required'` | Discriminator literal — always ``"auth_required"``. |
| `provider` | `str` |  | Provider identifier, e.g. ``"jira"``. |
| `tool_name` | `Optional[str]` | `None` | Name of the tool that triggered the exception. |
| `auth_url` | `Optional[str]` | `None` | Authorization URL to open in the popup (may be absent if the provider could not generate one at exception time). |
| `scopes` | `List[str]` |  | Scopes needed by the provider. |
| `message` | `str` |  | Human-readable explanation surfaced in the chat UI. |
| `auth_kind` | `Optional[str]` | `None` | Authentication flow used by the provider. |
| `user_code` | `Optional[str]` | `None` | Device-code flow code for the user to enter. |
| `verification_uri` | `Optional[str]` | `None` | Device-code flow verification URL. |
| `expires_in` | `Optional[int]` | `None` | Seconds until the device code expires. |
| `retry_safe` | `bool` | `False` | Server-authored; True only when the server proved no tool body began. Absent/False means no automatic resend. |

## Alias `AuthRequiredPayload`

Re-exported from [`parrot.auth.credentials.AuthRequiredPayload`](API-Reference-parrot.auth.credentials).

## Class `ChannelLinkPreview`

Read-only preview of a pending channel link (FEAT-777 M2/M5).

Returned by ``GET /api/v1/channel-links/{nonce}`` before the user confirms.
Never carries the nonce or any credential material.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | Channel being linked (``"slack"`` in v1). |
| `channel_user_id` | `str` |  | Team-qualified channel id, ``"{team_id}:{slack_user_id}"``. |
| `team_id` | `str` |  | Slack workspace id shown to the user. |
| `nav_user_id` | `str` |  | Navigator user id of the logged-in session that would own the link. |

## Class `ConnectInitRequest`

Request body for ``POST .../integrations/{agent_id}/{provider}/connect``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `return_origin` | `Optional[str]` | `None` | The caller's ``window.location.origin`` used as the ``postMessage`` target in the popup callback page.  When absent, the server reads ``request.headers["Origin"]``. |

## Class `ConnectInitResponse`

Response for the connect-init endpoint.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `auth_url` | `str` |  | Full Atlassian authorization URL to open in a popup. |
| `state` | `str` |  | Opaque CSRF nonce; the client must not interpret it. |
| `scopes` | `List[str]` |  | Scopes included in the authorization request. |
| `expires_in` | `int` | `600` | Seconds the nonce remains valid (default 600). |

## Class `DisconnectResponse`

Response for the disconnect endpoint.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  | Provider that was disconnected. |
| `disconnected` | `bool` | `True` | Always ``True`` on success. |

## Class `EnableResponse`

Response for the confirm-enable endpoint.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `integration` | `IntegrationDescriptor` |  | Integration descriptor returned by the compatibility endpoint. |

## Class `IntegrationDescriptor`

Describes one OAuth2-capable integration for the menu listing.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  | Provider identifier, e.g. ``"jira"``. |
| `display_name` | `str` |  | Human-readable name, e.g. ``"Jira"``. |
| `icon` | `Optional[str]` | `None` | Icon identifier (Material Design Icons key) or URL. |
| `default_scopes` | `List[str]` |  | Scopes requested during the OAuth consent screen. |
| `connected` | `bool` | `False` | Whether the integration is usable (``status == "connected"``). |
| `status` | `Optional[IntegrationStatus]` | `None` | ``connected`` (row + readable tokens), ``disconnected`` (no row) or ``needs_reconnect`` (row exists but its vault tokens are missing or unreadable — the user must re-link the provider). |
| `account_id` | `Optional[str]` | `None` | Provider-side account identifier (available when connected). |
| `display_account_name` | `Optional[str]` | `None` | Human-readable account name. |
| `email` | `Optional[str]` | `None` | Account email (if the provider exposes it). |
| `connected_at` | `Optional[datetime]` | `None` | Timestamp when the credential was first stored. |
| `grant_origin` | `Optional[str]` | `None` | ``authorization_code`` \| ``device_code``; display/audit only (FEAT-777 M3). |
| `channels` | `List[str]` |  |  |
| `scopes_granted` | `List[str]` |  |  |
| `expires_at` | `Optional[float]` | `None` |  |
| `updated_at` | `Optional[datetime]` | `None` |  |

## Attribute `IntegrationStatus`

## Class `NotConnected`

No active connection for the provider; ``payload`` is the 409 body.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `AuthRequiredPayload` |  |  |

## Class `PulledToken`

POST /api/v1/connections/{provider}/token — access token only, NEVER a refresh token (S5).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |
| `access_token` | `str` |  |  |
| `expires_at` | `float` |  |  |
| `scopes` | `List[str]` |  |  |
| `account_id` | `str` | `''` |  |

## Class `UsersIntegrationRow`

Durable credential record stored in the ``users_integrations`` collection.

The composite key is ``(user_id, provider)``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Navigator user identifier. |
| `provider` | `str` |  | Provider identifier, e.g. ``"jira"``. |
| `canonical_identity` | `Optional[str]` | `None` | Stable identity shared across channel-specific IDs. |
| `channels` | `List[str]` |  | Every channel that connected or used this integration. |
| `status` | `Literal['active', 'revoked', 'needs_reconnect']` | `'active'` | ``"active"`` while the credential is usable; ``"revoked"`` after explicit disconnect, or ``"needs_reconnect"`` when credentials must be replaced. |
| `account_id` | `str` |  | Provider-side account ID (e.g. Atlassian ``accountId``). |
| `display_name` | `str` |  | Human-readable account name. |
| `email` | `Optional[str]` | `None` | Account email. |
| `scopes` | `List[str]` |  | Scopes granted during consent. |
| `scopes_granted` | `List[str]` |  | Explicitly granted provider scopes. |
| `expires_at` | `Optional[float]` | `None` | Access-token expiry timestamp, when available. |
| `cloud_id` | `Optional[str]` | `None` | Atlassian cloud ID (Jira-specific). |
| `site_url` | `Optional[str]` | `None` | Atlassian site URL. |
| `connected_at` | `datetime` |  | When the credential was first stored. |
| `grant_origin` | `Optional[str]` | `None` | ``authorization_code`` \| ``device_code``; display/audit only (FEAT-777 M3). |
| `updated_at` | `Optional[datetime]` | `None` | When the credential status or token data was last updated. |
| `last_used_at` | `Optional[datetime]` | `None` | When the credential was last used (updated by the toolkit). |

## Class `WhoAmI`

GET /api/v1/connections/me — the Navigator principal behind a CLI bearer.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `tenant_id` | `Optional[str]` | `None` |  |
| `canonical_identity` | `Optional[str]` | `None` |  |
| `email` | `Optional[str]` | `None` |  |
| `roles` | `List[str]` |  |  |
| `scopes` | `List[str]` |  |  |
