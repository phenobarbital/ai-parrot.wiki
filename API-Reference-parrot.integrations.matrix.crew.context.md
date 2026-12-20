# parrot.integrations.matrix.crew.context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/context.py)

Swarm request context propagated via ``contextvars`` (FEAT-463).

Carries per-request routing state — hop count, originating collaborative
session id, and the channel/trigger-event a request originated from — from
``MatrixCrewAgentWrapper.handle_message`` / ``handle_task`` down to
``AgentSwarmToolkit`` tool calls (e.g. ``ask_agent``), without threading
extra parameters through every intermediate layer.

## Attribute `current_channel_room`

Type: `contextvars.ContextVar[Optional[str]]`

## Attribute `current_hops`

Type: `contextvars.ContextVar[int]`

## Attribute `current_session`

Type: `contextvars.ContextVar[Optional[str]]`

## Attribute `current_trigger_event`

Type: `contextvars.ContextVar[Optional[str]]`
