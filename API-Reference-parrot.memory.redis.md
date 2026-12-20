# parrot.memory.redis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/memory/redis.py)

## Alias `ConversationHistory`

Re-exported from [`parrot.memory.abstract.ConversationHistory`](API-Reference-parrot.memory.abstract).

## Alias `ConversationMemory`

Re-exported from [`parrot.memory.abstract.ConversationMemory`](API-Reference-parrot.memory.abstract).

## Alias `ConversationTurn`

Re-exported from [`parrot.memory.abstract.ConversationTurn`](API-Reference-parrot.memory.abstract).

## Alias `OmissionStore`

Re-exported from [`parrot.memory.compaction.omission.OmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `REDIS_HISTORY_URL`

Re-exported from [`parrot.conf.REDIS_HISTORY_URL`](API-Reference-parrot.conf).

## Class `RedisConversation`

Redis-based conversation memory with proper encoding handling.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` | `None` | Redis connection URL; defaults to ``REDIS_HISTORY_URL``. |
| `key_prefix` | `str` | `'conversation'` | Prefix for every history key this instance owns (e.g. ``"chat"`` for the ``ChatStorage`` cold tier). |
| `use_hash_storage` | `bool` | `True` | Whether to use Redis hashes (recommended) or plain string keys. |
| `token_counter` | `Optional[TokenCounter]` | `None` | Stage 0.5 counter override (see :class:`~parrot.memory.abstract.ConversationMemory`). |
| `omission_store` | `Optional[OmissionStore]` | `None` | Omission-store override; defaults to a :class:`~parrot.memory.compaction.omission.RedisOmissionStore` sharing this instance's Redis client. |
| `normalize` | `bool` | `True` | Disables Stage 0 for this instance when ``False``. |
| `omission_ttl` | `Optional[int]` | `None` | Expiry (seconds) for the default omission store; ``None`` (default) means no expiry, independent of the (TTL-less) history keys. |
| `history_ttl` | `Optional[int]` | `None` | Expiry (seconds) refreshed on every write to a history key, so an idle conversation expires. ``None`` (default) keeps history keys TTL-less. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `history_ttl` | `Optional[int]` |  |

### Method `RedisConversation.create_history`

Create a new conversation history.

`create_history(user_id: str, session_id: str, metadata: Optional[Dict[str, Any]] = None, chatbot_id: Optional[str] = None) -> ConversationHistory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `ConversationHistory`

### Method `RedisConversation.get_history`

Get a conversation history, re-keying a legacy record if needed.

FEAT-524 unified the storage key to ``(chatbot, user, session)``.
Histories written before that live under the un-segmented
``conversation:{user}:{session}`` key, and these keys carry no TTL, so
without a fallback every live conversation would silently restart the
first time a bot asked for its history under the new key.

When ``chatbot_id`` is given and the segmented key holds nothing, the
legacy key is read once, copied under the segmented key and returned.
The legacy record is deliberately **left in place** so a rollback still
finds it. The copy is idempotent, so two concurrent first reads racing
each other is benign — no locking (spec §7 "Re-key race").

`get_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> Optional[ConversationHistory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `chatbot_id` | `Optional[str]` | `None` | Agent key segment. Falsy means "read the legacy key directly" — no re-key is attempted. |

Returns: `Optional[ConversationHistory]` — The history, or ``None`` when neither key holds one.

### Method `RedisConversation.update_history`

Update a conversation history.

`update_history(history: ConversationHistory) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `history` | `ConversationHistory` |  |  |

### Method `RedisConversation.read_metadata`

Read a conversation's whole ``metadata`` blob (FEAT-538).

In hash mode this is a single targeted ``hget``, avoiding the
FEAT-524 lazy legacy re-key that a full :meth:`get_history` may
perform as a side effect.

`read_metadata(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `chatbot_id` | `Optional[str]` | `None` | Agent key segment. |

Returns: `Optional[Dict[str, Any]]` — The metadata dict, or ``None`` when the conversation has none.

### Method `RedisConversation.merge_metadata`

Atomically compare-and-merge a conversation's ``metadata`` (FEAT-538).

``metadata`` is shared by writers that know nothing about each
other: the compaction layer owns ``metadata["compaction"]`` and
task memory owns ``metadata["task_memory"]``. The previous
read-modify-write lost whichever update landed second.

A task-scoped lock cannot fix that, because **the other writer
would not take it**. So this uses Redis' own
``WATCH``/``MULTI``/``EXEC``: the transaction aborts if *anyone*
touches the key in between, and ``mutate`` is re-run against the
freshly read value. Correctness therefore does not depend on every
writer cooperating — only on them going through Redis.

``mutate`` must be a **pure** function of the metadata it is
given: it may be called several times, and it must merge into the
dict it receives rather than into one captured earlier.

`merge_metadata(user_id: str, session_id: str, chatbot_id: Optional[str] = None, *, mutate: Callable[[Dict[str, Any]], Dict[str, Any]], ttl: Optional[int] = None, max_attempts: int = _MERGE_MAX_ATTEMPTS) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `chatbot_id` | `Optional[str]` | `None` | Agent key segment. |
| `mutate` | `Callable[[Dict[str, Any]], Dict[str, Any]]` |  | Pure function from current metadata to new metadata. |
| `ttl` | `Optional[int]` | `None` | Optional expiry in seconds applied to the conversation key. Task-memory mode requires an explicit finite hot-key retention when the underlying history has no TTL. |
| `max_attempts` | `int` | `_MERGE_MAX_ATTEMPTS` | Bound on compare-and-swap retries. |

Returns: `Dict[str, Any]` — The metadata that was written.

Raises:

- `RuntimeError` — If the merge still conflicts after
``max_attempts``. Callers that must not fail a user
action should treat this as a degraded cache write, not
as a lost record.

### Method `RedisConversation.upsert_turn`

Replace the stored turn with the same ``turn_id``, or insert it, in ONE compare-and-swap write.

Runs the ``add_turn`` normalize / count / offload steps. Idempotent: replaying the same turn leaves
one copy; the ordering fields of an existing turn never change.

`upsert_turn(user_id: str, session_id: str, turn: ConversationTurn, chatbot_id: Optional[str] = None, *, create: bool = True, keep_seed_suffix: bool = False) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `turn` | `ConversationTurn` |  | The turn to upsert. |
| `chatbot_id` | `Optional[str]` | `None` | Agent key segment. |
| `create` | `bool` | `True` | When ``True`` (default) a missing history is created holding ``turn``. When ``False`` a missing history is left missing and nothing is written: the existence check runs inside the same compare-and-swap, so the caller can seed the history first without racing an expiry. |
| `keep_seed_suffix` | `bool` | `False` | When ``True`` and the history carries a TRUNCATED ``cold_seed`` marker, a turn that is not stored yet and sorts before the oldest stored turn is NOT inserted (it lives in the cold tier): inserting it would leave a gap between it and the seeded suffix, and a read would count the gap as coverage. The call still returns ``True`` (the history exists, nothing to seed). A seed with pending tombstone validation instead returns ``False`` without writing, so the caller must finish that validation before retrying the upsert. |

Returns: `bool` — ``True`` when the turn was written or deliberately kept cold-only; ``False`` when ``create=False`` and no history exists, or ``keep_seed_suffix=True`` and the seed needs tombstone validation.

Raises:

- `RuntimeError` — the CAS still conflicts after ``_MERGE_MAX_ATTEMPTS`` (the caller's bus retries).

### Method `RedisConversation.remove_turn`

Remove the turn ``turn_id`` in ONE compare-and-swap write (``WATCH``/``MULTI``/``EXEC``).

The base read-modify-write (``get_history`` -> filter -> ``update_history``) overwrote a turn appended
between its read and its write. Here a concurrent writer aborts the transaction and the filter re-runs
against the fresh value. Hash mode rewrites only ``turns``/``updated_at``, so a concurrent ``metadata``
write survives as well. A legacy un-segmented history is re-keyed first (FEAT-524), exactly as
:meth:`get_history` would, so the turn also leaves the record the bot reads next.

`remove_turn(user_id: str, session_id: str, turn_id: str, chatbot_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `turn_id` | `str` |  | The turn to drop. |
| `chatbot_id` | `Optional[str]` | `None` | Agent key segment. |

Returns: `bool` — ``True`` when this call removed the turn; ``False`` when there is no history or it holds no such turn.

Raises:

- `RuntimeError` — the CAS still conflicts after ``_MERGE_MAX_ATTEMPTS`` (the deletion cleanup retries).

### Method `RedisConversation.clear_history`

Clear a conversation history.

`clear_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

### Method `RedisConversation.list_sessions`

List all session IDs for a user.

`list_sessions(user_id: str, chatbot_id: Optional[str] = None) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `List[str]`

### Method `RedisConversation.delete_history`

Delete a conversation history entirely.

`delete_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `bool`

### Method `RedisConversation.close`

Close the Redis connection.

`close()`

### Method `RedisConversation.ping`

Test Redis connection.

`ping() -> bool`

Returns: `bool`

### Method `RedisConversation.get_raw_data`

Get raw data from Redis for debugging.

`get_raw_data(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> Optional[Dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `Optional[Dict]`

### Method `RedisConversation.debug_conversation`

Debug method to inspect conversation data.

`debug_conversation(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `RedisConversation.list_sessions_by_chatbot`

List all sessions for a specific chatbot.

`list_sessions_by_chatbot(chatbot_id: str, user_id: Optional[str] = None) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  | The chatbot identifier |
| `user_id` | `Optional[str]` | `None` | Optional user filter |

Returns: `List[str]` — List of session IDs

### Method `RedisConversation.get_chatbot_stats`

Get statistics for a specific chatbot.

`get_chatbot_stats(chatbot_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  |  |

Returns: `Dict[str, Any]` — Dictionary with conversation counts, active users, etc.

### Method `RedisConversation.delete_all_chatbot_conversations`

Delete all conversations for a chatbot.

`delete_all_chatbot_conversations(chatbot_id: str, user_id: Optional[str] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  | The chatbot identifier |
| `user_id` | `Optional[str]` | `None` | Optional user filter |

Returns: `int` — Number of conversations deleted

### Method `RedisConversation.get_chatbot_users`

Get all users who have interacted with a chatbot.

`get_chatbot_users(chatbot_id: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  |  |

Returns: `List[str]`

## Alias `RedisOmissionStore`

Re-exported from [`parrot.memory.compaction.omission.RedisOmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `is_hydration_pending`

Re-exported from [`parrot.memory.abstract.is_hydration_pending`](API-Reference-parrot.memory.abstract).

## Alias `merge_pending_history`

Re-exported from [`parrot.memory.abstract.merge_pending_history`](API-Reference-parrot.memory.abstract).
