# parrot.integrations.matrix.crew.channels

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/channels.py)

Channel Manager for Matrix agent swarm channels (FEAT-463).

Materialises declared ``ChannelConfig`` entries as Matrix rooms — creating
them when missing, joining member agents, and publishing ``m.parrot.channel``
room state — and resolves ``room_id <-> ChannelConfig`` for the transport.
Also supports an optional Matrix Space grouping channels and tunnels as
children.

## Alias `ChannelConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.ChannelConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Class `ChannelManager`

Materialise declared channels as Matrix rooms and resolve room ↔ channel.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MatrixCrewConfig` |  | The crew configuration declaring ``channels`` and ``space``. |
| `appservice` | `MatrixAppService` |  | The ``MatrixAppService`` used for all room I/O. |

### Method `ChannelManager.ensure_channels`

Ensure every declared channel exists as a Matrix room.

For each ``ChannelConfig``: use ``room_id`` when set, else resolve
the ``#<name>:<server_name>`` alias, else create a new room. Member
agents are invited/joined, and ``m.parrot.channel`` state is
published (or reconciled when the room already existed). When
``space.enabled`` is set, a Matrix Space is created/resolved first
and every channel is linked to it as a child.

`ensure_channels() -> Dict[str, str]`

Returns: `Dict[str, str]` — Mapping of channel name to room id.

### Method `ChannelManager.alias_for`

Build the full room alias for a channel name.

`alias_for(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Channel name (alias localpart). |

Returns: `str` — The full room alias, e.g. ``#general:parrot.local``.

### Method `ChannelManager.channel_for_room`

Look up a channel's declared configuration by its room id.

`channel_for_room(room_id: str) -> Optional[ChannelConfig]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | A Matrix room id. |

Returns: `Optional[ChannelConfig]` — The matching ``ChannelConfig``, or ``None`` if unknown.

### Method `ChannelManager.room_for_channel`

Look up a channel's room id by its declared name.

`room_for_channel(name: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Channel name. |

Returns: `Optional[str]` — The room id, or ``None`` if the channel hasn't been materialised.

### Method `ChannelManager.is_member`

Check whether an agent is a declared member of a channel.

`is_member(agent_name: str, channel: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Agent name to check. |
| `channel` | `str` |  | Channel name. |

Returns: `bool` — ``True`` if the agent is a member of the channel.

### Method `ChannelManager.list_channels`

List all declared channels with their resolved room ids.

`list_channels() -> List[dict]`

Returns: `List[dict]` — A list of dicts: ``{name, visibility, answer_policy, agents, room_id}``.

### Method `ChannelManager.ensure_space`

Create or resolve the Matrix Space room, when enabled.

`ensure_space() -> Optional[str]`

Returns: `Optional[str]` — The Space room id, or ``None`` when ``space.enabled`` is ``False``.

### Method `ChannelManager.link_to_space`

Link a channel/tunnel room to the Space as a child.

Writes ``m.space.child`` on the Space room and ``m.space.parent``
on the child room.

`link_to_space(room_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | The child room id to link. |

## Alias `ChannelStateContent`

Re-exported from [`parrot.integrations.matrix.events.ChannelStateContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `MatrixAppService`

Re-exported from [`parrot.integrations.matrix.appservice.MatrixAppService`](API-Reference-parrot.integrations.matrix.appservice).

## Alias `MatrixCrewConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.MatrixCrewConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Alias `ParrotEventType`

Re-exported from [`parrot.integrations.matrix.events.ParrotEventType`](API-Reference-parrot.integrations.matrix.events).

## Attribute `logger`
