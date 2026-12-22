# parrot.flows.dev_loop.sdd_coder.views

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/views.py)

Compatible full responses and bounded, recoverable compact projections.

Spec `sdd/specs/sdd-execution-optimization.spec.md` (FEAT-584), module M3
("Vistas compactas compatibles", R2). `full` is the unmodified prior wire
contract. `compact` first persists the WHOLE payload as one immutable,
execution-scoped evidence artifact -- a reference is never handed out before
the snapshot it points to is durable (spec: "artefactos inmutables antes de
exponer refs") -- then returns a bounded (<=16 KiB) projection that never
drops a decision, an outcome, a reason or a blocker/pending id: oversized id
lists are paginated into their own recoverable artifact instead of being
silently truncated. A `retry_native` reservation's free text
(`coder_feedback`/`validation_verdict`/`experience_briefing`) is paged the
same way: published in full first, then replaced inline by a marker naming
its page -- never truncated, never emptied. The projector is purely
structural (keyed off the dumped field names), so it works for both
`CoderPlan` and `CoderJobView` payloads without importing either model.

## Attribute `COMPACT_VIEW_BUDGET_BYTES`

## Alias `ExecutionEvidenceStore`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.evidence.ExecutionEvidenceStore`](API-Reference-parrot.flows.dev_loop.sdd_coder.evidence).

## Attribute `logger`

## Function `project_response`

Preserve full data or publish detail before returning a compact snapshot.

`project_response(payload: BaseModel, *, mode: Literal['full', 'compact'], execution_id: str, store: ExecutionEvidenceStore) -> Dict[str, object]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `BaseModel` |  | The tool result model to project (`CoderPlan`/`CoderJobView`). |
| `mode` | `Literal['full', 'compact']` |  | `'full'` returns the existing `model_dump()` contract unmodified. `'compact'` projects it into a bounded, recoverable view. |
| `execution_id` | `str` |  | The execution `payload` belongs to; every artifact this call publishes in `compact` mode is scoped underneath it. |
| `store` | `ExecutionEvidenceStore` |  | The durable evidence store `compact` mode persists into. |

Returns: `Dict[str, object]` — A JSON-safe dict: the untouched full dump for `'full'`, or a compact, <=16 KiB one for `'compact'` -- always including `evidence_ref` (the full snapshot, recoverable via `coder_read_artifact`) and `required_pages_remaining` (any paginated id lists or retry texts, empty when none).
