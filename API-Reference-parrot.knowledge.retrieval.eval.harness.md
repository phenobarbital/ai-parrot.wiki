# parrot.knowledge.retrieval.eval.harness

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/retrieval/eval/harness.py)

The evaluation harness itself (spec §7): golden set + routing eval + head-to-head.

A single command produces the whole report; the golden set is loadable
independently of the harness — the labelled query set is the durable
asset here and will outlive any particular implementation of the
retriever it measures.

## Alias `ClassMetrics`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.ClassMetrics`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Class `GoldenQuery`

One hand-authored, labelled golden-set query (spec §7).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | Stable query identifier (e.g. ``"q0001"``). |
| `query` | `str` |  | The natural-language query text. |
| `language` | `str` |  | ``"es"`` or ``"en"``. |
| `expected_class` | `QueryClass` |  | The `QueryClass` this query should be routed to. |
| `expected_rule` | `str` |  | Which decision-list rule (``"R1"``..``"R7"``) should match. |
| `reference_nodes` | `tuple[str, ...]` | `()` | The labelled ground-truth answer set — node identifiers (qualnames, in this golden set) a correct retrieval should surface. |

## Class `GoldenSet`

The versioned, committed golden set (spec §7).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` |  | Bumped whenever the query set changes, so a report states which version it was measured against. |
| `created` | `str` |  | ISO date the set was authored/last revised. |
| `description` | `str` |  | Free-form provenance note. |
| `queries` | `tuple[GoldenQuery, ...]` |  | The labelled queries. |

## Class `HeadToHeadReport`

FEAT-435 vs FEAT-217's `GraphExpandedRetriever`, same golden set (spec §5.0, OQ-8).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `golden_set_version` | `str` |  | Which `GoldenSet.version` this measures. |
| `feat_435_recall_at_k` | `float` |  | Mean recall@k for this layer. |
| `feat_217_recall_at_k` | `float` |  | Mean recall@k for `GraphExpandedRetriever`. |
| `feat_435_latency` | `LatencyPercentiles` |  | p50/p95/p99 for this layer. |
| `feat_217_latency` | `LatencyPercentiles` |  | p50/p95/p99 for `GraphExpandedRetriever`. |
| `k` | `int` |  | The `k` recall@k was computed at. |
| `verdict` | `str` |  | ``"feat_435_wins"``, ``"feat_217_wins"``, or ``"inconclusive"`` — a margin below `_INCONCLUSIVE_MARGIN` is ALWAYS inconclusive, never declared a win (spec §7). |

## Alias `LatencyPercentiles`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.LatencyPercentiles`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `QueryClass`

Re-exported from [`parrot.knowledge.retrieval.classifier.QueryClass`](API-Reference-parrot.knowledge.retrieval.classifier).

## Alias `QueryClassifier`

Re-exported from [`parrot.knowledge.retrieval.classifier.QueryClassifier`](API-Reference-parrot.knowledge.retrieval.classifier).

## Class `RoutingEvalReport`

Routing-quality metrics over one golden-set run (spec §7).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `golden_set_version` | `str` |  | Which `GoldenSet.version` this measures. |
| `per_class` | `dict[QueryClass, ClassMetrics]` |  | Precision/recall/support per `QueryClass`. |
| `escalation_rate` | `float` |  | Fraction of queries that escalated at least once. |
| `traversal_free_fraction` | `float` |  | Fraction answered by `DirectSymbolPolicy` alone — the §4.4 headline number. |
| `latency` | `LatencyPercentiles` |  | p50/p95/p99 over per-query `classify()` wall time. |
| `rule_hit_counts` | `dict[str, int]` |  | How many golden-set queries matched each rule — used to confirm every rule R1-R7 is actually exercised. |

## Alias `latency_percentiles`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.latency_percentiles`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Function `load_golden_set`

Load the committed golden set from disk.

`load_golden_set(path: Path | None = None) -> GoldenSet`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path \| None` | `None` | Path to the golden set JSON file. Defaults to the file committed alongside this module (`golden_set.json`). |

Returns: `GoldenSet` — The parsed, validated `GoldenSet`.

## Attribute `logger`

## Alias `precision_recall_per_class`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.precision_recall_per_class`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `recall_at_k`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.recall_at_k`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Function `run_head_to_head`

Run the same golden set through both retrievers; report both, fairly.

Same pinned workspace, same `k`, same golden set, both retrievers
cold — the caller is responsible for constructing `feat_435_retrieve`/
`feat_217_retrieve` so that invariant holds (spec §5.0: "Be scrupulous
about the head-to-head being fair").

Both callables must return ranked node identifiers in the SAME id
space as `GoldenQuery.reference_nodes` (this golden set uses stable
qualnames, not raw L0 `node_id`s, since those are pipeline-specific
and not stable across re-index runs) — resolving `GraphExpandedRetriever`'s
raw `node_id`s to that space is the caller's responsibility.

`run_head_to_head(golden_set: GoldenSet, *, feat_435_retrieve: Callable[[str], Awaitable[Sequence[str]]], feat_217_retrieve: Callable[[str], Awaitable[Sequence[str]]], k: int = 10) -> HeadToHeadReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `golden_set` | `GoldenSet` |  | The labelled golden set to run through both. |
| `feat_435_retrieve` | `Callable[[str], Awaitable[Sequence[str]]]` |  | Async ``query -> ranked ids`` for this layer. |
| `feat_217_retrieve` | `Callable[[str], Awaitable[Sequence[str]]]` |  | Async ``query -> ranked ids`` for `GraphExpandedRetriever` (FEAT-217, read-only — spec §5.0). |
| `k` | `int` | `10` | recall@k's ``k``. |

Returns: `HeadToHeadReport` — The `HeadToHeadReport`, with a `verdict` that is `"inconclusive"` whenever the margin is narrow — never asserted as a win on a narrow margin (spec §7).

## Function `run_routing_eval`

Run every golden-set query through `classifier` and score routing quality.

`classify()` itself never escalates or executes a policy (INV-3) —
this measures classification quality only. Escalation execution and
per-query latency of the full retrieval pipeline is a separate,
heavier measurement left to a caller that wires up real policies.

`run_routing_eval(classifier: QueryClassifier, golden_set: GoldenSet) -> RoutingEvalReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `classifier` | `QueryClassifier` |  | The `QueryClassifier` under test. |
| `golden_set` | `GoldenSet` |  | The labelled golden set to run. |

Returns: `RoutingEvalReport` — The computed `RoutingEvalReport`.

## Alias `traversal_free_fraction`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.traversal_free_fraction`](API-Reference-parrot.knowledge.retrieval.eval.metrics).
