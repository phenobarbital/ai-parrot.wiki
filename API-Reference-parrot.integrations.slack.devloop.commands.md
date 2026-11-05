# parrot.integrations.slack.devloop.commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/slack/devloop/commands.py)

`/devloop` slash-command handler (FEAT-555 M10).

## Alias `CommandSyntaxError`

Re-exported from [`parrot.integrations.devloop.models.CommandSyntaxError`](ref:parrot.integrations.devloop.models).

## Alias `DevLoopDispatchService`

Re-exported from [`parrot.integrations.devloop.service.DevLoopDispatchService`](ref:parrot.integrations.devloop.service).

## Alias `NotRunOwnerError`

Re-exported from [`parrot.integrations.devloop.models.NotRunOwnerError`](ref:parrot.integrations.devloop.models).

## Alias `Requester`

Re-exported from [`parrot.integrations.devloop.models.Requester`](ref:parrot.integrations.devloop.models).

## Alias `RunNotFoundError`

Re-exported from [`parrot.integrations.devloop.models.RunNotFoundError`](ref:parrot.integrations.devloop.models).

## Alias `SlackAgentWrapper`

Re-exported from [`parrot.integrations.slack.wrapper.SlackAgentWrapper`](ref:parrot.integrations.slack.wrapper).

## Alias `SlackDevLoopTransport`

Re-exported from [`parrot.integrations.slack.devloop.transport.SlackDevLoopTransport`](ref:parrot.integrations.slack.devloop.transport).

## Alias `USAGE`

Re-exported from [`parrot.integrations.devloop.parser.USAGE`](ref:parrot.integrations.devloop.parser).

## Function `devloop_command_handler`

Router handler for ``/devloop``.

Returns the ephemeral ack dict immediately (Slack's 3s window); all
dispatch/cancel work runs in a background task tracked on the
wrapper.

`devloop_command_handler(payload: dict[str, Any], *, wrapper: 'SlackAgentWrapper', service: 'DevLoopDispatchService', transport: 'SlackDevLoopTransport') -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict[str, Any]` |  | keys ``team_id``, ``user_id``, ``channel_id``, ``text``, ``response_url`` (wrapper.py:357-363). |
| `wrapper` | `'SlackAgentWrapper'` |  | The Slack wrapper this command is bound to. |
| `service` | `'DevLoopDispatchService'` |  | The channel-neutral dispatch service. |
| `transport` | `'SlackDevLoopTransport'` |  | The Slack transport bound to ``wrapper``. |

Returns: `dict[str, Any]` — The immediate ephemeral ack dict.

## Attribute `logger`

## Alias `parse_command`

Re-exported from [`parrot.integrations.devloop.parser.parse_command`](ref:parrot.integrations.devloop.parser).
