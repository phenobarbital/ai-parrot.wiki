# parrot.storage.hydration

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/storage/hydration.py)

``HydrationSource`` over a ``ConversationBackend`` (FEAT-886 M14).

A pure translation layer: backend (storage) errors become hydration errors, stored rows become
``ConversationTurn`` through the tolerant reader. It never converts a failure, a deleted session or an
unready index into ``None`` / ``[]``.

## Class `ChatStorageHydrationSource`

Hydration source backed by the ChatStorage cold tier.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `ConversationBackend` |  | The initialised cold-tier backend (the same one ``ChatStorage`` writes to). |

### Method `ChatStorageHydrationSource.load_turns`

Newest ``max_turns`` turns, ascending; ``None`` when the session has none.

`load_turns(agent_name: str, user_id: str, session_id: str, max_turns: int) -> Optional[List[ConversationTurn]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `max_turns` | `int` |  |  |

Returns: `Optional[List[ConversationTurn]]`

Raises:

- `ValueError` — ``max_turns < 1``.
- `HydrationNotReadyError` — the chronological index is not ready.
- `HydrationInvalidError` — the chronological index is invalid (terminal).
- `SessionDeletedError` — the session is tombstoned.
- `HydrationUnavailableError` — the backend failed or a row could not be read.

### Method `ChatStorageHydrationSource.is_deleted`

Authoritative deletion guard. Raises ``HydrationUnavailableError`` if it cannot be determined.

`is_deleted(agent_name: str, user_id: str, session_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `bool`

### Method `ChatStorageHydrationSource.max_sequence`

Durable maximum sequence for allocator recovery (0 when none).

`max_sequence(agent_name: str, user_id: str, session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `int`

## Alias `ChatStorageTurn`

Re-exported from [`parrot.storage.models.ChatStorageTurn`](API-Reference-parrot.storage.models).

## Alias `ConversationBackend`

Re-exported from [`parrot.storage.backends.base.ConversationBackend`](API-Reference-parrot.storage.backends.base).

## Alias `ConversationDeletedError`

Re-exported from [`parrot.storage.errors.ConversationDeletedError`](API-Reference-parrot.storage.errors).

## Alias `ConversationTurn`

Re-exported from [`parrot.memory.abstract.ConversationTurn`](API-Reference-parrot.memory.abstract).

## Alias `HydrationInvalidError`

Re-exported from [`parrot.memory.hydration.HydrationInvalidError`](API-Reference-parrot.memory.hydration).

## Alias `HydrationNotReadyError`

Re-exported from [`parrot.memory.hydration.HydrationNotReadyError`](API-Reference-parrot.memory.hydration).

## Alias `HydrationSource`

Re-exported from [`parrot.memory.hydration.HydrationSource`](API-Reference-parrot.memory.hydration).

## Alias `HydrationUnavailableError`

Re-exported from [`parrot.memory.hydration.HydrationUnavailableError`](API-Reference-parrot.memory.hydration).

## Alias `IndexNotReadyError`

Re-exported from [`parrot.storage.errors.IndexNotReadyError`](API-Reference-parrot.storage.errors).

## Alias `SessionDeletedError`

Re-exported from [`parrot.memory.hydration.SessionDeletedError`](API-Reference-parrot.memory.hydration).

## Alias `StorageError`

Re-exported from [`parrot.storage.errors.StorageError`](API-Reference-parrot.storage.errors).
