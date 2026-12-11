# parrot.integrations.msteams.auth

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/auth.py)

MS Teams per-user session and its store.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `InMemoryStateStore`

Re-exported from [`parrot.integrations.core.state.InMemoryStateStore`](API-Reference-parrot.integrations.core.state).

## Class `MSTeamsAuthStrategy`

Bot Framework Token Service to Navigator session.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Any` |  | Teams integration configuration containing the OAuth connection name. |
| `store` | `MSTeamsSessionStore` |  | Per-user Teams session store. |
| `exchange` | `TokenExchangeClient` |  | Client which exchanges provider tokens for Navigator sessions. |
| `logger_` | `Any` | `None` | Optional logger for adapter failures. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `connection_name` | `Optional[str]` | Return the Azure Bot OAuth connection name, if configured. |

### Method `MSTeamsAuthStrategy.lock_for`

Return the per-user lock serialising authentication work for one Teams user.

`lock_for(key: str) -> asyncio.Lock`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | The Teams user key (see ``user_key``). |

Returns: `asyncio.Lock` — The lock dedicated to that user.

### Method `MSTeamsAuthStrategy.ensure_authenticated`

Serialised wrapper: concurrent activities of one user exchange only once.

`ensure_authenticated(turn_context: TurnContext) -> MSTeamsUserSession`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  | The current Bot Framework turn context. |

Returns: `MSTeamsUserSession` — The user's cached or newly resolved session.

### Method `MSTeamsAuthStrategy.fetch_provider_token`

Fetch the current user's token from the Bot Framework Token Service.

`fetch_provider_token(turn_context: TurnContext) -> Optional[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  | The current Bot Framework turn context. |

Returns: `Optional[Any]` — A populated TokenResponse, or ``None`` if no token is available.

### Method `MSTeamsAuthStrategy.exchange_sso_token`

Exchange a Teams SSO token through the Bot Framework Token Service.

`exchange_sso_token(turn_context: TurnContext, exchange_request: TokenExchangeRequest) -> Optional[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  | The current Bot Framework turn context. |
| `exchange_request` | `TokenExchangeRequest` |  | The token-exchange invoke request. |

Returns: `Optional[Any]` — The exchanged TokenResponse, or ``None`` when no connection exists.

### Method `MSTeamsAuthStrategy.send_signin_card`

Send an OAuthCard carrying the Bot Framework sign-in link.

`send_signin_card(turn_context: TurnContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  | The current Bot Framework turn context. |

### Method `MSTeamsAuthStrategy.sign_out`

Clear the Navigator session before revoking the Token Service token.

`sign_out(turn_context: TurnContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  | The current Bot Framework turn context. |

## Class `MSTeamsSessionStore`

Sessions for one agent's Teams users, over an injected state store.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Agent namespace for stored session keys. |
| `store` | `Any` | `None` | Async state store implementing ``set``, ``get``, and ``delete``. |
| `logger_` | `Any` | `None` | Logger used for store diagnostics. |

### Method `MSTeamsSessionStore.is_expired`

Return whether the session's external credential has expired.

`is_expired(session: MSTeamsUserSession) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `MSTeamsUserSession` |  |  |

Returns: `bool`

### Method `MSTeamsSessionStore.get_or_create`

Return the live session, rehydrating from the store if needed.

`get_or_create(turn_context: TurnContext) -> MSTeamsUserSession`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  | The current Bot Framework turn context. |

Returns: `MSTeamsUserSession` — The cached or newly created session for the speaking user.

### Method `MSTeamsSessionStore.save`

Persist serializable session fields with a token-derived TTL.

`save(session: MSTeamsUserSession) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `MSTeamsUserSession` |  | Session to persist. |

### Method `MSTeamsSessionStore.clear`

Drop a local and stored session without failing for a missing key.

`clear(key: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | The Teams user key to clear. |

## Class `MSTeamsUserSession`

Cached identity for one Teams user of one agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_key` | `str` |  |  |
| `teams_user_id` | `str` |  |  |
| `aad_object_id` | `Optional[str]` | `None` |  |
| `tenant_id` | `Optional[str]` | `None` |  |
| `display_name` | `Optional[str]` | `None` |  |
| `nav_user_id` | `Optional[str]` | `None` |  |
| `nav_session_token` | `Optional[str]` | `None` |  |
| `nav_email` | `Optional[str]` | `None` |  |
| `authenticated` | `bool` | `False` |  |
| `authenticated_at` | `Optional[datetime]` | `None` |  |
| `external_expires_at` | `Optional[datetime]` | `None` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |
| `tool_manager` | `Optional['ToolManager']` | `None` |  |
| `user_agent` | `Optional['AbstractBot']` | `None` |  |
| `post_login_ran` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_key` | `str` |  |  |
| `teams_user_id` | `str` |  |  |
| `aad_object_id` | `Optional[str]` | `None` |  |
| `tenant_id` | `Optional[str]` | `None` |  |
| `display_name` | `Optional[str]` | `None` |  |
| `nav_user_id` | `Optional[str]` | `None` |  |
| `nav_session_token` | `Optional[str]` | `None` |  |
| `nav_email` | `Optional[str]` | `None` |  |
| `authenticated` | `bool` | `False` |  |
| `authenticated_at` | `Optional[datetime]` | `None` |  |
| `external_expires_at` | `Optional[datetime]` | `None` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `tool_manager` | `Optional['ToolManager']` | `field(default=None, repr=False, compare=False)` |  |
| `user_agent` | `Optional['AbstractBot']` | `field(default=None, repr=False, compare=False)` |  |
| `post_login_ran` | `bool` | `field(default=False, repr=False, compare=False)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `user_id` | `str` | Return Navigator id when authenticated, else a Teams-scoped fallback. |

### Method `MSTeamsUserSession.set_authenticated`

Mark the session authenticated with Navigator credentials.

`set_authenticated(nav_user_id: str, session_token: str, display_name: Optional[str] = None, email: Optional[str] = None, external_expires_at: Optional[datetime] = None, **extra_meta: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nav_user_id` | `str` |  | Canonical Navigator user identifier. |
| `session_token` | `str` |  | Navigator session token. |
| `display_name` | `Optional[str]` | `None` | Display name supplied by Navigator. |
| `email` | `Optional[str]` | `None` | Navigator email address. |
| `external_expires_at` | `Optional[datetime]` | `None` | Expiry of the exchanged external credential. |
| `**extra_meta` | `Any` | `{}` | Additional serializable metadata for the session. |

## Alias `TokenExchangeClient`

Re-exported from [`parrot.auth.token_exchange.TokenExchangeClient`](API-Reference-parrot.auth.token_exchange).

## Alias `ToolManager`

Re-exported from [`parrot.tools.ToolManager`](API-Reference-parrot.tools).

## Attribute `logger`

## Function `user_key`

Return the Entra ``oid`` when present, else the Teams-scoped id.

Same precedence as ``_get_user_id``.

`user_key(turn_context: TurnContext) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  | The current Bot Framework turn context. |

Returns: `str` — The stable key for the Teams user.
