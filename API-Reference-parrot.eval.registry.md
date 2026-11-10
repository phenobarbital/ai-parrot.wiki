# parrot.eval.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/eval/registry.py)

Lightweight decorator registries for evaluators and metrics.

FEAT-217 — Module 2. These registries are intentionally minimal: plain
``dict`` backed, import-cycle free (no dependency on the ABCs), and
independent from the bot-specific ``AgentRegistry``.

Usage::

    from parrot.eval.registry import register_evaluator, get_evaluator

    @register_evaluator("state_based")
    class StateBasedEvaluator(AbstractEvaluator):
        ...

    klass = get_evaluator("state_based")

## Function `get_evaluator`

Return the evaluator class registered under *name*.

`get_evaluator(name: str) -> type`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registry key used with ``@register_evaluator``. |

Returns: `type` — The registered class.

Raises:

- `KeyError` — If *name* has not been registered.

## Function `get_metric`

Return the metric class registered under *name*.

`get_metric(name: str) -> type`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registry key used with ``@register_metric``. |

Returns: `type` — The registered class.

Raises:

- `KeyError` — If *name* has not been registered.

## Function `list_evaluators`

Return a sorted list of all registered evaluator names.

`list_evaluators() -> list[str]`

Returns: `list[str]` — Sorted list of evaluator registry keys.

## Function `list_metrics`

Return a sorted list of all registered metric names.

`list_metrics() -> list[str]`

Returns: `list[str]` — Sorted list of metric registry keys.

## Attribute `logger`

## Function `register_evaluator`

Class decorator that registers an evaluator under *name*.

Example::

    @register_evaluator("state_based")
    class StateBasedEvaluator(AbstractEvaluator):
        ...

`register_evaluator(name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registry key.  Must be unique; a duplicate raises ``ValueError``. |

Raises:

- `ValueError` — If *name* is already registered.

## Function `register_metric`

Class decorator that registers a metric under *name*.

Example::

    @register_metric("state_match")
    class StateMatch(Metric):
        ...

`register_metric(name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registry key.  Must be unique; a duplicate raises ``ValueError``. |

Raises:

- `ValueError` — If *name* is already registered.
