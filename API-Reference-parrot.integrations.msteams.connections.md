# parrot.integrations.msteams.connections

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/connections.py)

Teams connections (FEAT-775): principal source, permission context, notifier and cards.

TASK-5066 owns the principal/context part; TASK-5067 appends the notifier, TASK-5068 the card builders.

## Attribute `CONNECTION_NOTIFIER_KEY`

## Alias `ConnectionEvent`

Re-exported from [`parrot.auth.oauth2.events.ConnectionEvent`](API-Reference-parrot.auth.oauth2.events).

## Alias `DEFAULT_ADAPTIVE_CARD_VERSION`

Re-exported from [`parrot.outputs.cards.spec.DEFAULT_ADAPTIVE_CARD_VERSION`](API-Reference-parrot.outputs.cards.spec).

## Alias `IntegrationDescriptor`

Re-exported from [`parrot.auth.oauth2.models.IntegrationDescriptor`](API-Reference-parrot.auth.oauth2.models).

## Attribute `MSTEAMS_CHANNEL`

## Class `MSTeamsConnectionNotifier`

FEAT-773 ``ChannelNotifier`` for Teams: every provider, every lifecycle event, multi-bot routing.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref_store` | `Optional[MSTeamsConversationRefStore]` |  |  |

### Method `MSTeamsConnectionNotifier.attach`

Register the adapter of one Teams bot under its Microsoft app id.

`attach(app_id: str, adapter: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app_id` | `str` |  |  |
| `adapter` | `Any` |  |  |

### Method `MSTeamsConnectionNotifier.notify`

Send the lifecycle message to the owning conversation; log every failure, never raise.

`notify(event: ConnectionEvent, state_payload: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `ConnectionEvent` |  |  |
| `state_payload` | `Dict[str, Any]` |  |  |

## Class `MSTeamsConversationRefStore`

Latest personal conversation reference per Navigator user (Redis, JSON).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  |  |
| `ttl_s` | `int` | `_CONVREF_TTL_S` |  |

### Method `MSTeamsConversationRefStore.save`

Store (and refresh the TTL of) the reference; log and swallow Redis errors.

`save(nav_user_id: str, conversation_reference: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nav_user_id` | `str` |  |  |
| `conversation_reference` | `Dict[str, Any]` |  |  |

### Method `MSTeamsConversationRefStore.get`

Return the stored reference or ``None`` (missing, undecodable or Redis error).

`get(nav_user_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nav_user_id` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

## Class `MSTeamsPrincipalSource`

Principal for the speaking Teams user, from the cached FEAT-729 session; never runs an exchange.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Optional[MSTeamsSessionStore]` |  |  |

### Method `MSTeamsPrincipalSource.session_for_turn`

Return the live authenticated session, or ``None``.

Requires ``authenticated``, ``nav_user_id``, ``aad_object_id`` and an unexpired credential.

`session_for_turn(turn_context: 'TurnContext') -> Optional[MSTeamsUserSession]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `'TurnContext'` |  |  |

Returns: `Optional[MSTeamsUserSession]`

### Method `MSTeamsPrincipalSource.principal_for_turn`

Return the FEAT-773 principal for an authenticated turn, else ``None``.

`principal_for_turn(turn_context: 'TurnContext') -> Optional[Principal]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `'TurnContext'` |  |  |

Returns: `Optional[Principal]`

## Alias `MSTeamsSessionStore`

Re-exported from [`parrot.integrations.msteams.auth.MSTeamsSessionStore`](API-Reference-parrot.integrations.msteams.auth).

## Alias `MSTeamsUserSession`

Re-exported from [`parrot.integrations.msteams.auth.MSTeamsUserSession`](API-Reference-parrot.integrations.msteams.auth).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Class `TeamsConnectState`

What the Teams channel puts in ``IntegrationsService.start_connect(extra_state=...)``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_reference` | `Dict[str, Any]` |  |  |
| `bot_app_id` | `str` |  |  |

## Function `build_msteams_permission_context`

Build the Navigator PBAC context for a validated Teams session.

``session.user_id`` is the Navigator id (PBAC subject); ``channel_user_id`` is the AAD oid used only for
OAuth credential lookup. Roles stay empty: Teams sessions carry no verified role claims.

`build_msteams_permission_context(session: MSTeamsUserSession) -> PermissionContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `MSTeamsUserSession` |  |  |

Returns: `PermissionContext`

## Alias `build_principal_context`

Re-exported from [`parrot.auth.permission.build_principal_context`](API-Reference-parrot.auth.permission).

## Function `connect_card`

Build a card with one ``Connect <Provider>`` OpenUrl button.

`connect_card(provider_display: str, auth_url: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider_display` | `str` |  |  |
| `auth_url` | `str` |  |  |

Returns: `Dict[str, Any]`

## Function `connections_status_card`

Build provider status lines and matching connect or disconnect actions.

`connections_status_card(rows: List[IntegrationDescriptor]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `List[IntegrationDescriptor]` |  |  |

Returns: `Dict[str, Any]`

## Function `device_code_card`

Build device-code instructions without an OAuth redirect URL.

`device_code_card(provider_display: str, user_code: str, verification_uri: str, expires_in: Optional[int]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider_display` | `str` |  |  |
| `user_code` | `str` |  |  |
| `verification_uri` | `str` |  |  |
| `expires_in` | `Optional[int]` |  |  |

Returns: `Dict[str, Any]`

## Function `get_or_create_connection_notifier`

Return the app's single Teams notifier, creating it on first use (one per aiohttp app).

`get_or_create_connection_notifier(app: Any, ref_store: Optional[MSTeamsConversationRefStore]) -> MSTeamsConnectionNotifier`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
| `ref_store` | `Optional[MSTeamsConversationRefStore]` |  |  |

Returns: `MSTeamsConnectionNotifier`

## Attribute `logger`

## Function `provider_picker_card`

Build one connect Submit action per provider.

`provider_picker_card(providers: List[Tuple[str, str]]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `providers` | `List[Tuple[str, str]]` |  |  |

Returns: `Dict[str, Any]`

## Function `send_adaptive_card`

Send ``card`` as an Adaptive Card attachment.

`send_adaptive_card(turn_context: 'TurnContext', card: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `'TurnContext'` |  |  |
| `card` | `Dict[str, Any]` |  |  |
