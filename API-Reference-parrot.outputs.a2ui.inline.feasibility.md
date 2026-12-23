# parrot.outputs.a2ui.inline.feasibility

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/inline/feasibility.py)

Per-component data-feasibility checks for the inline emitter (FEAT-755).

A schema-valid config can still be unrenderable — a KPICard with no scalar value, a
Timeline with no events. The emitter runs these checks after parsing and degrades
instead of emitting an empty-looking card. Emitter-local by design: no
``CapabilityRegistry`` coupling (the rev-1 layer-1 hook was never built).

Pure module: no parrot imports, no pandas. ``frame`` is duck-tested only.

## Class `FeasibilityResult`

Outcome of a feasibility check; ``reason`` is a fixed code when infeasible.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `feasible` | `bool` |  |
| `reason` | `Optional[str]` |  |

## Function `check_feasibility`

Run ``component``'s feasibility rule against ``config``.

An unknown component is feasible — schema validation decides for it, which keeps
this module closed to edits when FEAT-753/754 register new components.

Never raises: a malformed ``config`` yields an infeasible result, not an exception.

`check_feasibility(component: str, config: Mapping[str, Any], frame: Any | None) -> FeasibilityResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `str` |  | Catalog component name. |
| `config` | `Mapping[str, Any]` |  | Parsed component config. |
| `frame` | `Any \| None` |  | Optional data frame, duck-tested only. |

Returns: `FeasibilityResult` — The feasibility result.
