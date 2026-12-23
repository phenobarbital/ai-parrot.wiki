# parrot.integrations.matrix.appservice

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/matrix/appservice.py)

Matrix Application Service for AI-Parrot.

Wraps mautrix.appservice.AppService to provide:
- Virtual MXIDs for each registered agent
- Event routing from homeserver push to agents
- HookEvent emission compatible with AutonomousOrchestrator
- Lifecycle management (start/stop)

## Attribute `EventCallback`

## Attribute `HAS_MAUTRIX`

## Class `MatrixAppService`

Matrix Application Service for AI-Parrot.

Provides each registered agent with a virtual MXID and receives
events from the homeserver via HTTP push (no polling).

Usage::

    config = MatrixAppServiceConfig(
        as_token="...",
        hs_token="...",
        homeserver="http://localhost:8008",
        server_name="parrot.local",
        agent_mxid_map={"FinanceAgent": "parrot-finance"},
    )
    appservice = MatrixAppService(config)
    appservice.set_event_callback(my_handler)
    await appservice.start()

    # Each agent gets its own Matrix presence
    await appservice.register_agent("FinanceAgent", "Finance Agent")

    # Send a message as a specific agent
    await appservice.send_as_agent(
        "FinanceAgent", "!room:server", "Revenue is $1M"
    )

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MatrixAppServiceConfig` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `running` | `bool` | Whether the AS is currently running. |
| `bot_intent` | `IntentAPI` | Get the IntentAPI for the bot user. |

### Method `MatrixAppService.start`

Start the Application Service HTTP server.

`start() -> None`

### Method `MatrixAppService.stop`

Stop the Application Service HTTP server.

`stop() -> None`

### Method `MatrixAppService.register_agent`

Register an agent as a virtual Matrix user.

`register_agent(agent_name: str, displayname: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Agent name (used for MXID generation). |
| `displayname` | `Optional[str]` | `None` | Display name for the virtual user. |

Returns: `str` — The full MXID of the virtual user.

### Method `MatrixAppService.unregister_agent`

Remove a virtual agent (leaves rooms, clears state).

`unregister_agent(agent_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

### Method `MatrixAppService.ensure_agent_in_room`

Join a virtual agent to a room.

`ensure_agent_in_room(agent_name: str, room_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of a registered agent. |
| `room_id` | `str` |  | Room to join. |

### Method `MatrixAppService.list_agents`

Return mapping of registered agent_name → mxid.

`list_agents() -> Dict[str, str]`

Returns: `Dict[str, str]`

### Method `MatrixAppService.send_as_agent`

Send a message to a room as a specific agent.

`send_as_agent(agent_name: str, room_id: str, message: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of the registered agent. |
| `room_id` | `str` |  | Target room. |
| `message` | `str` |  | Message text. |

Returns: `str` — Event ID of the sent message.

### Method `MatrixAppService.send_formatted_as_agent`

Send a formatted HTML message as a specific virtual agent.

Sends a ``m.text`` event with both a plain-text ``body`` and an HTML
``formatted_body``, using the ``org.matrix.custom.html`` format. Matrix
clients that support rich text will render the HTML; others fall back
to the plain-text body.

`send_formatted_as_agent(agent_name: str, room_id: str, body: str, formatted_body: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of the registered agent. |
| `room_id` | `str` |  | Target room. |
| `body` | `str` |  | Plain-text message body (shown in non-HTML clients). |
| `formatted_body` | `str` |  | HTML-formatted message body (shown in rich clients). |

Returns: `str` — Event ID of the sent message.

Raises:

- `ValueError` — If the agent is not registered.

### Method `MatrixAppService.send_as_bot`

Send a message as the bot user.

`send_as_bot(room_id: str, message: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  |  |
| `message` | `str` |  |  |

Returns: `str`

### Method `MatrixAppService.send_custom_event_as_agent`

Send a custom Matrix event as a specific virtual agent.

`send_custom_event_as_agent(agent_name: str, room_id: str, event_type: str, content: dict) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | The registered agent name. |
| `room_id` | `str` |  | The Matrix room ID. |
| `event_type` | `str` |  | The Matrix event type string. |
| `content` | `dict` |  | The event content dict. |

Returns: `Optional[str]` — The event ID if sent successfully, None otherwise.

### Method `MatrixAppService.send_reply_as_agent`

Send a reply-to message as a specific virtual agent.

Sets the ``m.in_reply_to`` relation so Matrix clients render the
message as a threaded reply to the referenced event.

`send_reply_as_agent(agent_name: str, room_id: str, message: str, reply_to_event_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of the registered agent. |
| `room_id` | `str` |  | Target room. |
| `message` | `str` |  | Reply text. |
| `reply_to_event_id` | `str` |  | Event ID of the message being replied to. |

Returns: `str` — Event ID of the sent reply.

Raises:

- `ValueError` — If the agent is not registered.

### Method `MatrixAppService.send_reply_as_bot`

Send a reply-to message as the bot user.

Sets the ``m.in_reply_to`` relation so Matrix clients render the
message as a threaded reply to the referenced event.

`send_reply_as_bot(room_id: str, message: str, reply_to_event_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Target room. |
| `message` | `str` |  | Reply text. |
| `reply_to_event_id` | `str` |  | Event ID of the message being replied to. |

Returns: `str` — Event ID of the sent reply.

### Method `MatrixAppService.create_room_as_bot`

Create a room as the AppService bot and return its room_id.

``preset`` / ``visibility`` are the Matrix string values (mapped to
the corresponding mautrix enums).

`create_room_as_bot(*, name: Optional[str] = None, alias_localpart: Optional[str] = None, topic: Optional[str] = None, is_direct: bool = False, preset: str = 'private_chat', visibility: str = 'private', invitees: Optional[List[str]] = None, initial_state: Optional[List[dict]] = None, creation_content: Optional[dict] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `Optional[str]` | `None` | Optional room name (``m.room.name``). |
| `alias_localpart` | `Optional[str]` | `None` | Optional alias local part; a room alias ``#<alias_localpart>:<server_name>`` is created and mapped to the new room. |
| `topic` | `Optional[str]` | `None` | Optional room topic (``m.room.topic``). |
| `is_direct` | `bool` | `False` | Whether to flag the room as a direct message. |
| `preset` | `str` | `'private_chat'` | Matrix room creation preset string (``private_chat``, ``trusted_private_chat``, or ``public_chat``). |
| `visibility` | `str` | `'private'` | Room directory visibility (``private`` or ``public``). |
| `invitees` | `Optional[List[str]]` | `None` | Optional list of MXIDs to invite at creation time. |
| `initial_state` | `Optional[List[dict]]` | `None` | Optional list of initial state event dicts. |
| `creation_content` | `Optional[dict]` | `None` | Optional extra ``m.room.create`` content, e.g. ``{"type": "m.space"}`` to create a Matrix Space room. |

Returns: `str` — The newly created room's id.

Raises:

- `RuntimeError` — If the AppService has not been started.

### Method `MatrixAppService.set_room_state_as_bot`

Send a state event to a room as the AppService bot.

`set_room_state_as_bot(room_id: str, event_type: str, content: dict, state_key: str = '') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Target room id. |
| `event_type` | `str` |  | The Matrix state event type string. |
| `content` | `dict` |  | The state event content dict. |
| `state_key` | `str` | `''` | The state key (default ``""``). |

Returns: `str` — The id of the state event that was sent.

### Method `MatrixAppService.get_room_state_as_bot`

Fetch a state event from a room as the AppService bot.

`get_room_state_as_bot(room_id: str, event_type: str, state_key: str = '') -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Target room id. |
| `event_type` | `str` |  | The Matrix state event type string. |
| `state_key` | `str` | `''` | The state key (default ``""``). |

Returns: `Optional[dict]` — The state event content dict, or ``None`` if it does not exist.

### Method `MatrixAppService.resolve_alias`

Resolve a room alias to a room id.

`resolve_alias(alias: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `alias` | `str` |  | A full room alias, e.g. ``#general:parrot.local``. |

Returns: `Optional[str]` — The resolved room id, or ``None`` if the alias does not exist.

### Method `MatrixAppService.leave_as_agent`

Leave a room as a specific registered agent.

`leave_as_agent(agent_name: str, room_id: str, reason: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of a registered agent. |
| `room_id` | `str` |  | Room to leave. |
| `reason` | `Optional[str]` | `None` | Optional leave reason. |

Raises:

- `ValueError` — If the agent is not registered.

### Method `MatrixAppService.set_event_callback`

Set the callback for incoming room messages.

`set_event_callback(callback: EventCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `EventCallback` |  |  |

### Method `MatrixAppService.set_custom_event_callback`

Set the callback for incoming custom ``m.parrot.*`` events.

The callback is invoked for ``m.parrot.task``, ``m.parrot.result``
and ``m.parrot.feedback`` events with signature:
    async def handler(event_type: str, content: dict, room_id: str, sender: str) -> None

For backward compatibility, a legacy 2-arg callback
(``async def handler(event_type: str, content: dict) -> None``, as
used by ``HybridDelegator.on_custom_event``) is automatically
wrapped in an adapter that drops ``room_id``/``sender``.

`set_custom_event_callback(callback: Callable) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `Callable` |  | Async callable accepting either ``(event_type, content, room_id, sender)`` or the legacy ``(event_type, content)``. |

## Alias `MatrixAppServiceConfig`

Re-exported from [`parrot.integrations.matrix.models.MatrixAppServiceConfig`](API-Reference-parrot.integrations.matrix.models).

## Alias `ParrotEventType`

Re-exported from [`parrot.integrations.matrix.events.ParrotEventType`](API-Reference-parrot.integrations.matrix.events).
