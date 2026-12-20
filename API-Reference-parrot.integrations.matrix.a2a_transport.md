# parrot.integrations.matrix.a2a_transport

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/a2a_transport.py)

Matrix A2A Transport — agent-to-agent communication over Matrix.

Uses custom m.parrot.* events to implement A2A protocol semantics
on top of Matrix rooms, enabling federated agent communication
with persistent history.

## Alias `AgentCardEventContent`

Re-exported from [`parrot.integrations.matrix.events.AgentCardEventContent`](API-Reference-parrot.integrations.matrix.events).

## Class `MatrixA2ATransport`

A2A transport layer using Matrix as the message bus.

Enables agent-to-agent communication by mapping A2A concepts
onto Matrix rooms and custom events:

- Agent discovery → m.parrot.agent_card state events
- Task submission → m.parrot.task message events
- Task results → m.parrot.result message events
- Status updates → m.parrot.status message events

Each agent can publish its card in a room and other agents
discover it by reading room state. Federation comes for free
from Matrix.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `MatrixClientWrapper` |  |  |

### Method `MatrixA2ATransport.publish_card`

Publish an agent's A2A card as room state.

`publish_card(room_id: str, card_data: Dict[str, Any], *, state_key: str = '') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Room to publish in. |
| `card_data` | `Dict[str, Any]` |  | AgentCard.to_dict() output or AgentCardEventContent dict. |
| `state_key` | `str` | `''` | State key (default: empty for the room's primary agent). |

Returns: `str` — Event ID of the state event.

### Method `MatrixA2ATransport.discover_card`

Read an agent's card from room state.

`discover_card(room_id: str, state_key: str = '') -> Optional[AgentCardEventContent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Room to query. |
| `state_key` | `str` | `''` | State key of the card. |

Returns: `Optional[AgentCardEventContent]` — Parsed AgentCardEventContent or None if not found.

### Method `MatrixA2ATransport.send_task`

Send a task to an agent room via m.parrot.task.

`send_task(room_id: str, content: str, *, task_id: Optional[str] = None, context_id: Optional[str] = None, target_agent: Optional[str] = None, skill_id: Optional[str] = None, metadata: Optional[Dict[str, Any]] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Target room (the agent's "inbox"). |
| `content` | `str` |  | Task prompt text. |
| `task_id` | `Optional[str]` | `None` | Optional task ID (auto-generated if None). |
| `context_id` | `Optional[str]` | `None` | Optional context for multi-turn. |
| `target_agent` | `Optional[str]` | `None` | Routing hint for which agent should handle. |
| `skill_id` | `Optional[str]` | `None` | Specific skill to invoke. |
| `metadata` | `Optional[Dict[str, Any]]` | `None` | Additional metadata. |

Returns: `str` — The task_id.

### Method `MatrixA2ATransport.send_result`

Send a task result via m.parrot.result.

`send_result(room_id: str, task_id: str, content: str, *, context_id: Optional[str] = None, artifacts: Optional[List[Dict[str, Any]]] = None, success: bool = True, error: Optional[str] = None, metadata: Optional[Dict[str, Any]] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Room where the task was submitted. |
| `task_id` | `str` |  | ID of the completed task. |
| `content` | `str` |  | Result text. |
| `context_id` | `Optional[str]` | `None` | Context ID from the task. |
| `artifacts` | `Optional[List[Dict[str, Any]]]` | `None` | Optional list of artifact dicts. |
| `success` | `bool` | `True` | Whether the task succeeded. |
| `error` | `Optional[str]` | `None` | Error message if failed. |
| `metadata` | `Optional[Dict[str, Any]]` | `None` | Additional metadata. |

Returns: `str` — Event ID of the result event.

### Method `MatrixA2ATransport.send_status`

Send a status update via m.parrot.status.

`send_status(room_id: str, task_id: str, state: str, *, message: Optional[str] = None, progress: Optional[float] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Room containing the task. |
| `task_id` | `str` |  | Task being updated. |
| `state` | `str` |  | Status string (working, failed, input_required). |
| `message` | `Optional[str]` | `None` | Human-readable status message. |
| `progress` | `Optional[float]` | `None` | Optional progress value (0.0 - 1.0). |

Returns: `str` — Event ID of the status event.

### Method `MatrixA2ATransport.wait_for_result`

Wait for a m.parrot.result event matching the task_id.

`wait_for_result(room_id: str, task_id: str, *, timeout: float = 60.0) -> Optional[ResultEventContent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Room to listen in. |
| `task_id` | `str` |  | Task ID to wait for. |
| `timeout` | `float` | `60.0` | Maximum time to wait in seconds. |

Returns: `Optional[ResultEventContent]` — Parsed ResultEventContent or None on timeout.

## Alias `MatrixClientWrapper`

Re-exported from [`parrot.integrations.matrix.client.MatrixClientWrapper`](API-Reference-parrot.integrations.matrix.client).

## Alias `ParrotEventType`

Re-exported from [`parrot.integrations.matrix.events.ParrotEventType`](API-Reference-parrot.integrations.matrix.events).

## Alias `ResultEventContent`

Re-exported from [`parrot.integrations.matrix.events.ResultEventContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `StatusEventContent`

Re-exported from [`parrot.integrations.matrix.events.StatusEventContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `TaskEventContent`

Re-exported from [`parrot.integrations.matrix.events.TaskEventContent`](API-Reference-parrot.integrations.matrix.events).
