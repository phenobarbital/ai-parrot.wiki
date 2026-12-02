# parrot.memory.mem

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/memory/mem.py)

## Alias `ConversationHistory`

Re-exported from [`parrot.memory.abstract.ConversationHistory`](API-Reference-parrot.memory.abstract).

## Alias `ConversationMemory`

Re-exported from [`parrot.memory.abstract.ConversationMemory`](API-Reference-parrot.memory.abstract).

## Alias `ConversationTurn`

Re-exported from [`parrot.memory.abstract.ConversationTurn`](API-Reference-parrot.memory.abstract).

## Class `InMemoryConversation`

In-memory implementation of conversation memory.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token_counter` | `Optional[TokenCounter]` | `None` | Stage 0.5 counter override (see :class:`~parrot.memory.abstract.ConversationMemory`). |
| `omission_store` | `Optional[OmissionStore]` | `None` | Omission-store override; defaults to a fresh :class:`InMemoryOmissionStore`. |
| `normalize` | `bool` | `True` | Disables Stage 0 for this instance when ``False``. |

### Method `InMemoryConversation.create_history`

Create a new conversation history.

`create_history(user_id: str, session_id: str, metadata: Optional[Dict[str, Any]] = None, chatbot_id: Optional[str] = None) -> ConversationHistory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `ConversationHistory`

### Method `InMemoryConversation.get_history`

Get a conversation history.

`get_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> Optional[ConversationHistory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `Optional[ConversationHistory]`

### Method `InMemoryConversation.update_history`

Update a conversation history.

`update_history(history: ConversationHistory) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `history` | `ConversationHistory` |  |  |

### Method `InMemoryConversation.clear_history`

Clear a conversation history.

`clear_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

### Method `InMemoryConversation.list_sessions`

List all session IDs for a user.

`list_sessions(user_id: str, chatbot_id: Optional[str] = None) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `List[str]`

### Method `InMemoryConversation.delete_history`

Delete a conversation history entirely.

`delete_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `bool`

## Alias `InMemoryOmissionStore`

Re-exported from [`parrot.memory.compaction.omission.InMemoryOmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `OmissionStore`

Re-exported from [`parrot.memory.compaction.omission.OmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `is_hydration_pending`

Re-exported from [`parrot.memory.abstract.is_hydration_pending`](API-Reference-parrot.memory.abstract).

## Alias `merge_pending_history`

Re-exported from [`parrot.memory.abstract.merge_pending_history`](API-Reference-parrot.memory.abstract).
