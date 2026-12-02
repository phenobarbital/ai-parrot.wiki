# parrot.handlers.stream

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/stream.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.AbstractBot`](API-Reference-parrot.bots).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.AfterToolCallEvent`](API-Reference-parrot.core.events.lifecycle).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.BeforeToolCallEvent`](API-Reference-parrot.core.events.lifecycle).

## Class `StreamHandler`

Streaming Endpoints for Parrot LLM Responses.

Supports:
- SSE (Server-Sent Events)
- WebSockets
- NDJSON
- Chunked transfer encoding

FEAT-446: unlike the crew/flow-authoring handlers (which enforce auth
via the class-level ``@is_authenticated()`` decorator — see
``handlers/crew/handler.py`` — a per-view mechanism), these routes
rely entirely on navigator-auth's GLOBAL auth middleware: closing
them was done by removing their ``exclude_list`` entries in
``configure_routes()`` below, not by adding a decorator. The
WebSocket route additionally needs
``_ws_subprotocol_preauth_middleware`` since the global middleware
doesn't understand the ``Sec-WebSocket-Protocol`` JWT convention WS
clients without a session cookie rely on.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `active_connections` | `Set[web.WebSocketResponse]` |  |

### Method `StreamHandler.stream_sse`

Server-Sent Events (SSE) streaming endpoint
Best for: Unidirectional streaming, HTTP/1.1 compatible

`stream_sse(request: web.Request) -> web.StreamResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.StreamResponse`

### Method `StreamHandler.stream_ndjson`

NDJSON (Newline Delimited JSON) streaming endpoint
Best for: Clients that can parse JSON lines, more flexible than SSE

`stream_ndjson(request: web.Request) -> web.StreamResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.StreamResponse`

### Method `StreamHandler.stream_chunked`

Plain chunked transfer encoding
Best for: Simple text streaming without special formatting

`stream_chunked(request: web.Request) -> web.StreamResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.StreamResponse`

### Method `StreamHandler.stream_websocket`

WebSocket endpoint for bidirectional streaming
Best for: Real-time bidirectional communication, chat applications

`stream_websocket(request: web.Request) -> web.WebSocketResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.WebSocketResponse`

### Method `StreamHandler.broadcast`

Broadcast message to all connected clients

`broadcast(message: dict)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `dict` |  |  |

### Method `StreamHandler.configure_routes`

Configure routes for streaming endpoints.

FEAT-446 (TASK-2324): these four routes used to self-exclude from
navigator-auth's middleware (via ``exclude_list.append(...)``),
making every bot stream anonymous. The excludes are intentionally
removed — navigator-auth's auth middleware now enforces
authentication on all four routes (it raises
``web.HTTPUnauthorized`` for unauthenticated callers; see
``navigator_auth/middlewares/abstract.py``). This is a breaking
change by design (spec §7 "Known Risks / Gotchas").

Code-review fix: also registers
``_ws_subprotocol_preauth_middleware`` ahead of navigator-auth's
own auth middleware, so the WS route's pre-existing
``Sec-WebSocket-Protocol: jwt, <token>`` auth convention (for
clients that can't rely on a session cookie or an
``Authorization`` header on a WS upgrade) still works now that
the route is no longer excluded — see that method's docstring.

`configure_routes(app: web.Application)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.ToolCallFailedEvent`](API-Reference-parrot.core.events.lifecycle).

## Alias `get_global_registry`

Re-exported from [`parrot.core.events.lifecycle.get_global_registry`](API-Reference-parrot.core.events.lifecycle).

## Alias `in_turn_scope`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.in_turn_scope`](API-Reference-parrot.core.events.lifecycle.turn_scope).

## Attribute `logger`

## Alias `turn_scope`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.turn_scope`](API-Reference-parrot.core.events.lifecycle.turn_scope).
