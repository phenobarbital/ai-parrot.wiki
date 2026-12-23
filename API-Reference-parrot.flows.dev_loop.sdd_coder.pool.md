# parrot.flows.dev_loop.sdd_coder.pool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/pool.py)

Execution pool runtime with private state, reservations and suspensions (FEAT-559 M2).

Each execution owns its effective seats, assigner, generation counter, cached
plan, active attempt reservations and local suspensions. Server startup must
not perform a model probe before the execution's ledger exclusions are known.

## Alias `ChunkAssigner`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.ChunkAssigner`](API-Reference-parrot.flows.dev_loop.sdd_coder.roster).

## Alias `CoderSuspensionStore`

Re-exported from [`parrot.knowledge.wiki.ledger.coder_suspensions.CoderSuspensionStore`](API-Reference-parrot.knowledge.wiki.ledger.coder_suspensions).

## Alias `ComplexityAssessment`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityAssessment`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `ComplexityPolicy`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityPolicy`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Class `ExecutionPool`

Per-execution runtime, condition, reservations and views.

Bound immutably to `(execution_id, feature_id, worktree_path)` for its
whole lifetime. Owns one `asyncio.Condition` for admission coordination;
never shares mutable state (seats, rotation, exclusions, cached plan)
with any other pool instance.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execution_id` | `str` |  | Caller-generated UUID identifying this execution. |
| `feature_id` | `str` |  | Feature this execution operates on. |
| `worktree_path` | `str` |  | Absolute path to the canonical feature worktree. |
| `roster` | `RosterConfig` |  | Original roster configuration (read-only; never mutated). |
| `seats` | `List[RosterSeat]` |  | Effective seats after probing -- this pool copies the list, it never mutates the caller's. |
| `suspension_store` | `CoderSuspensionStore` |  | Durable suspension history store. |
| `initial_exclusions` | `List[ModelKey]` |  | Models already suspended (from durable history) before this execution began; immutable for this execution's lifetime -- only `suspend()` adds further, execution-local exclusions on top of these. |
| `inherited_records` | `Sequence[SuspensionRecord]` | `()` | The durable `SuspensionRecord`s behind `initial_exclusions` (FEAT-599 / FEAT-559 AC-12). Display and attribution only: a key listed here but absent from `initial_exclusions` is NOT excluded. |
| `rotation_anchors` | `Sequence[str]` | `()` | Saved cursor labels when reopening this execution. |
| `rotation_phase` | `Optional[Mapping[str, int]]` | `None` | Saved consumed weighted turns; ``None`` for a label-only snapshot. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `execution_id` | `str` | The execution UUID this pool is bound to. |
| `feature_id` | `str` | The feature ID this pool operates on. |
| `worktree_path` | `str` | Absolute path to the canonical feature worktree. |
| `roster_fingerprint` | `str` | Fingerprint of the roster this pool was constructed with (resume validation). |
| `generation` | `int` | Current generation counter; increments on every suspension, invalidating cached plans. |
| `status` | `ExecutionStatus` | Current lifecycle state (``active`` / ``exhausted`` / ``recovery_required`` / ``closed``). |
| `seats` | `List[RosterSeat]` | A copy of this pool's effective seats (probed, before any exclusion). |
| `complexity` | `ComplexityPolicy` | A copy of the complexity policy snapshotted for this execution. |
| `persistence_degraded` | `bool` | True once a durable write (snapshot or suspension) failed and has not been retried successfully. |

### Method `ExecutionPool.resolve_admission`

Return the ``(task_id, key)`` reservation behind *attempt_uid*, or ``None`` when not admitted here.

`resolve_admission(attempt_uid: str) -> Optional[Tuple[str, ModelKey]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  | The reservation id issued by `admit()`. |

Returns: `Optional[Tuple[str, ModelKey]]` — The task and model key the reservation holds, or ``None``.

### Method `ExecutionPool.restore_local_exclusions`

Replay this execution's own exclusions from a durable snapshot (restart path).

Only the admission-time exclusion set is restored: seat views are not
re-marked because the probe that built this pool already ran with these
keys excluded (FEAT-559 spec: "replay own suspensions regardless of expiry").

`restore_local_exclusions(keys: Iterable[ModelKey]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `keys` | `Iterable[ModelKey]` |  | The snapshot's ``local_exclusions``. |

### Method `ExecutionPool.require_fallback`

Flag that the worker must fall back (no eligible seat, or history unreadable).

`require_fallback(reason: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `str` |  | Short machine-readable reason exposed as ``fallback_reason``. |

### Method `ExecutionPool.set_persistence_degraded`

Record the outcome of the latest durable write attempt.

`set_persistence_degraded(degraded: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `degraded` | `bool` |  | ``True`` after a failed snapshot/settlement write, ``False`` once a retry succeeded. |

### Method `ExecutionPool.view`

Return a read-only snapshot of the current pool state.

`view() -> ExecutionPoolView`

Returns: `ExecutionPoolView`

### Method `ExecutionPool.snapshot`

Return a durable snapshot for journaling/restoration (TASK-3282 owns the filesystem side).

`native_reservations`/`outstanding_job_ids` are intentionally empty
here: this pool tracks MCP admission reservations only -- the engine
(out of this task's scope) enriches those two fields from its own
native-prep/job bookkeeping before journaling to disk.

`snapshot() -> ExecutionSnapshot`

Returns: `ExecutionSnapshot`

### Method `ExecutionPool.admit`

Reserve `key` for one attempt of `task_id`, returning its reservation UID.

With `wait=True` (the default) this blocks (releasing the condition)
while `key` is busy with a healthy, non-excluded seat. Every wake-up
re-checks status/exclusion from scratch -- a key suspended while
something waits on it raises `ValueError` instead of looping or
hanging forever.

With `wait=False` a busy key raises `SeatBusyError` immediately. Use
this from request handlers that cannot afford an open-ended wait --
e.g. `coder_prepare_native`, whose reservation is only ever released by
a LATER `coder_merge` call: parking there would wait on a request that
has not been issued yet (the 2026-09-24 sdd-worker wedge).

`admit(task_id: str, key: ModelKey, *, wait: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `key` | `ModelKey` |  |  |
| `wait` | `bool` | `True` |  |

Returns: `str`

Raises:

- `ValueError` — the pool is closed/recovering, `key` is excluded
(initial or local), unknown to this pool, or probe-failed.
- `SeatBusyError` — `wait=False` and `key` is currently reserved.

### Method `ExecutionPool.release`

Release a settled attempt's reservation and wake every waiter.

Unknown `attempt_uid` is a no-op (logged): a duplicate/late release
must never raise into an already-finished caller.

`release(attempt_uid: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |

### Method `ExecutionPool.suspend`

Exclude every alias in `record.blocked_keys` for the rest of this execution, then persist.

Local state changes (and the `generation` bump that invalidates any
cached plan) happen under the condition, BEFORE the durable append --
no later admission can select a just-suspended model even if the
ledger write is slow. Disk I/O never holds the condition. Does not
release a live reservation: a suspended-but-busy seat keeps running
until its own `release()`.

`suspend(record: SuspensionRecord) -> SuspensionReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `SuspensionRecord` |  |  |

Returns: `SuspensionReceipt`

### Method `ExecutionPool.assigner`

Project the reservation rings onto a snapshot of currently free seats.

`assigner() -> Optional[ChunkAssigner]`

Returns: `Optional[ChunkAssigner]`

### Method `ExecutionPool.is_exhausted`

True when no seat remains that could ever be selected right now.

A busy-but-healthy seat is NOT exhausted -- it becomes eligible again
once its holder releases; only suspended/unavailable/probe-failed
seats count against eligibility here.

`is_exhausted() -> bool`

Returns: `bool`

### Method `ExecutionPool.close`

Mark the pool closed: no new admissions; wakes every waiter to fail fast instead of hanging.

`close() -> None`

### Method `ExecutionPool.mark_recovery_required`

Mark the pool as requiring reconciliation after a restart; wakes waiters to fail fast.

`mark_recovery_required() -> None`

### Method `ExecutionPool.mark_exhausted`

Mark the pool exhausted (no eligible seat can ever be selected); wakes waiters to fail fast.

`mark_exhausted() -> None`

### Method `ExecutionPool.is_busy`

Whether *seat*'s model is currently reserved by an admitted attempt.

`is_busy(seat: RosterSeat) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seat` | `RosterSeat` |  |  |

Returns: `bool`

### Method `ExecutionPool.is_dispatchable`

Whether *seat* could be admitted now or once it is free (FEAT-1055).

True when the seat has a model identity, its seat view exists and is available, not suspended and not
probe-failed, and its key is in neither the initial nor the local exclusions. A busy seat is dispatchable:
busy is transient, the other conditions last for the rest of the execution. Sync and lock-free (read-only).

`is_dispatchable(seat: RosterSeat) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seat` | `RosterSeat` |  |  |

Returns: `bool`

### Method `ExecutionPool.select_free_seat`

Pick a healthy, free, not-yet-tried seat of *kind* for a retry (FEAT-559 / FEAT-561).

A candidate must be of *kind*, not in *tried_seats*, inside
*eligible_labels* when given (complexity routing: "a failed strong-model
attempt cannot retry through a weak seat"), and pass the health checks
of `is_dispatchable` (model identity, available, not suspended, not
probe-failed, key not excluded -- initial or local).

A candidate that is merely *busy* is worth waiting for: with ``wait=True``
this parks on the pool condition until a `release()` or `suspend()` and
re-evaluates from scratch. With ``wait=False`` a busy-only situation
returns ``None`` immediately -- the native retry rule: a native seat is
released only by the orchestrator's `merge()`, which may be sequenced
after this job's `coder_wait`, so waiting inside the job could park it
until the wait timeout.

A zero-weight seat is returned only when no healthy, eligible, untried seat
of positive weight exists. This is decided before busy seats are left out,
so busy positive seats are waited for (or yield ``None``), never replaced
by a zero-weight one.

`select_free_seat(*, kind: SeatKind, tried_seats: Set[str], eligible_labels: Optional[Set[str]] = None, wait: bool = False, busy_labels: AbstractSet[str] = frozenset(), any_kind_positive: bool = False) -> Optional[RosterSeat]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `SeatKind` |  | ``"mcp"`` or ``"native"``. |
| `tried_seats` | `Set[str]` |  | Labels already attempted for this task. |
| `eligible_labels` | `Optional[Set[str]]` | `None` | Optional restriction to the task's eligible label set. |
| `wait` | `bool` | `False` | Whether to wait for a busy-but-healthy candidate. |
| `busy_labels` | `AbstractSet[str]` | `frozenset()` | Seats to treat as busy although not reserved in this pool. |
| `any_kind_positive` | `bool` | `False` | Count positive seats of every kind before allowing a zero-weight one (placement of planned work, not a retry). |

Returns: `Optional[RosterSeat]` — A free, healthy `RosterSeat`, or ``None`` when the pool is closed / recovering, exhausted for this request, or (``wait=False``) only busy candidates remain.

## Alias `ExecutionPoolView`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.ExecutionPoolView`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `ExecutionSnapshot`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.ExecutionSnapshot`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `ExecutionStatus`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.ExecutionStatus`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `ModelKey`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.ModelKey`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `PoolSeatView`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.PoolSeatView`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `RosterConfig`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RosterConfig`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `RosterSeat`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RosterSeat`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Class `SeatBusyError`

`admit(wait=False)` found `key` reserved by another live attempt.

Deliberately NOT a `ValueError`: the engine maps `admit()`'s `ValueError`s
(excluded / closed / unknown seat) to "not dispatched"; a busy seat is a
transient scheduling condition the caller must surface as `seat_busy`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `ModelKey` |  |  |
| `task_id` | `str` |  |  |
| `held_by_task_id` | `str` |  |  |

## Alias `SeatKind`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.SeatKind`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `SuspensionReceipt`

Re-exported from [`parrot.knowledge.wiki.ledger.coder_suspensions.SuspensionReceipt`](API-Reference-parrot.knowledge.wiki.ledger.coder_suspensions).

## Alias `SuspensionRecord`

Re-exported from [`parrot.knowledge.wiki.ledger.coder_suspensions.SuspensionRecord`](API-Reference-parrot.knowledge.wiki.ledger.coder_suspensions).

## Alias `advance_reservation_ring`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.advance_reservation_ring`](API-Reference-parrot.flows.dev_loop.sdd_coder.roster).

## Function `effective_key`

Compute the exact `ModelKey` for a roster seat.

Mirrors `RosterProbe._is_excluded`'s native-default normalization
(`roster.py`): a native seat's identity is always `("native", model or
"haiku")`. Returns `None` for an mcp seat with no configured model --
that seat can never be admitted and is excluded from the pool's seat
views rather than raising (the empty-model exclusion itself is the
probe's job, spec: `model_identity_required`).

`effective_key(seat: RosterSeat) -> Optional[ModelKey]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seat` | `RosterSeat` |  |  |

Returns: `Optional[ModelKey]`

## Alias `eligible_seats`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.eligible_seats`](API-Reference-parrot.flows.dev_loop.sdd_coder.roster).

## Alias `is_cheap_seat`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.is_cheap_seat`](API-Reference-parrot.flows.dev_loop.sdd_coder.roster).

## Alias `is_strong_seat`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.is_strong_seat`](API-Reference-parrot.flows.dev_loop.sdd_coder.roster).

## Attribute `logger`

## Alias `render_suspension_history`

Re-exported from [`parrot.knowledge.wiki.ledger.coder_suspensions.render_suspension_history`](API-Reference-parrot.knowledge.wiki.ledger.coder_suspensions).

## Alias `reservation_order`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.reservation_order`](API-Reference-parrot.flows.dev_loop.sdd_coder.roster).

## Function `roster_fingerprint`

Deterministic, stable fingerprint of a roster's configuration.

Used to detect `execution_config_mismatch` on resume (a caller reusing an
`execution_id` with a roster that has since changed) -- computed once at
pool construction, never recomputed from mutable runtime state. Public
(not `_`-prefixed): the engine's `begin_execution` resume path needs the
CURRENT roster's fingerprint to compare against an existing pool's, without
constructing a throwaway `ExecutionPool` just to read the property.

`roster_fingerprint(roster: RosterConfig) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `roster` | `RosterConfig` |  |  |

Returns: `str`
