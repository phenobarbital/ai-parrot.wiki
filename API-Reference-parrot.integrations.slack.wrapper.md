# parrot.integrations.slack.wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/slack/wrapper.py)

Slack Agent Wrapper.

Handles Slack Events API and slash commands with async processing,
signature verification, and event deduplication.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AppLinkIssuer`

Re-exported from [`parrot.integrations.slack.commands.connection_commands.AppLinkIssuer`](API-Reference-parrot.integrations.slack.commands.connection_commands).

## Alias `ConversationMemory`

Re-exported from [`parrot.memory.ConversationMemory`](API-Reference-parrot.memory).

## Alias `EventDeduplicator`

Re-exported from [`parrot.integrations.slack.dedup.EventDeduplicator`](API-Reference-parrot.integrations.slack.dedup).

## Alias `InMemoryConversation`

Re-exported from [`parrot.memory.InMemoryConversation`](API-Reference-parrot.memory).

## Alias `JiraOAuthManager`

Re-exported from [`parrot.auth.jira_oauth.JiraOAuthManager`](API-Reference-parrot.auth.jira_oauth).

## Attribute `MessageInterceptor`

Async callable given the raw Slack event dict; returns True when it consumed the event (no LLM answer).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `ParsedResponse`

Re-exported from [`parrot.integrations.parser.ParsedResponse`](API-Reference-parrot.integrations.parser).

## Alias `SlackAgentConfig`

Re-exported from [`parrot.integrations.slack.models.SlackAgentConfig`](API-Reference-parrot.integrations.slack.models).

## Class `SlackAgentWrapper`

Wrap an AI-Parrot agent for Slack Events and slash commands.

Features:
- HMAC-SHA256 signature verification
- Event deduplication to prevent duplicate processing
- Async background processing (returns HTTP 200 immediately)
- Concurrency limiting via semaphore
- Retry header detection (ignores Slack retries)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `AbstractBot` |  | The AI-Parrot agent to wrap. |
| `config` | `SlackAgentConfig` |  | Slack configuration including tokens and settings. |
| `app` | `web.Application` |  | The aiohttp application to register routes on. |
| `oauth_manager` | `Optional[JiraOAuthManager]` | `None` | Optional :class:`JiraOAuthManager` retained for Jira OAuth notifier compatibility. When provided, a :class:`SlackOAuthNotifier` is stored on the app. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `conversations` | `Dict[str, ConversationMemory]` |  |

### Method `SlackAgentWrapper.start`

Start the deduplication cleanup task.

`start() -> None`

### Method `SlackAgentWrapper.stop`

Stop background tasks and cleanup.

`stop() -> None`

### Method `SlackAgentWrapper.add_message_interceptor`

Register a pre-LLM interceptor; interceptors run in registration order, first ``True`` wins.

`add_message_interceptor(interceptor: MessageInterceptor) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interceptor` | `MessageInterceptor` |  | Async callable given the raw Slack event dict; returns ``True`` when it consumed the event. |

### Method `SlackAgentWrapper.post_message`

``chat.postMessage``; return the new message ``ts`` or ``None`` on failure (never raises).

`post_message(channel: str, text: str, blocks: Optional[List[Dict[str, Any]]] = None, thread_ts: Optional[str] = None) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | Channel ID to post to. |
| `text` | `str` |  | Fallback text for notifications. |
| `blocks` | `Optional[List[Dict[str, Any]]]` | `None` | Optional Block Kit blocks. |
| `thread_ts` | `Optional[str]` | `None` | Optional thread timestamp for replies. |

Returns: `Optional[str]` — The posted message's ``ts``, or ``None`` on failure.

### Method `SlackAgentWrapper.update_message`

``chat.update``; ``False`` on failure (rate-limit ⇒ log + ``False``, never raise).

`update_message(channel: str, ts: str, text: str, blocks: Optional[List[Dict[str, Any]]] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | Channel ID the message lives in. |
| `ts` | `str` |  | The message's ``ts``. |
| `text` | `str` |  | New fallback text. |
| `blocks` | `Optional[List[Dict[str, Any]]]` | `None` | Optional new Block Kit blocks. |

Returns: `bool` — ``True`` on success, ``False`` otherwise.

### Method `SlackAgentWrapper.open_dm`

``conversations.open`` ⇒ DM channel id, or ``None``.

Used as the fallback thread root when the bot is not in a channel
(``not_in_channel``).

`open_dm(user_id: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | The Slack user id to open a DM with. |

Returns: `Optional[str]` — The DM channel id, or ``None`` on failure.

## Alias `SlackAssistantHandler`

Re-exported from [`parrot.integrations.slack.assistant.SlackAssistantHandler`](API-Reference-parrot.integrations.slack.assistant).

## Alias `SlackCommandRouter`

Re-exported from [`parrot.integrations.slack.commands.SlackCommandRouter`](API-Reference-parrot.integrations.slack.commands).

## Alias `SlackInteractiveHandler`

Re-exported from [`parrot.integrations.slack.interactive.SlackInteractiveHandler`](API-Reference-parrot.integrations.slack.interactive).

## Alias `SlackOAuthNotifier`

Re-exported from [`parrot.integrations.slack.oauth_callback.SlackOAuthNotifier`](API-Reference-parrot.integrations.slack.oauth_callback).

## Function `convert_markdown_to_mrkdwn`

Convert standard Markdown to Slack mrkdwn format.

Slack's mrkdwn is a subset of Markdown with different syntax:
- Bold: **text** → *text*
- Italic: *text* / _text_ → _text_
- Links: [label](url) → <url|label>
- Headings: # Heading → *Heading*
- Bullets: - item / * item → • item
- Horizontal rules: --- → (removed)

`convert_markdown_to_mrkdwn(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`

## Alias `parse_response`

Re-exported from [`parrot.integrations.parser.parse_response`](API-Reference-parrot.integrations.parser).

## Alias `register_connection_commands`

Re-exported from [`parrot.integrations.slack.commands.connection_commands.register_connection_commands`](API-Reference-parrot.integrations.slack.commands.connection_commands).

## Alias `register_queued_commands`

Re-exported from [`parrot.integrations.slack.commands.queued_commands.register_queued_commands`](API-Reference-parrot.integrations.slack.commands.queued_commands).

## Alias `verify_slack_signature_raw`

Re-exported from [`parrot.integrations.slack.security.verify_slack_signature_raw`](API-Reference-parrot.integrations.slack.security).
