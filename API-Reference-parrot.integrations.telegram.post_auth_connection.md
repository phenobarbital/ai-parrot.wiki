# parrot.integrations.telegram.post_auth_connection

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/telegram/post_auth_connection.py)

Generic secondary-authorization provider for the staged Telegram /login (FEAT-776 M9).

## Alias `ConnectionEvent`

Re-exported from [`parrot.auth.oauth2.events.ConnectionEvent`](API-Reference-parrot.auth.oauth2.events).

## Class `ConnectionPostAuthProvider`

``PostAuthProvider`` for any registered OAuth2 provider; writes no identity rows or tokens.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider_id` | `str` |  |  |
| `service` | `'IntegrationsService'` |  |  |
| `app` | `Mapping[str, Any]` |  |  |
| `session_hook` | `Optional['SessionHook']` | `None` |  |

### Method `ConnectionPostAuthProvider.build_auth_url`

Start a connect for a verified pending candidate; raise on any failure (required-step failure).

`build_auth_url(session: Any, config: Any, callback_base_url: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `Any` |  |  |
| `config` | `Any` |  |  |
| `callback_base_url` | `str` |  |  |

Returns: `str`

### Method `ConnectionPostAuthProvider.handle_result`

Route a retained code/state through the single FEAT-773 callback consumer, once.

`handle_result(data: Dict[str, Any], session: Any, primary_auth_data: Dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |
| `session` | `Any` |  |  |
| `primary_auth_data` | `Dict[str, Any]` |  |  |

Returns: `bool`

## Alias `IntegrationsService`

Re-exported from [`parrot.auth.oauth2.service.IntegrationsService`](API-Reference-parrot.auth.oauth2.service).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Class `PendingLoginAttempt`

A validated primary login awaiting its secondary authorizations (never an active session).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_id` | `str` |  |  |
| `telegram_id` | `int` |  |  |
| `chat_id` | `int` |  |  |
| `bot_id` | `str` |  |  |
| `principal` | `Principal` |  |  |
| `permission_context` | `PermissionContext` |  |  |
| `candidate` | `Any` |  |  |
| `actions` | `List['PostAuthAction']` |  |  |
| `expires_at` | `float` |  |  |
| `completed` | `Set[str]` | `set()` |  |
| `failed` | `Set[str]` | `set()` |  |
| `events` | `Dict[str, Any]` | `dict()` |  |
| `finalized` | `bool` | `False` |  |
| `cancelled` | `bool` | `False` |  |
| `expired` | `bool` | `False` |  |
| `expiry_reported` | `bool` | `False` |  |
| `state_expires_in` | `Optional[int]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_id` | `str` |  |  |
| `telegram_id` | `int` |  |  |
| `chat_id` | `int` |  |  |
| `bot_id` | `str` |  |  |
| `principal` | `Principal` |  |  |
| `permission_context` | `PermissionContext` |  |  |
| `candidate` | `Any` |  |  |
| `actions` | `List['PostAuthAction']` |  |  |
| `expires_at` | `float` |  |  |
| `completed` | `Set[str]` | `field(default_factory=set)` |  |
| `failed` | `Set[str]` | `field(default_factory=set)` |  |
| `events` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `finalized` | `bool` | `False` |  |
| `cancelled` | `bool` | `False` |  |
| `expired` | `bool` | `False` |  |
| `expiry_reported` | `bool` | `False` |  |
| `state_expires_in` | `Optional[int]` | `None` |  |

## Class `PendingLoginCoordinator`

Own pending login attempts; correlate completions; finalize exactly once.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `finalize` | `Callable[[PendingLoginAttempt], Awaitable[None]]` |  |  |
| `on_failed` | `Optional[Callable[[PendingLoginAttempt, str], Awaitable[None]]]` | `None` |  |
| `on_expired` | `Optional[Callable[[PendingLoginAttempt], Awaitable[None]]]` | `None` |  |
| `clock` | `Callable[[], float]` | `time.monotonic` |  |

### Method `PendingLoginCoordinator.create`

New attempt with an unpredictable id; supersedes any attempt for the same Telegram user.

`create(**fields: Any) -> PendingLoginAttempt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**fields` | `Any` | `{}` |  |

Returns: `PendingLoginAttempt`

### Method `PendingLoginCoordinator.expire`

Expire a registered overdue attempt and tell the user once; ``False`` when it is not overdue.

`expire(attempt_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_id` | `str` |  |  |

Returns: `bool`

### Method `PendingLoginCoordinator.sweep`

Expire every overdue attempt now; returns how many were expired.

`sweep() -> int`

Returns: `int`

### Method `PendingLoginCoordinator.cap_expiry`

Lower ``expires_at`` to the outstanding OAuth state's expiry.

`cap_expiry(attempt_id: str, state_expires_in: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_id` | `str` |  |  |
| `state_expires_in` | `int` |  |  |

### Method `PendingLoginCoordinator.get`

Return a live, unexpired attempt, or ``None``.

`get(attempt_id: str) -> Optional[PendingLoginAttempt]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_id` | `str` |  |  |

Returns: `Optional[PendingLoginAttempt]`

### Method `PendingLoginCoordinator.supersede`

Invalidate the currently indexed attempt for one Telegram user.

`supersede(telegram_id: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `telegram_id` | `int` |  |  |

### Method `PendingLoginCoordinator.cancel`

Invalidate under the attempt lock (serialized with finalize).

`cancel(*, attempt_id: Optional[str] = None, telegram_id: Optional[int] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_id` | `Optional[str]` | `None` |  |
| `telegram_id` | `Optional[int]` | `None` |  |

### Method `PendingLoginCoordinator.on_provider_completed`

Correlate a completion and finalize the attempt when its chain is satisfied.

`on_provider_completed(event: 'ConnectionEvent', state_payload: Dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `'ConnectionEvent'` |  |  |
| `state_payload` | `Dict[str, Any]` |  |  |

Returns: `bool`

### Method `PendingLoginCoordinator.on_provider_failed`

Fail required actions or settle optional actions, then finalize if appropriate.

`on_provider_failed(attempt_id: str, provider_id: str, reason: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_id` | `str` |  |  |
| `provider_id` | `str` |  |  |
| `reason` | `str` |  |  |

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `PostAuthAction`

Re-exported from [`parrot.integrations.telegram.models.PostAuthAction`](API-Reference-parrot.integrations.telegram.models).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `SessionHook`

Re-exported from [`parrot.integrations.telegram.connection_notifier.SessionHook`](API-Reference-parrot.integrations.telegram.connection_notifier).
