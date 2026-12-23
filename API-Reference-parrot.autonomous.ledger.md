# parrot.autonomous.ledger

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/autonomous/ledger.py)

Typed Event Ledger for the autonomous harness.

FEAT-212 — Typed Event Ledger & Crash Resume.

Provides:
- ``LedgerEvent``: Pydantic wrapper for a persisted lifecycle event.
- ``LedgerConfig``: Configuration for the recorder and backend.
- ``AgentLedgerState``: Read projection for /health and /status.
- ``IncompleteExecution``: Read projection for crash-resume detection.
- ``LEDGER_DDL``: Idempotent DDL for the ``harness_ledger`` Postgres table.
- ``EventLedger`` (ABC): Abstract interface for the ledger store.
- ``PostgresLedgerBackend``: Postgres append-only implementation.
- ``InMemoryLedgerBackend``: In-memory backend for testing (no DB required).
- ``LedgerRecorder``: Subscribes to the global lifecycle registry and
  persists all events (except filtered ones) via batched async writes.

Usage::

    # Wire up at app startup:
    db = app["database"]
    backend = PostgresLedgerBackend(db)
    await backend.ensure_schema()
    recorder = LedgerRecorder(backend)
    recorder.start()
    # At orchestrator start (opt-in):
    await orchestrator.resume(backend)

## Class `AgentLedgerState`

Read projection of an agent's recent ledger activity.

Consumed by ``/health`` and ``/status`` endpoints (FEAT-210).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | The agent whose state this describes. |
| `last_activity` | `Optional[datetime]` | `None` | Timestamp of the most recent ledger entry for this agent. |
| `open_executions` | `int` | `0` | Count of traces with an opening event but no closing event. |
| `closed_executions` | `int` | `0` | Count of traces with both opening and closing events. |
| `total_events` | `int` | `0` | Total number of ledger rows for this agent. |

## Class `EventLedger`

Abstract interface for the persistent event ledger.

All writes are append-only. Implementations MUST guarantee a
monotonically increasing ``seq`` on every ``append`` call.

### Method `EventLedger.append`

Persist a ledger event and return its assigned ``seq``.

`append(event: LedgerEvent) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `LedgerEvent` |  | A ``LedgerEvent`` (``seq`` may be None before this call). |

Returns: `int` — The monotonic sequence number assigned to the persisted row.

### Method `EventLedger.read`

Return ledger events matching the given filters.

`read(*, agent_id: Optional[str] = None, since_seq: Optional[int] = None, event_class: Optional[str] = None, limit: int = 100) -> list[LedgerEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `Optional[str]` | `None` | Filter to events from this agent (None = all agents). |
| `since_seq` | `Optional[int]` | `None` | Only return events with ``seq > since_seq``. |
| `event_class` | `Optional[str]` | `None` | Filter to events with this ``event_class`` name. |
| `limit` | `int` | `100` | Maximum number of results (ordered by seq ascending). |

Returns: `list[LedgerEvent]` — List of ``LedgerEvent`` objects ordered by ``seq`` ascending.

### Method `EventLedger.last_state`

Return the latest activity projection for an agent.

`last_state(agent_id: str) -> AgentLedgerState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | The agent to query. |

Returns: `AgentLedgerState` — An ``AgentLedgerState`` with last_activity, open/closed counts.

### Method `EventLedger.find_incomplete`

Detect executions with an opening event but no matching closing event.

An "opening" event is one of: ``BeforeInvokeEvent``, ``BeforeToolCallEvent``.
A "closing" event is one of: ``AfterInvokeEvent``, ``InvokeFailedEvent``,
``AfterToolCallEvent``, ``ToolCallFailedEvent``.

Correlation is by ``trace_id``: a trace is incomplete if it has at least
one opening class and no closing class in the ledger.

`find_incomplete() -> list[IncompleteExecution]`

Returns: `list[IncompleteExecution]` — List of ``IncompleteExecution`` objects, one per open trace.

## Alias `INVOKE_CONTENT_EVENTS`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.INVOKE_CONTENT_EVENTS`](API-Reference-parrot.core.events.lifecycle.events.invoke).

## Alias `INVOKE_CONTENT_FIELDS`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.INVOKE_CONTENT_FIELDS`](API-Reference-parrot.core.events.lifecycle.events.invoke).

## Class `InMemoryLedgerBackend`

In-memory ``EventLedger`` implementation for use in tests and CI.

Replicates the exact semantics of ``PostgresLedgerBackend``:
monotonic ``seq``, correct filtering, ``find_incomplete`` logic.

