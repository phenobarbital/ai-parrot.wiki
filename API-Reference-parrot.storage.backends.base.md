# parrot.storage.backends.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/storage/backends/base.py)

Abstract ConversationBackend interface for pluggable storage.

All storage backends — DynamoDB, SQLite, Postgres, MongoDB — implement this
ABC. The shared contract test suite in tests/storage/test_backend_contract.py
validates that all backends exhibit identical observable behavior.

FEAT-116: dynamodb-fallback-redis — Module 1 (ConversationBackend ABC).
See wiki/stores/storage-backends.md for the backend selection matrix.

## Class `ConversationBackend`

Abstract storage backend for conversations, threads, turns, and artifacts.

All implementations MUST preserve the semantics of the DynamoDB reference
implementation (see backends/dynamodb.py). Verified by the shared contract
test suite in tests/storage/test_backend_contract.py.

The ABC operates on plain ``dict`` payloads; Pydantic model
serialization/deserialization is the responsibility of ``ChatStorage``
and ``ArtifactStore``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_connected` | `bool` | Return True when the backend is ready to accept requests. |

### Method `ConversationBackend.initialize`

Open connections and create schema/indexes if needed (idempotent).

`initialize() -> None`

### Method `ConversationBackend.close`

Release all backend connections.

`close() -> None`

### Method `ConversationBackend.put_thread`

Create or replace a thread metadata item.

`put_thread(user_id: str, agent_id: str, session_id: str, metadata: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `metadata` | `dict` |  |  |

### Method `ConversationBackend.update_thread`

Update specific attributes on an existing thread metadata item.

`update_thread(user_id: str, agent_id: str, session_id: str, **updates) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `**updates` |  | `{}` |  |

### Method `ConversationBackend.query_threads`

List thread metadata items for a user+agent pair, newest first.

`query_threads(user_id: str, agent_id: str, limit: int = 50) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `limit` | `int` | `50` |  |

Returns: `List[dict]`

### Method `ConversationBackend.put_turn`

Store a conversation turn.

`put_turn(user_id: str, agent_id: str, session_id: str, turn_id: str, data: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `str` |  |  |
| `data` | `dict` |  |  |

### Method `ConversationBackend.query_turns`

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

### Method `ConversationBackend.delete_turn`

Delete a single conversation turn.

`delete_turn(user_id: str, agent_id: str, session_id: str, turn_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `str` |  |  |

Returns: `bool` — True if the turn existed and was deleted, False otherwise.

### Method `ConversationBackend.delete_thread_cascade`

Delete all items for a session (thread metadata + turns + artifacts).

`delete_thread_cascade(user_id: str, agent_id: str, session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `int` — Number of items deleted.

### Method `ConversationBackend.put_artifact`

Store an artifact item.

`put_artifact(user_id: str, agent_id: str, session_id: str, artifact_id: str, data: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |
| `data` | `dict` |  |  |

### Method `ConversationBackend.get_artifact`

Get a single artifact by its key.

`get_artifact(user_id: str, agent_id: str, session_id: str, artifact_id: str) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |

Returns: `Optional[dict]` — Artifact dict or None if not found.

### Method `ConversationBackend.query_artifacts`

List all artifacts for a session.

`query_artifacts(user_id: str, agent_id: str, session_id: str) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `List[dict]`

### Method `ConversationBackend.delete_artifact`

Delete a single artifact.

`delete_artifact(user_id: str, agent_id: str, session_id: str, artifact_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |

### Method `ConversationBackend.delete_session_artifacts`

Delete all artifacts for a session.

`delete_session_artifacts(user_id: str, agent_id: str, session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `int` — Number of artifacts deleted.

### Method `ConversationBackend.build_overflow_prefix`

Return a stable key prefix for overflow storage.

Default implementation yields a DynamoDB-compatible shape so existing
S3 layouts do not change. Backends MAY override if they want a
different overflow layout (e.g., filesystem-friendly paths).

`build_overflow_prefix(user_id: str, agent_id: str, session_id: str, artifact_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier. |
| `agent_id` | `str` |  | Agent/bot identifier. |
| `session_id` | `str` |  | Conversation session identifier. |
| `artifact_id` | `str` |  | Artifact identifier. |

Returns: `str` — Key prefix string, e.g. ``"artifacts/USER#u#AGENT#a/THREAD#s/aid"``.
