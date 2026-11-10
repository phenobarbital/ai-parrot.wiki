# parrot.integrations.telegram.crew

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/telegram/crew/__init__.py)

Telegram Crew Transport — multi-agent crew in a Telegram supergroup.

Provides all public types for configuring and running a crew of AI agents
that communicate via @mentions in a shared Telegram supergroup, managed
by a coordinator bot with a pinned registry message.

Usage::

    from parrot.integrations.telegram.crew import (
        TelegramCrewTransport,
        TelegramCrewConfig,
    )

    config = TelegramCrewConfig.from_yaml("crew.yaml")
    async with TelegramCrewTransport(config) as transport:
        await asyncio.Event().wait()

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

## Alias `TelegramCrewTransport`

Re-exported from [`parrot.integrations.telegram.crew.transport.TelegramCrewTransport`](API-Reference-parrot.integrations.telegram.crew.transport).

## Alias `format_reply`

Re-exported from [`parrot.integrations.telegram.crew.mention.format_reply`](API-Reference-parrot.integrations.telegram.crew.mention).

## Alias `mention_from_card`

Re-exported from [`parrot.integrations.telegram.crew.mention.mention_from_card`](API-Reference-parrot.integrations.telegram.crew.mention).

## Alias `mention_from_username`

Re-exported from [`parrot.integrations.telegram.crew.mention.mention_from_username`](API-Reference-parrot.integrations.telegram.crew.mention).
