# parrot.tools.working_memory.task_memory

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/tools/working_memory/task_memory/__init__.py)

Recoverable task memory for :class:`WorkingMemoryToolkit` (FEAT-538).

Working memory retains *named intermediate results*. It does not retain a
task's goal, constraints, plan, evidence, decisions or unresolved
failures as a recoverable unit — so after conversation compaction or a
process/REPL restart an agent cannot tell what is done, which result is
authoritative, or what is safe to run next. Mutable aliases are not
evidence of completed work.

This package adds that missing unit:

- **The journal is the source of truth**; ``TaskState`` is a pure,
  versioned reducer projection of it (D6). Replay never re-executes
  validators or tools.
- **Evidence is versioned.** Registering an artifact allocates
  ``artifact_id@version``; overwriting an alias moves the alias and
  increments the version, so older evidence stays valid and resolvable.
- **Attribution is turn-scoped and declared** (D3): ``declared``,
  ``plan``, ``none`` or ``ambiguous``. Attribution never completes a
  step, and a successful tool call is never evidence on its own.
- **Recall is bounded, deterministic and read-only** (D5). It appends no
  events, loads no data, and runs no tools.

Layout::

    models.py    domain models, enums, limits and typed errors
    config.py    opt-in TASK_MEMORY_* configuration

Every symbol re-exported here is leaf-safe: importing this package pulls
in stdlib, ``pydantic`` and ``orjson`` only, never a concrete backend,
``pandas`` or the toolkit itself. Concrete backends are imported lazily
by the components that need them.

.. warning::

   **Delivery A is not durable.** It provides in-process continuity.
   Durable multi-pod continuity — PostgreSQL, blob write-through, crash
   reconciliation, retention scheduling — arrives with Delivery B. Do
   not describe Delivery A as recoverable across a restart.

## Alias `Actor`

Re-exported from [`parrot.tools.working_memory.task_memory.models.Actor`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `AddConstraint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.AddConstraint`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `AddStep`

Re-exported from [`parrot.tools.working_memory.task_memory.models.AddStep`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ArtifactAvailability`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ArtifactAvailability`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ArtifactDescriptor`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ArtifactDescriptor`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ArtifactKind`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ArtifactKind`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ArtifactPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ArtifactPayload`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `Attribution`

Re-exported from [`parrot.tools.working_memory.task_memory.models.Attribution`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `CallOutcome`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CallOutcome`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `CompletionMode`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CompletionMode`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `CompletionPolicy`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CompletionPolicy`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `CompletionSource`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CompletionSource`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `Constraint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.Constraint`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `CursorError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CursorError`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `DEFAULT_REDACTED_KEYS`

Re-exported from [`parrot.tools.working_memory.task_memory.config.DEFAULT_REDACTED_KEYS`](ref:parrot.tools.working_memory.task_memory.config).

## Alias `DeactivateConstraint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.DeactivateConstraint`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `Decision`

Re-exported from [`parrot.tools.working_memory.task_memory.models.Decision`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `DecisionPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.DecisionPayload`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `DegradedPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.DegradedPayload`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `EventType`

Re-exported from [`parrot.tools.working_memory.task_memory.models.EventType`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `EvidenceRef`

Re-exported from [`parrot.tools.working_memory.task_memory.models.EvidenceRef`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `InitialStepSpec`

Re-exported from [`parrot.tools.working_memory.task_memory.models.InitialStepSpec`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `InvocationRecord`

Re-exported from [`parrot.tools.working_memory.task_memory.models.InvocationRecord`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `JournalEvent`

Re-exported from [`parrot.tools.working_memory.task_memory.models.JournalEvent`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `LimitExceeded`

Re-exported from [`parrot.tools.working_memory.task_memory.models.LimitExceeded`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `Limits`

Re-exported from [`parrot.tools.working_memory.task_memory.models.Limits`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `MIB`

Re-exported from [`parrot.tools.working_memory.task_memory.config.MIB`](ref:parrot.tools.working_memory.task_memory.config).

## Alias `PlanChange`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanChange`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `PlanChanges`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanChanges`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `PlanConstraintSpec`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanConstraintSpec`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `PlanStepPatch`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanStepPatch`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `PlanStepSpec`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanStepSpec`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `PlanUpdatePayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanUpdatePayload`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `PlanValidationError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanValidationError`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ReducerError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ReducerError`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ReplBinding`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ReplBinding`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ResumeHint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ResumeHint`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ResumeHintPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ResumeHintPayload`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `RetentionPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.RetentionPayload`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `RevisionConflict`

Re-exported from [`parrot.tools.working_memory.task_memory.models.RevisionConflict`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `SCHEMA_VERSION`

Re-exported from [`parrot.tools.working_memory.task_memory.models.SCHEMA_VERSION`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ScopeViolation`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ScopeViolation`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `SetPlanComplete`

Re-exported from [`parrot.tools.working_memory.task_memory.models.SetPlanComplete`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `StepPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.StepPayload`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `StepStatus`

Re-exported from [`parrot.tools.working_memory.task_memory.models.StepStatus`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `SupersedeStep`

Re-exported from [`parrot.tools.working_memory.task_memory.models.SupersedeStep`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `TaskContext`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskContext`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `TaskLifecyclePayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskLifecyclePayload`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `TaskMemoryConfig`

Re-exported from [`parrot.tools.working_memory.task_memory.config.TaskMemoryConfig`](ref:parrot.tools.working_memory.task_memory.config).

## Alias `TaskMemoryError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskMemoryError`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `TaskMemoryUnavailable`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskMemoryUnavailable`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `TaskScope`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskScope`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `TaskState`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskState`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `TaskStatus`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskStatus`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `TaskStep`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskStep`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `ToolCallPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ToolCallPayload`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `UnknownValidatorError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.UnknownValidatorError`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `UpdateConstraint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.UpdateConstraint`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `UpdateStep`

Re-exported from [`parrot.tools.working_memory.task_memory.models.UpdateStep`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `new_id`

Re-exported from [`parrot.tools.working_memory.task_memory.models.new_id`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `serialized_bytes`

Re-exported from [`parrot.tools.working_memory.task_memory.models.serialized_bytes`](ref:parrot.tools.working_memory.task_memory.models).

## Alias `utc_now`

Re-exported from [`parrot.tools.working_memory.task_memory.models.utc_now`](ref:parrot.tools.working_memory.task_memory.models).
