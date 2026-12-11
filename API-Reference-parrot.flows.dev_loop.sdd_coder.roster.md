# parrot.flows.dev_loop.sdd_coder.roster

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/roster.py)

Roster probe + distinct-seat chunk assigner (spec §3 M2; G2, G6, G8).

## Class `ChunkAssigner`

Distinct-seat chunking with a rotating start index (spec G2).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seats` | `List[RosterSeat]` |  |  |

### Method `ChunkAssigner.assign`

Sort by id; each exclusive task alone first, then shared chunk k = shared[k*n:(k+1)*n];
task j ↦ seats[(start+j) % n]; start
advances by one for each chunk produced, so consecutive chunks begin on a
different seat even when every chunk is a full `n`-sized batch (a `+= len(chunk)`
step would be a no-op mod `n` whenever the batch is full-sized).

`eligible_labels`, when given, maps each wave task's ID to the set of seat
labels it may be dispatched to (spec "Models and dispatch rules"): every
task in `wave` must have a non-empty entry, or this raises `ValueError`.
Seats are still assigned by the same rotating cyclic order and
one-seat-per-chunk rule, restricted to each task's eligible set. When the
next task's only eligible seats are already used in the current chunk,
that chunk is closed early and a new one (on the next rotation) continues
with that task, rather than ever dispatching it to an ineligible seat.

`assign(wave: List[TaskRef], task_files: Dict[str, str], *, eligible_labels: Optional[Dict[str, Set[str]]] = None) -> List[PlanChunk]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wave` | `List[TaskRef]` |  |  |
| `task_files` | `Dict[str, str]` |  |  |
| `eligible_labels` | `Optional[Dict[str, Set[str]]]` | `None` |  |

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

This restriction MUST stay in step with `SddCoderEngine._run_attempt`'s
dispatch-time admission check, which rejects BOTH classifications on a
non-strong seat. While this function was the looser of the two, `plan()`
handed every `unknown` task to a standard MCP seat that dispatch then
refused with `complex_model_unavailable`, and `_eligible_retry_labels` --
which derives its restricted retry set from right here -- resolved to the
full roster, so the retry ladder rotated through the same ineligible seats
and never reached a strong one. Such tasks were permanently undispatchable.

Never matches a seat nickname or an inferred alias, and never overrides
seat availability or suspension: `seats` is expected to already be the
caller's available/unsuspended subset.

`eligible_seats(assessment: ComplexityAssessment, seats: List[RosterSeat], policy: ComplexityPolicy) -> List[RosterSeat]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `assessment` | `ComplexityAssessment` |  |  |
| `seats` | `List[RosterSeat]` |  |  |
| `policy` | `ComplexityPolicy` |  |  |

Returns: `List[RosterSeat]`

## Function `eligible_seats_for_tier`

Seat hint for an expert tier (FEAT-890 AC11); unknown tier -> standard.

The tier is mapped through ``config.expert_tier_seats``:

* ``complex``: reuse :func:`eligible_seats` with a synthetic complex assessment
  (only strong-model seats).
* ``standard``: plain seats only, in roster order.
* ``cheap``: plain seats only, in roster order. Seats carry no cost data, so
  there is no further ordering among the plain seats.

This restriction MUST stay in step with `SddCoderEngine._run_attempt`'s
dispatch-time admission check.

`eligible_seats_for_tier(tier: str, seats: List[RosterSeat], policy: ComplexityPolicy, config: RosterConfig) -> List[RosterSeat]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tier` | `str` |  |  |
| `seats` | `List[RosterSeat]` |  |  |
| `policy` | `ComplexityPolicy` |  |  |
| `config` | `RosterConfig` |  |  |

Returns: `List[RosterSeat]`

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
