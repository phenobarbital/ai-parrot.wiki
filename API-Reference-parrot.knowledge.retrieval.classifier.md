# parrot.knowledge.retrieval.classifier

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/retrieval/classifier.py)

`QueryClassifier` — the decision list that routes a query to a policy.

Spec §4.3. Deliberately a decision list, not a model: "auditable, zero
warm-up, zero drift". INV-3 makes `classify()` a pure function of
``(query_text, GraphStats, RetrievalBudget)`` — no I/O, no LLM call, no
clock, same inputs → same decision, always replayable offline.

**Naming (spec §5.0):** this feature's routing-decision model is
`RetrievalRoutingDecision`, never `RoutingDecision` — that name belongs to
`parrot/bots/mixins/intent_router.py` (LLM intent routing, an unrelated
concern). Do not import or extend it here.

## Alias `DerivedSymbolIndex`

Re-exported from [`parrot.knowledge.retrieval.symbols.DerivedSymbolIndex`](API-Reference-parrot.knowledge.retrieval.symbols).

## Class `EscalationStep`

One step of the escalation ladder (spec §4.4).

Populated by TASK-2282's sequential escalation driver
(`parrot.knowledge.retrieval.escalation`) and appended to
`RetrievalRoutingDecision.escalations` so wasted-work ratio (spec §7)
stays measurable — every attempted escalation is recorded, including
ones that could not run because the next rung's policy is not yet
implemented in the v1 cut.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `from_class` | `QueryClass` |  | The `QueryClass` escalated away from. |
| `to_class` | `QueryClass` |  | The `QueryClass` escalated to. |
| `trigger` | `str` |  | Which `SufficiencyCheck` fired (``"coverage"``, ``"margin"``, ``"dangling"``). |
| `elapsed_ms` | `float` |  | Cost of the step that was escalated away from. |
| `policy_attempted` | `str` | `''` | Kind identifier of the policy the ladder tried to escalate to (e.g. ``"PersonalizedPageRankPolicy"``) — recorded even when that policy is not in the v1 cut and could not actually run. |
| `used` | `bool` | `False` | Whether `policy_attempted` actually ran and its result was used. ``False`` when the rung's policy is unimplemented, or when the escalation was attempted but the deadline was hit first — the attempt is still recorded, never silently dropped. |

## Class `GraphStats`

Minimal placeholder graph statistics (INV-3's `classify()` input).

None of the v1 decision rules (R1-R7) actually key off graph-wide
statistics — they are pure functions of `QueryFeatures` — but INV-3
names `GraphStats` as part of `classify()`'s input signature, so the
type exists here rather than being invented ad hoc later. Deliberately
minimal: do not wire up `graphindex/analytics.py` (heavier than the
classifier's sub-millisecond latency budget allows) — that is future
work, not this task's scope.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_count` | `int` | `0` | Total resident node count, if known. |
| `edge_count` | `int` | `0` | Total resident edge count, if known. |

## Class `QueryClass`

The query taxonomy a `QueryClassifier` routes into (spec §4.1).

## Class `QueryClassifier`

Pure, deterministic query router (spec §4).

Design principle: **the classifier must never be the thing that costs
latency.** `classify()` is a pure function over cheap `QueryFeatures` —
no I/O, no LLM call, no clock (INV-3).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbols` | `DerivedSymbolIndex` |  | The in-process symbol index `extract_features` will resolve code-literal tokens against. |
| `shadow_mode` | `bool` | `False` | Default shadow-mode setting (spec §4.5) — classify and log, but the decision is not meant to be acted upon by the caller. Can be overridden per-call. |

### Method `QueryClassifier.classify`

Classify `query` into a `RetrievalRoutingDecision`.

Pure function of ``(query, stats, budget)`` plus the classifier's
bound `symbols` index (INV-3): no I/O, no LLM call, no clock. Same
inputs always produce a byte-identical decision.

`classify(query: str, stats: GraphStats | None = None, budget: RetrievalBudget | None = None, *, policy_override: str | None = None, shadow_mode: bool | None = None) -> RetrievalRoutingDecision`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The natural-language query text. |
| `stats` | `GraphStats \| None` | `None` | Graph-wide statistics (currently unused by any v1 rule — accepted for INV-3 signature completeness). |
| `budget` | `RetrievalBudget \| None` | `None` | The request's `RetrievalBudget` (currently unused by any v1 rule — accepted for INV-3 signature completeness). |
| `policy_override` | `str \| None` | `None` | Escape hatch (spec §4.5) — bypasses rule evaluation entirely, forcing `policy`. Logged, and sets `matched_rule="OVERRIDE"`. |
| `shadow_mode` | `bool \| None` | `None` | Per-call override of the constructor's `shadow_mode` default. When true, the decision is logged as shadow-mode (for offline calibration) but is otherwise identical — `classify()` never "acts" on a decision itself, so shadow mode changes only the log record, not the return value. |

Returns: `RetrievalRoutingDecision` — The `RetrievalRoutingDecision` — `matched_rule` names exactly which rule fired (or ``"OVERRIDE"``).

## Alias `QueryFeatures`

Re-exported from [`parrot.knowledge.retrieval.features.QueryFeatures`](API-Reference-parrot.knowledge.retrieval.features).

## Alias `RetrievalBudget`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalBudget`](API-Reference-parrot.knowledge.retrieval.models).

## Class `RetrievalRoutingDecision`

The full routing trace for one request (spec §4.3, §8).

Fully serializable (`model_dump_json`/`model_validate_json`) so a
production trace can be replayed offline against a modified decision
list with no retrieval re-execution (spec §8).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query_class` | `QueryClass` |  | The `QueryClass` this query was routed to. When `policy_override` was used, this reflects `QueryClass.UNKNOWN` since classification was bypassed entirely. |
| `policy` | `str` |  | Kind identifier of the policy actually selected to run (e.g. ``"DirectSymbolPolicy"``). A v1-cut identifier — no `RetrievalPolicy` discriminated union exists yet (T5 onward). |
| `intended_policy` | `str \| None` | `None` | Set when `query_class`'s spec-table default policy (spec §4.1) is not yet implemented in the v1 cut and a substitution to `policy` occurred. ``None`` when `policy` IS the intended default — the substitution is never silent. |
| `matched_rule` | `str` |  | Which rule matched (``"R1"``..``"R7"``), or ``"OVERRIDE"`` when `policy_override` bypassed classification. |
| `features` | `QueryFeatures` |  | The `QueryFeatures` classification was computed from. |
| `escalations` | `tuple[EscalationStep, ...]` | `()` | Steps taken by the escalation ladder (spec §4.4). Always empty from `classify()` itself — TASK-2282 appends to this during execution. |

## Alias `extract_features`

Re-exported from [`parrot.knowledge.retrieval.features.extract_features`](API-Reference-parrot.knowledge.retrieval.features).

## Attribute `logger`
