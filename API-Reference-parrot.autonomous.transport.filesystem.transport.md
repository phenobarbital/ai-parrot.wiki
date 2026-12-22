# parrot.autonomous.transport.filesystem.transport

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/autonomous/transport/filesystem/transport.py)

FilesystemTransport — top-level orchestrator for filesystem-based multi-agent communication.

## Alias `AbstractTransport`

Re-exported from [`parrot.autonomous.transport.base.AbstractTransport`](API-Reference-parrot.autonomous.transport.base).

## Alias `ActivityFeed`

Re-exported from [`parrot.autonomous.transport.filesystem.feed.ActivityFeed`](API-Reference-parrot.autonomous.transport.filesystem.feed).

## Alias `AgentRegistry`

Re-exported from [`parrot.autonomous.transport.filesystem.registry.AgentRegistry`](API-Reference-parrot.autonomous.transport.filesystem.registry).

## Alias `ChannelManager`

Re-exported from [`parrot.autonomous.transport.filesystem.channel.ChannelManager`](API-Reference-parrot.autonomous.transport.filesystem.channel).

## Class `FilesystemTransport`

Multi-agent transport over the local filesystem.

Composes ``AgentRegistry``, ``InboxManager``, ``ActivityFeed``,
``ChannelManager``, and ``ReservationManager`` into a unified API.
Manages the agent lifecycle (presence registration, heartbeat loop)
and exposes the public interface for messaging, broadcasting,
discovery, and resource reservations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Human-readable name for this agent. |
| `config` | `Optional[FilesystemTransportConfig]` | `None` | Transport configuration. |
| `agent_id` | `Optional[str]` | `None` | Optional explicit agent ID. Generated if not provided. |
| `role` | `str` | `'agent'` | Agent role string (e.g. "agent", "coordinator"). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent_id` | `str` | The unique agent ID for this transport instance. |
| `agent_name` | `str` | The human-readable agent name. |

### Method `FilesystemTransport.start`

Start the transport: register presence, begin heartbeat loop.

`start() -> None`

### Method `FilesystemTransport.stop`

Stop the transport: cancel heartbeat, release reservations, deregister.

`stop() -> None`

### Method `FilesystemTransport.send`

Send a point-to-point message to another agent.

`send(to: str, content: str, msg_type: str = 'message', payload: Optional[Dict[str, Any]] = None, reply_to: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `to` | `str` |  | Target agent name or ID. |
| `content` | `str` |  | Message content. |
| `msg_type` | `str` | `'message'` | Message type identifier. |
| `payload` | `Optional[Dict[str, Any]]` | `None` | Optional structured payload. |
| `reply_to` | `Optional[str]` | `None` | Optional message ID this replies to. |

Returns: `str` — The generated message ID.

Raises:

- `ValueError` — If the target agent is not found in the registry.

### Method `FilesystemTransport.broadcast`

Broadcast a message to a channel.

`broadcast(content: str, channel: str = 'general', payload: Optional[Dict[str, Any]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | Message content. |
| `channel` | `str` | `'general'` | Target channel name. |
| `payload` | `Optional[Dict[str, Any]]` | `None` | Optional structured payload. |

### Method `FilesystemTransport.messages`

Yield incoming point-to-point messages from this agent's inbox.

`messages() -> AsyncGenerator[Dict[str, Any], None]`

Returns: `AsyncGenerator[Dict[str, Any], None]`

### Method `FilesystemTransport.channel_messages`

Yield messages from a broadcast channel.

`channel_messages(channel: str = 'general', since_offset: int = 0) -> AsyncGenerator[Dict[str, Any], None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` | `'general'` | Channel name. |
| `since_offset` | `int` | `0` | 0-based offset to start from. |

Returns: `AsyncGenerator[Dict[str, Any], None]`

### Method `FilesystemTransport.list_agents`

List all currently active agents.

`list_agents() -> List[Dict[str, Any]]`

Returns: `List[Dict[str, Any]]` — List of agent info dicts.

### Method `FilesystemTransport.whois`

Look up an agent by name or ID.

`whois(name_or_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name_or_id` | `str` |  | Agent name or ID. |

Returns: `Optional[Dict[str, Any]]` — Agent info dict, or None if not found.

### Method `FilesystemTransport.reserve`

Acquire cooperative resource reservations.

`reserve(paths: List[str], reason: str = '') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `paths` | `List[str]` |  | List of resource paths to reserve. |
| `reason` | `str` | `''` | Human-readable reason. |

Returns: `bool` — True if all reservations acquired, False if conflict.

### Method `FilesystemTransport.release`

Release resource reservations.

`release(paths: Optional[List[str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `paths` | `Optional[List[str]]` | `None` | Specific paths to release. If None, release all. |

### Method `FilesystemTransport.set_status`

Update this agent's status in the registry.

`set_status(status: str, message: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `str` |  | Status string (e.g. "idle", "busy"). |
| `message` | `str` | `''` | Optional status message. |

## Alias `FilesystemTransportConfig`

Re-exported from [`parrot.autonomous.transport.filesystem.config.FilesystemTransportConfig`](API-Reference-parrot.autonomous.transport.filesystem.config).

## Alias `InboxManager`

Re-exported from [`parrot.autonomous.transport.filesystem.inbox.InboxManager`](API-Reference-parrot.autonomous.transport.filesystem.inbox).

## Alias `ReservationManager`

Re-exported from [`parrot.autonomous.transport.filesystem.reservation.ReservationManager`](API-Reference-parrot.autonomous.transport.filesystem.reservation).

## Attribute `logger`
