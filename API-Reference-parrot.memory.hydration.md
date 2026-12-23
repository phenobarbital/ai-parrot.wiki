# parrot.memory.hydration

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/hydration.py)

Hydration protocol: source interface, typed outcomes and sequence allocation (FEAT-886 M13).

The bot consults an injected :class:`HydrationSource` on a history miss and never imports ``ChatStorage``.
This module defines no storage logic; ``parrot.storage.hydration.ChatStorageHydrationSource`` implements it.

## Alias `ConversationTurn`

Re-exported from [`parrot.memory.abstract.ConversationTurn`](API-Reference-parrot.memory.abstract).

## Class `HydrationError`

Base class for hydration outcomes that are neither a hit nor an empty history.

## Class `HydrationInvalidError`

The chronological index is invalid (a turn has a missing or unparseable timestamp).

Terminal until the stored data is repaired: retrying the read cannot succeed.

## Class `HydrationNotReadyError`

The chronological index is not backfilled yet. Retryable once the backfill completes.

## Class `HydrationSource`

Where a bot fetches a budget-sized window of past turns on a history miss.

### Method `HydrationSource.load_turns`

Newest ``max_turns`` turns, ascending. ``None`` = active session with no retained turns.

Raises one of the three :class:`HydrationError` subclasses; never returns ``[]`` or ``None`` for a
failure, a deleted session or an unready index.

`load_turns(agent_name: str, user_id: str, session_id: str, max_turns: int) -> Optional[List[ConversationTurn]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `max_turns` | `int` |  |  |

Returns: `Optional[List[ConversationTurn]]`

### Method `HydrationSource.is_deleted`

Authoritative deletion guard. Raises :class:`HydrationUnavailableError` if it cannot be determined.

`is_deleted(agent_name: str, user_id: str, session_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `bool`

### Method `HydrationSource.max_sequence`

Durable maximum sequence for the session (0 when none), for allocator recovery.

`max_sequence(agent_name: str, user_id: str, session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `int`

## Class `HydrationUnavailableError`

The source could not be read (transport / backend failure). Retryable on a later round.

## Class `LocalSequenceAllocator`

Per-process allocator for in-memory / file memory (no cross-worker guarantee).

### Method `LocalSequenceAllocator.next`

`next(agent_name, user_id, session_id, *, floor=None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` |  |  |  |
| `user_id` |  |  |  |
| `session_id` |  |  |  |
| `floor` |  | `None` |  |

Returns: `int`

## Class `RedisSequenceAllocator`

``INCR``-based allocator shared across workers; recovers from the durable maximum after counter loss.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_client` | `Any` |  |  |
| `key_prefix` | `str` | `'conversation'` |  |

### Method `RedisSequenceAllocator.next`

`next(agent_name, user_id, session_id, *, floor=None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` |  |  |  |
| `user_id` |  |  |  |
| `session_id` |  |  |  |
| `floor` |  | `None` |  |

Returns: `int`

## Class `SequenceAllocator`

Monotonic per-``(agent, user, session)`` sequence shared by every worker.

### Method `SequenceAllocator.next`

Next sequence, strictly greater than every value issued before.

When the counter does not exist it is initialised from ``floor()`` (the durable maximum).

`next(agent_name: str, user_id: str, session_id: str, *, floor: Optional[Callable[[], Awaitable[int]]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `floor` | `Optional[Callable[[], Awaitable[int]]]` | `None` |  |

Returns: `int`

## Class `SessionDeletedError`

The conversation identity is tombstoned. Terminal: never hydrate, never retry.
