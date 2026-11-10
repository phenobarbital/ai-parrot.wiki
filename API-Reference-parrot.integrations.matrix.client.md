# parrot.integrations.matrix.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/matrix/client.py)

Async Matrix client wrapper for AI-Parrot.

Thin abstraction over mautrix.client.Client that exposes only
the operations needed by MatrixHook, MatrixStreamHandler, and
MatrixA2ATransport.

## Attribute `HAS_MAUTRIX`

## Class `MatrixClientWrapper`

Async wrapper around mautrix Client for AI-Parrot operations.

Handles connection lifecycle, message sending, message editing
(for streaming), room state management, and event listening.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `homeserver` | `str` |  |  |
| `mxid` | `str` |  |  |
| `access_token` | `str` |  |  |
| `device_id` | `str` | `'PARROT'` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client` | `MautrixClient` | Access the underlying mautrix Client (for event handler registration). |
| `mxid` | `str` | Return the bot's Matrix ID. |

### Method `MatrixClientWrapper.connect`

Connect to the homeserver and start syncing.

`connect() -> None`

### Method `MatrixClientWrapper.start_sync`

Start the /sync loop in background.

`start_sync() -> None`

### Method `MatrixClientWrapper.disconnect`

Stop syncing and close the client.

`disconnect() -> None`

### Method `MatrixClientWrapper.send_text`

Send a text message to a room.

`send_text(room_id: str, text: str, *, html: Optional[str] = None, msg_type: str = 'm.text') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Target room. |
| `text` | `str` |  | Plain-text body. |
| `html` | `Optional[str]` | `None` | Optional HTML formatted body. |
| `msg_type` | `str` | `'m.text'` | Message type (m.text, m.notice, etc.). |

Returns: `str` — The event_id of the sent message.

### Method `MatrixClientWrapper.edit_message`

Edit a previously sent message (used for streaming).

Uses the m.replace relation type per MSC2676.

`edit_message(room_id: str, original_event_id: str, new_text: str, *, new_html: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Room containing the original message. |
| `original_event_id` | `str` |  | Event ID to edit. |
| `new_text` | `str` |  | New plain-text body. |
| `new_html` | `Optional[str]` | `None` | Optional new HTML body. |

Returns: `str` — The event_id of the edit event.

### Method `MatrixClientWrapper.send_event`

Send a custom message event to a room.

`send_event(room_id: str, event_type: str, content: Dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Target room. |
| `event_type` | `str` |  | Event type string (e.g., m.parrot.task). |
| `content` | `Dict[str, Any]` |  | Event content dict. |

Returns: `str` — The event_id.

### Method `MatrixClientWrapper.set_room_state`

Set a state event in a room.

`set_room_state(room_id: str, event_type: str, content: Dict[str, Any], state_key: str = '') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Target room. |
| `event_type` | `str` |  | State event type (e.g., m.parrot.agent_card). |
| `content` | `Dict[str, Any]` |  | State content dict. |
| `state_key` | `str` | `''` | State key (default: empty). |

Returns: `str` — The event_id.

### Method `MatrixClientWrapper.get_room_state_event`

Read a state event from a room.

`get_room_state_event(room_id: str, event_type: str, state_key: str = '') -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Room to query. |
| `event_type` | `str` |  | State event type. |
| `state_key` | `str` | `''` | State key. |

Returns: `Optional[Dict[str, Any]]` — The event content dict, or None if not found.

### Method `MatrixClientWrapper.on_message`

Register a handler for m.room.message events.

The callback receives (room_id: RoomID, event: MessageEvent).

`on_message(callback: Callable[..., Coroutine[Any, Any, None]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `Callable[..., Coroutine[Any, Any, None]]` |  |  |

### Method `MatrixClientWrapper.on_custom_event`

Register a handler for a custom event type.

`on_custom_event(event_type: str, callback: Callable[..., Coroutine[Any, Any, None]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event_type` | `str` |  | The m.parrot.* event type string. |
| `callback` | `Callable[..., Coroutine[Any, Any, None]]` |  | Async callback receiving the event. |
