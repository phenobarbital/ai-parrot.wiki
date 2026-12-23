# parrot.integrations.telegram.human_tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/telegram/human_tool.py)

Telegram-aware HumanTool.

Resolves the ``HumanInteractionManager`` lazily from the process-wide
default (set at integration startup) and auto-fills ``target_humans``
from the current Telegram chat id stored in a ContextVar by
:class:`TelegramAgentWrapper`.

This lets agents declare a ``HumanTool`` inside ``agent_tools()`` —
before the integration layer has had a chance to wire the HITL manager —
and still have the right manager + recipient resolved at invocation time.

## Alias `HumanTool`

Re-exported from [`parrot.human.HumanTool`](API-Reference-parrot.human).

## Class `TelegramHumanTool`

A :class:`HumanTool` that auto-resolves manager + target from Telegram context.

Resolution order for ``target_humans`` on each invocation:
    1. Explicit ``target_humans`` from the LLM call.
    2. ``self.default_targets`` from construction.
    3. The current Telegram chat id (ContextVar set by the wrapper).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `default_channel` | `Optional[str]` | `None` |  |
| `default_targets` | `Optional[List[str]]` | `None` |  |
| `source_agent` | `Optional[str]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

## Alias `get_current_telegram_chat_id`

Re-exported from [`parrot.integrations.telegram.context.get_current_telegram_chat_id`](API-Reference-parrot.integrations.telegram.context).

## Alias `get_default_human_manager`

Re-exported from [`parrot.human.get_default_human_manager`](API-Reference-parrot.human).
