# parrot.integrations.telegram.connection_notifier

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/connection_notifier.py)

Generic Telegram ChannelNotifier for connection events (FEAT-776 M7).

## Alias `ChannelNotifierRegistry`

Re-exported from [`parrot.auth.oauth2.events.ChannelNotifierRegistry`](API-Reference-parrot.auth.oauth2.events).

## Alias `ConnectionEvent`

Re-exported from [`parrot.auth.oauth2.events.ConnectionEvent`](API-Reference-parrot.auth.oauth2.events).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Attribute `SessionHook`

## Class `TelegramConnectionNotifier`

Deliver connection events to Telegram chats; log failures, never raise.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identity_service` | `Optional[Any]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `channel` | `str` |  |

### Method `TelegramConnectionNotifier.attach`

Make ``bot`` available for deliveries recorded with ``bot_id``.

`attach(bot_id: str, bot: 'Bot') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_id` | `str` |  |  |
| `bot` | `'Bot'` |  |  |

### Method `TelegramConnectionNotifier.record_connect_bot`

Remember the bot a principal last logged in or connected from (resolves events without a chat target).

`record_connect_bot(user_id: str, bot_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `bot_id` | `str` |  |  |

### Method `TelegramConnectionNotifier.register_session_hook`

Register provider-specific session effects.

Hooks are kept per ``(bot_id, provider)``: with several Telegram bots on one app each bot's wrapper keeps
its own hook instead of the last registration replacing the others. Without ``bot_id`` the hook serves
every bot.

`register_session_hook(provider_id: str, *, bot_id: Optional[str] = None, on_completed: Optional[SessionHook] = None, on_revoked: Optional[SessionHook] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider_id` | `str` |  |  |
| `bot_id` | `Optional[str]` | `None` |  |
| `on_completed` | `Optional[SessionHook]` | `None` |  |
| `on_revoked` | `Optional[SessionHook]` | `None` |  |

### Method `TelegramConnectionNotifier.set_login_coordinator`

Route staged-login completions to a pending-login coordinator.

With ``bot_id`` the coordinator serves only that bot (completions carry the issuing bot's id), so several
Telegram bots sharing one app each finalize their own attempts; without it the coordinator is the default.

`set_login_coordinator(coordinator: Any, bot_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `coordinator` | `Any` |  |  |
| `bot_id` | `Optional[str]` | `None` |  |

### Method `TelegramConnectionNotifier.run_completed_hooks`

Apply the registered session hooks for completions that were held back during a staged login.

`run_completed_hooks(telegram_id: int, events: Any, bot_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `telegram_id` | `int` |  |  |
| `events` | `Any` |  |  |
| `bot_id` | `Optional[str]` | `None` |  |

### Method `TelegramConnectionNotifier.notify`

Resolve target, send plain text, and run the session hook without raising.

`notify(event: ConnectionEvent, state_payload: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `ConnectionEvent` |  |  |
| `state_payload` | `Dict[str, Any]` |  |  |

## Function `get_or_create_telegram_notifier`

Return the app notifier, creating and registering it once.

`get_or_create_telegram_notifier(app: MutableMapping[str, Any], *, identity_service: Optional[Any] = None) -> TelegramConnectionNotifier`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `MutableMapping[str, Any]` |  |  |
| `identity_service` | `Optional[Any]` | `None` |  |

Returns: `TelegramConnectionNotifier`
