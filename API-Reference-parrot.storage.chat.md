# parrot.storage.chat

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/storage/chat.py)

Unified hot+cold chat storage.

Redis (via RedisConversation) for fast access to recent turns.
DynamoDB (via ConversationDynamoDB) for permanent history, search, and analytics.

FEAT-103: Migrated from DocumentDB to DynamoDB.

## Alias `ChatMessage`

Re-exported from [`parrot.storage.models.ChatMessage`](API-Reference-parrot.storage.models).

## Class `ChatStorage`

Unified chat persistence with Redis hot cache and DynamoDB cold storage.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_conversation` | `Optional[Any]` | `None` |  |
| `dynamodb` | `Optional[Any]` | `None` |  |
| `document_db` | `Optional[Any]` | `None` |  |

### Method `ChatStorage.initialize`

Connect DynamoDB backend and set up Redis.

`initialize() -> None`

### Method `ChatStorage.close`

Release connections.

`close() -> None`

### Method `ChatStorage.save_turn`

Save a complete user->assistant turn.

Writes to Redis (hot) synchronously and to DynamoDB (cold)
as a fire-and-forget background task.

`save_turn(*, turn_id: Optional[str] = None, user_id: str, session_id: str, agent_id: str, user_message: str, assistant_response: str, output: Any = None, output_mode: Optional[str] = None, data: Any = None, code: Optional[str] = None, model: Optional[str] = None, provider: Optional[str] = None, response_time_ms: Optional[int] = None, tool_calls: Optional[List[Dict[str, Any]]] = None, sources: Optional[List[Dict[str, Any]]] = None, metadata: Optional[Dict[str, Any]] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `Optional[str]` | `None` | Optional client-provided turn identifier. When the frontend sends a ``message_id`` the handler can forward it here so both sides share the same ID, preventing duplicates on sync.  Falls back to a server-generated UUID when *None*. |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `user_message` | `str` |  |  |
| `assistant_response` | `str` |  |  |
| `output` | `Any` | `None` |  |
| `output_mode` | `Optional[str]` | `None` |  |
| `data` | `Any` | `None` |  |
| `code` | `Optional[str]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `provider` | `Optional[str]` | `None` |  |
| `response_time_ms` | `Optional[int]` | `None` |  |
| `tool_calls` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `sources` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `str` — The turn_id used (client-provided or generated).

### Method `ChatStorage.load_conversation`

Load messages for a conversation, Redis-first with DynamoDB fallback.

`load_conversation(user_id: str, session_id: str, agent_id: Optional[str] = None, limit: int = DEFAULT_LIST_LIMIT) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `agent_id` | `Optional[str]` | `None` |  |
| `limit` | `int` | `DEFAULT_LIST_LIMIT` |  |

Returns: `List[Dict[str, Any]]` — List of message dicts, sorted by timestamp ascending.

### Method `ChatStorage.get_conversation_metadata`

Load conversation metadata.

Note: This method requires user_id and agent_id for DynamoDB
queries. If they are not available, returns None.

`get_conversation_metadata(session_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `ChatStorage.list_user_conversations`

List conversations for a user from DynamoDB.

`list_user_conversations(user_id: str, agent_id: Optional[str] = None, limit: int = DEFAULT_LIST_LIMIT, since: Optional[datetime] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `Optional[str]` | `None` |  |
| `limit` | `int` | `DEFAULT_LIST_LIMIT` |  |
| `since` | `Optional[datetime]` | `None` |  |

Returns: `List[Dict[str, Any]]` — List of thread metadata dicts, sorted by updated_at desc.

### Method `ChatStorage.create_conversation`

Create a conversation thread in DynamoDB.

`create_conversation(user_id: str, session_id: str, agent_id: str, title: str = 'New Conversation') -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `title` | `str` | `'New Conversation'` |  |

Returns: `Optional[Dict[str, Any]]`

### Method `ChatStorage.update_conversation_title`

Update the title of a conversation in DynamoDB.

Note: DynamoDB requires user_id and agent_id to build the PK.

`update_conversation_title(session_id: str, title: str, user_id: Optional[str] = None, agent_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `title` | `str` |  |  |
| `user_id` | `Optional[str]` | `None` |  |
| `agent_id` | `Optional[str]` | `None` |  |

Returns: `bool`

### Method `ChatStorage.delete_conversation`

Delete a conversation from both Redis and DynamoDB.

Cascade-deletes from both the conversations table and artifacts table.

`delete_conversation(user_id: str, session_id: str, agent_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `agent_id` | `Optional[str]` | `None` |  |

Returns: `bool` — True if at least one store deleted successfully.

### Method `ChatStorage.delete_turn`

Delete a single turn from DynamoDB.

Note: DynamoDB requires user_id and agent_id to build the PK.

`delete_turn(session_id: str, turn_id: str, user_id: Optional[str] = None, agent_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `turn_id` | `str` |  |  |
| `user_id` | `Optional[str]` | `None` |  |
| `agent_id` | `Optional[str]` | `None` |  |

Returns: `bool` — True if deletion succeeded.

### Method `ChatStorage.get_context_for_agent`

Return recent messages formatted for LLM context window.

`get_context_for_agent(user_id: str, session_id: str, agent_id: Optional[str] = None, max_turns: int = DEFAULT_CONTEXT_TURNS, model: str = 'claude') -> List[Dict[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `agent_id` | `Optional[str]` | `None` |  |
| `max_turns` | `int` | `DEFAULT_CONTEXT_TURNS` |  |
| `model` | `str` | `'claude'` |  |

Returns: `List[Dict[str, str]]` — List of {role, content} dicts ready for the model API.

## Attribute `DEFAULT_CONTEXT_TURNS`

## Attribute `DEFAULT_LIST_LIMIT`

## Attribute `HOT_TTL_HOURS`

## Alias `MessageRole`

Re-exported from [`parrot.storage.models.MessageRole`](API-Reference-parrot.storage.models).

## Alias `Source`

Re-exported from [`parrot.storage.models.Source`](API-Reference-parrot.storage.models).

## Alias `ToolCall`

Re-exported from [`parrot.storage.models.ToolCall`](API-Reference-parrot.storage.models).

## Alias `render_history`

Re-exported from [`parrot.memory.render.render_history`](API-Reference-parrot.memory.render).
