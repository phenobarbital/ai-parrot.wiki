# parrot.mcp.session_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/mcp/session_store.py)

Redis-backed shared session + event store (FEAT-477, Module 6, G5/OQ4).

The project's own deploy template runs `aiohttp.GunicornWebWorker` with
`(2xCPUs)+1` workers, recycles them every 2000 requests, and states
*"Do NOT rely on in-process dicts for cross-request state"*
(`autonomous/deploy/templates.py:3`). Today
`StreamableHttpMCPServer._sessions` is a plain dict and its `StreamBuffer`
event log is an in-process ring, so a session created on one worker is
invisible to the next, and its buffered events cannot be replayed there —
**this also affects the existing tool-level Streamable HTTP endpoint**, not
just the new agent mounts.

This module defines the storage abstraction and two implementations:

- :class:`InMemorySessionStore` — the current in-process behavior, kept
  available as an **explicit** choice (never an automatic fallback) for
  tests and single-worker development.
- :class:`RedisSessionStore` — the shared, cross-worker-visible
  implementation. **Fails closed**: any Redis error raises
  :class:`SessionStoreUnavailable` rather than silently degrading to
  per-process state, which is exactly the failure mode this module exists
  to eliminate.

Both honor `MCPServerConfig.session_ttl` / `.event_buffer_size` — no new
configuration knobs are introduced.

## Class `InMemorySessionStore`

In-process implementation — today's behavior, kept as an explicit choice.

