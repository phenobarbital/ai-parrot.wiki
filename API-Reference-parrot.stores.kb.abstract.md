# parrot.stores.kb.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/stores/kb/abstract.py)

## Class `AbstractKnowledgeBase`

Base class for all knowledge bases.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `category` | `str` |  |  |
| `description` | `str` | `None` |  |
| `activation_patterns` | `List[str]` | `None` |  |
| `always_active` | `bool` | `False` |  |
| `priority` | `int` | `0` |  |

### Method `AbstractKnowledgeBase.should_activate`

Determine if this KB should be activated for the query.
Returns (should_activate, confidence_score)

`should_activate(query: str, context: Dict[str, Any]) -> Tuple[bool, float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `context` | `Dict[str, Any]` |  |  |

Returns: `Tuple[bool, float]`

### Method `AbstractKnowledgeBase.close`

Cleanup resources if needed.

`close()`

### Method `AbstractKnowledgeBase.search`

Search for relevant facts/information.
Different KBs implement this differently.

`search(query: str, k: int = 5, score_threshold: float = 0.6, user_id: str = None, session_id: str = None, ctx: RequestContext = None, **kwargs) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `k` | `int` | `5` |  |
| `score_threshold` | `float` | `0.6` |  |
| `user_id` | `str` | `None` |  |
| `session_id` | `str` | `None` |  |
| `ctx` | `RequestContext` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `List[Dict[str, Any]]`

### Method `AbstractKnowledgeBase.format_context`

Format results for prompt injection.

`format_context(results: List[Dict]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `results` | `List[Dict]` |  |  |

Returns: `str`

## Alias `RequestContext`

Re-exported from [`parrot.utils.helpers.RequestContext`](API-Reference-parrot.utils.helpers).
