# parrot.integrations.slack.commands.queued_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/slack/commands/queued_commands.py)

Slack queued slash commands with a bounded acknowledgement path.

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

## Alias `SlackCommandRouter`

Re-exported from [`parrot.integrations.slack.commands.SlackCommandRouter`](API-Reference-parrot.integrations.slack.commands).

## Class `SlackQueuedCommands`

Own a Slack wrapper's background commands and registered names.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `Any` |  |  |
| `commands` | `List[QueuedCommand]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `registered_names` | `List[str]` |  |
| `help_entries` | `List[tuple[str, str]]` |  |

### Method `SlackQueuedCommands.register`

Register queued commands, aliases and requester-scoped job controls.

`register(router: SlackCommandRouter) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `SlackCommandRouter` |  |  |

Returns: `List[str]`

### Method `SlackQueuedCommands.start`

Initialize local execution without awaiting Redis health.

`start() -> None`

### Method `SlackQueuedCommands.shutdown`

Deliver interruptions and stop the service.

`shutdown() -> None`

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

Discover and register queued commands, or return ``None`` when absent.

`register_queued_commands(router: SlackCommandRouter, wrapper: Any) -> Optional[SlackQueuedCommands]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `SlackCommandRouter` |  |  |
| `wrapper` | `Any` |  |  |

Returns: `Optional[SlackQueuedCommands]`
