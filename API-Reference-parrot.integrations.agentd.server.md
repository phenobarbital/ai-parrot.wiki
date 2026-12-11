# parrot.integrations.agentd.server

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/agentd/server.py)

Unix-domain-socket JSON-RPC server for the Agent CLI Daemon (agentd).

Implements Module 4 of ``sdd/specs/agent-cli-daemon.spec.md``: the
transport server sitting between the wire protocol (``protocol.py``,
TASK-2208) and the daemon service (``service.py``, TASK-2212). Owns the
socket lifecycle (including stale-socket detection), per-connection
``Session`` state, method dispatch, streaming notification delivery, and
event fan-out via ``EventBroker``.

No RPC method implementations live here — those are supplied by the caller
as a ``dispatch`` mapping (built by ``AgentDaemon`` in TASK-2212).

## Class `DaemonAlreadyRunning`

Raised when a live daemon is already listening on the socket path.

## Class `EventBroker`

Subscribe/fan-out broadcaster for scheduler/daemon events.

Sessions opt in via `subscribe()` (typically from an `events.subscribe`
RPC handler) and receive every `publish()`ed notification until they
`unsubscribe()` or disconnect.

### Method `EventBroker.subscribe`

Add `session` to the broadcast set.

`subscribe(session: Session) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `Session` |  |  |

### Method `EventBroker.unsubscribe`

Remove `session` from the broadcast set (idempotent).

`unsubscribe(session: Session) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `Session` |  |  |

### Method `EventBroker.publish`

Fan out a notification to every subscribed session.

Dead/broken connections are dropped silently (best-effort
broadcast) rather than raising — one bad subscriber must not break
delivery to the rest.

`publish(method: str, params: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `str` |  | Notification method name (e.g. `event.job_executed`). |
| `params` | `dict[str, Any]` |  | Notification payload. |

## Attribute `Handler`

## Class `JsonRpcUnixServer`

JSON-RPC 2.0 / NDJSON server over a Unix domain socket.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `socket_path` | `Path` |  |  |
| `dispatch` | `dict[str, Handler]` |  |  |
| `max_line_bytes` | `int` | `DEFAULT_MAX_LINE_BYTES` |  |
| `service_identity` | `ServiceIdentityConfig \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `socket_path` |  | Path to the UDS socket file. |
| `dispatch` |  | Mapping of RPC method name to `Handler`. Mutable after construction — callers may add/replace entries at any time (the same `dict` object is retained, not copied). |
| `max_line_bytes` |  | NDJSON line-size limit passed to `read_message()`. |
| `event_broker` |  | Shared `EventBroker` for this server instance. |
| `service_identity` |  | Fallback caller identity (FEAT-434) used when a UDS peer's credentials cannot be resolved via `SO_PEERCRED`. |
| `active_connections` | `int` | Number of currently connected sessions. |

### Method `JsonRpcUnixServer.start`

Bind and start accepting connections.

`start() -> None`

Raises:

- `DaemonAlreadyRunning` — If a live daemon already owns
`socket_path`.

### Method `JsonRpcUnixServer.close`

Stop accepting connections, close all sessions, unlink the socket.

`close() -> None`

## Class `RpcHandlerError`

Raised by a dispatch handler to return a specific JSON-RPC error.

Use this instead of a bare exception when a handler needs to surface
one of the application-range error codes (spec §2 "Wire Protocol":
`AGENT_BUSY`, `UNKNOWN_AGENT_METHOD`, `SCHEDULER_UNAVAILABLE`,
`SCHEDULE_NOT_FOUND`) rather than the generic `INTERNAL_ERROR`
fallback every other exception gets.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `int` |  |  |
| `message` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `code` |  | The JSON-RPC (or agentd application-range) error code. |
| `message` |  | The error message. |

## Class `Session`

Per-connection state for one UDS client.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `writer` | `asyncio.StreamWriter` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `session_id` |  | Unique identifier for this connection (its own "conversation session", per spec §2). |
| `writer` |  | The connection's ``asyncio.StreamWriter``. |
| `subscribed` |  | Whether this session is subscribed to broadcast events via ``EventBroker``. |
| `stream_ids` | `set[str]` | Active `chat.send(stream=true)` stream identifiers for this session. |
| `tasks` | `set[asyncio.Task]` | In-flight handler tasks for this session (tracked so they can be cancelled on disconnect). |
| `permission_context` | `PermissionContext \| None` | The caller's resolved `PermissionContext` (FEAT-434) — the OS user of the UDS peer, or the configured service identity when peer credentials are unavailable. `None` until `JsonRpcUnixServer._handle_connection` resolves it. |
| `identity_source` | `str \| None` | How `permission_context` was resolved — one of `"peercred"` or `"service_identity"` — for logging/audit. |

### Method `Session.send`

Serialize and write one message, serialized under this session's lock.

`send(message: RpcResponse | RpcNotification) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `RpcResponse \| RpcNotification` |  | The response or notification to send. |

### Method `Session.notify`

Send a server-initiated notification (e.g. `chat.delta`).

`notify(method: str, params: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `str` |  | Notification method name. |
| `params` | `dict[str, Any]` |  | Notification payload. |
