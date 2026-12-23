# parrot.flows.dev_loop.sdd_coder.evidence

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/evidence.py)

Durable execution evidence with atomic publication and confined reads.

Spec `sdd/specs/sdd-execution-optimization.spec.md` (FEAT-584), module M2
(evidence/events, R3). Evidence is persisted OUTSIDE any worktree, under a
root already validated by `telemetry.resolve_durable_root` (this module
only reuses an already-resolved `root`; it never resolves one itself), so
the record survives `git worktree remove` (spec AC7).

Two artifact kinds live under one execution's directory:

- ``executions/<execution_id>/events.jsonl`` — append-only, one canonical
  JSON line per `WorkflowEvent`, deduplicated by `event_id`. A crash mid
  write leaves at most one incomplete trailing line, which the next append
  repairs away before writing; corruption anywhere else in the file blocks
  reliable reading instead of being silently skipped.
- ``executions/<execution_id>/artifacts/<sha256>.json`` — content-addressed
  snapshots published via `put_artifact`, immutable once written and
  published only via a temp-file-then-`os.replace` swap so a reader never
  observes a partial file.

Writers are serialized both within one process (an `asyncio.Lock` per
execution) and across processes (a blocking `fcntl.flock` on a sibling lock
file), because multiple sdd-coder attempts/executions can run concurrently
against the same durable root (spec R3: "concurrencia de executions").
`read_artifact` only ever resolves paths that are structurally confined to
one execution's `artifacts/` directory (a validated sha256-hex filename,
never a symlink), so `artifact_id`/`execution_id` are never caller-
controlled filesystem paths (spec AC4).

## Attribute `ATTEMPT_UID_PATTERN`

Type: `str`

## Class `EvidenceConflictError`

Raised when an `event_id` is re-appended with different content.

## Class `EvidenceCorruptionError`

Raised when the durable store contains unreadable interior data.

Never raised for a truncated trailing line — that is a crash tail and
is repaired transparently. Raised for anything else: invalid JSON or
invalid UTF-8 anywhere but the last line, or a `<sha>.json` artifact
whose filename hash does not match its own content.

## Alias `EvidenceRef`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.optimization_models.EvidenceRef`](API-Reference-parrot.flows.dev_loop.sdd_coder.optimization_models).

## Class `ExecutionEvidenceStore`

Store immutable evidence outside worktrees, keyed by execution UUID.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

### Method `ExecutionEvidenceStore.append_event`

Append once per event_id; reject conflicting content and corruption.

`append_event(event: WorkflowEvent) -> EvidenceRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `WorkflowEvent` |  |  |

Returns: `EvidenceRef`

### Method `ExecutionEvidenceStore.put_artifact`

Publish canonical JSON and its hash only after durable persistence.

`put_artifact(execution_id: str, payload: BaseModel) -> EvidenceRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execution_id` | `str` |  |  |
| `payload` | `BaseModel` |  |  |

Returns: `EvidenceRef`

### Method `ExecutionEvidenceStore.read_artifact`

Return a bounded UTF-8 page with stable cursor and full snapshot hash.

`read_artifact(execution_id: str, artifact_id: str, offset: int = 0, limit: int = 8192) -> dict[str, object]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execution_id` | `str` |  |  |
| `artifact_id` | `str` |  |  |
| `offset` | `int` | `0` |  |
| `limit` | `int` | `8192` |  |

Returns: `dict[str, object]`

### Method `ExecutionEvidenceStore.record_attempt_identity`

Persist immutable engine-issued attempt attribution.

`record_attempt_identity(*, attempt_uid: str, feature_id: str, worktree: str, task_id: str, backend: str, model: str, execution_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |
| `feature_id` | `str` |  |  |
| `worktree` | `str` |  |  |
| `task_id` | `str` |  |  |
| `backend` | `str` |  |  |
| `model` | `str` |  |  |
| `execution_id` | `str` |  |  |

### Method `ExecutionEvidenceStore.read_attempt_identity`

Load a validated durable attribution record by UID.

`read_attempt_identity(attempt_uid: str) -> dict[str, str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |

Returns: `dict[str, str] | None`

## Attribute `MAX_READ_LIMIT`

Type: `int`

## Alias `WorkflowEvent`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.optimization_models.WorkflowEvent`](API-Reference-parrot.flows.dev_loop.sdd_coder.optimization_models).

## Attribute `logger`
