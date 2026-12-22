# parrot.experts.grid.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/experts/grid/models.py)

Scope grid models (FEAT-890 M5).

## Class `ExpertStageConfig`

One stage of a scope.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `stage` | `str` |  | Stage name (unique within a grid). |
| `experts` | `list[str]` |  | Expert names taking part in the stage. |
| `mode` | `StageMode` |  | Dispatch mode. |
| `gate` | `GateSpec \| None` | `None` | Optional gate attached to the stage. |
| `synthesis` | `str \| None` | `None` | Optional synthesis instruction/name. |
| `strict` | `bool` | `False` | Whether failures are fatal. |
| `conductor` | `str \| None` | `None` | Conductor agent name (inline mode only). |

## Alias `GateSpec`

Re-exported from [`parrot.bots.flows.core.gates.GateSpec`](API-Reference-parrot.bots.flows.core.gates).

## Class `ScopeGrid`

A scope: an ordered list of expert stages.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `str` |  |  |
| `description` | `str` | `''` |  |
| `match` | `ScopeMatch \| None` | `None` |  |
| `stages` | `list[ExpertStageConfig]` |  |  |

## Class `ScopeGridError`

Scope grid error carrying a :class:`ScopeGridErrorCode`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `ScopeGridErrorCode` |  |  |
| `message` | `str` |  |  |

## Class `ScopeGridErrorCode`

Error codes raised while loading/compiling a scope grid.

## Class `ScopeMatch`

Selector matching a grid to projects/tags.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `projects` | `list[str]` |  |  |
| `tags` | `list[str]` |  |  |

## Attribute `StageMode`
