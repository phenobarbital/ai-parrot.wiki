# parrot.agents.demo

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/agents/demo.py)

HITL Demo Agent — Travel Concierge.

This module defines the ``HITLDemoAgent`` ("Travel Concierge") registered as
``hitl_demo`` in the agent registry. It demonstrates the full web HITL flow:

1. Uses :class:`~parrot.handlers.web_hitl.WebHumanTool` (single_choice) to
   ask the user to pick a travel destination.
2. Uses :class:`~parrot.handlers.web_hitl.WebHumanTool` (free_text) to ask
   for the desired travel date.
3. Calls :class:`BookFlightTool` with the supplied destination and date.
   - If the date is malformed, ``BookFlightTool`` raises
     :class:`~parrot.core.exceptions.HumanInteractionInterrupt`, exercising
     the ``HandoffTool`` resume path.
   - If the date is valid, a fake confirmation string is returned.
4. Summarises the trip for the user.

Usage (via the web HITL stack)::

    POST /api/v1/agents/chat/hitl_demo
    {
        "query": "I want to book a flight",
        "session_id": "my-session-id",
        "ws_channel_id": "my-session-id"
    }

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot.tools.abstract.AbstractToolArgsSchema`](API-Reference-parrot.tools.abstract).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).

## Class `BookFlightSchema`

Arguments for the BookFlightTool.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `destination` | `str` |  |
| `date` | `str` |  |

## Class `BookFlightTool`

Demo tool that books a flight — or raises an interrupt on invalid input.

Accepts a *destination* and a *date*. If the date does not match
``YYYY-MM-DD``, raises :class:`~parrot.core.exceptions.HumanInteractionInterrupt`
so the agent can ask the user to provide a corrected date via the handoff
path. On a valid date, returns a fake booking confirmation string.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` | Tool name as registered in the LLM function-calling schema. |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |

## Class `HITLDemoAgent`

Travel Concierge — demonstrates the web HITL (Human-in-the-Loop) flow.

This agent uses :class:`~parrot.handlers.web_hitl.WebHumanTool` to ask
interactive questions over WebSocket, :class:`BookFlightTool` to simulate
flight booking (with intentional ``HumanInteractionInterrupt`` on bad dates),
and :class:`~parrot.core.tools.handoff.HandoffTool` for explicit handoff.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` | Forwarded to :class:`~parrot.bots.agent.BasicAgent`. |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`~parrot.bots.agent.BasicAgent`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent_id` | `str` | Registry name for this agent, fixed to ``"hitl_demo"``. |

### Method `HITLDemoAgent.agent_tools`

Return the tools used by this agent.

`agent_tools() -> List[AbstractTool]`

Returns: `List[AbstractTool]` — A list containing :class:`WebHumanTool`, :class:`HandoffTool`, class:`BookFlightTool`.

## Alias `HandoffTool`

Re-exported from [`parrot.core.tools.handoff.HandoffTool`](API-Reference-parrot.core.tools.handoff).

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).

## Alias `WebHumanTool`

Re-exported from [`parrot.handlers.web_hitl.WebHumanTool`](API-Reference-parrot.handlers.web_hitl).

## Attribute `logger`

## Alias `register_agent`

Re-exported from [`parrot.registry.register_agent`](API-Reference-parrot.registry).
