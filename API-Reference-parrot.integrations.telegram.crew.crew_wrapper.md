# parrot.integrations.telegram.crew.crew_wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/crew/crew_wrapper.py)

CrewAgentWrapper — per-agent message handler for crew context.

Bridges an AI-Parrot agent with the Telegram crew protocol.
Handles @mention routing, silent tool call execution, @mention-tagged
responses, document send/receive, typing indicators, and status
updates to the coordinator.

Uses composition (NOT inheritance) from TelegramAgentWrapper.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](ref:parrot.bots.abstract).

## Alias `AgentCard`

Re-exported from [`parrot.integrations.telegram.crew.agent_card.AgentCard`](ref:parrot.integrations.telegram.crew.agent_card).

## Alias `BotMentionedFilter`

Re-exported from [`parrot.integrations.telegram.filters.BotMentionedFilter`](ref:parrot.integrations.telegram.filters).

## Alias `CoordinatorBot`

Re-exported from [`parrot.integrations.telegram.crew.coordinator.CoordinatorBot`](ref:parrot.integrations.telegram.crew.coordinator).

## Class `CrewAgentWrapper`

Per-agent wrapper that handles @mention messages in a crew supergroup.

Responsibilities:
- Registers aiogram handlers for @mention and document messages.
- Routes incoming queries to the agent via ``agent.ask()``.
- Prefixes every response with the sender's @mention.
- Sends typing indicator while the agent processes.
- Notifies the :class:`CoordinatorBot` of busy/ready status transitions.
- Chunks long messages to stay under Telegram's 4096-char limit.
- Downloads documents via :class:`DataPayload` and passes them to the agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Bot` |  | The aiogram ``Bot`` instance for this agent. |
| `agent` | `AbstractBot` |  | An AI-Parrot agent (``AbstractBot`` subclass). |
| `card` | `AgentCard` |  | The ``AgentCard`` describing this agent. |
| `group_id` | `int` |  | Telegram supergroup chat ID. |
| `coordinator` | `CoordinatorBot` |  | The ``CoordinatorBot`` managing the pinned registry. |
| `config` | `Optional[dict]` | `None` | Optional dict with extra configuration overrides. |
| `payload` | `Optional[DataPayload]` | `None` | Optional :class:`DataPayload` for file handling. |

## Alias `DataPayload`

Re-exported from [`parrot.integrations.telegram.crew.payload.DataPayload`](ref:parrot.integrations.telegram.crew.payload).

## Alias `MediaDownloadRefused`

Re-exported from [`parrot.integrations.media_download.MediaDownloadRefused`](ref:parrot.integrations.media_download).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](ref:parrot.models.outputs).

## Alias `ParsedResponse`

Re-exported from [`parrot.integrations.parser.ParsedResponse`](ref:parrot.integrations.parser).

## Alias `allowed_media_hosts`

Re-exported from [`parrot.integrations.media_download.allowed_media_hosts`](ref:parrot.integrations.media_download).

## Alias `extract_query_from_mention`

Re-exported from [`parrot.integrations.telegram.utils.extract_query_from_mention`](ref:parrot.integrations.telegram.utils).

## Alias `format_reply`

Re-exported from [`parrot.integrations.telegram.crew.mention.format_reply`](ref:parrot.integrations.telegram.crew.mention).

## Attribute `logger`

## Alias `mention_from_username`

Re-exported from [`parrot.integrations.telegram.crew.mention.mention_from_username`](ref:parrot.integrations.telegram.crew.mention).

## Alias `parse_response`

Re-exported from [`parrot.integrations.parser.parse_response`](ref:parrot.integrations.parser).

## Alias `temp_download`

Re-exported from [`parrot.integrations.media_download.temp_download`](ref:parrot.integrations.media_download).
