# parrot.integrations.slack.socket_handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/slack/socket_handler.py)

Socket Mode handler for Slack integration.

Allows Slack integration without public webhook URLs by using WebSocket connections.
Recommended for: local development, environments behind firewalls.
For production, prefer webhook mode.

## Alias `SlackAgentWrapper`

Re-exported from [`parrot.integrations.slack.wrapper.SlackAgentWrapper`](API-Reference-parrot.integrations.slack.wrapper).

## Class `SlackSocketHandler`

Handle Slack events via Socket Mode (WebSocket connection).

Socket Mode allows receiving events from Slack without exposing
a public HTTP endpoint. It uses a WebSocket connection initiated
from the client side.

Requires:
- App-level token (xapp-...) with connections:write scope
- Socket Mode enabled in Slack app settings

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `SlackAgentWrapper` |  | The SlackAgentWrapper instance to route events to. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `wrapper` |  | The SlackAgentWrapper instance to route events to. |
| `client` |  | The SocketModeClient for WebSocket communication. |

### Method `SlackSocketHandler.start`

Connect to Slack via WebSocket.

This method establishes the WebSocket connection and starts
listening for events. It should be called as a background task.

`start() -> None`

### Method `SlackSocketHandler.stop`

Disconnect from Slack.

`stop() -> None`

## Attribute `logger`
