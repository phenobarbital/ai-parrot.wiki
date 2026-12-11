# parrot.advisors.manager

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-advisors/src/parrot/advisors/manager.py)

## Alias `REDIS_HISTORY_URL`

Re-exported from [`parrot.conf.REDIS_HISTORY_URL`](API-Reference-parrot.conf).

## Alias `SelectionHistory`

Re-exported from [`parrot.advisors.state.SelectionHistory`](API-Reference-parrot.advisors.state).

## Alias `SelectionPhase`

Re-exported from [`parrot.advisors.state.SelectionPhase`](API-Reference-parrot.advisors.state).

## Alias `SelectionState`

Re-exported from [`parrot.advisors.state.SelectionState`](API-Reference-parrot.advisors.state).

## Class `SelectionStateManager`

Manages selection state with Redis persistence and Memento pattern.

Responsibilities:
- CRUD for SelectionState
- Memento history management (undo/redo)
- State transitions
- TTL management

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` | `None` |  |
| `key_prefix` | `str` | `'product_selection'` |  |
| `state_ttl` | `timedelta` | `timedelta(hours=24)` |  |

### Method `SelectionStateManager.create_state`

Create a new selection state.

`create_state(session_id: str, user_id: str, catalog_id: str, product_ids: List[str], metadata: Dict[str, Any] = None) -> SelectionState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `catalog_id` | `str` |  |  |
| `product_ids` | `List[str]` |  |  |
| `metadata` | `Dict[str, Any]` | `None` |  |

Returns: `SelectionState`

### Method `SelectionStateManager.get_state`

Get current selection state.

`get_state(session_id: str, user_id: str) -> Optional[SelectionState]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `Optional[SelectionState]`

### Method `SelectionStateManager.apply_criteria`

Apply a criterion and filter products.

`apply_criteria(session_id: str, user_id: str, criteria_key: str, criteria_value: Any, question: str = None, answer: str = None, products_to_keep: List[str] = None) -> Tuple[SelectionState, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `criteria_key` | `str` |  |  |
| `criteria_value` | `Any` |  |  |
| `question` | `str` | `None` |  |
| `answer` | `str` | `None` |  |
| `products_to_keep` | `List[str]` | `None` |  |

Returns: `Tuple[SelectionState, int]` — Tuple of (updated_state, products_eliminated)

### Method `SelectionStateManager.undo`

Undo last action.

`undo(session_id: str, user_id: str) -> Tuple[Optional[SelectionState], Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `Tuple[Optional[SelectionState], Optional[str]]` — Tuple of (restored_state, action_undone) or (None, None) if can't undo

### Method `SelectionStateManager.redo`

Redo previously undone action.

`redo(session_id: str, user_id: str) -> Tuple[Optional[SelectionState], Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `Tuple[Optional[SelectionState], Optional[str]]` — Tuple of (restored_state, action_redone) or (None, None) if can't redo

### Method `SelectionStateManager.get_history_summary`

Get human-readable history for display.

`get_history_summary(session_id: str, user_id: str) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `List[Dict[str, Any]]`

### Method `SelectionStateManager.can_undo`

Check if undo is available.

`can_undo(session_id: str, user_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `bool`

### Method `SelectionStateManager.can_redo`

Check if redo is available.

`can_redo(session_id: str, user_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `bool`

### Method `SelectionStateManager.delete_state`

Delete selection state and history.

`delete_state(session_id: str, user_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `bool`

### Method `SelectionStateManager.close`

Close Redis connection.

`close()`

## Alias `StateSnapshot`

Re-exported from [`parrot.advisors.state.StateSnapshot`](API-Reference-parrot.advisors.state).
