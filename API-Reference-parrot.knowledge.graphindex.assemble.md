# parrot.knowledge.graphindex.assemble

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/graphindex/assemble.py)

Graph assembly stage for GraphIndex.

Builds a ``rustworkx.PyDiGraph`` from streams of ``UniversalNode`` and
``UniversalEdge``.  Node payloads are lightweight metadata dicts (IDs, kind,
title, domain_tags); source content is referenced via ``content_ref``, not
stored in the graph.

Per-tenant isolation: each ``GraphAssembler`` instance is scoped to a single
tenant, consistent with ``ArangoOntologyGraphStore`` isolation patterns.

## Class `GraphAssembler`

Build and query a rustworkx PyDiGraph from UniversalNode/UniversalEdge streams.

Maintains per-tenant graph isolation.  Node payloads are lightweight
metadata dicts (IDs, kind, title, domain_tags); source content is
referenced via ``content_ref``, not stored in the graph.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant identifier for graph isolation. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `graph` | `rustworkx.PyDiGraph` |  |
| `node_count` | `int` | Number of nodes in the graph. |
| `edge_count` | `int` | Number of edges in the graph. |

### Method `GraphAssembler.add_node`

Add a node to the graph.  Updates existing payload on duplicate ``node_id``.

`add_node(node: UniversalNode) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `UniversalNode` |  | ``UniversalNode`` to add. |

Returns: `int` — The rustworkx integer index for the node.

### Method `GraphAssembler.add_edge`

Add an edge to the graph.  Skips if source/target missing.

`add_edge(edge: UniversalEdge) -> Optional[int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `edge` | `UniversalEdge` |  | ``UniversalEdge`` to add. |

Returns: `Optional[int]` — The rustworkx edge index, or ``None`` if the edge was skipped.

### Method `GraphAssembler.add_nodes`

Batch-add nodes to the graph.

`add_nodes(nodes: list[UniversalNode]) -> list[int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `list[UniversalNode]` |  | List of nodes to add. |

Returns: `list[int]` — List of rustworkx integer indices in the same order.

### Method `GraphAssembler.add_edges`

Batch-add edges to the graph.

`add_edges(edges: list[UniversalEdge]) -> list[Optional[int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `edges` | `list[UniversalEdge]` |  | List of edges to add. |

Returns: `list[Optional[int]]` — List of edge indices (``None`` for skipped edges).

### Method `GraphAssembler.get_node`

Get node payload by ``node_id``.

`get_node(node_id: str) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The application-level node identifier. |

Returns: `Optional[dict]` — Node payload dict, or ``None`` if not found.

### Method `GraphAssembler.get_neighbors`

Get neighboring node payloads.

`get_neighbors(node_id: str, direction: str = 'outgoing') -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The node to query. |
| `direction` | `str` | `'outgoing'` | ``"outgoing"``, ``"incoming"``, or ``"both"``. |

Returns: `list[dict]` — List of neighbor payload dicts.

### Method `GraphAssembler.get_edges_for_node`

Get edge payloads connected to a node.

`get_edges_for_node(node_id: str, direction: str = 'both') -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The node to query. |
| `direction` | `str` | `'both'` | ``"outgoing"``, ``"incoming"``, or ``"both"``. |

Returns: `list[dict]` — List of edge payload dicts.

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `logger`
