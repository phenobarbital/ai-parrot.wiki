# parrot.tools.ambient_context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/ambient_context.py)

Per-task permission context for the LLM tool loop.

A bot hands the caller's identity to its LLM client through an attribute, and one client serves
many concurrent callers. The attribute therefore holds only :data:`AMBIENT_PERMISSION_CONTEXT`;
the identity itself lives in a ContextVar, so each task resolves its own.

## Attribute `AMBIENT_PERMISSION_CONTEXT`

Type: `Any`

## Function `ambient_permission_context`

Return the permission context bound for this task, or ``None``.

`ambient_permission_context() -> Any`

Returns: `Any`

## Function `bind_ambient_permission_context`

Bind ``pctx`` for this task and return the marker to store on the client.

``None`` keeps an enclosing binding, so a nested agent runs as the same caller.

`bind_ambient_permission_context(pctx: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pctx` | `Any` |  |  |

Returns: `Any`

## Function `scoped_permission_context`

Keep a method's binding to itself: coroutines restore it, async generators hold their own.

A generator's identity is bound only while one of its steps runs, so it follows the stream
across tasks and never stays with the consumer. Closing the wrapper closes the stream.

`scoped_permission_context(method: Callable[..., Any]) -> Callable[..., Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `Callable[..., Any]` |  |  |

Returns: `Callable[..., Any]`
