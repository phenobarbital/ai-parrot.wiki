# parrot_tools.procedures.guided

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/procedures/guided.py)

Guided-mode helpers for procedure task plans (FEAT-601 M11).

## Alias `AssembledProcedure`

Re-exported from [`parrot_tools.procedures.assembly.AssembledProcedure`](API-Reference-parrot_tools.procedures.assembly).

## Attribute `logger`

## Function `record_completion`

Record one workflow-pattern episode after a guided procedure completes.

`record_completion(episodic: Any, *, namespace: Any, procedure: AssembledProcedure, user_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episodic` | `Any` |  |  |
| `namespace` | `Any` |  |  |
| `procedure` | `AssembledProcedure` |  |  |
| `user_id` | `str` |  |  |

## Function `task_steps_for`

Map ordered procedure steps to a linear task-memory plan.

`task_steps_for(procedure: AssembledProcedure) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure` | `AssembledProcedure` |  |  |

Returns: `list[dict[str, Any]]`
