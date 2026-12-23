# parrot.autonomous.transport.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/autonomous/transport/base.py)

Abstract base class for all multi-agent transports.

## Class `AbstractTransport`

Abstract base for all multi-agent transports.

Defines the common interface for agent-to-agent communication.
Concrete implementations (e.g. ``FilesystemTransport``,
``TelegramCrewTransport``) must implement all abstract methods.

Supports async context manager for lifecycle management::

    async with MyTransport(...) as t:
        await t.send("agent-b", "hello")

### Method `AbstractTransport.start`

Start the transport (register presence, begin listening).

`start() -> None`

### Method `AbstractTransport.stop`

Stop the transport (deregister, clean up resources).

`stop() -> None`

### Method `AbstractTransport.send`

Send a point-to-point message to another agent.

`send(to: str, content: str, msg_type: str = 'message', payload: Optional[Dict[str, Any]] = None, reply_to: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `to` | `str` |  | Target agent ID or name. |
| `content` | `str` |  | Message content. |
| `msg_type` | `str` | `'message'` | Message type identifier. |
| `payload` | `Optional[Dict[str, Any]]` | `None` | Optional structured payload. |
| `reply_to` | `Optional[str]` | `None` | Optional message ID this is replying to. |

Returns: `str` — The message ID of the sent message.

### Method `AbstractTransport.broadcast`

Broadcast a message to a channel.

`broadcast(content: str, channel: str = 'general', payload: Optional[Dict[str, Any]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | Message content. |
| `channel` | `str` | `'general'` | Target channel name. |
| `payload` | `Optional[Dict[str, Any]]` | `None` | Optional structured payload. |

### Method `AbstractTransport.messages`

Yield incoming point-to-point messages.

`messages() -> AsyncGenerator[Dict[str, Any], None]`

Returns: `AsyncGenerator[Dict[str, Any], None]`

### Method `AbstractTransport.list_agents`

List all currently active agents.

`list_agents() -> List[Dict[str, Any]]`

Returns: `List[Dict[str, Any]]` — List of agent info dicts with at least ``agent_id`` and ``name``.

### Method `AbstractTransport.reserve`

Acquire cooperative resource reservations.

`reserve(paths: List[str], reason: str = '') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `paths` | `List[str]` |  | List of resource paths to reserve. |
| `reason` | `str` | `''` | Human-readable reason for the reservation. |

Returns: `bool` — True if all reservations acquired, False if any conflict.

### Method `AbstractTransport.release`

Release resource reservations.

`release(paths: Optional[List[str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `paths` | `Optional[List[str]]` | `None` | Specific paths to release. If None, release all. |

### Method `AbstractTransport.set_status`

Update this agent's status in the registry.

`set_status(status: str, message: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `str` |  | Status string (e.g. "idle", "busy", "working"). |
| `message` | `str` | `''` | Optional human-readable status message. |
