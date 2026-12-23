# parrot.bots.flows.plan.paths

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/plan/paths.py)

Dotted-path selection and per-item templating for ExecutionPlan.

Deliberately *not* JSONPath. The grammar is three constructs — dotted keys,
``[]`` to flatten a list, and ``[n]`` to index one — which is enough for
``for_each.select`` and :class:`~models.FacetSpec`, small enough to audit,
and has no evaluator to sandbox.

Grammar::

    path    := segment ( '.' segment )*
    segment := key | key '[]' | key '[' int ']'

Examples::

    "keys[]"                  -> the list at .keys
    "findings[].severity"     -> severity of every finding
    "metadata.scanner"        -> a scalar
    "findings[0].id"          -> id of the first finding

## Class `PathError`

Raised when a path is malformed or cannot be resolved.

## Function `compile_path`

Parse ``path`` into segments, raising on malformed input.

Parsing is separated from evaluation so a plan's paths can be checked at
validation time, before any tool runs.

`compile_path(path: str) -> List[tuple[str, str, int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | A dotted path, e.g. ``"findings[].severity"``. |

Returns: `List[tuple[str, str, int]]` — A list of ``(key, mode, index)`` triples where ``mode`` is one of ``"get"``, ``"flatten"`` or ``"index"``.

Raises:

- `PathError` — If the path is empty or a segment is malformed.

## Function `render_key`

Expand ``{index}``, ``{item}`` and ``{item.<field>}`` in a key template.

Used for ``PlanNode.store_as`` under ``for_each``. Anything not matching a
known variable is left untouched, so a literal brace in a key is
preserved rather than silently mangled.

`render_key(template: str, *, item: Any, index: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `template` | `str` |  | The key template, e.g. ``"report_{item.id}"``. |
| `item` | `Any` |  | The current item. |
| `index` | `int` |  | The current zero-based position. |

Returns: `str` — The expanded key.

Raises:

- `PathError` — If an ``{item.<field>}`` reference does not resolve.

## Function `select`

Resolve ``path`` against ``data``.

A path containing ``[]`` always yields a list (flattened one level per
marker); a path without one yields a single value. Missing keys resolve to
``default`` rather than raising, so a facet spec that does not match a
particular payload degrades to a missing facet instead of failing the run.

`select(data: Any, path: str | None, *, default: Any = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  | The payload to read. |
| `path` | `str \| None` |  | A dotted path, or ``None`` to return ``data`` unchanged. |
| `default` | `Any` | `None` | Value returned when the path does not resolve. |

Returns: `Any` — The selected value, a list when the path flattens, or ``default``.

Raises:

- `PathError` — If the path is malformed.
