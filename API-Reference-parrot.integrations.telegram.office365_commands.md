# parrot.integrations.telegram.office365_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/office365_commands.py)

Telegram command handlers for Office365 delegated connection.

The Office365 connection reuses the access token already obtained by
``/login`` when the wrapper is configured with ``auth_method: oauth2``.
This mirrors the explicit opt-in UX of ``/connect_jira`` while keeping
credential ownership on ``TelegramUserSession``.

## Attribute `SessionProvider`

## Alias `TelegramUserSession`

Re-exported from [`parrot.integrations.telegram.auth.TelegramUserSession`](API-Reference-parrot.integrations.telegram.auth).

## Function `connect_office365_handler`

Handle ``/connect_office365`` from Telegram chat.

`connect_office365_handler(message: Message, session_provider: SessionProvider) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |
| `session_provider` | `SessionProvider` |  |  |

## Function `disconnect_office365_handler`

Handle ``/disconnect_office365`` from Telegram chat.

`disconnect_office365_handler(message: Message, session_provider: SessionProvider) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |
| `session_provider` | `SessionProvider` |  |  |

## Function `office365_status_handler`

Handle ``/office365_status`` from Telegram chat.

`office365_status_handler(message: Message, session_provider: SessionProvider) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |
| `session_provider` | `SessionProvider` |  |  |

## Function `register_office365_commands`

Alias generic handlers when ``o365`` is connectable, else use session handlers.

`register_office365_commands(router: Router, session_provider: SessionProvider, *, commands: Optional[Any] = None, principal_source: Optional[Any] = None, context_source: Optional[Any] = None, extra_state_factory: Optional[Any] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `Router` |  |  |
| `session_provider` | `SessionProvider` |  |  |
| `commands` | `Optional[Any]` | `None` |  |
| `principal_source` | `Optional[Any]` | `None` |  |
| `context_source` | `Optional[Any]` | `None` |  |
| `extra_state_factory` | `Optional[Any]` | `None` |  |
