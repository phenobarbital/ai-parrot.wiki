# parrot.handlers.voice_ws

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/voice_ws.py)

Authenticated, agent-scoped voice WebSockets (FEAT-941).

Base class for ``/ws/transcribe/{agent_id}`` and ``/ws/speak/{agent_id}``: JWT from the ``jwt`` subprotocol (or a
first ``auth`` frame), navigator session loaded from the token payload, agent resolved with PBAC, and a watcher
that closes the socket when the session ends. Every step fails closed.

## Alias `AgentAccessDenied`

Re-exported from [`parrot.auth.agent_guard.AgentAccessDenied`](API-Reference-parrot.auth.agent_guard).

## Alias `AuthenticatedUser`

Re-exported from [`parrot.core.ws_auth.AuthenticatedUser`](API-Reference-parrot.core.ws_auth).

## Class `AuthenticatedVoiceWS`

Base for agent-scoped voice WebSockets (see spec section 3, Module 3).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token_validator` | `Optional[TokenValidator]` | `None` | Validator for the JWT carried by the handshake or auth frame. |
| `auth_timeout` | `float` | `10.0` | Wall-clock seconds allowed for first-frame authentication. |
| `max_msg_size` | `int` | `4 * 1024 * 1024` | Maximum accepted WebSocket frame size in bytes. |
| `session_recheck_interval` | `float` | `30.0` | Seconds between session checks; non-positive disables checks. |

### Method `AuthenticatedVoiceWS.handle`

Authenticate the request, enforce agent PBAC, and serve the socket.

`handle(request: web.Request) -> web.WebSocketResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | Incoming aiohttp WebSocket request. |

Returns: `web.WebSocketResponse` — The prepared WebSocket response after the connection ends.

### Method `AuthenticatedVoiceWS.serve`

Run the subclass message loop.

`serve(ctx: VoiceWSContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `VoiceWSContext` |  | Authenticated voice WebSocket context. |

Raises:

- `NotImplementedError` — When a subclass has not implemented its protocol.

### Method `AuthenticatedVoiceWS.send_error`

Send a structured error frame without raising for a closed socket.

`send_error(ws: Any, code: str, message: str, **extra: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ws` | `Any` |  | WebSocket-like object with ``send_json`` and ``closed``. |
| `code` | `str` |  | Stable machine-readable error code. |
| `message` | `str` |  | Human-readable error message. |
| `**extra` | `Any` | `{}` | Additional error fields. |

## Attribute `JWT_SUBPROTOCOL`

Type: `str`

## Alias `TokenValidator`

Re-exported from [`parrot.core.ws_auth.TokenValidator`](API-Reference-parrot.core.ws_auth).

## Class `VoiceWSContext`

What a voice socket knows after the handshake.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ws` | `Any` |  |  |
| `user` | `Any` |  |  |
| `agent` | `Any` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
