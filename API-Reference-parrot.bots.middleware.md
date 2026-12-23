# parrot.bots.middleware

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/middleware.py)

Prompt middleware pipeline for query transformation.

## Class `PromptMiddleware`

Single transformation step in the prompt pipeline.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `priority` | `int` | `0` |  |
| `transform` | `Callable[[str, Dict[str, Any]], Awaitable[str]]` | `None` |  |
| `enabled` | `bool` | `True` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `priority` | `int` | `0` |  |
| `transform` | `Callable[[str, Dict[str, Any]], Awaitable[str]]` | `None` |  |
| `enabled` | `bool` | `True` |  |

### Method `PromptMiddleware.apply`

`apply(query: str, context: Dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `context` | `Dict[str, Any]` |  |  |

Returns: `str`

## Class `PromptPipeline`

Ordered chain of prompt transformations applied before LLM call.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `has_middlewares` | `bool` |  |

### Method `PromptPipeline.add`

`add(middleware: PromptMiddleware) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `middleware` | `PromptMiddleware` |  |  |

### Method `PromptPipeline.remove`

`remove(name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

### Method `PromptPipeline.apply`

`apply(query: str, context: Dict[str, Any] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `context` | `Dict[str, Any]` | `None` |  |

Returns: `str`
