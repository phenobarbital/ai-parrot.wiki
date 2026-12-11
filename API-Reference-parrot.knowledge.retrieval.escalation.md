# parrot.knowledge.retrieval.escalation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/retrieval/escalation.py)

`SufficiencyCheck` + the sequential escalation driver (spec §4.4).

"Route optimistically, escalate on measured insufficiency" — the
alternative to pessimistic routing (sending every query through
traversal), and where the latency saving in this design actually comes
from.

The ladder: ``DIRECT_SYMBOL -> LOCAL_FACT -> RELATIONAL -> GLOBAL_SUMMARY``.
In the v1 cut only the first two rungs have implemented policies
(`DirectSymbolPolicy`, `VectorSeedPolicy`) — escalation beyond
``LOCAL_FACT`` degrades honestly: the attempt is recorded, the
unimplemented policy is never reported as having run.

## Alias `ContextBundle`

Re-exported from [`parrot.knowledge.retrieval.models.ContextBundle`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `DerivedSymbolIndex`

Re-exported from [`parrot.knowledge.retrieval.symbols.DerivedSymbolIndex`](API-Reference-parrot.knowledge.retrieval.symbols).

## Class `EscalationMode`

How escalation across the ladder is executed (spec §4.4, OQ-4).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `SEQUENTIAL` |  | Default — escalate one rung at a time, only when the previous rung proved insufficient. |
| `SPECULATIVE` |  | Deferred to v1.1 (T7b) — run the driver in this mode and it raises `NotImplementedError`. Defined now so the admission contract (`check_speculation_admission`) is decided before it lands. |
| `OFF` |  | Single policy, no escalation — for benchmarking (spec §4.4). |

## Alias `EscalationStep`

Re-exported from [`parrot.knowledge.retrieval.classifier.EscalationStep`](API-Reference-parrot.knowledge.retrieval.classifier).

## Alias `QueryClass`

Re-exported from [`parrot.knowledge.retrieval.classifier.QueryClass`](API-Reference-parrot.knowledge.retrieval.classifier).

## Alias `RetrievalBudget`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalBudget`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `RetrievalPolicyProtocol`

Re-exported from [`parrot.knowledge.retrieval.policies.base.RetrievalPolicyProtocol`](API-Reference-parrot.knowledge.retrieval.policies.base).

## Alias `RetrievalRequest`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalRequest`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `RetrievalRoutingDecision`

Re-exported from [`parrot.knowledge.retrieval.classifier.RetrievalRoutingDecision`](API-Reference-parrot.knowledge.retrieval.classifier).

## Alias `Seed`

Re-exported from [`parrot.knowledge.retrieval.policies.base.Seed`](API-Reference-parrot.knowledge.retrieval.policies.base).

## Class `SufficiencyCheck`

The three deterministic insufficiency triggers (spec §4.4).

A result is `insufficient` when any trigger fires — evaluated in
``coverage -> margin -> dangling`` order (the order in which the spec
presents them); the first one found is reported.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `min_units` | `int` | `3` | `coverage` fires when fewer than this many units survived pruning. |
| `margin_threshold` | `float` | `1.2` | `margin` fires when the ratio of the top seed's score to the lowest-ranked returned seed's score is below this threshold — i.e. the distribution is too flat for anything to have "stood out". A ratio of ``1.0`` means all scores are identical; larger ratios mean a clearer winner. |

### Method `SufficiencyCheck.evaluate`

Evaluate all three triggers against one bundle.

`evaluate(bundle: ContextBundle, seeds: tuple[Seed, ...], symbols: DerivedSymbolIndex) -> SufficiencyTrigger | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bundle` | `ContextBundle` |  | The `ContextBundle` produced by a policy's `assemble`. |
| `seeds` | `tuple[Seed, ...]` |  | The `Seed`s that policy's `seed` stage produced. |
| `symbols` | `DerivedSymbolIndex` |  | The `DerivedSymbolIndex` used to resolve call targets for the `dangling` trigger. |

Returns: `SufficiencyTrigger | None` — The first `SufficiencyTrigger` that fired, or ``None`` if the result is sufficient.

## Class `SufficiencyTrigger`

Which deterministic insufficiency signal fired (spec §4.4).

## Function `check_speculation_admission`

Enforce `SPECULATIVE` mode's admission rules (spec §4.4, RQ-3).

Written now so T7b (speculation) inherits a decided contract rather
than deciding it under deadline pressure later.

`check_speculation_admission(*, max_llm_calls: int, pin_count: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_llm_calls` | `int` |  | The request budget's `max_llm_calls`. |
| `pin_count` | `int` |  | ``len(workspace.pins)``. |

Raises:

- `ValueError` — If `max_llm_calls` is not ``0``, or `pin_count` is not
exactly ``1`` (RQ-3: the shared-seed guarantee speculation
relies on is per-store, and stores are not shared across
pins).

## Attribute `logger`

## Function `run_escalation_ladder`

Run `start_class`'s policy, escalating one rung at a time on insufficiency.

Budget is decremented across steps: each rung's `RetrievalBudget` gets
only the deadline remaining after prior rungs, and the driver stops
(flagging `truncated=True`) rather than let N escalations collectively
exceed the original `budget.deadline_ms` (INV-5).

`run_escalation_ladder(*, start_class: QueryClass, decision: RetrievalRoutingDecision, policies: Mapping[QueryClass, RetrievalPolicyProtocol], req: RetrievalRequest, budget: RetrievalBudget, symbols: DerivedSymbolIndex, graph: Any = None, mode: EscalationMode = EscalationMode.SEQUENTIAL, sufficiency: SufficiencyCheck = _DEFAULT_SUFFICIENCY_CHECK) -> tuple[ContextBundle | None, RetrievalRoutingDecision]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `start_class` | `QueryClass` |  | The `QueryClass` `QueryClassifier.classify()` routed to — the ladder's starting rung. |
| `decision` | `RetrievalRoutingDecision` |  | The `RetrievalRoutingDecision` to attach escalations to. |
| `policies` | `Mapping[QueryClass, RetrievalPolicyProtocol]` |  | ``QueryClass -> policy`` for every rung that HAS an implemented policy in this deployment (v1: `DIRECT_SYMBOL`, `LOCAL_FACT` only). Missing entries mean "not implemented" — handled honestly, never silently skipped-as-success. |
| `req` | `RetrievalRequest` |  | The retrieval request. |
| `budget` | `RetrievalBudget` |  | The request's original `RetrievalBudget`. |
| `symbols` | `DerivedSymbolIndex` |  | The `DerivedSymbolIndex`, for the `dangling` trigger. |
| `graph` | `Any` | `None` | Passed through to each policy's `seed`/`expand` stages. |
| `mode` | `EscalationMode` | `EscalationMode.SEQUENTIAL` | `EscalationMode` — `SPECULATIVE` raises immediately. |
| `sufficiency` | `SufficiencyCheck` | `_DEFAULT_SUFFICIENCY_CHECK` | The `SufficiencyCheck` to evaluate after each rung. |

Returns: `tuple[ContextBundle | None, RetrievalRoutingDecision]` — ``(bundle, decision)`` — `bundle` is ``None`` only if `start_class` itself has no implemented policy. `decision.escalations` records every attempted step.

Raises:

- `NotImplementedError` — If `mode` is `EscalationMode.SPECULATIVE` —
deferred to v1.1 (T7b, spec §10).
