# parrot.knowledge.retrieval.eval

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/retrieval/eval/__init__.py)

Evaluation harness for the GraphIndex Retrieval Layer (spec §7).

"Routing decisions are worthless without measurement. Ship the harness
with the feature, not after." Reference-based only — **no LLM-as-judge
anywhere in this package** (spec §7 states the documented position/
length/trial biases that rule it out).

## Alias `ClassMetrics`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.ClassMetrics`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `GoldenQuery`

Re-exported from [`parrot.knowledge.retrieval.eval.harness.GoldenQuery`](API-Reference-parrot.knowledge.retrieval.eval.harness).

## Alias `GoldenSet`

Re-exported from [`parrot.knowledge.retrieval.eval.harness.GoldenSet`](API-Reference-parrot.knowledge.retrieval.eval.harness).

## Alias `HeadToHeadReport`

Re-exported from [`parrot.knowledge.retrieval.eval.harness.HeadToHeadReport`](API-Reference-parrot.knowledge.retrieval.eval.harness).

## Alias `LatencyPercentiles`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.LatencyPercentiles`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `RoutingEvalReport`

Re-exported from [`parrot.knowledge.retrieval.eval.harness.RoutingEvalReport`](API-Reference-parrot.knowledge.retrieval.eval.harness).

## Alias `check_regression`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.check_regression`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `escalation_rate`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.escalation_rate`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `latency_percentiles`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.latency_percentiles`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `load_golden_set`

Re-exported from [`parrot.knowledge.retrieval.eval.harness.load_golden_set`](API-Reference-parrot.knowledge.retrieval.eval.harness).

## Alias `precision_recall_per_class`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.precision_recall_per_class`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `recall_at_k`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.recall_at_k`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `run_head_to_head`

Re-exported from [`parrot.knowledge.retrieval.eval.harness.run_head_to_head`](API-Reference-parrot.knowledge.retrieval.eval.harness).

## Alias `run_routing_eval`

Re-exported from [`parrot.knowledge.retrieval.eval.harness.run_routing_eval`](API-Reference-parrot.knowledge.retrieval.eval.harness).

## Alias `traversal_free_fraction`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.traversal_free_fraction`](API-Reference-parrot.knowledge.retrieval.eval.metrics).

## Alias `wasted_work_ratio`

Re-exported from [`parrot.knowledge.retrieval.eval.metrics.wasted_work_ratio`](API-Reference-parrot.knowledge.retrieval.eval.metrics).
