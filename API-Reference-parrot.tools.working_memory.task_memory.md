# parrot.tools.working_memory.task_memory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/working_memory/task_memory/__init__.py)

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

Re-exported from [`parrot.tools.working_memory.task_memory.models.Actor`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `AddConstraint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.AddConstraint`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `AddStep`

Re-exported from [`parrot.tools.working_memory.task_memory.models.AddStep`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ArtifactAvailability`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ArtifactAvailability`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ArtifactDescriptor`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ArtifactDescriptor`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ArtifactKind`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ArtifactKind`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ArtifactPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ArtifactPayload`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `Attribution`

Re-exported from [`parrot.tools.working_memory.task_memory.models.Attribution`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `CallOutcome`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CallOutcome`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `CompletionMode`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CompletionMode`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `CompletionPolicy`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CompletionPolicy`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `CompletionSource`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CompletionSource`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `Constraint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.Constraint`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `CursorError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.CursorError`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `DEFAULT_REDACTED_KEYS`

Re-exported from [`parrot.tools.working_memory.task_memory.config.DEFAULT_REDACTED_KEYS`](API-Reference-parrot.tools.working_memory.task_memory.config).

## Alias `DeactivateConstraint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.DeactivateConstraint`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `Decision`

Re-exported from [`parrot.tools.working_memory.task_memory.models.Decision`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `DecisionPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.DecisionPayload`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `DegradedPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.DegradedPayload`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `EventType`

Re-exported from [`parrot.tools.working_memory.task_memory.models.EventType`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `EvidenceRef`

Re-exported from [`parrot.tools.working_memory.task_memory.models.EvidenceRef`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `InitialStepSpec`

Re-exported from [`parrot.tools.working_memory.task_memory.models.InitialStepSpec`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `InvocationRecord`

Re-exported from [`parrot.tools.working_memory.task_memory.models.InvocationRecord`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `JournalEvent`

Re-exported from [`parrot.tools.working_memory.task_memory.models.JournalEvent`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `LimitExceeded`

Re-exported from [`parrot.tools.working_memory.task_memory.models.LimitExceeded`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `Limits`

Re-exported from [`parrot.tools.working_memory.task_memory.models.Limits`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `MIB`

Re-exported from [`parrot.tools.working_memory.task_memory.config.MIB`](API-Reference-parrot.tools.working_memory.task_memory.config).

## Alias `PlanChange`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanChange`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `PlanChanges`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanChanges`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `PlanConstraintSpec`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanConstraintSpec`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `PlanStepPatch`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanStepPatch`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `PlanStepSpec`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanStepSpec`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `PlanUpdatePayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanUpdatePayload`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `PlanValidationError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.PlanValidationError`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ReducerError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ReducerError`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ReplBinding`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ReplBinding`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ResumeHint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ResumeHint`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ResumeHintPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ResumeHintPayload`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `RetentionPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.RetentionPayload`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `RevisionConflict`

Re-exported from [`parrot.tools.working_memory.task_memory.models.RevisionConflict`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `SCHEMA_VERSION`

Re-exported from [`parrot.tools.working_memory.task_memory.models.SCHEMA_VERSION`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ScopeViolation`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ScopeViolation`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `SetPlanComplete`

Re-exported from [`parrot.tools.working_memory.task_memory.models.SetPlanComplete`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `StepPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.StepPayload`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `StepStatus`

Re-exported from [`parrot.tools.working_memory.task_memory.models.StepStatus`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `SupersedeStep`

Re-exported from [`parrot.tools.working_memory.task_memory.models.SupersedeStep`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `TaskContext`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskContext`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `TaskLifecyclePayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskLifecyclePayload`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `TaskMemoryConfig`

Re-exported from [`parrot.tools.working_memory.task_memory.config.TaskMemoryConfig`](API-Reference-parrot.tools.working_memory.task_memory.config).

## Alias `TaskMemoryError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskMemoryError`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `TaskMemoryUnavailable`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskMemoryUnavailable`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `TaskScope`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskScope`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `TaskState`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskState`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `TaskStatus`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskStatus`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `TaskStep`

Re-exported from [`parrot.tools.working_memory.task_memory.models.TaskStep`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `ToolCallPayload`

Re-exported from [`parrot.tools.working_memory.task_memory.models.ToolCallPayload`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `UnknownValidatorError`

Re-exported from [`parrot.tools.working_memory.task_memory.models.UnknownValidatorError`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `UpdateConstraint`

Re-exported from [`parrot.tools.working_memory.task_memory.models.UpdateConstraint`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `UpdateStep`

Re-exported from [`parrot.tools.working_memory.task_memory.models.UpdateStep`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `new_id`

Re-exported from [`parrot.tools.working_memory.task_memory.models.new_id`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `serialized_bytes`

Re-exported from [`parrot.tools.working_memory.task_memory.models.serialized_bytes`](API-Reference-parrot.tools.working_memory.task_memory.models).

## Alias `utc_now`

Re-exported from [`parrot.tools.working_memory.task_memory.models.utc_now`](API-Reference-parrot.tools.working_memory.task_memory.models).
