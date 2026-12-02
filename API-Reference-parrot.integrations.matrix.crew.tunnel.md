# parrot.integrations.matrix.crew.tunnel

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/tunnel.py)

Private agent-to-agent tunnels for the Matrix agent swarm (FEAT-463).

A *tunnel* is a lazily created, private 2-member Matrix room shared by an
unordered pair of agents, carrying ``m.parrot.task`` / ``m.parrot.result`` /
``m.parrot.feedback`` events. ``AgentTunnel.ask()`` sends a task and awaits
the matching result via a correlation-future — the same pattern used by
``MatrixA2ATransport.wait_for_result`` (``a2a_transport.py``), keyed by
``correlation_id`` instead of ``task_id``. Idle tunnels are tombstoned by a
periodic sweeper after ``ttl_minutes`` (``0`` = keep forever).

## Alias `AgentAnswer`

Re-exported from [`parrot.integrations.matrix.events.AgentAnswer`](API-Reference-parrot.integrations.matrix.events).

## Class `AgentTunnel`

A private, lazily created 2-agent tunnel room.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | The private room id backing this tunnel. |
| `agents` | `Tuple[str, str]` |  | The unordered pair of agent names, sorted. |
| `registry` | `TunnelRegistry` |  | The owning ``TunnelRegistry``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `last_used` | `datetime` | Timestamp of the last lookup, ``ask()`` start, or ``ask()`` completion; used by the TTL sweeper to detect idle tunnels. |
| `room_id` | `str` | The private room id backing this tunnel. |
| `agents` | `Tuple[str, str]` | The unordered pair of agent names, sorted. |
| `inflight` | `bool` | Whether this tunnel has at least one in-progress ``ask()``.  Consulted by :meth:`TunnelRegistry._sweep_once` so an idle-looking tunnel is never tombstoned while an ``ask()`` is still mid-flight. |

### Method `AgentTunnel.ask`

Ask ``target`` a question through this tunnel and await the answer.

`ask(requester: str, target: str, question: str, *, expected_schema: Optional[Dict[str, Any]] = None, timeout: Optional[float] = None, hops: int = 0, origin_session: Optional[str] = None) -> AgentAnswer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requester` | `str` |  | Name of the asking agent. |
| `target` | `str` |  | Name of the target agent. |
| `question` | `str` |  | The question text. |
| `expected_schema` | `Optional[Dict[str, Any]]` | `None` | Optional JSON Schema the answer must satisfy. |
| `timeout` | `Optional[float]` | `None` | Optional timeout override (seconds); defaults to ``TunnelConfig.default_timeout``. |
| `hops` | `int` | `0` | Number of hops already taken before this call. |
| `origin_session` | `Optional[str]` | `None` | Optional originating collaborative session id. |

Returns: `AgentAnswer` — An ``AgentAnswer`` envelope. On failure, ``answer`` is ``None`` and ``metadata["status"]`` is one of ``hop_limit``, ``timeout``, ``error``, or ``schema_error``; on success it is ``ok``.

### Method `AgentTunnel.send_feedback`

Send feedback about a prior tunnel exchange.

`send_feedback(requester: str, target: str, about_event_id: str, rating: int, comment: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requester` | `str` |  | Name of the agent sending feedback. |
| `target` | `str` |  | Name of the agent the feedback is about. |
| `about_event_id` | `str` |  | Event id the feedback refers to. |
| `rating` | `int` |  | Rating in ``[-1, 5]``. |
| `comment` | `Optional[str]` | `None` | Optional free-text comment. |

Returns: `str` — The id of the feedback event that was sent.

## Alias `ChannelManager`

Re-exported from [`parrot.integrations.matrix.crew.channels.ChannelManager`](API-Reference-parrot.integrations.matrix.crew.channels).

## Alias `FeedbackEventContent`

