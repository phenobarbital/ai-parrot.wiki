# parrot.tools.context_bound

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/tools/context_bound.py)

Instance attributes that one execution context can override without writing the shared instance.

Bots and LLM clients are shared by every caller. A request that needs its own ``tool_manager`` binds it with
:func:`local_attributes`: inside the block reads and writes use a context-local value, while other tasks,
schedulers and programmatic callers keep reading the instance's own.

## Class `ContextBoundAttribute`

Descriptor of an instance attribute that :func:`local_attributes` can make context-local.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage` | `str` |  | Name under which the shared value is kept in the instance ``__dict__``. |

## Attribute `TOOL_SETTINGS`

Type: `Tuple[str, ...]`

## Function `local_attributes`

Keep changes to the named attributes inside the current context until the block exits.

For a :class:`ContextBoundAttribute` the block starts from the current value, assignments stay local and
the shared instance is never written. Tasks created inside the block see the local values until it exits.
The binding follows the ``contextvars`` context: a thread that does not copy it (a bare
``run_in_executor``) reads the shared value, and a callback or timer armed inside the block reads the
local value only until the block exits.

Any other attribute (an object that does not declare the descriptor) is saved and put back on exit, which
does not isolate it from other callers.

`local_attributes(*targets: Tuple[Any, Tuple[str, ...]]) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*targets` | `Tuple[Any, Tuple[str, ...]]` | `()` | ``(instance, attribute names)`` pairs; a ``None`` instance is skipped. |

Returns: `Iterator[None]`

## Function `tool_manager_targets`

Return the :func:`local_attributes` targets that keep a request's tool manager off a shared bot.

They are the bot and every LLM client that runs its tools (``bot.tool_clients()``, a model-switching secondary
included), so none of them keeps serving the shared tool set inside the request. A bot without
``tool_clients`` contributes its ``_llm``.

`tool_manager_targets(bot: Any) -> List[Tuple[Any, Tuple[str, ...]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  | The shared bot. |

Returns: `List[Tuple[Any, Tuple[str, ...]]]` — ``(instance, TOOL_SETTINGS)`` pairs, the bot first.
