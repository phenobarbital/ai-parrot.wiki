# parrot.storage.backends.sqlite

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/storage/backends/sqlite.py)

SQLite conversation backend — zero-dependency local storage.

Uses ``aiosqlite`` (a transitive dependency of ``asyncdb[sqlite]``) for
async SQLite access.  Suitable for:
  - Data-analyst laptops without Docker or AWS credentials.
  - CI environments without external services.

Limitations (see wiki/stores/storage-backends.md):
  - Single-writer: SQLite serializes writes. Not suitable for multi-process
    deployments. For multi-worker local setups, use Postgres via Docker.
  - No built-in background TTL sweeper in v1. Expired rows are filtered on
    read paths; call ``sweep_expired()`` explicitly when desired.
  - File path only (no ``:memory:`` URIs) in v1; the factory always provides
    a real path.

FEAT-116: dynamodb-fallback-redis — Module 4 (SQLite backend).

## Alias `ConversationBackend`

Re-exported from [`parrot.storage.backends.base.ConversationBackend`](API-Reference-parrot.storage.backends.base).

## Class `ConversationSQLiteBackend`

Async SQLite implementation of ConversationBackend.

Stores threads, turns, and artifacts in two local SQLite tables.
Payload dicts are JSON-encoded so the schema stays simple.

Turn IDs MUST be zero-padded for lexicographic ordering to match
numeric ordering (e.g. ``"001"``, ``"002"``). This mirrors the
DynamoDB reference implementation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Filesystem path to the SQLite database file. |
| `default_ttl_days` | `int` | `180` | TTL for new rows in days (default 180). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_connected` | `bool` | Return True when the connection is open. |

### Method `ConversationSQLiteBackend.initialize`

Open the database connection and create tables (idempotent).

`initialize() -> None`

### Method `ConversationSQLiteBackend.close`

Close the database connection.

`close() -> None`

### Method `ConversationSQLiteBackend.put_thread`

Create or replace a thread metadata row.

`put_thread(user_id: str, agent_id: str, session_id: str, metadata: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `metadata` | `dict` |  |  |

### Method `ConversationSQLiteBackend.update_thread`

Update specific attributes on a thread metadata row.

`update_thread(user_id: str, agent_id: str, session_id: str, **updates) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `**updates` |  | `{}` |  |

### Method `ConversationSQLiteBackend.query_threads`

List thread metadata items for a user+agent pair, newest first.

`query_threads(user_id: str, agent_id: str, limit: int = 50) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `limit` | `int` | `50` |  |

Returns: `List[dict]`

### Method `ConversationSQLiteBackend.put_turn`

Store a conversation turn.

`put_turn(user_id: str, agent_id: str, session_id: str, turn_id: str, data: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `str` |  |  |
| `data` | `dict` |  |  |

### Method `ConversationSQLiteBackend.query_turns`

Query conversation turns for a session.

`query_turns(user_id: str, agent_id: str, session_id: str, limit: int = 10, newest_first: bool = True) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `limit` | `int` | `10` |  |
| `newest_first` | `bool` | `True` |  |

Returns: `List[dict]`

### Method `ConversationSQLiteBackend.delete_turn`

Delete a single conversation turn.

`delete_turn(user_id: str, agent_id: str, session_id: str, turn_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `str` |  |  |

Returns: `bool` — True if the turn existed and was deleted, False otherwise.

### Method `ConversationSQLiteBackend.delete_thread_cascade`

Delete all conversation items + artifacts for a session.

`delete_thread_cascade(user_id: str, agent_id: str, session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `int` — Number of rows deleted across both tables.

### Method `ConversationSQLiteBackend.put_artifact`

Store an artifact row.

`put_artifact(user_id: str, agent_id: str, session_id: str, artifact_id: str, data: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |
| `data` | `dict` |  |  |

### Method `ConversationSQLiteBackend.get_artifact`

Get a single artifact by its key.

`get_artifact(user_id: str, agent_id: str, session_id: str, artifact_id: str) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |

Returns: `Optional[dict]`

### Method `ConversationSQLiteBackend.query_artifacts`

List all artifacts for a session.

`query_artifacts(user_id: str, agent_id: str, session_id: str) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `List[dict]`

### Method `ConversationSQLiteBackend.delete_artifact`

Delete a single artifact row.

`delete_artifact(user_id: str, agent_id: str, session_id: str, artifact_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |

### Method `ConversationSQLiteBackend.delete_session_artifacts`

Delete all artifacts for a session.

`delete_session_artifacts(user_id: str, agent_id: str, session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `int` — Number of artifacts deleted.

### Method `ConversationSQLiteBackend.sweep_expired`

Delete all rows whose ``expires_at`` is in the past.

This helper is NOT called automatically in v1. Invoke it explicitly
when you want to reclaim space (e.g., on a schedule or at startup).

`sweep_expired() -> int`

Returns: `int` — Number of rows deleted across both tables.
