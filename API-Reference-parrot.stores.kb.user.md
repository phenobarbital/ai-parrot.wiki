# parrot.stores.kb.user

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/stores/kb/user.py)

## Alias `RedisKnowledgeBase`

Re-exported from [`parrot.stores.kb.redis.RedisKnowledgeBase`](API-Reference-parrot.stores.kb.redis).

## Class `UserPreferences`

KB for user preferences stored in Redis.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

### Method `UserPreferences.search`

Retrieve user preferences matching the query.

`search(query: str, user_id: Optional[str] = None, **kwargs) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search query |
| `user_id` | `Optional[str]` | `None` | User identifier (required) |
| `**kwargs` |  | `{}` | Additional parameters |

Returns: `List[Dict[str, Any]]` — List of preference facts

### Method `UserPreferences.set_preference`

Set a single user preference.

`set_preference(user_id: str, preference: str, value: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |
| `preference` | `str` |  | Preference name |
| `value` | `Any` |  | Preference value |

Returns: `bool` — True if successful

### Method `UserPreferences.get_preference`

Get a single user preference.

`get_preference(user_id: str, preference: str, default: Any = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |
| `preference` | `str` |  | Preference name |
| `default` | `Any` | `None` | Default value if not found |

Returns: `Any` — Preference value or default

### Method `UserPreferences.delete_preference`

Delete a single user preference.

`delete_preference(user_id: str, preference: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |
| `preference` | `str` |  | Preference name |

Returns: `bool` — True if successful

### Method `UserPreferences.get_all_preferences`

Get all preferences for a user.

`get_all_preferences(user_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |

Returns: `Dict[str, Any]` — Dict of all preferences

### Method `UserPreferences.clear_all_preferences`

Clear all preferences for a user.

`clear_all_preferences(user_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |

Returns: `bool` — True if successful

### Method `UserPreferences.update_preferences`

Update multiple preferences at once.

`update_preferences(user_id: str, preferences: Dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |
| `preferences` | `Dict[str, Any]` |  | Dictionary of preferences to update |

Returns: `bool` — True if successful

### Method `UserPreferences.has_preference`

Check if a user has a specific preference set.

`has_preference(user_id: str, preference: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |
| `preference` | `str` |  | Preference name |

Returns: `bool` — True if preference exists

### Method `UserPreferences.list_user_preference_keys`

Get list of all preference keys for a user.

`list_user_preference_keys(user_id: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |

Returns: `List[str]` — List of preference keys
