# parrot.integrations.telegram.queued_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/telegram/queued_commands.py)

Telegram routing for queued commands and requester job controls.

## Alias `JOB_COMMANDS`

Re-exported from [`parrot.integrations.core.queued.messages.JOB_COMMANDS`](API-Reference-parrot.integrations.core.queued.messages).

## Alias `JobNotice`

Re-exported from [`parrot.integrations.core.queued.JobNotice`](API-Reference-parrot.integrations.core.queued).

## Alias `QueuedCommand`

Re-exported from [`parrot.integrations.core.queued.QueuedCommand`](API-Reference-parrot.integrations.core.queued).

## Alias `QueuedCommandService`

Re-exported from [`parrot.integrations.core.queued.QueuedCommandService`](API-Reference-parrot.integrations.core.queued).

## Alias `Requester`

Re-exported from [`parrot.integrations.core.queued.Requester`](API-Reference-parrot.integrations.core.queued).

## Alias `TelegramAgentWrapper`

Re-exported from [`parrot.integrations.telegram.wrapper.TelegramAgentWrapper`](API-Reference-parrot.integrations.telegram.wrapper).

## Class `TelegramQueuedCommands`

Own one Telegram wrapper's queued-command service and handlers.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `TelegramAgentWrapper` |  |  |
| `commands` | `List[QueuedCommand]` |  |  |

### Method `TelegramQueuedCommands.register`

Register canonical/alias routes and requester-scoped job controls.

`register(router: Router) -> List[Tuple[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `Router` |  |  |

Returns: `List[Tuple[str, str]]`

### Method `TelegramQueuedCommands.shutdown`

Stop jobs while the Telegram session remains available for notices.

`shutdown() -> None`

## Alias `format_ack`

Re-exported from [`parrot.integrations.core.queued.messages.format_ack`](API-Reference-parrot.integrations.core.queued.messages).

## Alias `format_cancel`

Re-exported from [`parrot.integrations.core.queued.messages.format_cancel`](API-Reference-parrot.integrations.core.queued.messages).

## Alias `format_job_list`

Re-exported from [`parrot.integrations.core.queued.messages.format_job_list`](API-Reference-parrot.integrations.core.queued.messages).

## Alias `format_job_view`

Re-exported from [`parrot.integrations.core.queued.messages.format_job_view`](API-Reference-parrot.integrations.core.queued.messages).

## Alias `format_notice_header`

Re-exported from [`parrot.integrations.core.queued.messages.format_notice_header`](API-Reference-parrot.integrations.core.queued.messages).

## Alias `parse_response`

Re-exported from [`parrot.integrations.parser.parse_response`](API-Reference-parrot.integrations.parser).

## Alias `telegram_chat_scope`

Re-exported from [`parrot.integrations.telegram.context.telegram_chat_scope`](API-Reference-parrot.integrations.telegram.context).