No external dependencies required.

### Method `InMemoryLedgerBackend.append`

Assign a monotonic seq and store the event in memory.

`append(event: LedgerEvent) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `LedgerEvent` |  | The ``LedgerEvent`` to persist. |

Returns: `int` — The assigned sequence number.

### Method `InMemoryLedgerBackend.read`

Return filtered events ordered by seq ascending.

`read(*, agent_id: Optional[str] = None, since_seq: Optional[int] = None, event_class: Optional[str] = None, limit: int = 100) -> list[LedgerEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `Optional[str]` | `None` | Filter to this agent_id (None = all). |
| `since_seq` | `Optional[int]` | `None` | Return only events with seq > since_seq. |
| `event_class` | `Optional[str]` | `None` | Filter to this event_class. |
| `limit` | `int` | `100` | Maximum number of results. |

Returns: `list[LedgerEvent]` — Filtered and limited list of ``LedgerEvent`` objects.

### Method `InMemoryLedgerBackend.last_state`

Compute the activity projection from in-memory events.

`last_state(agent_id: str) -> AgentLedgerState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | The agent to query. |

Returns: `AgentLedgerState` — ``AgentLedgerState`` with counts derived from stored events.

### Method `InMemoryLedgerBackend.find_incomplete`

Find traces with an opening event but no closing event.

`find_incomplete() -> list[IncompleteExecution]`

Returns: `list[IncompleteExecution]` — ``IncompleteExecution`` objects for each unclosed trace.

## Class `IncompleteExecution`

An execution that was opened (Before*) but never closed (After*/Failed*).

Populated by ``EventLedger.find_incomplete()`` and consumed by
``AutonomousOrchestrator.resume()`` to re-enqueue stalled work.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `trace_id` | `str` |  | Distributed trace ID that identifies this execution. |
| `agent_id` | `Optional[str]` | `None` | Agent that started the execution (may be None). |
| `event_class` | `str` | `''` | Class name of the opening event. |
| `event_data` | `dict` |  | ``event_data`` dict from the opening event. |
| `timestamp` | `datetime` |  | When the opening event was recorded. |
| `last_seq` | `int` | `0` | Sequence number of the most recent event in this trace. |

## Attribute `LEDGER_DDL`

Type: `str`

## Class `LedgerConfig`

Configuration for the ledger recorder and backend.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | Whether the recorder is active. |
| `exclude_event_classes` | `set[str]` |  | Set of ``__name__`` strings to filter out. ``ClientStreamChunkEvent`` is excluded by default to avoid flooding the ledger with high-frequency stream events. |
| `batch_size` | `int` |  | Maximum number of events to flush per batch iteration. |
| `table_name` | `str` | `'harness_ledger'` | Postgres table name (must match DDL). |

### Method `LedgerConfig.validate_table_name`

Ensure table_name is a safe SQL identifier (alphanumeric + underscore).

`validate_table_name(v: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `str` |  | The proposed table name. |

Returns: `str` — The validated table name, unchanged.

Raises:

- `ValueError` — If the table name contains characters that would make
it unsafe to interpolate into a SQL statement.

## Class `LedgerEvent`

Pydantic wrapper for a single persisted lifecycle event.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `seq` | `Optional[int]` | `None` | Monotonic sequence number assigned by the store. ``None`` before the event has been persisted. |
| `event_id` | `str` |  | UUID4 string from ``LifecycleEvent.event_id``. |
| `event_class` | `str` |  | ``type(evt).__name__`` of the original lifecycle event. |
| `trace_id` | `Optional[str]` | `None` | ``evt.trace_context.trace_id`` for distributed correlation. |
| `source_type` | `str` | `''` | Emitter category (``"agent"`` \| ``"client"`` \| ``"tool"``). |
| `source_name` | `str` | `''` | Name of the specific emitter. |
| `agent_id` | `Optional[str]` | `None` | Agent identifier resolved from ``source_name``. |
| `timestamp` | `datetime` |  | UTC datetime of the original event. |
| `event_data` | `dict` |  | Full JSON-safe dict from ``evt.to_dict()``. |

### Method `LedgerEvent.from_lifecycle`

Construct a ``LedgerEvent`` from any ``LifecycleEvent``.

Uses ``LifecycleEvent.to_dict()`` for JSON-safe serialization.
``agent_id`` is resolved from ``source_name`` (simple; can be
refined later with metadata/trace correlation per spec §8).

`from_lifecycle(evt: LifecycleEvent) -> 'LedgerEvent'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evt` | `LifecycleEvent` |  | A concrete ``LifecycleEvent`` instance (frozen dataclass). |

Returns: `'LedgerEvent'` — A new ``LedgerEvent`` ready for persistence (seq is None).

## Class `LedgerRecorder`

Subscribe to the global lifecycle registry and persist all events.

Uses an internal ``asyncio.Queue`` and a background flush task to avoid
blocking the agent hot-path. Events filtered by ``where`` are never
enqueued, so ``ClientStreamChunkEvent`` incurs zero overhead.

One ``LedgerRecorder`` per process — duplicate instances cause duplicate
ledger rows.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ledger` | `EventLedger` |  | An ``EventLedger`` backend instance. |
| `config` | `Optional[LedgerConfig]` | `None` | Optional ``LedgerConfig``; defaults are used if not provided. |

### Method `LedgerRecorder.start`

Subscribe to the global registry and start the background flush task.

Must be called from within a running asyncio event loop.

Raises a ``RuntimeWarning`` (via :func:`warnings.warn`) if called on
an already-started instance to prevent duplicate ledger rows.

`start() -> None`

### Method `LedgerRecorder.stop`

Unsubscribe from the global registry and await the flush task.

Making ``stop`` async allows the flush loop's shutdown drain (which
calls ``await self._ledger.append(...)`` for each remaining event) to
complete before this method returns — guaranteeing no events are lost
on graceful shutdown.

`stop() -> None`

### Method `LedgerRecorder.on_event`

Convert a lifecycle event to a ``LedgerEvent`` and enqueue it.

This is the async callback registered with ``EventRegistry.subscribe``.
It returns immediately after putting the event on the queue — the
actual persistence happens in the background ``_flush_loop``.

`on_event(evt: LifecycleEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evt` | `LifecycleEvent` |  | Any ``LifecycleEvent`` that passed the ``where`` filter. |

## Alias `LifecycleEvent`

Re-exported from [`parrot.core.events.lifecycle.LifecycleEvent`](API-Reference-parrot.core.events.lifecycle).

## Class `PostgresLedgerBackend`

Postgres append-only implementation of ``EventLedger``.

Uses the ``asyncdb`` pattern (``app["database"]`` / ``db.acquire()``)
consistent with the rest of the server layer.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `db` | `Any` |  | An asyncdb database instance (``app["database"]``). |
| `config` | `Optional[LedgerConfig]` | `None` | Optional ``LedgerConfig``; defaults are used if not provided. |

### Method `PostgresLedgerBackend.ensure_schema`

Execute the idempotent DDL statements against the database.

Each statement is executed individually so that asyncpg (which does
not support multi-statement strings) can handle them correctly.
Safe to call multiple times (``CREATE TABLE / INDEX IF NOT EXISTS``).

`ensure_schema() -> None`

### Method `PostgresLedgerBackend.append`

Insert an event row and return the assigned ``BIGSERIAL`` seq.

`append(event: LedgerEvent) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `LedgerEvent` |  | The ``LedgerEvent`` to persist. |

Returns: `int` — The monotonically increasing sequence number from Postgres.

### Method `PostgresLedgerBackend.read`

Return filtered ledger events ordered by seq.

`read(*, agent_id: Optional[str] = None, since_seq: Optional[int] = None, event_class: Optional[str] = None, limit: int = 100) -> list[LedgerEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `Optional[str]` | `None` | Filter rows to this agent_id. |
| `since_seq` | `Optional[int]` | `None` | Return only rows with seq > since_seq. |
| `event_class` | `Optional[str]` | `None` | Filter rows to this event_class. |
| `limit` | `int` | `100` | Maximum number of rows to return. |

Returns: `list[LedgerEvent]` — A list of ``LedgerEvent`` objects ordered by seq ascending.

### Method `PostgresLedgerBackend.last_state`

Return the latest activity projection for an agent.

`last_state(agent_id: str) -> AgentLedgerState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | The agent to query. |

Returns: `AgentLedgerState` — ``AgentLedgerState`` with last_activity and execution counts.

### Method `PostgresLedgerBackend.find_incomplete`

Find traces with an opening event but no closing event.

`find_incomplete() -> list[IncompleteExecution]`

Returns: `list[IncompleteExecution]` — ``IncompleteExecution`` objects for each open trace.

## Alias `get_global_registry`

Re-exported from [`parrot.core.events.lifecycle.get_global_registry`](API-Reference-parrot.core.events.lifecycle).
