# parrot.knowledge.wiki.procedure.operations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/procedure/operations.py)

Transport-neutral procedure operations (FEAT-891).

## Alias `INDEX_FILE`

Re-exported from [`parrot.knowledge.wiki.procedure.models.INDEX_FILE`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Alias `OperationResult`

Re-exported from [`parrot.knowledge.wiki.operations.OperationResult`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `PLANE_DIR`

Re-exported from [`parrot.knowledge.wiki.procedure.models.PLANE_DIR`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Attribute `PROCEDURE_NEXT_DESCRIPTION`

## Class `ProcedureNextInput`

Arguments for ``wiki_procedure_next``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feature` | `str \| None` | `None` | Feature slug or FEAT id; default: from the current branch. |
| `task` | `str \| None` | `None` | Task id, e.g. TASK-123. |

## Function `op_procedure_next`

Resolve the next valid procedure step(s) for ``context['root']`` with local probes only.

Never raises: any failure while loading the plane or resolving is returned as an ``is_error`` result.

`op_procedure_next(store: Any, params: ProcedureNextInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
| `params` | `ProcedureNextInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `procedure_plane_available`

True when ``<shared-root>/.parrot/procedure/procedures.json`` exists for ``root``.

`procedure_plane_available(root: Path | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` |  |  |

Returns: `bool`

## Alias `project`

Re-exported from [`parrot.knowledge.wiki.project`](API-Reference-parrot.knowledge.wiki).
