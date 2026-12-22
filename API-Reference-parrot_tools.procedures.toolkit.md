# parrot_tools.procedures.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/procedures/toolkit.py)

Procedures toolkit — every action is authorized before it runs (FEAT-601 M11).

## Alias `AssembledProcedure`

Re-exported from [`parrot_tools.procedures.assembly.AssembledProcedure`](API-Reference-parrot_tools.procedures.assembly).

## Alias `AuthorizationDenied`

Re-exported from [`parrot_tools.procedures.retrieval.AuthorizationDenied`](API-Reference-parrot_tools.procedures.retrieval).

## Alias `Clarification`

Re-exported from [`parrot_tools.procedures.retrieval.Clarification`](API-Reference-parrot_tools.procedures.retrieval).

## Attribute `GUIDED_TOOLS`

Type: `tuple[str, ...]`

## Attribute `MAX_ROWS`

## Alias `PatternPlan`

Re-exported from [`parrot_tools.procedures.retrieval.PatternPlan`](API-Reference-parrot_tools.procedures.retrieval).

## Alias `ProceduresAnswerService`

Re-exported from [`parrot_tools.procedures.service.ProceduresAnswerService`](API-Reference-parrot_tools.procedures.service).

## Class `ProceduresToolkit`

Read assembly procedures, guide technicians, and curate technician tips.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `ProceduresAnswerService` |  |  |
| `request_context` | `RequestContext` |  |  |
| `library` | `Any \| None` | `None` |  |
| `task_memory` | `Any \| None` | `None` |  |
| `episodic` | `Any \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `tool_prefix` | `str` |  |
| `confirming_tools` | `frozenset` |  |
| `exclude_tools` | `tuple[str, ...]` |  |

### Method `ProceduresToolkit.find_procedure`

Find a procedure without guessing when multiple candidates match.

`find_procedure(query: str, equipment: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `equipment` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.get_steps`

Return the released ordered steps for one procedure.

`get_steps(procedure_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.get_step`

Return one released procedure step with its safety context.

`get_step(procedure_id: str, order: int) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure_id` | `str` |  |  |
| `order` | `int` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.prerequisites`

Return the released parts, tools, and hazards needed before starting.

`prerequisites(procedure_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.media_for_step`

Return bounded media metadata for a procedure step.

`media_for_step(step_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.tips_for_step`

Return active, non-orphaned tips associated with one step.

`tips_for_step(step_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.related_equipment`

Return equipment sharing a module with the supplied equipment.

`related_equipment(equipment_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `equipment_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.find_part`

Resolve an exploded-view callout to its manual part.

`find_part(media_id: str, callout: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `media_id` | `str` |  |  |
| `callout` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.set_equipment_serial`

Validate and retain the current equipment serial in trusted request context.

`set_equipment_serial(serial: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `serial` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.add_tip`

Attach a technician-authored tip to a procedure step.

`add_tip(step_id: str, text: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_id` | `str` |  |  |
| `text` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.retire_tip`

Retire a tip as a curator-only action.

`retire_tip(tip_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tip_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.verification_queue`

Return a bounded curator verification queue.

`verification_queue(limit: int = 20) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `20` |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.verify_procedure`

Mark one procedure verified as a curator-only operation.

`verify_procedure(procedure_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.start_guided`

Start a durable, linear guided task for a released procedure.

`start_guided(procedure_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.next_step`

Return the next pending guided step and persist a resume hint.

`next_step(task_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.mark_done`

Complete one procedure step with synthetic revision-pinned evidence.

`mark_done(task_id: str, step_id: str, note: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `step_id` | `str` |  |  |
| `note` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `ProceduresToolkit.resume_guided`

Resume the task-memory selected guided procedure without guessing.

`resume_guided() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Alias `RequestContext`

Re-exported from [`parrot_tools.procedures.retrieval.RequestContext`](API-Reference-parrot_tools.procedures.retrieval).

## Attribute `logger`

## Alias `record_completion`

Re-exported from [`parrot_tools.procedures.guided.record_completion`](API-Reference-parrot_tools.procedures.guided).

## Alias `task_steps_for`

Re-exported from [`parrot_tools.procedures.guided.task_steps_for`](API-Reference-parrot_tools.procedures.guided).
