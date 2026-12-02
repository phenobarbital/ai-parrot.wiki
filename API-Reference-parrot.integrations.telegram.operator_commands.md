# parrot.integrations.telegram.operator_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/operator_commands.py)

Operator-only Telegram commands for the autonomous harness (FEAT-210).

This module defines ``OperatorCommandsMixin`` — a mixin class that adds 7
operator-restricted command handlers to ``TelegramAgentWrapper``.  The mixin
is mixed in by TASK-1398 (wrapper.py) and its commands are registered via
``_register_operator_commands()``.

Commands implemented here:
- /context  — show the conversation's system-prompt / shaping context (read-only)
- /memory   — show recent conversation turns (read-only, limited to N)
- /model    — show the agent's model name and LLM provider (read-only)
- /mission  — show the heartbeat mission string (read-only; degrades if absent)
- /health   — project heartbeat liveness (degrades if FEAT-209 not wired)
- /status   — composite view: heartbeat + ephemeral sub-agents (each section degrades independently)
- /thread   — fork work to an ephemeral sub-agent (FEAT-208; degrades if absent)

All external feature imports (FEAT-208, FEAT-209) are guarded with
try/except ImportError so the wrapper starts cleanly even when those
features have not been merged or installed.

## Alias `ConversationMemory`

Re-exported from [`parrot.memory.abstract.ConversationMemory`](API-Reference-parrot.memory.abstract).

## Alias `HeartbeatManager`

Re-exported from [`parrot.autonomous.heartbeat.HeartbeatManager`](API-Reference-parrot.autonomous.heartbeat).

## Alias `HeartbeatState`

Re-exported from [`parrot.autonomous.heartbeat.HeartbeatState`](API-Reference-parrot.autonomous.heartbeat).

## Class `OperatorCommandsMixin`

Operator-only Telegram commands for the autonomous harness.

This mixin adds 7 command handlers and the ``_register_operator_commands``
registration helper.  It is designed to be mixed into ``TelegramAgentWrapper``
via multiple-inheritance.

The mixin relies on the following attributes being present on ``self``:
- ``self.config``          — TelegramAgentConfig (with operator_chat_ids,
                             enable_operator_commands from TASK-1394)
- ``self.agent``           — AbstractBot instance
- ``self.conversations``   — Dict[int, ConversationMemory]
- ``self.app``             — aiohttp web.Application (may be None or dict)
- ``self.router``          — aiogram Router
- ``self.logger``          — standard Python logger
- ``_is_operator()``       — gate method added by TASK-1394
- ``_send_safe_message()`` — safe reply helper from wrapper.py
- ``_typing_indicator()``  — optional; used by /thread for Telegram UX.
                             When absent, /thread still works without indicator.

### Method `OperatorCommandsMixin.handle_context`

Handle /context — show the conversation shaping context (read-only).

Projects metadata stored in the conversation history for the
operator's chat.  Does NOT mutate any state.

`handle_context(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  | Incoming aiogram Message. |

### Method `OperatorCommandsMixin.handle_memory`

Handle /memory — show recent conversation turns (read-only).

Displays the ``_MEMORY_TURN_LIMIT`` most recent turns for the chat.
Output is truncated to avoid Telegram's 4096-character message limit.
Does NOT mutate any state.

`handle_memory(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  | Incoming aiogram Message. |

### Method `OperatorCommandsMixin.handle_model`

Handle /model — show the agent's model name and LLM provider (read-only).

Reads ``self.agent.model`` and ``self.agent.use_llm`` via ``getattr``
for safety.  Does NOT change the agent's model.

`handle_model(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  | Incoming aiogram Message. |

### Method `OperatorCommandsMixin.handle_mission`

Handle /mission — show the heartbeat mission string (read-only).

Consumes HeartbeatManager (FEAT-209).  Degrades gracefully when
the heartbeat is not configured or FEAT-209 is not installed.

`handle_mission(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  | Incoming aiogram Message. |

### Method `OperatorCommandsMixin.handle_health`

Handle /health — project heartbeat liveness.

Consumes ``HeartbeatManager.get_all_states()`` (FEAT-209).
Degrades to "heartbeat not configured" when HeartbeatManager is
absent or not wired in the aiohttp application.

`handle_health(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  | Incoming aiogram Message. |

### Method `OperatorCommandsMixin.handle_status`

Handle /status — composite view of heartbeat and ephemeral sub-agents.

Combines HeartbeatManager state (FEAT-209) and active ephemeral
sub-agent info (FEAT-208).  Each section degrades independently
when its source is not configured.

`handle_status(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  | Incoming aiogram Message. |

### Method `OperatorCommandsMixin.handle_thread`

Handle /thread <task> — fork work to an ephemeral sub-agent (FEAT-208).

Parses the task description from the message text, spawns an ephemeral
sub-agent via the ``bot_manager`` in ``self.app``, awaits the result
with a timeout, and delivers the response.  Degrades to "sub-agents
not available" when FEAT-208 is not wired.

`handle_thread(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  | Incoming aiogram Message. |
