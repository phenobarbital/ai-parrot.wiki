# parrot.integrations.telegram.context

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/context.py)

Per-request context helpers for the Telegram integration.

Exposes a ContextVar holding the current Telegram chat id so tools
executed inside ``agent.ask()`` (e.g. ``HumanTool``) can discover
who to address without the LLM having to know raw chat ids.

## Attribute `current_telegram_chat_id`

Type: `ContextVar[Optional[str]]`

## Function `get_current_telegram_chat_id`

Return the current Telegram chat id, or None if unset.

`get_current_telegram_chat_id() -> Optional[str]`

Returns: `Optional[str]`

## Function `telegram_chat_scope`

Set the current Telegram chat id for the duration of the block.

`telegram_chat_scope(chat_id: int | str | None) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chat_id` | `int \| str \| None` |  |  |

Returns: `Iterator[None]`
