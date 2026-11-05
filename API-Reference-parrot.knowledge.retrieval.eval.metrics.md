# parrot.knowledge.retrieval.eval.metrics

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/retrieval/eval/metrics.py)

Reference-based metrics for the evaluation harness (spec §7).

**No LLM-as-judge anywhere in this module or package** — §7 rules it out
explicitly: "LLM-as-judge evaluation in this literature suffers documented
position, length, and trial biases severe enough to flip reported win
rates; narrow margins from such judging are not evidence." Every metric
here is a deterministic computation over labelled ground truth.

## Class `ClassMetrics`

Precision/recall for one `QueryClass` (spec §7).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query_class` | `QueryClass` |  | Which class this is for. |
| `precision` | `float` |  | Of queries the classifier routed to this class, the fraction whose true label was also this class. |
| `recall` | `float` |  | Of queries whose true label is this class, the fraction the classifier actually routed here. |
| `support` | `int` |  | Number of golden-set queries with this true label. |

## Class `LatencyPercentiles`

p50/p95/p99 latency (spec §7).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `p50` | `float` |  | Median latency, milliseconds. |
| `p95` | `float` |  | 95th percentile latency, milliseconds. |
| `p99` | `float` |  | 99th percentile latency, milliseconds. |
| `count` | `int` |  | Number of samples the percentiles were computed over. |

## Alias `QueryClass`

Re-exported from [`parrot.knowledge.retrieval.classifier.QueryClass`](API-Reference-parrot.knowledge.retrieval.classifier).

## Function `check_regression`

Regression gate: which classes degraded beyond `tolerance` (spec §7).

"A routing rule change that improves one class must not degrade
another beyond a set tolerance" — this checks every class
independently; an improvement elsewhere never offsets a regression.

`check_regression(baseline: Mapping[QueryClass, float], candidate: Mapping[QueryClass, float], *, tolerance: float = 0.05) -> list[QueryClass]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `baseline` | `Mapping[QueryClass, float]` |  | ``QueryClass -> metric`` (e.g. recall) from the prior run. |
| `candidate` | `Mapping[QueryClass, float]` |  | ``QueryClass -> metric`` from the run under test. |
| `tolerance` | `float` | `0.05` | Maximum allowed drop before a class is flagged. |

Returns: `list[QueryClass]` — The `QueryClass`es whose `candidate` metric dropped by more than `tolerance` versus `baseline`. Empty means the gate passes.

## Function `escalation_rate`

Fraction of queries that escalated at least once.

`escalation_rate(escalation_counts: Sequence[int]) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `escalation_counts` | `Sequence[int]` |  | Number of escalation steps per query (0 = no escalation). |

Returns: `float` — Fraction (``[0, 1]``) of queries with at least one escalation.

## Function `latency_percentiles`

Compute p50/p95/p99 over a sample of latencies.

`latency_percentiles(latencies_ms: Sequence[float]) -> LatencyPercentiles`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `latencies_ms` | `Sequence[float]` |  | Per-query wall-clock latencies, in milliseconds. |

Returns: `LatencyPercentiles` — The computed `LatencyPercentiles`.

## Attribute `logger`

## Function `precision_recall_per_class`

Compute per-class precision/recall over `(predicted, expected)` pairs.

`precision_recall_per_class(predictions: Sequence[tuple[QueryClass, QueryClass]]) -> dict[QueryClass, ClassMetrics]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `predictions` | `Sequence[tuple[QueryClass, QueryClass]]` |  | One `(predicted_class, expected_class)` tuple per golden-set query. |

Returns: `dict[QueryClass, ClassMetrics]` — ``QueryClass -> ClassMetrics`` for every class that appears as either a prediction or an expectation.

## Function `recall_at_k`

Reference-based node-set recall@k (spec §7) — no LLM judging.

`recall_at_k(retrieved_node_ids: Sequence[str], reference_node_ids: Iterable[str], k: int) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `retrieved_node_ids` | `Sequence[str]` |  | Node ids returned by a policy, best-first. |
| `reference_node_ids` | `Iterable[str]` |  | The golden set's labelled correct answer set. |
| `k` | `int` |  | How many of `retrieved_node_ids` to consider. |

Returns: `float` — Fraction of `reference_node_ids` present in the top-`k` of `retrieved_node_ids`. ``1.0`` if the reference set is empty.

## Function `traversal_free_fraction`

Fraction of traffic answered without any traversal or LLM call (spec §4.4).

This is the headline number the escalation-ladder hypothesis (spec
§4.4) is measured against: `DirectSymbolPolicy` is the no-traversal,
no-LLM fast path (spec §5.1) — every other v1 policy performs at least
a seed search.

`traversal_free_fraction(policies_used: Sequence[str]) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policies_used` | `Sequence[str]` |  | The `policy` actually used per query (post any escalation), as recorded on each query's `RetrievalRoutingDecision.policy`. |

Returns: `float` — Fraction of queries whose final policy was ``"DirectSymbolPolicy"``.

## Function `wasted_work_ratio`

Cost of the escalated path ÷ cost of the correct-first-time path (spec §7).

`wasted_work_ratio(escalated_cost_ms: float, correct_first_time_cost_ms: float) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `escalated_cost_ms` | `float` |  | Total wall-clock cost when the router escalated before reaching a sufficient result. |
| `correct_first_time_cost_ms` | `float` |  | Cost the SAME query would have taken had the router picked the correct rung first. |

Returns: `float` — The ratio. ``1.0`` means no waste; values `> 1.0` quantify the overhead of misrouting-then-escalating.
