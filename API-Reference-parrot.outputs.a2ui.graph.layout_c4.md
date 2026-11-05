# parrot.outputs.a2ui.graph.layout_c4

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/graph/layout_c4.py)

Deterministic C4 layout for ``GraphSpec(kind="c4")`` (FEAT-754, spec §3 Module 3).

Tier 0 = persons, tier 1 = internal elements laid in nested boundary boxes, tier 2 = other ``*_ext``.
Pure integer slot arithmetic, scaled at the end; no networkx.

## Attribute `DEFAULT_BOUNDARY_IN_ROW`

Type: `int`

## Attribute `DEFAULT_SHAPE_IN_ROW`

Type: `int`

## Function `compute_c4_positions`

Compute deterministic C4 positions with no edge-driven cycle handling.

`compute_c4_positions(spec: GraphSpec, *, rank_sep: float = 80.0, node_sep: float = 40.0) -> LayoutResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `GraphSpec` |  |  |
| `rank_sep` | `float` | `80.0` |  |
| `node_sep` | `float` | `40.0` |  |

Returns: `LayoutResult`

Raises:

- `GraphTooLargeError` — If the graph exceeds ``MAX_STATIC_NODES``.
