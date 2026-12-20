# parrot.integrations.slack.assistant

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/slack/assistant.py)

Slack Agents & AI Apps integration for AI-Parrot.

Implements the assistant container experience with split-view panel,
suggested prompts, loading states, thread titles, and streaming.

Part of FEAT-010: Slack Wrapper Integration Enhancements.

Ref: https://api.slack.com/docs/apps/ai

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `SlackAgentWrapper`

Re-exported from [`parrot.integrations.slack.wrapper.SlackAgentWrapper`](API-Reference-parrot.integrations.slack.wrapper).

## Class `SlackAssistantHandler`

Handles Slack's Agents & AI Apps events.

Provides a native AI assistant experience in Slack with:
- Split-view panel UI
- Suggested prompts
- Loading states with rotating messages
- Thread titles
- Chat streaming (when agent supports it)

Example::

    handler = SlackAssistantHandler(wrapper)
    await handler.handle_thread_started(event, payload)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `SlackAgentWrapper` |  | The SlackAgentWrapper instance to integrate with. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `wrapper` |  | The parent SlackAgentWrapper instance. |
| `config` |  | Slack configuration from the wrapper. |

### Method `SlackAssistantHandler.handle_thread_started`

Handle assistant_thread_started — user opens assistant container.

Sends a welcome message and sets suggested prompts for the new thread.

`handle_thread_started(event: Dict[str, Any], payload: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Dict[str, Any]` |  | The event data containing assistant_thread info. |
| `payload` | `Dict[str, Any]` |  | The full payload (for additional context if needed). |

### Method `SlackAssistantHandler.handle_context_changed`

Handle assistant_thread_context_changed — user switched channels.

Updates the stored context for the thread.

`handle_context_changed(event: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Dict[str, Any]` |  | The event data containing the new context. |

### Method `SlackAssistantHandler.handle_user_message`

Handle message.im in an assistant thread.

Processes the user's message, sets loading status, generates response,
and sends it back with optional streaming.

`handle_user_message(event: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Dict[str, Any]` |  | The message event data. |

### Method `SlackAssistantHandler.get_thread_context`

Get stored context for a thread.

`get_thread_context(thread_ts: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `thread_ts` | `str` |  | Thread timestamp. |

Returns: `Optional[Dict[str, Any]]` — Context dictionary if available, None otherwise.

## Attribute `logger`

## Alias `parse_response`

Re-exported from [`parrot.integrations.parser.parse_response`](API-Reference-parrot.integrations.parser).
