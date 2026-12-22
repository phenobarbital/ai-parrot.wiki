# parrot.knowledge.retrieval.policies.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/retrieval/policies/base.py)

The four-stage retrieval policy protocol (spec §5).

Every concrete policy (`DirectSymbolPolicy`, `VectorSeedPolicy`, and later
`PersonalizedPageRankPolicy`/`SteinerTreePolicy`/`AncestrySummaryPolicy`/
`RationalePolicy`) implements the same four stages. Stages are
individually skippable (a policy may no-op a stage that does not apply to
it) but are **never reordered** — a future refactor changing that shape
would force edits across every policy.

## Alias `ContextBundle`

Re-exported from [`parrot.knowledge.retrieval.models.ContextBundle`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `EdgeRef`

Re-exported from [`parrot.knowledge.retrieval.models.EdgeRef`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `NodeRef`

Re-exported from [`parrot.knowledge.retrieval.models.NodeRef`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `RetrievalBudget`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalBudget`](API-Reference-parrot.knowledge.retrieval.models).

## Class `RetrievalPolicyProtocol`

The four-stage protocol every retrieval policy implements.

### Method `RetrievalPolicyProtocol.seed`

Produce seed anchors for `req.query`.

`seed(req: RetrievalRequest, graph: Any) -> tuple[Seed, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `req` | `RetrievalRequest` |  |  |
| `graph` | `Any` |  |  |

Returns: `tuple[Seed, ...]`

### Method `RetrievalPolicyProtocol.expand`

Expand from `seeds` into a candidate `Subgraph`.

`expand(seeds: tuple[Seed, ...], graph: Any, budget: RetrievalBudget) -> Subgraph`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seeds` | `tuple[Seed, ...]` |  |  |
| `graph` | `Any` |  |  |
| `budget` | `RetrievalBudget` |  |  |

Returns: `Subgraph`

### Method `RetrievalPolicyProtocol.prune`

Trim `subgraph` down to fit `budget`.

`prune(subgraph: Subgraph, budget: RetrievalBudget) -> Subgraph`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `subgraph` | `Subgraph` |  |  |
| `budget` | `RetrievalBudget` |  |  |

Returns: `Subgraph`

### Method `RetrievalPolicyProtocol.assemble`

Read content and build the final `ContextBundle`.

`assemble(subgraph: Subgraph, budget: RetrievalBudget) -> ContextBundle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `subgraph` | `Subgraph` |  |  |
| `budget` | `RetrievalBudget` |  |  |

Returns: `ContextBundle`

## Alias `RetrievalRequest`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalRequest`](API-Reference-parrot.knowledge.retrieval.models).

## Class `Seed`

One seed anchor a policy starts expansion from (spec §5).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `NodeRef` |  | The seed `NodeRef`. |
| `score` | `float` |  | Policy-local seed relevance. Not comparable across policies (same caveat as `Evidence.score`, spec §3.2). |

## Class `Subgraph`

Nodes gathered by `expand`/`prune`, ready for `assemble` (spec §5).

`nodes` and `edge_paths` are parallel tuples (same length, same
order) rather than a mapping, so the model stays frozen/hashable —
``edge_paths[i]`` is how ``nodes[i]`` was reached from the seed set
(empty for the seeds themselves).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `tuple[NodeRef, ...]` |  | Candidate `NodeRef`s for the eventual `ContextBundle`. |
| `edge_paths` | `tuple[tuple[EdgeRef, ...], ...]` | `()` | Per-node reach path, parallel to `nodes`. |
| `truncated` | `bool` | `False` | INV-5 — ``True`` iff the budget was exhausted before expansion/pruning completed. |

### Method `Subgraph.model_post_init`

Pad `edge_paths` with empty tuples if the caller omitted it.

`model_post_init(context: Any, /) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `Any` |  |  |

## Attribute `logger`
