# parrot.flows.dev_loop.sdd_coder.roster

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/roster.py)

Roster probe + distinct-seat chunk assigner (spec §3 M2; G2, G6, G8).

## Alias `CheapModelIdentity`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.CheapModelIdentity`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Class `ChunkAssigner`

Distinct-seat chunking with a rotating start index (spec G2).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seats` | `List[RosterSeat]` |  | Free seats tasks may be placed on. |
| `start` | `int` | `0` | Rotation position of the first chunk (pool-less, all-one path). |
| `reservation_rings` | `Optional[List[List[RosterSeat]]]` | `None` | A pool's rings; `assign` projects on a copy. |
| `reservation_used` | `Optional[Mapping[str, int]]` | `None` | The pool's consumed weighted turns, projected on a copy. |
| `live_labels` | `Optional[Set[str]]` | `None` | Healthy ring seats, busy ones included; ``None`` means every ring seat. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `start` | `int` | Rotation position of the next chunk, so a rebuilt assigner can carry it on. |
| `seat_labels` | `Set[str]` | Labels of the seats this assigner can place a task on. |

### Method `ChunkAssigner.placeable_labels`

Free seats of *allowed* a task may be placed on, honouring zero weight.

While a healthy allowed seat of positive weight exists, busy or not, only
positive seats qualify, so the result is empty when all of them are busy.

`placeable_labels(allowed: Optional[Set[str]]) -> Set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed` | `Optional[Set[str]]` |  | The task's eligible labels; ``None`` means unrestricted. |

Returns: `Set[str]` — The labels that can take the task now.

### Method `ChunkAssigner.assign`

Batches come from `partition_wave` (id order, each exclusive task alone first);
the parallel batch is re-chunked as shared[k*n:(k+1)*n];
task j ↦ seats[(start+j) % n]; start
advances by one for each chunk produced, so consecutive chunks begin on a
different seat even when every chunk is a full `n`-sized batch (a `+= len(chunk)`
step would be a no-op mod `n` whenever the batch is full-sized).

Execution pools supply reservation rings instead: each placement advances its
own group in a plan-local projection. Only admission advances the pool.

`eligible_labels`, when given, maps each wave task's ID to the set of seat
labels it may be dispatched to (spec "Models and dispatch rules"): every
task in `wave` must have a non-empty entry, or this raises `ValueError`.
Seats are still assigned by the same rotating cyclic order and
one-seat-per-chunk rule, restricted to each task's eligible set. When the
next task's only eligible seats are already used in the current chunk,
that chunk is closed early and a new one (on the next rotation) continues
with that task, rather than ever dispatching it to an ineligible seat.

`preferred_labels` (FEAT-1047, spec §2: trivial standard tasks prefer a
cheap seat), when given, maps a task's ID to the seat labels it prefers.
Preference is a subset of permission and never bypasses it: at each seat
search the unused ``preferred ∩ allowed`` seats are scanned first, in the
same cyclic rotation order, and only when that intersection is empty does
the ordinary unused-allowed pass run -- so an occupied cheap seat never
closes a chunk while free plain capacity remains, and a preferred label
outside the allowed set is never assigned. An empty preferred set means
"no preference", never "unrestricted".

`assign(wave: List[TaskRef], task_files: Dict[str, str], *, eligible_labels: Optional[Dict[str, Set[str]]] = None, preferred_labels: Optional[Dict[str, Set[str]]] = None) -> List[PlanChunk]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wave` | `List[TaskRef]` |  |  |
| `task_files` | `Dict[str, str]` |  |  |
| `eligible_labels` | `Optional[Dict[str, Set[str]]]` | `None` |  |
| `preferred_labels` | `Optional[Dict[str, Set[str]]]` | `None` |  |

Returns: `List[PlanChunk]`

### Method `ChunkAssigner.retry_seat`

Next MCP seat after `failed_label` in roster order not in `exclude`; None when none left.

Never returns a `kind="native"` seat: the retry ladder (`SddCoderEngine._run_task`)
only ever calls this after an MCP-seat dispatch attempt failed, and re-dispatches via
`dispatcher.dispatch()` — a native seat has no dispatcher (it is a Claude Code
`Agent` call `sdd-worker` makes itself via `coder_prepare_native`), so returning one
here would hit `_run_attempt`'s `assert seat.backend is not None` instead of
performing a real retry (code review finding, FEAT-549).

`eligible_labels`, when given, restricts the candidate to that set (spec:
"Probe fallbacks, retry_seat and native preparation apply the same model
restriction" -- a failed strong-model attempt cannot retry through a
weak seat).

Zero-weight seats are candidates only when no positive one is. A weighted
assigner picks by remaining quota and counts the retry as a turn.

`retry_seat(failed_label: str, exclude: Set[str], *, eligible_labels: Optional[Set[str]] = None) -> Optional[RosterSeat]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `failed_label` | `str` |  |  |
| `exclude` | `Set[str]` |  |  |
| `eligible_labels` | `Optional[Set[str]]` | `None` |  |

