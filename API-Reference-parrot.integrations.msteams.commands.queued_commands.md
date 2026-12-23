# parrot.integrations.msteams.commands.queued_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/msteams/commands/queued_commands.py)

MS Teams queued-command routing and proactive result delivery.

## Alias `JobNotice`

Re-exported from [`parrot.integrations.core.queued.JobNotice`](API-Reference-parrot.integrations.core.queued).

## Alias `MSTeamsCommandRouter`

Re-exported from [`parrot.integrations.msteams.commands.MSTeamsCommandRouter`](API-Reference-parrot.integrations.msteams.commands).

## Alias `QueuedCommand`

Re-exported from [`parrot.integrations.core.queued.QueuedCommand`](API-Reference-parrot.integrations.core.queued).

## Alias `QueuedCommandService`

Re-exported from [`parrot.integrations.core.queued.QueuedCommandService`](API-Reference-parrot.integrations.core.queued).

## Alias `Requester`

Re-exported from [`parrot.integrations.core.queued.Requester`](API-Reference-parrot.integrations.core.queued).

## Class `TeamsQueuedCommands`

Own one Teams wrapper's service and captured conversation callbacks.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `Any` |  |  |
| `commands` | `List[QueuedCommand]` |  |  |

### Method `TeamsQueuedCommands.register`

Register async turn-context handlers and owner-scoped controls.

`register(router: MSTeamsCommandRouter) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `MSTeamsCommandRouter` |  |  |

### Method `TeamsQueuedCommands.shutdown`

Stop the service before platform resources close.

`shutdown() -> None`

## Alias `command_args`

Re-exported from [`parrot.integrations.msteams.commands.command_args`](API-Reference-parrot.integrations.msteams.commands).

## Alias `discover_queued_commands`

Re-exported from [`parrot.integrations.core.queued.discover_queued_commands`](API-Reference-parrot.integrations.core.queued).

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

## Function `register_queued_commands`

Discover and register, returning None when no queued command exists.

`register_queued_commands(router: MSTeamsCommandRouter, wrapper: Any) -> Optional[TeamsQueuedCommands]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `MSTeamsCommandRouter` |  |  |
| `wrapper` | `Any` |  |  |

Returns: `Optional[TeamsQueuedCommands]`
