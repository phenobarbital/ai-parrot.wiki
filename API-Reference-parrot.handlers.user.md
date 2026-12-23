# parrot.handlers.user

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/user.py)

UserSocketManager - WebSocket Manager with Redis PubSub for User Interactions.

This module provides a WebSocket manager that extends navigator's WebSocketManager
with features for:
- JWT-based authentication
- Redis-backed user info storage
- Geolocation tracking
- Channel-based messaging
- Direct user-to-user messaging

## Alias `REDIS_SERVICES_URL`

Re-exported from [`parrot.conf.REDIS_SERVICES_URL`](API-Reference-parrot.conf).

## Class `UserSocketManager`

WebSocket Manager with Redis PubSub integration for per-user interactions.

Features:
- JWT authentication via msg_type="auth"
- Configurable channel subscriptions
- User info storage in Redis
- Geolocation tracking
- Direct messaging between users

Usage:
```python
from aiohttp import web
from parrot.handlers.user import UserSocketManager

app = web.Application()
ws_manager = UserSocketManager(
    app,
    redis_url="redis://localhost:6379/4",
    default_channels=["information", "following", "alerts"]
)

# Optional: Register a custom message callback
async def custom_handler(ws, channel, msg_type, content, username, client_info):
    logging.getLogger(__name__).debug("Custom message from %s: %s", username, content)
    return True  # Return True to indicate message was handled

ws_manager.register_message_handler(custom_handler)
```

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | aiohttp Application instance |
| `redis_url` | `str` | `None` | Redis connection URL (default: REDIS_SERVICES_URL from conf) |
| `default_channels` | `Optional[List[str]]` | `None` | List of channels to subscribe users to automatically |
| `route_prefix` | `str` | `'/ws/user'` | URL prefix for WebSocket endpoint |
| `**kwargs` |  | `{}` | Additional arguments passed to WebSocketManager |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_channels` | `List[str]` |  |
| `redis` | `Optional[aioredis.Redis]` |  |
| `pool` | `Optional[aioredis.ConnectionPool]` |  |
| `authenticated_users` | `Dict[web.WebSocketResponse, Dict[str, Any]]` |  |
| `user_sockets` | `Dict[str, Set[web.WebSocketResponse]]` |  |
| `pending_auth` | `Set[web.WebSocketResponse]` |  |
| `pubsub_tasks` | `List[asyncio.Task]` |  |
| `channel_subscriptions` | `Dict[str, List[web.WebSocketResponse]]` |  |
| `custom_message_handlers` | `List[Callable]` |  |

### Method `UserSocketManager.register_message_handler`

Register a custom message handler callback.

The handler signature should be:
async def handler(ws, channel, msg_type, content, username, client_info) -> bool

Return True to indicate the message was handled and should not be
processed further.

`register_message_handler(handler: Callable)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `handler` | `Callable` |  |  |

### Method `UserSocketManager.broadcast_to_channel`

Broadcast a message to all subscribers of a channel.

`broadcast_to_channel(channel: str, message: Dict[str, Any], exclude_ws: Optional[web.WebSocketResponse] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | Channel name |
| `message` | `Dict[str, Any]` |  | Message dict to send |
| `exclude_ws` | `Optional[web.WebSocketResponse]` | `None` | Optional WebSocket to exclude from broadcast |

### Method `UserSocketManager.broadcast_to_all`

Broadcast a message to all authenticated users.

`broadcast_to_all(message: Dict[str, Any], exclude_ws: Optional[web.WebSocketResponse] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Dict[str, Any]` |  | Message dict to send |
| `exclude_ws` | `Optional[web.WebSocketResponse]` | `None` | Optional WebSocket to exclude from broadcast |

### Method `UserSocketManager.send_direct_message`

Send a direct message to a specific user.

`send_direct_message(from_username: str, to_username: str, content: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `from_username` | `str` |  | Sender username |
| `to_username` | `str` |  | Recipient username |
| `content` | `Any` |  | Message content |

Returns: `bool` — True if message was sent successfully

### Method `UserSocketManager.get_user_by_username`

Get one open WebSocket for a user by username.

`get_user_by_username(username: str) -> Optional[web.WebSocketResponse]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `username` | `str` |  |  |

Returns: `Optional[web.WebSocketResponse]`

### Method `UserSocketManager.get_online_users`

Get list of all online usernames.

`get_online_users() -> List[str]`

Returns: `List[str]`

### Method `UserSocketManager.user_geolocation`

Process and store user geolocation update.

`user_geolocation(username: str, latitude: float, longitude: float)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `username` | `str` |  | User's username |
| `latitude` | `float` |  | Latitude coordinate |
| `longitude` | `float` |  | Longitude coordinate |

### Method `UserSocketManager.get_user_location`

Get stored location for a user.

`get_user_location(username: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `username` | `str` |  | User's username |

Returns: `Optional[Dict[str, Any]]` — Location dict or None

### Method `UserSocketManager.on_connect`

Handle new WebSocket connection.

Override parent method to mark connection as pending auth.
Note: Signature matches parent: (ws, channel, client_info, session)

`on_connect(ws: web.WebSocketResponse, channel: str, client_info: Dict[str, Any], session: Any)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ws` | `web.WebSocketResponse` |  |  |
| `channel` | `str` |  |  |
| `client_info` | `Dict[str, Any]` |  |  |
| `session` | `Any` |  |  |

### Method `UserSocketManager.on_message`

Handle incoming WebSocket messages.

Processes message types:
- auth: JWT authentication
- location: Geolocation update
- message: Channel message
- broadcast: Broadcast to all users
- direct: Direct message to user
- subscribe: Subscribe to channel
- unsubscribe: Unsubscribe from channel

`on_message(ws: web.WebSocketResponse, channel: str, msg_type: str, msg_content: Any, username: str, client_info: Dict[str, Any], session: Any)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ws` | `web.WebSocketResponse` |  |  |
| `channel` | `str` |  |  |
| `msg_type` | `str` |  |  |
| `msg_content` | `Any` |  |  |
| `username` | `str` |  |  |
| `client_info` | `Dict[str, Any]` |  |  |
| `session` | `Any` |  |  |

### Method `UserSocketManager.on_disconnect`

Handle client disconnection.

`on_disconnect(ws: web.WebSocketResponse, channel: str, client_info: Dict[str, Any])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ws` | `web.WebSocketResponse` |  |  |
| `channel` | `str` |  |  |
| `client_info` | `Dict[str, Any]` |  |  |

### Method `UserSocketManager.notify_channel`

Send a notification to a specific channel (for external use by AgentTalk).

`notify_channel(channel_name: str, message: Dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel_name` | `str` |  | Channel to notify |
| `message` | `Dict[str, Any]` |  | Message payload |

Returns: `bool` — True if channel exists and message sent, False otherwise
