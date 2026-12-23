# parrot.integrations.slack.notifier

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/slack/notifier.py)

Provider-agnostic Slack connection notifier (FEAT-777 M2, AC-6).

Registered in the process-wide ``ChannelNotifierRegistry`` by ``SlackAgentWrapper``. One notifier per
channel: with several Slack bots the last registered token wins (v1 limitation). Never writes identities.

## Alias `ConnectionEvent`

Re-exported from [`parrot.auth.oauth2.events.ConnectionEvent`](API-Reference-parrot.auth.oauth2.events).

## Class `SlackConnectionNotifier`

DM a Slack user about connection lifecycle events for any provider.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_token` | `str` |  |  |

### Method `SlackConnectionNotifier.notify`

Send the DM for ``completed`` / ``revoked`` / ``refresh_failed``; other kinds are ignored.

`notify(event: ConnectionEvent, state_payload: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `ConnectionEvent` |  |  |
| `state_payload` | `Dict[str, Any]` |  |  |

## Attribute `logger`
