# parrot.knowledge.retrieval.policies

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/retrieval/policies/__init__.py)

Retrieval policies (spec §5) — the four-stage seed/expand/prune/assemble
implementations `QueryClassifier` routes queries to.

Grows task by task: `DirectSymbolPolicy` (TASK-2280), `VectorSeedPolicy`
(TASK-2281), and later `PersonalizedPageRankPolicy`/`SteinerTreePolicy`/
`AncestrySummaryPolicy`/`RationalePolicy` (v1.1). The full
``RetrievalPolicy`` discriminated union (spec §5.0) is assembled here,
below, and grows as later policies land — a closed set: "Adding a policy
is a spec change, not a config change."

Lives here (not in `models.py`) because `models.py` is imported BY every
policy module (`NodeRef`, `Evidence`, etc.) — a `RetrievalPolicy` union
referencing concrete policy classes there would be a circular import.
This package already imports every policy class, so it is the natural,
non-circular home.

## Alias `DirectSymbolPolicy`

Re-exported from [`parrot.knowledge.retrieval.policies.direct_symbol.DirectSymbolPolicy`](API-Reference-parrot.knowledge.retrieval.policies.direct_symbol).

## Attribute `RetrievalPolicy`

## Alias `RetrievalPolicyProtocol`

Re-exported from [`parrot.knowledge.retrieval.policies.base.RetrievalPolicyProtocol`](API-Reference-parrot.knowledge.retrieval.policies.base).

## Alias `Seed`

Re-exported from [`parrot.knowledge.retrieval.policies.base.Seed`](API-Reference-parrot.knowledge.retrieval.policies.base).

## Alias `Subgraph`

Re-exported from [`parrot.knowledge.retrieval.policies.base.Subgraph`](API-Reference-parrot.knowledge.retrieval.policies.base).

## Alias `VectorSeedPolicy`

Re-exported from [`parrot.knowledge.retrieval.policies.vector_seed.VectorSeedPolicy`](API-Reference-parrot.knowledge.retrieval.policies.vector_seed).