Re-exported from [`parrot.integrations.matrix.events.FeedbackEventContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `MatrixAppService`

Re-exported from [`parrot.integrations.matrix.appservice.MatrixAppService`](API-Reference-parrot.integrations.matrix.appservice).

## Alias `ParrotEventType`

Re-exported from [`parrot.integrations.matrix.events.ParrotEventType`](API-Reference-parrot.integrations.matrix.events).

## Alias `ResultEventContent`

Re-exported from [`parrot.integrations.matrix.events.ResultEventContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `TaskEventContent`

Re-exported from [`parrot.integrations.matrix.events.TaskEventContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `TunnelConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.TunnelConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Class `TunnelRegistry`

Registry of private agent-to-agent tunnels.

Lazily creates and caches one tunnel room per unordered agent pair,
routes inbound ``m.parrot.{task,result,feedback}`` custom events, and
sweeps idle tunnels according to ``TunnelConfig.ttl_minutes``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `TunnelConfig` |  | Tunnel configuration (TTL, hop limit, timeout, ...). |
| `appservice` | `MatrixAppService` |  | The ``MatrixAppService`` used for all room I/O. |
| `channels` | `ChannelManager` |  | The ``ChannelManager`` (used to link tunnels into the optional Space). |
| `wrappers` | `Dict[str, Any]` |  | Mapping of agent name to ``MatrixCrewAgentWrapper`` (typed ``Any`` to avoid a circular import; the wrapper's ``handle_task`` is added in TASK-2482). |
| `server_name` | `str` |  | The homeserver's server name. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `TunnelConfig` | The tunnel configuration. |
| `appservice` | `MatrixAppService` | The ``MatrixAppService`` used for all room I/O. |

### Method `TunnelRegistry.get_or_create`

Get the existing tunnel for a pair of agents, or create it.

The pair key is symmetric — ``("a", "b")`` and ``("b", "a")``
resolve to the same tunnel.

`get_or_create(agent_a: str, agent_b: str) -> AgentTunnel`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_a` | `str` |  | First agent name. |
| `agent_b` | `str` |  | Second agent name. |

Returns: `AgentTunnel` — The (possibly newly created) ``AgentTunnel``.

### Method `TunnelRegistry.register_future`

Register a pending result future for a correlation id.

`register_future(correlation_id: str) -> asyncio.Future`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `correlation_id` | `str` |  | The correlation id of the outstanding task. |

Returns: `asyncio.Future` — The newly created future, to be awaited by the caller.

### Method `TunnelRegistry.discard_future`

Drop a pending result future (e.g. after a timeout).

`discard_future(correlation_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `correlation_id` | `str` |  | The correlation id of the future to discard. |

### Method `TunnelRegistry.is_tunnel_room`

Check whether a room id is a known tunnel room.

`is_tunnel_room(room_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | The Matrix room id. |

Returns: `bool` — ``True`` if the room is a registered tunnel room.

### Method `TunnelRegistry.feedback_for`

List feedback received in a tunnel room.

`feedback_for(room_id: str) -> List[FeedbackEventContent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | The tunnel room id. |

Returns: `List[FeedbackEventContent]` — A list of ``FeedbackEventContent`` received in that room.

### Method `TunnelRegistry.list_tunnels`

List all active tunnels (for the ``!tunnels`` coordinator command).

`list_tunnels() -> List[dict]`

Returns: `List[dict]` — A list of dicts: ``{agents, room_id, last_used}``.

### Method `TunnelRegistry.on_custom_event`

Route an inbound ``m.parrot.{task,result,feedback}`` event.

`on_custom_event(event_type: str, content: dict, room_id: str, sender: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event_type` | `str` |  | The Matrix event type string. |
| `content` | `dict` |  | The event content dict. |
| `room_id` | `str` |  | The room the event was received in. |
| `sender` | `str` |  | The MXID of the event sender. |

### Method `TunnelRegistry.start_sweeper`

Start the periodic idle-tunnel sweeper.

No-op when ``TunnelConfig.ttl_minutes == 0`` (tunnels kept forever).

`start_sweeper() -> None`

### Method `TunnelRegistry.stop`

Stop the periodic sweeper, if running.

`stop() -> None`

## Alias `TunnelStateContent`

Re-exported from [`parrot.integrations.matrix.events.TunnelStateContent`](API-Reference-parrot.integrations.matrix.events).

## Attribute `logger`
