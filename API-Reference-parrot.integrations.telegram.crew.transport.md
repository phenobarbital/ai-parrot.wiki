# parrot.integrations.telegram.crew.transport

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/telegram/crew/transport.py)

TelegramCrewTransport — top-level orchestrator for multi-agent crew.

Manages the full lifecycle of a multi-agent crew in a Telegram supergroup:
coordinator bot startup, agent wrapper creation, agent registration,
aiogram polling, and graceful shutdown.

Usage::

    config = TelegramCrewConfig.from_yaml("crew.yaml")
    async with TelegramCrewTransport(config) as transport:
        # transport is running — agents respond to @mentions
        await asyncio.Event().wait()  # or your application loop

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AgentCard`

Re-exported from [`parrot.integrations.telegram.crew.agent_card.AgentCard`](API-Reference-parrot.integrations.telegram.crew.agent_card).

## Alias `AgentSkill`

Re-exported from [`parrot.integrations.telegram.crew.agent_card.AgentSkill`](API-Reference-parrot.integrations.telegram.crew.agent_card).

## Alias `CoordinatorBot`

Re-exported from [`parrot.integrations.telegram.crew.coordinator.CoordinatorBot`](API-Reference-parrot.integrations.telegram.crew.coordinator).

## Alias `CrewAgentEntry`

Re-exported from [`parrot.integrations.telegram.crew.config.CrewAgentEntry`](API-Reference-parrot.integrations.telegram.crew.config).

## Alias `CrewAgentWrapper`

Re-exported from [`parrot.integrations.telegram.crew.crew_wrapper.CrewAgentWrapper`](API-Reference-parrot.integrations.telegram.crew.crew_wrapper).

## Alias `CrewRegistry`

Re-exported from [`parrot.integrations.telegram.crew.registry.CrewRegistry`](API-Reference-parrot.integrations.telegram.crew.registry).

## Alias `DataPayload`

Re-exported from [`parrot.integrations.telegram.crew.payload.DataPayload`](API-Reference-parrot.integrations.telegram.crew.payload).

## Alias `TelegramCrewConfig`

Re-exported from [`parrot.integrations.telegram.crew.config.TelegramCrewConfig`](API-Reference-parrot.integrations.telegram.crew.config).

## Class `TelegramCrewTransport`

Orchestrator for a multi-agent crew in a Telegram supergroup.

Manages the lifecycle of all bots: a coordinator bot and one aiogram
``Bot`` + ``CrewAgentWrapper`` per configured agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `TelegramCrewConfig` |  | The ``TelegramCrewConfig`` describing the crew setup. |
| `bot_manager` | `Optional[object]` | `None` | Optional ``BotManager`` instance for retrieving agents by ``chatbot_id``.  When provided, ``start()`` will look up agent instances automatically. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `coordinator` | `Optional[CoordinatorBot]` |  |

### Method `TelegramCrewTransport.from_config`

Construct a transport from a ``TelegramCrewConfig``.

`from_config(config: TelegramCrewConfig, bot_manager: Optional[object] = None) -> TelegramCrewTransport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `TelegramCrewConfig` |  | Validated crew configuration. |
| `bot_manager` | `Optional[object]` | `None` | Optional ``BotManager`` for agent retrieval. |

Returns: `TelegramCrewTransport` — A new ``TelegramCrewTransport`` instance (not yet started).

### Method `TelegramCrewTransport.start`

Start the crew transport.

1. Create a shared ``DataPayload`` for file exchange.
2. Start the ``CoordinatorBot`` (sends + pins the registry message).
3. For each agent in config, create a ``Bot``, ``Dispatcher``,
   ``CrewAgentWrapper``, build an ``AgentCard``, register with the
   coordinator, and start aiogram polling.

`start() -> None`

### Method `TelegramCrewTransport.stop`

Stop the crew transport gracefully.

1. Cancel all polling tasks.
2. Unregister all agents from the coordinator.
3. Stop the coordinator bot.
4. Close all bot sessions.
5. Clean up payload temp files.

`stop() -> None`

### Method `TelegramCrewTransport.send_message`

Send a text message from a specific agent bot.

`send_message(from_username: str, mention: str, text: str, reply_to_message_id: Optional[int] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `from_username` | `str` |  | Telegram username of the sending agent. |
| `mention` | `str` |  | @mention to include in the message. |
| `text` | `str` |  | The message text. |
| `reply_to_message_id` | `Optional[int]` | `None` | Optional message ID to reply to. |

Raises:

- `KeyError` — If ``from_username`` is not a registered agent.

### Method `TelegramCrewTransport.send_document`

Send a document from a specific agent bot.

`send_document(from_username: str, mention: str, file_path: str, caption: str = '', reply_to_message_id: Optional[int] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `from_username` | `str` |  | Telegram username of the sending agent. |
| `mention` | `str` |  | @mention to include in the caption. |
| `file_path` | `str` |  | Path to the file to send. |
| `caption` | `str` | `''` | Optional caption text. |
| `reply_to_message_id` | `Optional[int]` | `None` | Optional message ID to reply to. |

Raises:

- `KeyError` — If ``from_username`` is not a registered agent.

### Method `TelegramCrewTransport.list_online_agents`

Return a list of currently active (non-offline) agents.

`list_online_agents() -> List[AgentCard]`

Returns: `List[AgentCard]` — List of ``AgentCard`` instances for agents that are online.

### Method `TelegramCrewTransport.get_wrapper`

Get the ``CrewAgentWrapper`` for a specific agent.

`get_wrapper(username: str) -> Optional[CrewAgentWrapper]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `username` | `str` |  | Telegram username of the agent (without @). |

Returns: `Optional[CrewAgentWrapper]` — The wrapper instance, or ``None`` if not found.

## Alias `format_reply`

Re-exported from [`parrot.integrations.telegram.crew.mention.format_reply`](API-Reference-parrot.integrations.telegram.crew.mention).

## Attribute `logger`
