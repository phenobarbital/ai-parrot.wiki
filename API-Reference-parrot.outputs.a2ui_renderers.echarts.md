# parrot.outputs.a2ui_renderers.echarts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-visualizations/src/parrot/outputs/a2ui_renderers/echarts.py)

ECharts payload renderer (Module 5, satellite).

Deterministic replacement for the legacy ``formats/echarts.py`` (which loaded ECharts
from a CDN). This renderer emits the ECharts **option JSON** as its primary output from
a baked ``Chart`` component's data; an optional HTML wrap inlines the *vendored*
``formats/assets/echarts.min.js`` bundle (never a CDN ``<script src>``).

Security (G1): no code strings, no ``exec``; the option payload is a plain dict built
from validated component data.

## Alias `AbstractA2UIRenderer`

Re-exported from [`parrot.outputs.a2ui.renderers.AbstractA2UIRenderer`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `BASIC_CATALOG_ID`

Re-exported from [`parrot.outputs.a2ui.catalog.basic.BASIC_CATALOG_ID`](API-Reference-parrot.outputs.a2ui.catalog.basic).

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Alias `CreateSurface`

Re-exported from [`parrot.outputs.a2ui.models.CreateSurface`](API-Reference-parrot.outputs.a2ui.models).

## Alias `DEFAULT_CATALOG_ID`

Re-exported from [`parrot.outputs.a2ui.catalog.base.DEFAULT_CATALOG_ID`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Class `EChartsRenderer`

Chart/Graph-component → ECharts option JSON renderer (+ optional vendored HTML wrap).

### Method `EChartsRenderer.render`

Render the first Chart or viz-core Graph component to an ECharts option.

Graph is dispatched BEFORE Chart (spec Implementation Notes): a
viz-core ``Graph`` (resolved catalog-aware, via the satellite's
shared ``resolve_component_catalog`` helper — spec §7 "sibling spec
overlap") wins over a Parrot ``Chart`` if both are somehow present.

`render(envelope: CreateSurface, *, bake: bool = True, wrap_html: bool = False) -> RenderedArtifact`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `CreateSurface` |  | The validated envelope containing a ``Chart`` or viz-core ``Graph`` component. |
| `bake` | `bool` | `True` | Bindings are always resolved (static output). |
| `wrap_html` | `bool` | `False` | When ``True``, emit a self-contained HTML document inlining the vendored ECharts bundle instead of raw option JSON. |

Returns: `RenderedArtifact` — A ``RenderedArtifact`` (``application/json`` or ``text/html``); any sibling component this renderer does not render is recorded in ``metadata["degraded"]`` (AC-G3 — degradation must be visible, never silent).

Raises:

- `ValueError` — If the envelope contains neither a ``Chart`` nor a
viz-core ``Graph`` component.

## Alias `GraphEdge`

Re-exported from [`parrot.outputs.a2ui.graph.GraphEdge`](API-Reference-parrot.outputs.a2ui.graph).

## Alias `GraphSpec`

Re-exported from [`parrot.outputs.a2ui.graph.GraphSpec`](API-Reference-parrot.outputs.a2ui.graph).

## Alias `RenderedArtifact`

Re-exported from [`parrot.outputs.a2ui.artifacts.RenderedArtifact`](API-Reference-parrot.outputs.a2ui.artifacts).

## Alias `RendererCapabilities`

Re-exported from [`parrot.outputs.a2ui.renderers.RendererCapabilities`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `STATE_TO_STATUS`

Re-exported from [`parrot.outputs.a2ui_renderers._graph_svg.STATE_TO_STATUS`](API-Reference-parrot.outputs.a2ui_renderers._graph_svg).

## Alias `VIZ_CORE_CATALOG_ID`

Re-exported from [`parrot.outputs.a2ui.catalog.viz_core.VIZ_CORE_CATALOG_ID`](API-Reference-parrot.outputs.a2ui.catalog.viz_core).

## Alias `bake_envelope`

Re-exported from [`parrot.outputs.a2ui.baking.bake_envelope`](API-Reference-parrot.outputs.a2ui.baking).

## Alias `compute_positions`

Re-exported from [`parrot.outputs.a2ui.graph.compute_positions`](API-Reference-parrot.outputs.a2ui.graph).

## Alias `degradation_record`

Re-exported from [`parrot.outputs.a2ui.renderers.degrade.degradation_record`](API-Reference-parrot.outputs.a2ui.renderers.degrade).

## Alias `intercepts`

Re-exported from [`parrot.outputs.a2ui_renderers._intercept.intercepts`](API-Reference-parrot.outputs.a2ui_renderers._intercept).

## Attribute `logger`

## Alias `parrot`

Re-exported from `parrot`.

## Alias `register_a2ui_renderer`

Re-exported from [`parrot.outputs.a2ui.renderers.register_a2ui_renderer`](API-Reference-parrot.outputs.a2ui.renderers).