Returns: `Optional[RosterSeat]`

## Alias `ComplexityAssessment`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityAssessment`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `ComplexityPolicy`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityPolicy`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `ModelKey`

Re-exported from [`parrot.knowledge.wiki.ledger.coder_suspensions.ModelKey`](API-Reference-parrot.knowledge.wiki.ledger.coder_suspensions).

## Alias `PlanChunk`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.PlanChunk`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `PlannedTask`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.PlannedTask`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `RosterConfig`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RosterConfig`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Class `RosterProbe`

Decides which configured seats are usable right now. Never raises.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config_getter` | `Callable[..., Any]` | `conf.config.get` |  |
| `which` | `Callable[[str], Optional[str]]` | `shutil.which` |  |
| `smoke` | `Optional[SmokeFn]` | `None` |  |
| `smoke_timeout_s` | `int` | `60` |  |

### Method `RosterProbe.probe`

One result per seat, roster order. Rules: spec §7 'Probe rules'.

`probe(roster: RosterConfig, *, excluded: Optional[Set[ModelKey]] = None) -> List[SeatProbeResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `roster` | `RosterConfig` |  | The roster configuration to probe. |
| `excluded` | `Optional[Set[ModelKey]]` | `None` | Set of ModelKey (backend, model) to skip for probing. |

Returns: `List[SeatProbeResult]`

## Alias `RosterSeat`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RosterSeat`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `SeatProbeResult`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.SeatProbeResult`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Attribute `SmokeFn`

## Alias `TaskRef`

Re-exported from [`parrot.flows.dev_loop.task_scheduler.TaskRef`](API-Reference-parrot.flows.dev_loop.task_scheduler).

## Function `advance_reservation_ring`

Record one turn of *label* in its ring.

A weighted seat stays at the head until its quota is spent; otherwise the ring
starts at the seat's successor. A cycle ends once the positive live seats took as
many turns as their weights add up to; turns beyond a quota are carried into the
next cycle and unused quota is dropped.

`advance_reservation_ring(rings: List[List[RosterSeat]], label: str, used: Optional[Dict[str, int]] = None, live: Optional[Set[str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rings` | `List[List[RosterSeat]]` |  | Reservation rings, rotated in place. |
| `label` | `str` |  | The selected seat. |
| `used` | `Optional[Dict[str, int]]` | `None` | label -> consumed turns, updated in place; ``None`` rotates only. |
| `live` | `Optional[Set[str]]` | `None` | Labels that can still be selected; ``None`` means every seat. |

## Function `available_seats`

Seats with available=True, roster order, `model` replaced by `model_used`.

`available_seats(roster: RosterConfig, results: List[SeatProbeResult]) -> List[RosterSeat]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `roster` | `RosterConfig` |  |  |
| `results` | `List[SeatProbeResult]` |  |  |

Returns: `List[RosterSeat]`

## Alias `conf`

Re-exported from [`parrot.conf`](API-Reference-parrot).

## Function `default_smoke`

Engine default ``SmokeFn`` (FEAT-1050 M8): does the seat's endpoint serve *model*?

`default_smoke(seat: RosterSeat, model: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seat` | `RosterSeat` |  | The roster seat to smoke-check. |
| `model` | `str` |  | The model ID to verify. |

Returns: `bool` — True when the endpoint is reachable and serves the model (2xx, transient errors). False when the model is unknown/unsupported (404, 401, 403, 400 with model name in body). False when the API key or base URL cannot be resolved.

## Function `eligible_seats`

Filter `seats` to those permitted for `assessment`'s classification (spec §2).

`standard` tasks may use only seats that are not configured in
`policy.strong_models`, keeping their supplied roster order.

`complex` AND `unknown` tasks are both restricted to seats whose exact
`(backend, model)` pair -- `backend="native"` for `kind="native"` seats --
matches one of `policy.strong_models`'s configured identities (spec §2:
"Both complex and unknown require the strong-model allowlist"; §"Models and
dispatch rules": "Complex/unknown tasks may use only a matching, available
model"). `unknown` means an applicable signal could not be measured, and an
unmeasured task may well be a complex one, so it is routed conservatively
rather than defaulting to the full roster.

This restriction MUST stay in step with `SddCoderEngine._run_attempt`'s admission check: complex/unknown on a
non-strong seat is refused (`complex_model_unavailable`), and so is a standard task on a strong seat
(`standard_seat_unavailable`, FEAT-987) unless the attempt is a FEAT-1040 escalation (`escalated_from`). While this
function was the looser of the two, every `unknown` task was planned onto a seat that dispatch refused.

Retries use this filter only when `policy.strong_models` is empty. Otherwise `_eligible_retry_labels` returns the
strong seats for every classification (FEAT-1040), so a failed standard task escalates to a strong seat.

Never matches a seat nickname or an inferred alias, and never overrides
seat availability or suspension: `seats` is expected to already be the
caller's available/unsuspended subset.

FEAT-1047 (spec §2, AC3): for a `standard` task a cheap seat is admitted
only under its individual ceiling -- the per-identity `max_points` when
set (an explicit zero narrows the identity to fully measured zero-point
tasks), otherwise the policy-wide `cheap_max_points` -- compared against
the assessment's `total_points` with an explicit ``is not None`` check,
so a configured ceiling of 0 still admits measured zeroes while an
unconfigured (None) ceiling admits nothing. The ceiling is enforced with
the same fail-closed rule dispatch-time admission uses: preference is a
subset of permission and never bypasses it.

`eligible_seats(assessment: ComplexityAssessment, seats: List[RosterSeat], policy: ComplexityPolicy) -> List[RosterSeat]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `assessment` | `ComplexityAssessment` |  |  |
| `seats` | `List[RosterSeat]` |  |  |
| `policy` | `ComplexityPolicy` |  |  |

Returns: `List[RosterSeat]`

## Function `is_cheap_seat`

Return True when `seat` is one of `policy.cheap_models` (FEAT-1047).

A seat is cheap when its exact `(backend, model)` pair -- `backend="native"`
for `kind="native"` seats -- matches a configured cheap-model identity. A
cheap seat is preferred for fully measured zero-point standard tasks and
admitted, under its ceiling, for low-scoring standard tasks.

`is_cheap_seat(seat: RosterSeat, policy: ComplexityPolicy) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seat` | `RosterSeat` |  | The roster seat to test. |
| `policy` | `ComplexityPolicy` |  | The complexity policy holding `cheap_models`. |

Returns: `bool` — True when the seat is a cheap seat.

## Alias `is_exclusive_batch`

Re-exported from [`parrot.flows.dev_loop.task_scheduler.is_exclusive_batch`](API-Reference-parrot.flows.dev_loop.task_scheduler).

## Function `is_strong_seat`

Return True when `seat` is one of `policy.strong_models` (FEAT-987).

A seat is strong when its exact `(backend, model)` pair -- `backend="native"`
for `kind="native"` seats -- matches a configured strong-model identity. A
strong seat serves only complex/unknown tasks; every other seat serves only
standard tasks. Never matches a seat label or an inferred alias.

`is_strong_seat(seat: RosterSeat, policy: ComplexityPolicy) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seat` | `RosterSeat` |  | The roster seat to test. |
| `policy` | `ComplexityPolicy` |  | The complexity policy holding `strong_models`. |

Returns: `bool` — True when the seat is a strong seat.

## Alias `partition_wave`

Re-exported from [`parrot.flows.dev_loop.task_scheduler.partition_wave`](API-Reference-parrot.flows.dev_loop.task_scheduler).

## Function `reservation_order`

Selection order of one ring: seats with quota left, then spent ones, then zero-weight seats.

Ring order is kept inside each group. An all-one ring is returned as it is.

`reservation_order(ring: List[RosterSeat], used: Mapping[str, int]) -> List[RosterSeat]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ring` | `List[RosterSeat]` |  | One reservation ring, head first. |
| `used` | `Mapping[str, int]` |  | label -> turns consumed in the current weighted cycle. |

Returns: `List[RosterSeat]` — The seats in the order a selector must try them.

## Function `routing_band`

Apply §2 to validated evidence. Fail closed on inconsistent scored metrics.

Derive a routing band from a validated complexity assessment and active policy.
Band calculation is independent of seat health, preference and live pricing.

`routing_band(assessment: ComplexityAssessment, policy: ComplexityPolicy) -> Literal['trivial', 'cheap_eligible', 'plain_only'] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `assessment` | `ComplexityAssessment` |  | The validated complexity assessment with scored metrics. |
| `policy` | `ComplexityPolicy` |  | The complexity policy with `cheap_models` and band definitions. |

Returns: `Literal['trivial', 'cheap_eligible', 'plain_only'] | None` — - None when no cheap policy is configured, or for complex/unknown tasks. - "trivial" for fully measured standard-zero tasks. - "cheap_eligible" for standard tasks with positive scores under all ceilings. - "plain_only" for other measured standard tasks.

Raises:

- `ValueError` — When standard evidence is inconsistent (missing scored metrics
with state "ok" or "not_applicable", or component points not matching
the assessment's total_points).
