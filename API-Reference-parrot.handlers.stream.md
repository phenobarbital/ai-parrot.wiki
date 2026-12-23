# parrot.handlers.stream

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/stream.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.AbstractBot`](API-Reference-parrot.bots).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.AfterToolCallEvent`](API-Reference-parrot.core.events.lifecycle).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.BeforeToolCallEvent`](API-Reference-parrot.core.events.lifecycle).

## Alias `OutputMode`

Re-exported from [`parrot.outputs.OutputMode`](API-Reference-parrot.outputs).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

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

FEAT-953: installs the opt-in AgentTalk rate limiter before the routes.

`configure_routes(app: web.Application)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.ToolCallFailedEvent`](API-Reference-parrot.core.events.lifecycle).

## Alias `build_eval_context`

Re-exported from [`parrot.auth.eval_context.build_eval_context`](API-Reference-parrot.auth.eval_context).

## Alias `enforce_agent_talk_rate_limit`

Re-exported from [`parrot.handlers.agent_rate_limit.enforce_agent_talk_rate_limit`](API-Reference-parrot.handlers.agent_rate_limit).

## Alias `get_global_registry`

Re-exported from [`parrot.core.events.lifecycle.get_global_registry`](API-Reference-parrot.core.events.lifecycle).

## Alias `get_scope_resolver`

Re-exported from [`parrot.handlers.scope.get_scope_resolver`](API-Reference-parrot.handlers.scope).

## Alias `has_installed_resolver`

Re-exported from [`parrot.handlers.scope.has_installed_resolver`](API-Reference-parrot.handlers.scope).

## Alias `in_turn_scope`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.in_turn_scope`](API-Reference-parrot.core.events.lifecycle.turn_scope).

## Alias `install_agent_talk_rate_limit`

Re-exported from [`parrot.handlers.agent_rate_limit.install_agent_talk_rate_limit`](API-Reference-parrot.handlers.agent_rate_limit).

## Alias `resolve_agent_talk_principal`

Re-exported from [`parrot.handlers.agent_rate_limit.resolve_agent_talk_principal`](API-Reference-parrot.handlers.agent_rate_limit).

## Alias `resolve_user_id`

Re-exported from [`parrot.auth.session_identity.resolve_user_id`](API-Reference-parrot.auth.session_identity).

## Alias `sanitize_search_params`

Re-exported from [`parrot.handlers.client_input.sanitize_search_params`](API-Reference-parrot.handlers.client_input).

## Alias `turn_scope`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.turn_scope`](API-Reference-parrot.core.events.lifecycle.turn_scope).

## Alias `with_request_caller`

Re-exported from [`parrot.handlers.caller_context.with_request_caller`](API-Reference-parrot.handlers.caller_context).
