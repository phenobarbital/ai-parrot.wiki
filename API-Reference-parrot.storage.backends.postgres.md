# parrot.storage.backends.postgres

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/storage/backends/postgres.py)

PostgreSQL conversation backend using asyncpg via asyncdb[pg].

Production-grade backend for GCP deployments and dev environments with a
shared Postgres instance. Uses JSONB for payload columns.

FEAT-116: dynamodb-fallback-redis — Module 5 (Postgres backend).

## Alias `BackfillBatch`

Re-exported from [`parrot.storage.backends.base.BackfillBatch`](API-Reference-parrot.storage.backends.base).

## Alias `ConversationBackend`

Re-exported from [`parrot.storage.backends.base.ConversationBackend`](API-Reference-parrot.storage.backends.base).

## Alias `ConversationDeletedError`

Re-exported from [`parrot.storage.errors.ConversationDeletedError`](API-Reference-parrot.storage.errors).

## Class `ConversationPostgresBackend`

Async PostgreSQL implementation of ConversationBackend.

Uses asyncpg directly (via a thin wrapper) for JSONB support.
Every ``put_*`` operation uses ``INSERT ... ON CONFLICT ... DO UPDATE``
semantics to match DynamoDB's overwrite-or-create behaviour.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  | PostgreSQL DSN, e.g. ``"postgresql://user:pw@host:5432/parrot"``. |
| `default_ttl_days` | `int` | `180` | TTL for new rows in days (default 180). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_connected` | `bool` |  |

### Method `ConversationPostgresBackend.initialize`

Open connection pool and create tables (idempotent).

`initialize() -> None`

### Method `ConversationPostgresBackend.close`

Close connection pool.

`close() -> None`

### Method `ConversationPostgresBackend.put_thread`

`put_thread(user_id: str, agent_id: str, session_id: str, metadata: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `metadata` | `dict` |  |  |

### Method `ConversationPostgresBackend.update_thread`

`update_thread(user_id: str, agent_id: str, session_id: str, **updates) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `**updates` |  | `{}` |  |

### Method `ConversationPostgresBackend.query_threads`

`query_threads(user_id: str, agent_id: str, limit: int = 50) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `limit` | `int` | `50` |  |

Returns: `List[dict]`

### Method `ConversationPostgresBackend.put_turn`

Idempotent upsert by ``turn_id``; tombstone check + upsert in one locked transaction.

`put_turn(user_id: str, agent_id: str, session_id: str, turn_id: str, data: dict) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `str` |  |  |
| `data` | `dict` |  |  |

Returns: `dict`

Raises:

- `StorageUnavailableError` — not connected / transport failure.
- `ConversationDeletedError` — the session or this turn is tombstoned.
- `StorageWriteError` — the durable write failed (nothing is swallowed).

### Method `ConversationPostgresBackend.query_turns`

`query_turns(user_id: str, agent_id: str, session_id: str, limit: int = 10, newest_first: bool = True) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `limit` | `int` | `10` |  |
| `newest_first` | `bool` | `True` |  |

Returns: `List[dict]`

### Method `ConversationPostgresBackend.delete_turn`

`delete_turn(user_id: str, agent_id: str, session_id: str, turn_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `str` |  |  |

Returns: `bool`

### Method `ConversationPostgresBackend.delete_thread_cascade`

`delete_thread_cascade(user_id: str, agent_id: str, session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `int`

### Method `ConversationPostgresBackend.query_turn_window`

Newest ``limit`` turns by (ts_utc, seq, turn_id), limit applied descending, returned ascending.

`query_turn_window(user_id: str, agent_id: str, session_id: str, limit: int) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `limit` | `int` |  |  |

Returns: `List[dict]`

### Method `ConversationPostgresBackend.max_sequence`

Highest stored sequence for the session, ``0`` when none (durable maximum).

`max_sequence(user_id: str, agent_id: str, session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `int`

### Method `ConversationPostgresBackend.put_tombstone`

Durably record a session (``turn_id=None``) or turn deletion. Idempotent; no TTL.

`put_tombstone(user_id: str, agent_id: str, session_id: str, turn_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `Optional[str]` | `None` |  |

### Method `ConversationPostgresBackend.deleted_turn_ids`

Every turn-scoped tombstone of the session in one query.

`deleted_turn_ids(user_id: str, agent_id: str, session_id: str) -> Set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `Set[str]`

### Method `ConversationPostgresBackend.deleted_session_ids`

The session-tombstoned members of ``session_ids`` in one query (ids bound as a ``text[]``).

`deleted_session_ids(user_id: str, agent_id: str, session_ids: Sequence[str]) -> Set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_ids` | `Sequence[str]` |  |  |

Returns: `Set[str]`

### Method `ConversationPostgresBackend.is_deleted`

Whether the session (or session OR this turn) is tombstoned; raises when it cannot be determined.

`is_deleted(user_id: str, agent_id: str, session_id: str, turn_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `Optional[str]` | `None` |  |

Returns: `bool`

### Method `ConversationPostgresBackend.get_index_state`

``'ready'`` | ``'pending'`` | ``'invalid'``.

Derived: ``ready`` iff the session has no live turn row without ``ts_utc``; the state table
only distinguishes ``invalid`` from ``pending``.

`get_index_state(user_id: str, agent_id: str, session_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `str`

### Method `ConversationPostgresBackend.backfill_batch`

Index up to ``batch_size`` legacy turns after ``cursor`` (resumable, safe next to new writes).

``invalid_sessions`` entries are formatted ``"<user_id>/<agent_id>/<session_id>"``.

`backfill_batch(cursor: Optional[str], batch_size: int) -> BackfillBatch`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cursor` | `Optional[str]` |  |  |
| `batch_size` | `int` |  |  |

Returns: `BackfillBatch`

### Method `ConversationPostgresBackend.put_artifact`

`put_artifact(user_id: str, agent_id: str, session_id: str, artifact_id: str, data: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |
| `data` | `dict` |  |  |

### Method `ConversationPostgresBackend.get_artifact`

`get_artifact(user_id: str, agent_id: str, session_id: str, artifact_id: str) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |

Returns: `Optional[dict]`

### Method `ConversationPostgresBackend.query_artifacts`

`query_artifacts(user_id: str, agent_id: str, session_id: str) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `List[dict]`

### Method `ConversationPostgresBackend.delete_artifact`

`delete_artifact(user_id: str, agent_id: str, session_id: str, artifact_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |

### Method `ConversationPostgresBackend.delete_session_artifacts`

`delete_session_artifacts(user_id: str, agent_id: str, session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `int`

### Method `ConversationPostgresBackend.sweep_expired`

Delete rows past their TTL (optional helper, not auto-called).

`sweep_expired() -> int`

Returns: `int`

## Alias `IndexNotReadyError`

Re-exported from [`parrot.storage.errors.IndexNotReadyError`](API-Reference-parrot.storage.errors).

## Alias `StorageError`

Re-exported from [`parrot.storage.errors.StorageError`](API-Reference-parrot.storage.errors).

## Alias `StorageUnavailableError`

Re-exported from [`parrot.storage.errors.StorageUnavailableError`](API-Reference-parrot.storage.errors).

## Alias `StorageWriteError`

Re-exported from [`parrot.storage.errors.StorageWriteError`](API-Reference-parrot.storage.errors).
