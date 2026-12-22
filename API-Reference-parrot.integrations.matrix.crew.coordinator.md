# parrot.integrations.matrix.crew.coordinator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/coordinator.py)

Matrix crew coordinator bot — manages pinned status board.

Maintains a pinned message in the general room that shows the live status
of all agents in the crew (ready / busy / offline).  The board is updated
on every agent join, leave, or status-change event, subject to a
configurable rate limit.

## Alias `MatrixAgentCard`

Re-exported from [`parrot.integrations.matrix.crew.registry.MatrixAgentCard`](API-Reference-parrot.integrations.matrix.crew.registry).

## Class `MatrixCoordinator`

Manages the pinned status board in the general room.

Creates (or updates) a single pinned message in the general room that
reflects the current state of all registered agents.  Updates are
rate-limited to ``_rate_limit_interval`` seconds to avoid excessive edits.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` |  |  | A ``MatrixClientWrapper`` (or any object exposing ``send_text``, ``edit_message``, and ``client.send_state_event``). |
| `registry` | `MatrixCrewRegistry` |  | The shared ``MatrixCrewRegistry``. |
| `general_room_id` | `str` |  | Room ID of the shared general room. |
| `rate_limit_interval` | `float` | `0.5` | Minimum seconds between status-board edits. |

### Method `MatrixCoordinator.start`

Create the initial status board message and pin it.

Sends the rendered status board to the general room, stores the
returned event ID, and pins the message via ``m.room.pinned_events``.

`start() -> None`

### Method `MatrixCoordinator.stop`

Post a shutdown notice to the general room.

`stop() -> None`

### Method `MatrixCoordinator.on_agent_join`

Called when an agent joins the crew.

`on_agent_join(card: MatrixAgentCard) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `MatrixAgentCard` |  | The ``MatrixAgentCard`` of the joining agent. |

### Method `MatrixCoordinator.on_agent_leave`

Called when an agent leaves the crew.

`on_agent_leave(agent_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of the departing agent. |

### Method `MatrixCoordinator.on_status_change`

Called when an agent's status changes.

`on_status_change(agent_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of the agent whose status changed. |

### Method `MatrixCoordinator.refresh_status_board`

Re-render and edit the pinned status board message.

Rate-limited: if called within ``_rate_limit_interval`` seconds of
the previous update it is silently skipped.

`refresh_status_board() -> None`

### Method `MatrixCoordinator.render_channels`

Render the ``!channels`` listing text.

`render_channels(channels: List[dict]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `List[dict]` |  | List of channel dicts as returned by ``ChannelManager.list_channels`` — ``{name, visibility, answer_policy, agents, room_id}``. |

Returns: `str` — Multi-line text describing every declared channel.

### Method `MatrixCoordinator.render_agents`

Render the ``!agents`` listing text from the current registry state.

`render_agents() -> str`

Returns: `str` — Multi-line text with one status line per registered agent.

### Method `MatrixCoordinator.render_tunnels`

Render the ``!tunnels`` listing text.

`render_tunnels(tunnels: List[dict]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tunnels` | `List[dict]` |  | List of tunnel dicts as returned by ``TunnelRegistry.list_tunnels`` — ``{agents, room_id, last_used}``. |

Returns: `str` — Multi-line text describing every active tunnel.

## Alias `MatrixCrewRegistry`

Re-exported from [`parrot.integrations.matrix.crew.registry.MatrixCrewRegistry`](API-Reference-parrot.integrations.matrix.crew.registry).
