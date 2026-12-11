# parrot.memory.dynamics.grade

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/memory/dynamics/grade.py)

Grade selection after trusted evidence and attribution admission.

## Attribute `Attribution`

## Alias `Grade`

Re-exported from [`parrot.memory.dynamics.models.Grade`](API-Reference-parrot.memory.dynamics.models).

## Alias `ReviewSignal`

Re-exported from [`parrot.memory.dynamics.models.ReviewSignal`](API-Reference-parrot.memory.dynamics.models).

## Function `select_grade`

Choose AGAIN/EASY/HARD/GOOD in contract order, or no review.

The caller has already admitted the scope, the final exposure and the outcome evidence. This function
only orders the grade rules; it never reads a store and never trusts a model-provided grade.

`select_grade(signal: ReviewSignal, *, attribution: Attribution | None, memory_error_signature: str | None, verified_recovery: bool) -> Grade | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `signal` | `ReviewSignal` |  | Verified outcome evidence for one attempt. |
| `attribution` | `Attribution \| None` |  | How the memory was attributed to the outcome. ``"cited"`` is an explicit validated citation, ``"overlap"`` is the opt-in heuristic, and ``None`` means the memory was not attributed. |
| `memory_error_signature` | `str \| None` |  | Error signature recorded on the memory under review, if any. |
| `verified_recovery` | `bool` |  | Whether attribution verified a structural link between this memory and the recovery artifacts of the outcome. |

Returns: `Grade | None` — The selected grade, or ``None`` when the outcome earns no review.
