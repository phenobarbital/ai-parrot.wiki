# parrot.integrations.matrix.crew.swarm

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/swarm.py)

Concurrent swarm session manager for the Matrix agent swarm (FEAT-463).

``SwarmSessionManager`` enforces ``CollaborativeConfig.max_concurrent_sessions``
per room and ``cooldown_seconds`` between trigger events, and starts
``MatrixCollaborativeSession`` instances as background tasks — replacing the
single-session-per-room limit with a concurrent, per-session-id map.

## Alias `CollaborativeConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.CollaborativeConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Alias `MatrixCollaborativeSession`

Re-exported from [`parrot.integrations.matrix.crew.session.MatrixCollaborativeSession`](API-Reference-parrot.integrations.matrix.crew.session).

## Alias `MatrixCrewTransport`

Re-exported from [`parrot.integrations.matrix.crew.transport.MatrixCrewTransport`](API-Reference-parrot.integrations.matrix.crew.transport).

## Class `SwarmSessionManager`

Starts and bounds concurrent collaborative sessions per room.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `CollaborativeConfig` |  | Collaborative session configuration. |
| `transport` | `MatrixCrewTransport` |  | The owning ``MatrixCrewTransport`` (used for ``_active_sessions``, ``_build_session``, ``_run_session``, and ``_appservice``). |

### Method `SwarmSessionManager.active`

List active sessions in a room.

`active(room_id: str) -> List[MatrixCollaborativeSession]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | The Matrix room id. |

Returns: `List[MatrixCollaborativeSession]` — The active (not completed/failed) sessions currently running in that room.

### Method `SwarmSessionManager.maybe_start`

Start a new collaborative session, subject to cap and cooldown.

`maybe_start(room_id: str, sender: str, body: str, event_id: str, *, explicit: bool = False) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Matrix room id the trigger occurred in. |
| `sender` | `str` |  | MXID of the human who triggered the session. |
| `body` | `str` |  | The question / trigger text. |
| `event_id` | `str` |  | Event id of the triggering message. |
| `explicit` | `bool` | `False` | When ``True`` (e.g. ``!investigate``), the cooldown check is skipped — only the concurrency cap still applies. |

Returns: `Optional[str]` — The new session's id, or ``None`` when the room is at capacity or the request was suppressed by the cooldown.