Suitable for tests and single-worker development. Never silently
substituted for `RedisSessionStore` — a caller opts into this by name.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ttl` | `int` | `3600` |  |
| `max_events` | `int` | `1000` |  |

### Method `InMemorySessionStore.create_session`

`create_session(*, user: Any, protocol_version: str = '2025-03-26', session_id: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user` | `Any` |  |  |
| `protocol_version` | `str` | `'2025-03-26'` |  |
| `session_id` | `str \| None` | `None` |  |

Returns: `str`

### Method `InMemorySessionStore.get_session`

`get_session(session_id: str) -> SessionRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

Returns: `SessionRecord | None`

### Method `InMemorySessionStore.touch_session`

`touch_session(session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

### Method `InMemorySessionStore.delete_session`

`delete_session(session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

### Method `InMemorySessionStore.append_event`

`append_event(session_id: str, stream_id: str, message: dict[str, Any]) -> StreamEventRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `stream_id` | `str` |  |  |
| `message` | `dict[str, Any]` |  |  |

Returns: `StreamEventRecord`

### Method `InMemorySessionStore.events_after`

`events_after(session_id: str, stream_id: str, sequence: int) -> list[StreamEventRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `stream_id` | `str` |  |  |
| `sequence` | `int` |  |  |

Returns: `list[StreamEventRecord]`

## Class `RedisSessionStore`

Redis-backed implementation — a session created by one worker is
visible to every other, and survives a worker recycle.

Every operation wraps the underlying client call and raises
`SessionStoreUnavailable` on any error — **fail closed**. A fallback to
a local dict here would reintroduce exactly the bug this task fixes,
and hide it.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  | An async Redis-like client (`redis.asyncio`-shaped: `get`/`setex`/`expire`/`delete`/`incr`/`rpush`/`lrange`/`ltrim`). |
| `ttl` | `int` | `3600` | Session retention in seconds (`MCPServerConfig.session_ttl`). |
| `max_events` | `int` | `1000` | Max buffered events per `(session_id, stream_id)` (`MCPServerConfig.event_buffer_size`). |

### Method `RedisSessionStore.create_session`

`create_session(*, user: Any, protocol_version: str = '2025-03-26', session_id: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user` | `Any` |  |  |
| `protocol_version` | `str` | `'2025-03-26'` |  |
| `session_id` | `str \| None` | `None` |  |

Returns: `str`

### Method `RedisSessionStore.get_session`

`get_session(session_id: str) -> SessionRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

Returns: `SessionRecord | None`

### Method `RedisSessionStore.touch_session`

`touch_session(session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

### Method `RedisSessionStore.delete_session`

`delete_session(session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

### Method `RedisSessionStore.append_event`

`append_event(session_id: str, stream_id: str, message: dict[str, Any]) -> StreamEventRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `stream_id` | `str` |  |  |
| `message` | `dict[str, Any]` |  |  |

Returns: `StreamEventRecord`

### Method `RedisSessionStore.events_after`

`events_after(session_id: str, stream_id: str, sequence: int) -> list[StreamEventRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `stream_id` | `str` |  |  |
| `sequence` | `int` |  |  |

Returns: `list[StreamEventRecord]`

## Class `SessionRecord`

Durable, cross-worker-visible session metadata.

Deliberately excludes anything that cannot survive a process
boundary — no `asyncio.Event`/`asyncio.Task` references, and no
`time.monotonic()` values (meaningless outside the process that took
them). `created_at`/`last_seen` are wall-clock epoch seconds instead.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session identifier issued to the client. |
| `protocol_version` | `str` |  | Negotiated MCP protocol version. |
| `created_at` | `float` |  | Wall-clock epoch seconds the session was created. |
| `last_seen` | `float` |  | Wall-clock epoch seconds of the last access. |
| `principal` | `Any` | `None` | Stable identifier of the authenticated principal that opened the session, or `None` when the auth method establishes no identity. |

## Class `SessionStore`

Abstract interface for a shared session + event store.

Subclasses implement the storage; callers depend only on this
interface so the in-memory and Redis-backed implementations are
interchangeable — but the choice between them must always be
**explicit** (constructor injection), never an automatic fallback.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ttl` | `int` |  | Session retention in seconds (`MCPServerConfig.session_ttl`). |
| `max_events` | `int` |  | Max buffered events retained per `(session_id, stream_id)` (`MCPServerConfig.event_buffer_size`) — once exceeded, the oldest events are dropped (no longer replayable), matching `StreamBuffer`'s existing ring semantics. |

### Method `SessionStore.create_session`

Create and persist a new session.

`create_session(*, user: Any, protocol_version: str = '2025-03-26', session_id: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user` | `Any` |  | The authenticated principal (or `None`), stored as-is on the resulting `SessionRecord.principal`. |
| `protocol_version` | `str` | `'2025-03-26'` | Negotiated MCP protocol version. |
| `session_id` | `str \| None` | `None` | A pre-generated session id to persist under (used when a caller — e.g. `StreamableHttpMCPServer`, which mints its own cryptographically secure id — already has one). A fresh `secrets.token_urlsafe(32)` id is generated when omitted. |

Returns: `str` — The session id.

Raises:

- `SessionStoreUnavailable` — If the store cannot persist the
session.

### Method `SessionStore.get_session`

Look up a session's metadata.

`get_session(session_id: str) -> SessionRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session identifier. |

Returns: `SessionRecord | None` — The `SessionRecord`, or `None` if it does not exist or has expired.

Raises:

- `SessionStoreUnavailable` — If the store cannot service the
lookup.

### Method `SessionStore.touch_session`

Refresh a session's `last_seen` and extend its TTL.

`touch_session(session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session identifier. |

Raises:

- `SessionStoreUnavailable` — If the store cannot service the
update.

### Method `SessionStore.delete_session`

Delete a session and its buffered events.

`delete_session(session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session identifier. |

Raises:

- `SessionStoreUnavailable` — If the store cannot service the
deletion.

### Method `SessionStore.append_event`

Buffer one outbound message for `(session_id, stream_id)`.

`append_event(session_id: str, stream_id: str, message: dict[str, Any]) -> StreamEventRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session identifier. |
| `stream_id` | `str` |  | The stream identifier within that session. |
| `message` | `dict[str, Any]` |  | The JSON-RPC message to buffer. |

Returns: `StreamEventRecord` — The persisted `StreamEventRecord` (with its assigned `sequence`).

Raises:

- `SessionStoreUnavailable` — If the store cannot persist the
event.

### Method `SessionStore.events_after`

Return buffered events with `sequence > sequence`.

`events_after(session_id: str, stream_id: str, sequence: int) -> list[StreamEventRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session identifier. |
| `stream_id` | `str` |  | The stream identifier within that session. |
| `sequence` | `int` |  | The last sequence number the caller already has. |

Returns: `list[StreamEventRecord]` — Buffered events after `sequence`, oldest first.

Raises:

- `SessionStoreUnavailable` — If the store cannot service the
read.

## Class `SessionStoreUnavailable`

Raised when the backing store cannot service a request.

Callers MUST surface this as a clean error to the client — never catch
it and silently fall back to per-process state, which would
reintroduce exactly the multi-worker bug this module fixes.

## Class `StreamEventRecord`

One durable, replayable event within one session's stream.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `stream_id` | `str` |  | The stream this event belongs to (scoped within its session — the same `stream_id` in two different sessions are unrelated streams). |
| `sequence` | `int` |  | Monotonically increasing, per-`(session_id, stream_id)` sequence number — combines with `stream_id` to form the SSE `Last-Event-ID` the same way `StreamEvent.event_id` does. |
| `message` | `dict[str, Any]` |  | The buffered JSON-RPC message. |
