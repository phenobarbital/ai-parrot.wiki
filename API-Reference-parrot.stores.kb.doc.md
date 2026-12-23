# parrot.stores.kb.doc

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/stores/kb/doc.py)

## Class `ChatbotSettings`

Knowledge Base for chatbot-specific settings.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `ChatbotSettings.search`

Retrieve chatbot settings.

`search(query: str, chatbot_id: Optional[str] = None, **kwargs) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `List[Dict[str, Any]]`

### Method `ChatbotSettings.get_setting`

Get a specific chatbot setting.

`get_setting(chatbot_id: str, setting: str, default: Any = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  |  |
| `setting` | `str` |  |  |
| `default` | `Any` | `None` |  |

Returns: `Any`

### Method `ChatbotSettings.set_setting`

Set a specific chatbot setting.

`set_setting(chatbot_id: str, setting: str, value: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  |  |
| `setting` | `str` |  |  |
| `value` | `Any` |  |  |

Returns: `bool`

## Class `DocumentMetadata`

Knowledge Base for document metadata and indexing.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `DocumentMetadata.search`

Search document metadata.

FIXED: Properly handle user_id filtering since it's stored as a field,
not part of the key structure.

`search(query: str, user_id: Optional[str] = None, **kwargs) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `user_id` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `List[Dict[str, Any]]`

### Method `DocumentMetadata.add_document`

Add document metadata.

`add_document(doc_id: str, user_id: str, title: str, filename: str, description: str = '', tags: List[str] = None, **metadata) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  | Document identifier |
| `user_id` | `str` |  | Owner user ID |
| `title` | `str` |  | Document title |
| `filename` | `str` |  | Original filename |
| `description` | `str` | `''` | Document description |
| `tags` | `List[str]` | `None` | Document tags |
| `**metadata` |  | `{}` | Additional metadata |

Returns: `bool` — True if successful

### Method `DocumentMetadata.get_document`

Get a specific document's metadata.

`get_document(doc_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `DocumentMetadata.delete_document`

Delete a document's metadata.

`delete_document(doc_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |

Returns: `bool`

### Method `DocumentMetadata.list_user_documents`

List all documents for a specific user.

`list_user_documents(user_id: str, limit: int = 100) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `limit` | `int` | `100` |  |

Returns: `List[Dict[str, Any]]`

### Method `DocumentMetadata.search_by_tags`

Search documents by tags.

`search_by_tags(tags: List[str], user_id: Optional[str] = None, match_all: bool = False) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tags` | `List[str]` |  | List of tags to search for |
| `user_id` | `Optional[str]` | `None` | Optional user filter |
| `match_all` | `bool` | `False` | If True, document must have all tags; if False, any tag matches |

Returns: `List[Dict[str, Any]]` — List of matching documents

## Alias `RedisKnowledgeBase`

Re-exported from [`parrot.stores.kb.redis.RedisKnowledgeBase`](API-Reference-parrot.stores.kb.redis).

## Class `UserContext`

Knowledge Base for user context and session data.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `UserContext.search`

Retrieve user context matching the query.

`search(query: str, user_id: Optional[str] = None, **kwargs) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `user_id` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `List[Dict[str, Any]]`

### Method `UserContext.update_context`

Update user context with new data.

`update_context(user_id: str, context_data: Dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |
| `context_data` | `Dict[str, Any]` |  | Context data to update |

Returns: `bool` — True if successful

### Method `UserContext.get_context`

Get all context for a user.

`get_context(user_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `UserContext.set_context_field`

Set a specific context field.

`set_context_field(user_id: str, field: str, value: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `field` | `str` |  |  |
| `value` | `Any` |  |  |

Returns: `bool`

### Method `UserContext.get_context_field`

Get a specific context field.

`get_context_field(user_id: str, field: str, default: Any = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `field` | `str` |  |  |
| `default` | `Any` | `None` |  |

Returns: `Any`

### Method `UserContext.clear_context`

Clear all context for a user.

`clear_context(user_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |

Returns: `bool`
