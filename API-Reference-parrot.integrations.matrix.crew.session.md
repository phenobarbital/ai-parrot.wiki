# parrot.integrations.matrix.crew.session

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/session.py)

Collaborative session orchestrator for Matrix multi-agent investigation.

``MatrixCollaborativeSession`` manages the full lifecycle of a phased
collaborative investigation triggered by ``!investigate`` in a Matrix room:

1. **INVESTIGATING** — All registered agents investigate the question in parallel.
2. **CROSS_POLLINATING** (1-N configurable rounds) — Agents see each other's
   results injected as enriched context and refine their analysis.
3. **SYNTHESIZING** — A dedicated summarizer agent (or raw results fallback)
   produces the final answer.
4. **COMPLETED** (or **FAILED** on error) — Session archived, transport
   returns to normal routing.

## Alias `AgentAnswer`

Re-exported from [`parrot.integrations.matrix.events.AgentAnswer`](API-Reference-parrot.integrations.matrix.events).

## Alias `AgentRoundResult`

Re-exported from [`parrot.integrations.matrix.crew.session_models.AgentRoundResult`](API-Reference-parrot.integrations.matrix.crew.session_models).

## Alias `BotManager`

Re-exported from [`parrot.manager.BotManager`](API-Reference-parrot.manager).

## Alias `CollaborativeConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.CollaborativeConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Alias `CollaborativeSessionState`

Re-exported from [`parrot.integrations.matrix.crew.session_models.CollaborativeSessionState`](API-Reference-parrot.integrations.matrix.crew.session_models).

## Alias `MatrixAgentCard`

Re-exported from [`parrot.integrations.matrix.crew.registry.MatrixAgentCard`](API-Reference-parrot.integrations.matrix.crew.registry).

## Alias `MatrixAppService`

Re-exported from [`parrot.integrations.matrix.appservice.MatrixAppService`](API-Reference-parrot.integrations.matrix.appservice).

## Class `MatrixCollaborativeSession`

Stateful session managing one collaborative investigation in a Matrix room.

Orchestrates phased rounds directly via Matrix messages. The Matrix room
is the shared memory — agents communicate by posting messages that others
can see.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | Unique identifier for this session (UUID string). |
| `room_id` | `str` |  | Matrix room where the session takes place. |
| `question` | `str` |  | The original question from the ``!investigate`` command. |
| `config` | `CollaborativeConfig` |  | Collaborative session configuration. |
| `appservice` | `'MatrixAppService'` |  | Shared ``MatrixAppService`` for sending messages. |
| `registry` | `'MatrixCrewRegistry'` |  | ``MatrixCrewRegistry`` for agent discovery. |
| `wrappers` | `Dict[str, 'MatrixCrewAgentWrapper']` |  | Mapping of agent_name → ``MatrixCrewAgentWrapper``. |
| `server_name` | `str` |  | Matrix server domain (e.g. "example.com"). |
| `trigger_event_id` | `Optional[str]` | `None` |  |
| `tunnels` | `Optional['TunnelRegistry']` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `phase` | `SessionPhase` | Current lifecycle phase of the session. |
| `is_active` | `bool` | Whether the session is still in progress (not completed/failed). |

### Method `MatrixCollaborativeSession.run`

Execute the full session lifecycle.

Phases: investigate → cross-pollinate (N rounds) → synthesize.
The entire run is wrapped in ``session_timeout``.

`run() -> CollaborativeSessionState`

Returns: `CollaborativeSessionState` — The final ``CollaborativeSessionState`` after the session ends.

### Method `MatrixCollaborativeSession.handle_inter_agent_message`

Route an @mention from one agent to another during an active session.

Called by the transport when an agent message containing an @mention
is received during an active collaborative session.

`handle_inter_agent_message(sender_mxid: str, body: str, event_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sender_mxid` | `str` |  | Full MXID of the sending agent. |
| `body` | `str` |  | Message body containing the @mention. |
| `event_id` | `str` |  | Matrix event ID of the incoming message. |

### Method `MatrixCollaborativeSession.cancel`

Cancel the session and post a notice to the room.

`cancel(reason: str = 'Cancelled by user') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `str` | `'Cancelled by user'` | Human-readable cancellation reason. |

## Alias `MatrixCrewAgentWrapper`

Re-exported from [`parrot.integrations.matrix.crew.crew_wrapper.MatrixCrewAgentWrapper`](API-Reference-parrot.integrations.matrix.crew.crew_wrapper).

## Alias `MatrixCrewRegistry`

Re-exported from [`parrot.integrations.matrix.crew.registry.MatrixCrewRegistry`](API-Reference-parrot.integrations.matrix.crew.registry).

## Alias `SessionPhase`

Re-exported from [`parrot.integrations.matrix.crew.session_models.SessionPhase`](API-Reference-parrot.integrations.matrix.crew.session_models).

## Alias `TunnelRegistry`

Re-exported from [`parrot.integrations.matrix.crew.tunnel.TunnelRegistry`](API-Reference-parrot.integrations.matrix.crew.tunnel).

## Alias `ctx`

Re-exported from [`parrot.integrations.matrix.crew.context`](API-Reference-parrot.integrations.matrix.crew).

## Alias `parse_mention`

Re-exported from [`parrot.integrations.matrix.crew.mention.parse_mention`](API-Reference-parrot.integrations.matrix.crew.mention).
