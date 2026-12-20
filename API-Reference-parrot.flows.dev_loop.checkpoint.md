# parrot.flows.dev_loop.checkpoint

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/checkpoint.py)

Dev Workflow Recovery Adapter — DevCheckpointCoordinator (spec §3 Module 3).

Implements the dev-workflow-specific glue between the generic checkpoint
engine (``bots/flows/core/checkpoint``, TASK-2622..2624) and the explicit-edge
graphs built by ``dev_loop``/``dev_flow``:

* A stable, namespaced checkpoint identity — ``"<workflow>/<run_id>"`` —
  inside the existing ``flowckpt:{flow_id}:*`` Redis key family (the slash
  never collides with the store's colon-delimited key parsing).
* A deterministic SHA-256 input fingerprint over the normalized brief,
  repository identity, and routing-relevant execution policy, carried as
  ``CheckpointInputMetadata`` (TASK-2623) and checked on every resume
  attempt (spec §2 step 2).
* Fresh-vs-resume selection: a checkpoint miss builds a new checkpoint-
  enabled flow via the caller's factory; a hit resumes it through
  ``AgentsFlow.resume(flow_factory=..., seed_context=..., expected_input=...)``
  (TASK-2622/2623), never ``from_definition()``.
* Shared-state projection: the allowlisted checkpoint_shared_data
  projector used on the WRITE side (``project_shared_data``, passed as
  ``AgentsFlow(checkpoint_shared_data=...)``), and the matching decode-and-
  restore step used on the READ side after a successful resume
  (``_restore_shared_data``) — never the full live ``shared_data`` mapping,
  which may hold a ``SessionHost``, dispatchers, or toolkits.
* Recovered-artifact validation: a restored ``research_output``/
  ``planner_output`` worktree must still be registered on the expected
  branch, and the spec/task-index files it references must exist.
* Structured recovery events/logs (spec §5): ``cache_miss``,
  ``checkpoint_committed``, ``resume_started``, ``node_restored``,
  ``node_rerun``, ``artifact_validation_failure``, ``fingerprint_mismatch``,
  ``lease_conflict``, ``checkpoint_persistence_failure``.

Wiring this coordinator into ``dev_loop``/``dev_flow``'s actual flow
construction and runner (per-run flow factories, registering the dev-loop
result types with ``register_checkpoint_type()``) is TASK-2626/2627 — this
module is deliberately self-contained and does not import or modify
``dev_loop/flow.py`` or ``dev_loop/runner.py``.

``flow_factory`` contract (spec §2 New Public Interfaces uses the loose
``Callable[..., AgentsFlow]``; this module pins it down): a callable
``(definition: FlowDefinition | None) -> AgentsFlow`` that always builds
the SAME programmatic explicit-edge graph — via ``add_node``/``add_edge``,
never ``from_definition()`` — with ``checkpoint=True``,
``checkpoint_required=True``, and a ``checkpoint_store``/
``checkpoint_shared_data`` already bound by the caller (TASK-2626/2627).
This exactly matches ``AgentsFlow.resume()``'s own calling convention
(``flow_factory(checkpoint.definition)``), so the SAME closure passed to
``DevCheckpointCoordinator.prepare()`` is also handed straight through to
``resume()`` unmodified. The factory cannot know this run's stable
``flow_id`` or its computed ``CheckpointInputMetadata`` in advance (the
coordinator computes the fingerprint); ``prepare()`` therefore binds both
onto the freshly-built flow directly (``flow.flow_id``,
``flow._checkpoint_input_arg``) before returning it — both are read
lazily by ``AgentsFlow._ensure_checkpointer()``, only when the first
checkpoint is about to be built, so setting them post-construction (before
any ``run_flow()`` call) is safe and has no other side effect.

## Alias `AgentsFlow`

Re-exported from [`parrot.bots.flows.AgentsFlow`](API-Reference-parrot.bots.flows).

## Alias `CheckpointFingerprintMismatchError`

Re-exported from [`parrot.bots.flows.core.checkpoint.CheckpointFingerprintMismatchError`](API-Reference-parrot.bots.flows.core.checkpoint).

## Alias `CheckpointInputMetadata`

Re-exported from [`parrot.bots.flows.core.checkpoint.CheckpointInputMetadata`](API-Reference-parrot.bots.flows.core.checkpoint).

## Alias `CheckpointPersistenceError`

Re-exported from [`parrot.bots.flows.core.checkpoint.CheckpointPersistenceError`](API-Reference-parrot.bots.flows.core.checkpoint).

## Alias `CheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.CheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint).

## Class `DevCheckpointCoordinator`

Dev workflow recovery adapter (spec §3 Module 3).

One instance is shared across runs of the same workflow; it carries no
per-run mutable state beyond the resolved checkpoint stores. See the
module docstring for the ``flow_factory`` contract and the shared-data
projection/restoration split.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any \| None` | `None` | Ephemeral ``CheckpointStore`` name/instance/None (env fallback) — resolved via ``get_checkpoint_store()``. |
| `durable_store` | `Any \| None` | `None` | Durable ``CheckpointStore`` name/instance/None. Checked first when given, mirroring ``AgentsFlow.resume()``. |

### Method `DevCheckpointCoordinator.emit_recovery_event`

Log one structured recovery event.

Public so callers outside ``prepare()``'s own control flow
(TASK-2626/2627's per-run flow wiring, e.g. from an
``on_node_event`` hook) can emit the events ``prepare()`` itself
has no visibility into — ``checkpoint_committed`` (a mid-run
required-barrier success) and ``node_rerun`` (the scheduler
re-executing an incomplete frontier node) — through the same
structured shape as the ones ``prepare()`` emits directly
(``cache_miss``, ``resume_started``, ``node_restored``,
``fingerprint_mismatch``, ``lease_conflict``,
``artifact_validation_failure``, ``checkpoint_persistence_failure``).

`emit_recovery_event(event: str, **payload: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `str` |  | One of the spec §5 recovery event kinds. |
| `**payload` | `Any` | `{}` | Event-specific structured fields (``flow_id``, ``workflow``, ``run_id``, ...). |

### Method `DevCheckpointCoordinator.prepare`

Select fresh vs. resumed execution for one dev-workflow run.

See the module docstring for the ``flow_factory`` contract.

`prepare(*, workflow: Literal['dev-loop', 'dev-flow'], run_id: str, brief: BaseModel, live_context: FlowContext, flow_factory: Callable[[FlowDefinition | None], AgentsFlow], execution_policy: dict[str, Any]) -> tuple[AgentsFlow, Literal['fresh', 'resumed']]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `workflow` | `Literal['dev-loop', 'dev-flow']` |  | ``"dev-loop"`` or ``"dev-flow"``. |
| `run_id` | `str` |  | The caller's stable run identity. A generated new id is intentionally always a cache miss (spec §8 OQ1). |
| `brief` | `BaseModel` |  | The run's input brief, fingerprinted alongside ``execution_policy``. |
| `live_context` | `FlowContext` |  | The caller's fresh, live ``FlowContext`` (already bound to a fresh ``SessionHost``, dispatchers, trace context for THIS process) — seeded in place on resume, never replaced. |
| `flow_factory` | `Callable[[FlowDefinition \| None], AgentsFlow]` |  | ``(definition) -> AgentsFlow``. See module docstring. |
| `execution_policy` | `dict[str, Any]` |  | Routing-relevant policy dict fingerprinted alongside the brief. May include ``"repository"`` and ``"document_identity"`` string keys, read here for the fingerprint (both default to ``""`` when absent). |

Returns: `tuple[AgentsFlow, Literal['fresh', 'resumed']]` — ``(flow, "fresh")`` on a cache miss, or ``(flow, "resumed")`` after a successful resume with ``live_context`` seeded and validated.

Raises:

- `CheckpointFingerprintMismatchError` — If a checkpoint exists for
``run_id`` but its recorded input no longer matches.
- `FlowLockedError` — If another process already holds the resume
lease for this flow identity.
- `RecoveredArtifactError` — If a resumed run's worktree/spec/task
artifacts are missing, unregistered, on the wrong branch,
or otherwise invalid.
- `CheckpointPersistenceError` — If the initial checkpoint lookup
itself fails (e.g. Redis unavailable).

## Alias `DevelopmentOutput`

Re-exported from [`parrot.flows.dev_loop.models.DevelopmentOutput`](API-Reference-parrot.flows.dev_loop.models).

## Alias `FlowCheckpoint`

Re-exported from [`parrot.bots.flows.core.checkpoint.FlowCheckpoint`](API-Reference-parrot.bots.flows.core.checkpoint).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.FlowContext`](API-Reference-parrot.bots.flows).

## Alias `FlowDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.FlowDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `FlowLockedError`

Re-exported from [`parrot.bots.flows.core.checkpoint.FlowLockedError`](API-Reference-parrot.bots.flows.core.checkpoint).

## Alias `FlowStateSerializer`

Re-exported from [`parrot.bots.flows.core.checkpoint.FlowStateSerializer`](API-Reference-parrot.bots.flows.core.checkpoint).

## Alias `PlannerOutput`

Re-exported from [`parrot.flows.dev_loop.models.PlannerOutput`](API-Reference-parrot.flows.dev_loop.models).

## Class `RecoveredArtifactError`

A recovered checkpoint's referenced artifacts are invalid.

Raised when a restored ``research_output``/``planner_output``'s
worktree is missing, unregistered, or on the wrong branch, or when a
referenced spec/task-index file no longer exists on disk. Recovery
must fail explicitly rather than dispatch development/QA against
invalid state (spec §2 step 5).

## Alias `ResearchOutput`

Re-exported from [`parrot.flows.dev_loop.models.ResearchOutput`](API-Reference-parrot.flows.dev_loop.models).

## Attribute `TOPOLOGY_VERSION`

## Function `compute_input_fingerprint`

SHA-256 digest over deterministic JSON (spec §2).

Includes: workflow kind, topology version, the normalized brief
(``model_dump(mode="json")``), repository identity, routing-relevant
execution policy, and the referenced SDD document identity (feature/
document runs). Excludes timestamps, hostnames, trace ids, Redis
clients, dispatcher instances — anything volatile or live.

`compute_input_fingerprint(*, workflow: Literal['dev-loop', 'dev-flow'], brief: BaseModel, repository: str, execution_policy: dict[str, Any], document_identity: str = '') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `workflow` | `Literal['dev-loop', 'dev-flow']` |  | ``"dev-loop"`` or ``"dev-flow"``. |
| `brief` | `BaseModel` |  | The run's input brief (``WorkBrief``/``FeatureBrief``/...). |
| `repository` | `str` |  | Repository identity/base path this run operates on. |
| `execution_policy` | `dict[str, Any]` |  | Routing-relevant policy (QA/approval/pool settings, ...). Caller-defined shape; only its own keys/values participate in the digest, so an unrelated key never changes it — but adding a NEW routing-relevant key without updating existing callers is a behavior change for them (a previously stable fingerprint would now differ), so callers should keep this dict's shape stable across a deployment. |
| `document_identity` | `str` | `''` | Optional referenced SDD document identity (spec/proposal path) for feature/document-driven runs. ``""`` (default) for bug-triage runs, which reference no such document until ``ResearchNode`` creates one. |

Returns: `str` — Hex-encoded SHA-256 digest.

## Alias `get_checkpoint_store`

Re-exported from [`parrot.bots.flows.core.checkpoint.get_checkpoint_store`](API-Reference-parrot.bots.flows.core.checkpoint).

## Attribute `logger`

## Function `project_shared_data`

``checkpoint_shared_data`` projector (write side, spec §3 Module 3).

Returns only the allowlisted keys present in ``ctx.shared_data`` — the
dev workflows' typed results/briefs — never the full live mapping.
Passed as ``AgentsFlow(checkpoint_shared_data=project_shared_data)``
by the flow factory (TASK-2626/2627).

`project_shared_data(ctx: FlowContext) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The live ``FlowContext`` being checkpointed. |

Returns: `dict[str, Any]` — The allowlisted subset of ``ctx.shared_data``.
