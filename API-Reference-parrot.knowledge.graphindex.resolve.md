# parrot.knowledge.graphindex.resolve

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/graphindex/resolve.py)

Cross-domain resolution stage for GraphIndex.

Level 1 embedding-threshold pass: for each pair of nodes from DIFFERENT
extractors (identified by different source domains), computes cosine
similarity from the FAISS index.  If ``sim > threshold``, emits a
``mentions`` edge with ``provenance=Provenance.INFERRED`` and
``confidence=sim``.

Level 2 LLM verification is deferred to v2.

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Provenance`

Re-exported from [`parrot.knowledge.graphindex.schema.Provenance`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `ResolutionConfig`

Configuration for cross-domain resolution.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `threshold` | `float` | `0.75` | Global cosine similarity threshold.  Pairs with similarity above this value will produce ``mentions`` edges. |
| `max_edges_per_node` | `int` | `10` | Maximum number of inferred edges per source node to prevent combinatorial explosion. |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `threshold` | `float` | `0.75` |  |
| `max_edges_per_node` | `int` | `10` |  |

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `logger`

## Function `resolve_cross_domain`

Discover implicit cross-domain edges via embedding similarity.

For each pair of nodes from different extractors (different domain
strings), checks cosine similarity via the FAISS index.  Emits
``mentions`` edges where similarity exceeds the configured threshold.

`resolve_cross_domain(nodes: list[UniversalNode], embedder: object, config: Optional[ResolutionConfig] = None) -> list[UniversalEdge]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `list[UniversalNode]` |  | All nodes from all extractors. |
| `embedder` | `object` |  | A ``GraphIndexEmbedder`` instance with the FAISS index already populated (i.e., after the embed stage). |
| `config` | `Optional[ResolutionConfig]` | `None` | Resolution configuration.  Uses ``ResolutionConfig()`` defaults if not provided. |

Returns: `list[UniversalEdge]` — List of new ``UniversalEdge`` objects with ``provenance=Provenance.INFERRED``.
