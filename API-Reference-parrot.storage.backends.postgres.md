# parrot.storage.backends.postgres

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/storage/backends/postgres.py)

PostgreSQL conversation backend using asyncpg via asyncdb[pg].

Production-grade backend for GCP deployments and dev environments with a
shared Postgres instance. Uses JSONB for payload columns.

FEAT-116: dynamodb-fallback-redis — Module 5 (Postgres backend).

## Alias `ConversationBackend`

Re-exported from [`parrot.storage.backends.base.ConversationBackend`](API-Reference-parrot.storage.backends.base).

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

`put_turn(user_id: str, agent_id: str, session_id: str, turn_id: str, data: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `str` |  |  |
| `data` | `dict` |  |  |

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
