# parrot_tools.procedures.assembly

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/procedures/assembly.py)

Pure, deterministic assembly of one procedure answer (FEAT-601 M10).

No I/O and no model: traversal rows plus the selected card revision fully
determine the output. Gaps are recorded rather than filled.

## Class `AssembledProcedure`

Everything a procedure answer may release, plus recorded gaps.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure` | `ProcedureView` |  |  |
| `steps` | `list[StepView]` |  |  |
| `prerequisites` | `Prerequisites` |  |  |
| `hazards` | `list[HazardView]` |  |  |
| `media` | `list[MediaView]` |  |  |
| `tips` | `list[TipView]` |  |  |
| `citations` | `list[ProcedureCitation]` |  |  |
| `revision` | `ManualVersion` |  |  |
| `missing_required` | `list[str]` |  |  |
| `unsupported_fields` | `list[str]` |  |  |
| `filtered_by_serial` | `list[str]` |  |  |
| `needs_serial` | `bool` | `False` |  |

## Alias `RequestContext`

Re-exported from [`parrot_tools.procedures.retrieval.RequestContext`](API-Reference-parrot_tools.procedures.retrieval).

## Alias `RetrievalResult`

Re-exported from [`parrot_tools.procedures.retrieval.RetrievalResult`](API-Reference-parrot_tools.procedures.retrieval).

## Function `assemble_procedure`

Assemble one revision's deterministic procedure representation.

`assemble_procedure(result: RetrievalResult, *, kind: ProcedureAnswerKind, step_order: int | None = None, include_tips: bool = True, context: Optional[RequestContext] = None) -> AssembledProcedure`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `RetrievalResult` |  | Traversal output for exactly one selected card revision. |
| `kind` | `ProcedureAnswerKind` |  | Requested answer kind. |
| `step_order` | `int \| None` | `None` | Requested order when assembling a single step. |
| `include_tips` | `bool` | `True` | Whether eligible technician tips are included. |
| `context` | `Optional[RequestContext]` | `None` | Trusted equipment model and serial, if available. |

Returns: `AssembledProcedure` — The assembly and every detected release gap.

Raises:

- `ValueError` — If no selected manual/revision or procedure is available.

## Attribute `logger`
