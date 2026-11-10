# parrot.outputs.a2ui.graph

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/graph/__init__.py)

``parrot.outputs.a2ui.graph`` — the ``Graph`` viz-core composite's core vocabulary.

Pure, synchronous modules shared by every renderer and the catalog layer
(FEAT-529): :mod:`.models` (the Pydantic ``GraphSpec`` family),
:mod:`.mermaid` (the Mermaid codecs, including C4), and :mod:`.layout`
(the layered layout, with :mod:`.layout_c4` for C4 placement).

## Alias `C4BoundaryType`

Re-exported from [`parrot.outputs.a2ui.graph.models.C4BoundaryType`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `C4ElementType`

Re-exported from [`parrot.outputs.a2ui.graph.models.C4ElementType`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `C4Level`

Re-exported from [`parrot.outputs.a2ui.graph.models.C4Level`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `C4_LOSSY_FIELDS`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_c4.C4_LOSSY_FIELDS`](API-Reference-parrot.outputs.a2ui.graph.mermaid_c4).

## Alias `Direction`

Re-exported from [`parrot.outputs.a2ui.graph.models.Direction`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `EdgeKind`

Re-exported from [`parrot.outputs.a2ui.graph.models.EdgeKind`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `GraphEdge`

Re-exported from [`parrot.outputs.a2ui.graph.models.GraphEdge`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `GraphGroup`

Re-exported from [`parrot.outputs.a2ui.graph.models.GraphGroup`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `GraphKind`

Re-exported from [`parrot.outputs.a2ui.graph.models.GraphKind`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `GraphLayout`

Re-exported from [`parrot.outputs.a2ui.graph.models.GraphLayout`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `GraphNode`

Re-exported from [`parrot.outputs.a2ui.graph.models.GraphNode`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `GraphSelection`

Re-exported from [`parrot.outputs.a2ui.graph.models.GraphSelection`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `GraphSpec`

Re-exported from [`parrot.outputs.a2ui.graph.models.GraphSpec`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `GraphTooLargeError`

Re-exported from [`parrot.outputs.a2ui.graph.layout.GraphTooLargeError`](API-Reference-parrot.outputs.a2ui.graph.layout).

## Alias `LayoutEngine`

Re-exported from [`parrot.outputs.a2ui.graph.models.LayoutEngine`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `LayoutResult`

Re-exported from [`parrot.outputs.a2ui.graph.layout.LayoutResult`](API-Reference-parrot.outputs.a2ui.graph.layout).

## Alias `MAX_STATIC_NODES`

Re-exported from [`parrot.outputs.a2ui.graph.layout.MAX_STATIC_NODES`](API-Reference-parrot.outputs.a2ui.graph.layout).

## Alias `MERMAID_DIAGRAM_ROUTE_KEY`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.MERMAID_DIAGRAM_ROUTE_KEY`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `MERMAID_DIAGRAM_ROUTE_UTTERANCES`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.MERMAID_DIAGRAM_ROUTE_UTTERANCES`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `MERMAID_DIAGRAM_TYPES`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.MERMAID_DIAGRAM_TYPES`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `MERMAID_SOURCE_MAX_BYTES`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.MERMAID_SOURCE_MAX_BYTES`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `MermaidCodecError`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid.MermaidCodecError`](API-Reference-parrot.outputs.a2ui.graph.mermaid).

## Alias `NodeShape`

Re-exported from [`parrot.outputs.a2ui.graph.models.NodeShape`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `NodeState`

Re-exported from [`parrot.outputs.a2ui.graph.models.NodeState`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `Position`

Re-exported from [`parrot.outputs.a2ui.graph.models.Position`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `RelHint`

Re-exported from [`parrot.outputs.a2ui.graph.models.RelHint`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `VizSize`

Re-exported from [`parrot.outputs.a2ui.graph.models.VizSize`](API-Reference-parrot.outputs.a2ui.graph.models).

## Alias `check_mermaid_source`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.check_mermaid_source`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `compute_c4_positions`

Re-exported from [`parrot.outputs.a2ui.graph.layout_c4.compute_c4_positions`](API-Reference-parrot.outputs.a2ui.graph.layout_c4).

## Alias `compute_positions`

Re-exported from [`parrot.outputs.a2ui.graph.layout.compute_positions`](API-Reference-parrot.outputs.a2ui.graph.layout).

## Alias `detect_diagram_type`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.detect_diagram_type`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `from_mermaid`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid.from_mermaid`](API-Reference-parrot.outputs.a2ui.graph.mermaid).

## Alias `from_mermaid_c4`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_c4.from_mermaid_c4`](API-Reference-parrot.outputs.a2ui.graph.mermaid_c4).

## Alias `graph_spec_from_mermaid_source`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.graph_spec_from_mermaid_source`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `normalize_mermaid_source`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.normalize_mermaid_source`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `to_mermaid`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid.to_mermaid`](API-Reference-parrot.outputs.a2ui.graph.mermaid).

## Alias `to_mermaid_c4`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_c4.to_mermaid_c4`](API-Reference-parrot.outputs.a2ui.graph.mermaid_c4).
