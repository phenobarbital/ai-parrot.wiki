# parrot.integrations.matrix.crew.crew_wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/crew_wrapper.py)

Per-agent message handler for the Matrix multi-agent crew.

Each ``MatrixCrewAgentWrapper`` handles messages directed at a specific agent:
typing indicators, BotManager resolution, response sending (with optional
streaming / chunking), and coordinator status notifications.

## Alias `Dispatch`

Re-exported from [`parrot.roost.gating.Dispatch`](API-Reference-parrot.roost.gating).

## Alias `MatrixAppService`

Re-exported from [`parrot.integrations.matrix.appservice.MatrixAppService`](API-Reference-parrot.integrations.matrix.appservice).

## Alias `MatrixCoordinator`

Re-exported from [`parrot.integrations.matrix.crew.coordinator.MatrixCoordinator`](API-Reference-parrot.integrations.matrix.crew.coordinator).

## Alias `MatrixCrewAgentEntry`

Re-exported from [`parrot.integrations.matrix.crew.config.MatrixCrewAgentEntry`](API-Reference-parrot.integrations.matrix.crew.config).

## Class `MatrixCrewAgentWrapper`

Per-agent handler for incoming Matrix crew messages.

Processes messages directed at a specific agent:
1. Updates registry status to ``busy``.
2. Sends a typing indicator (background task, cancelled on completion).
3. Resolves the agent via ``BotManager.get_bot(chatbot_id)``.
4. Calls ``agent.ask(body)`` to get a response.
5. Sends the response as the agent's virtual MXID.
6. Updates registry status back to ``ready``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Internal agent name (key in the crew config). |
| `config` | `'MatrixCrewAgentEntry'` |  | ``MatrixCrewAgentEntry`` for this agent. |
| `appservice` | `'MatrixAppService'` |  | Shared ``MatrixAppService`` managing virtual users. |
| `registry` | `'MatrixCrewRegistry'` |  | Shared ``MatrixCrewRegistry``. |
| `coordinator` | `'MatrixCoordinator'` |  | Shared ``MatrixCoordinator`` for status-board updates. |
| `server_name` | `str` |  | Matrix server domain (e.g. ``"example.com"``). |
| `streaming` | `bool` | `True` | Whether to use edit-based streaming. |
| `max_message_length` | `int` | `4096` | Chunk responses longer than this. |

### Method `MatrixCrewAgentWrapper.handle_message`

Process an incoming message directed at this agent.

`handle_message(room_id: str, sender: str, body: str, event_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Matrix room ID where the message was sent. |
| `sender` | `str` |  | Full MXID of the message sender. |
| `body` | `str` |  | Plain-text message body. |
| `event_id` | `str` |  | Matrix event ID of the incoming message. |

### Method `MatrixCrewAgentWrapper.handle_task`

Answer an inbound ``m.parrot.task`` and emit ``m.parrot.result``.

Runs this agent with a structured-output prompt built from the
task content (and ``expected_schema`` when present), then replies
as this agent with an ``m.parrot.result`` event carrying the same
``correlation_id`` (falling back to ``task_id`` for legacy
callers, e.g. ``HybridDelegator``). Never raises — any failure or
timeout is reported as a ``success=False`` result.

`handle_task(task: TaskEventContent, room_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `TaskEventContent` |  | The inbound task content. |
| `room_id` | `str` |  | The (tunnel) room to reply in. |

### Method `MatrixCrewAgentWrapper.handle_roost_wake`

Serve an inbound Roost ``query`` addressed to this agent (FEAT-827).

A ``parrot.roost.endpoint.WakeCallback``: pass it as ``wake=`` when building this agent's
``RoostEndpoint``. It is the Roost counterpart of :meth:`handle_task` — it seeds the swarm
request context with the inbound chain depth, so the agent's own ``ask_agent`` calls continue
the chain instead of restarting it at depth 0 and an A→B→A loop is cut by the hop limit.

Never raises: a failed or timed-out turn is answered with a typed ``failure``.

`handle_roost_wake(msg: 'RoostMessage', dispatch: 'Dispatch') -> Optional['RoostMessage']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `'RoostMessage'` |  | The inbound Roost message. |
| `dispatch` | `'Dispatch'` |  | The gating decision that led to this wake (unused; part of the callback contract). |

Returns: `Optional['RoostMessage']` — An ``inform`` reply carrying the agent's answer text and the tokens it spent, a ``failure`` reply (``TIMEOUT`` / ``INTERNAL``), or ``None`` when the message is not an addressed ``query`` (nothing is run and no reply is sent).

## Alias `MatrixCrewRegistry`

Re-exported from [`parrot.integrations.matrix.crew.registry.MatrixCrewRegistry`](API-Reference-parrot.integrations.matrix.crew.registry).

## Alias `ParrotEventType`

Re-exported from [`parrot.integrations.matrix.events.ParrotEventType`](API-Reference-parrot.integrations.matrix.events).

## Alias `ResultEventContent`

Re-exported from [`parrot.integrations.matrix.events.ResultEventContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `RoostMessage`

Re-exported from [`parrot.roost.messages.RoostMessage`](API-Reference-parrot.roost.messages).

## Alias `TaskEventContent`

Re-exported from [`parrot.integrations.matrix.events.TaskEventContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `ctx`

Re-exported from [`parrot.integrations.matrix.crew.context`](API-Reference-parrot.integrations.matrix.crew).
