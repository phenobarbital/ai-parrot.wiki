# parrot.knowledge.graphindex.signals

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/graphindex/signals.py)

Signal Knowledge Graph relevance model for GraphIndex (FEAT-190).

Five orthogonal pairwise signals between two ``UniversalNode`` instances,
combined into a single decomposed :class:`SignalRelevance` so an LLM
consumer can read *why* two nodes are related, not just a number:

1. **Direct links** — weighted sum over `EdgeKind` of edges that connect
   the pair in either direction.
2. **Source overlap** — Jaccard similarity over ``source_uri`` sets.
3. **Adamic-Adar** — shared-neighbour signal weighting rare connectors
   more than hubs. Via :mod:`networkx` (rustworkx 0.17 has no AA).
4. **Type affinity** — configurable ``NodeKind × NodeKind`` matrix.
5. **Embedding similarity** — cosine over FAISS-backed vectors. Opt-in
   via dependency injection of a :class:`GraphIndexEmbedder`. When
   absent, the four structural weights auto-renormalise to 1.0 so the
   combined score stays interpretable.

All sub-scores live in ``[0, 1]``. The combined score therefore lives
in ``[0, 1]`` whenever the configured weights sum to 1.0 (enforced by
:class:`SignalRelevanceConfig`).

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Embedder`

Re-exported from [`parrot.knowledge.graphindex.protocols.Embedder`](API-Reference-parrot.knowledge.graphindex.protocols).

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `SignalRelevance`

Decomposed pairwise relevance result.

Combined score is the weighted sum of the (≤5) normalised signals.
The raw sub-signal payloads (edges, shared sources, AA neighbours)
are kept on the model so an LLM consumer can explain *why* two
nodes are related without re-running the scorer.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_a` | `str` |  |  |
| `node_b` | `str` |  |  |
| `direct` | `float` |  |  |
| `source_overlap` | `float` |  |  |
| `adamic_adar` | `float` |  |  |
| `type_affinity` | `float` |  |  |
| `embedding` | `float` |  |  |
| `combined` | `float` |  |  |
| `direct_edges` | `list[dict]` |  |  |
| `shared_sources` | `list[str]` |  |  |
| `aa_neighbours` | `list[str]` |  |  |
| `embedding_available` | `bool` |  |  |

## Class `SignalRelevanceConfig`

Configuration for the five-signal relevance scorer.

Weights sum to 1.0; the validator enforces it. The embedding weight
is independent of whether an embedder is actually supplied to the
scorer — when it isn't, the remaining four weights are
auto-renormalised at scoring time (the config itself is frozen).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `w_direct` | `float` |  |  |
| `w_source_overlap` | `float` |  |  |
| `w_adamic_adar` | `float` |  |  |
| `w_type_affinity` | `float` |  |  |
| `w_embedding` | `float` |  |  |
| `edge_kind_weights` | `dict[EdgeKind, float]` |  |  |
| `type_affinity` | `dict[tuple[NodeKind, NodeKind], float]` |  |  |
| `adamic_adar_cap` | `float` |  |  |

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Function `compute_pairwise_signals`

Raw five signals without combination. Cheap building block.

`compute_pairwise_signals(graph: rustworkx.PyDiGraph, nodes: list[UniversalNode], node_a: str, node_b: str, embedder: Optional['Embedder'] = None) -> dict[str, float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph` | `rustworkx.PyDiGraph` |  |  |
| `nodes` | `list[UniversalNode]` |  |  |
| `node_a` | `str` |  |  |
| `node_b` | `str` |  |  |
| `embedder` | `Optional['Embedder']` | `None` |  |

Returns: `dict[str, float]`

## Attribute `logger`

## Function `relevance_neighborhood`

Top-K nodes most relevant to ``node_id`` by combined score.

`relevance_neighborhood(graph: rustworkx.PyDiGraph, nodes: list[UniversalNode], node_id: str, top_k: int = 10, config: Optional[SignalRelevanceConfig] = None, candidate_pool: Optional[Iterable[str]] = None, embedder: Optional['Embedder'] = None) -> list[SignalRelevance]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph` | `rustworkx.PyDiGraph` |  |  |
| `nodes` | `list[UniversalNode]` |  |  |
| `node_id` | `str` |  |  |
| `top_k` | `int` | `10` |  |
| `config` | `Optional[SignalRelevanceConfig]` | `None` |  |
| `candidate_pool` | `Optional[Iterable[str]]` | `None` |  |
| `embedder` | `Optional['Embedder']` | `None` |  |

Returns: `list[SignalRelevance]`

## Function `signal_relevance`

Pairwise five-signal relevance over an assembled GraphIndex.

See module docstring for the signal definitions. ``nodes`` is
currently accepted for forward-compat with FEAT-191/-192 callers
but not used here — every signal reads its inputs from the
in-memory graph payloads.

`signal_relevance(graph: rustworkx.PyDiGraph, nodes: list[UniversalNode], node_a: str, node_b: str, config: Optional[SignalRelevanceConfig] = None, embedder: Optional['Embedder'] = None) -> SignalRelevance`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph` | `rustworkx.PyDiGraph` |  |  |
| `nodes` | `list[UniversalNode]` |  |  |
| `node_a` | `str` |  |  |
| `node_b` | `str` |  |  |
| `config` | `Optional[SignalRelevanceConfig]` | `None` |  |
| `embedder` | `Optional['Embedder']` | `None` |  |

Returns: `SignalRelevance`

Raises:

- `KeyError` — If either ``node_a`` or ``node_b`` is not in the graph.
