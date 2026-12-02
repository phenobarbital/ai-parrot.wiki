# parrot.outputs.a2ui_renderers.interactive_html

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-visualizations/src/parrot/outputs/a2ui_renderers/interactive_html.py)

Interactive-HTML renderer (Module 7, satellite, FEAT-324 spec G7).

Emits a SINGLE self-contained HTML document — vendored Chart.js v4 (MIT,
``formats/assets/chart.umd.min.js``, shared placement convention with the
vendored ECharts bundle) + a small vanilla-JS runtime — driven entirely by
the envelope's ``dataModel``, embedded verbatim as
``<script type="application/json" id="report-data">``. Mirrors the reference
template's ``sdd/artifacts/budget_variance_dashboard_Template.html`` pattern
(data separable from markup) without reproducing its Google-Fonts
``@import`` (system font stack only — zero external network references).

Unlike :class:`~parrot.outputs.a2ui_renderers.ssr_html.SSRHTMLRenderer`
(``interactive=False``, fully static), this renderer intercepts ``Chart``,
``DataTable``, and ``Infographic`` BEFORE catalog lowering (``Chart``/
``DataTable``'s ``lower()`` implementations intentionally degrade to a
text/opaque-property summary — real graphics/table rendering is a RENDERER
concern, same precedent as :class:`~parrot.outputs.a2ui_renderers.echarts.EChartsRenderer`;
``Infographic`` is intercepted so its nested section descriptors can
recurse into the SAME Chart/DataTable interception rather than degrading
them via ``InfographicComponent.lower()``). Every other component renders
via the v1.0 lowering pipeline (composite -> ``to_components()`` -> bake ->
reconstruct -> dispatch by primitive), same order as SSR-HTML (FEAT-470
TASK-2543): a composite must be lowered+flattened BEFORE baking, since
template/binding expansion is exclusively ``bake_envelope``'s job.

**Behavior hooks** (vanilla JS, ES2017, no build step, no dependencies beyond
the vendored Chart.js UMD bundle):

* ``[data-chart-config]`` on a ``<canvas>`` — JSON chart config
  (``type``/``x``/``y``/``data``/``title``/``showLegend``, plus an optional
  ``tabs`` array of ``{"label", "data"}`` day-slices). Chart.js is
  instantiated from this on page load.
* ``trendline`` inside that config — a least-squares line over the first y
  column, fitted IN THE BROWSER so it follows the rows a day-tab or a filter
  leaves on screen, drawn dashed and kept out of the hover readout.
* ``[data-tabs-for="<chart-id>"]`` + ``[data-tab-index]`` buttons — day-tab
  switching: clicking a tab swaps the chart's active data slice
  (``config.tabs[index].data``). Rendered only when the Chart's properties
  carry a ``tabs`` list (optional; a single-dataset chart renders no tabs).
* ``[data-metric-toggle-for="<chart-id>"]`` + ``[data-metric-index]``
  buttons — metric toggle: one button per ``y`` column, toggling that
  series' visibility via Chart.js dataset visibility (rendered only when a
  chart has more than one ``y`` column).
* ``[data-sort-table]`` on a ``<table>`` + ``[data-sort-key]`` on its
  ``<th>`` cells — client-side column sort: reorders the ALREADY-rendered
  ``<tr>`` rows by parsed numeric or lexicographic comparison; no data
  re-fetch, no re-render from the data model.
* ``[data-tabs="<id>"]`` nav + ``[data-tab-index]`` buttons paired with
  ``[data-tabs-panes="<id>"]`` + ``[data-pane-index]`` panes (FEAT-470
  TASK-2544) — the generic ``Tabs`` PRIMITIVE's click-to-switch behavior,
  the same active-class-toggle pattern as the Chart day-tabs above.
* ``[data-filterbar]`` (FEAT-493 TASK-2716) — a ``FilterBar``'s rendered
  root: ``[data-filter-column]`` per filter (searchable multiselect —
  ``[data-msf-toggle]``, ``[data-msf-search]``, ``[data-act="all"/"none"]``,
  and its checkboxes), ``[data-filter-reset="<bar-id>"]`` (global reset),
  ``[data-filter-chips="<bar-id>"]`` / ``[data-filter-summary="<bar-id>"]``
  (live selection chips / summary line). Filtering never re-fetches or
  re-renders from scratch: a filtered ``<table>``'s already-formatted
  ``<tr data-row="...">`` rows (TASK-2711) are only shown/hidden, and each
  chart's ORIGINAL embedded rows (``data-chart-config``) are re-filtered
  and handed back to Chart.js. A filter applies only to a section whose
  bound rows carry that filter's column — checked per-row/per-dataset,
  never a hardcoded map.

All hooks are driven purely by component properties / the embedded data —
never hardcoded to any specific dashboard (the budget-variance example is
TASK-1873's acceptance proof, not part of this implementation).

## Alias `AbstractA2UIRenderer`

Re-exported from [`parrot.outputs.a2ui.renderers.AbstractA2UIRenderer`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `BASIC_CATALOG_ID`

Re-exported from [`parrot.outputs.a2ui.catalog.basic.BASIC_CATALOG_ID`](API-Reference-parrot.outputs.a2ui.catalog.basic).

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Alias `ComponentMetadata`

Re-exported from [`parrot.outputs.a2ui.models.ComponentMetadata`](API-Reference-parrot.outputs.a2ui.models).

## Alias `CreateSurface`

Re-exported from [`parrot.outputs.a2ui.models.CreateSurface`](API-Reference-parrot.outputs.a2ui.models).

## Alias `DEFAULT_CATALOG_ID`

Re-exported from [`parrot.outputs.a2ui.catalog.base.DEFAULT_CATALOG_ID`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `DesignSystem`

Re-exported from [`parrot.outputs.formats.assets.design_system.DesignSystem`](API-Reference-parrot.outputs.formats.assets.design_system).

## Alias `GraphComponent`

Re-exported from [`parrot.outputs.a2ui.catalog.viz_core.graph.GraphComponent`](API-Reference-parrot.outputs.a2ui.catalog.viz_core.graph).

## Alias `GraphSpec`

Re-exported from [`parrot.outputs.a2ui.graph.GraphSpec`](API-Reference-parrot.outputs.a2ui.graph).

## Alias `GraphTooLargeError`

Re-exported from [`parrot.outputs.a2ui.graph.GraphTooLargeError`](API-Reference-parrot.outputs.a2ui.graph).

## Class `InteractiveHTMLRenderer`

Self-contained interactive HTML renderer (vendored Chart.js + vanilla JS).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `theme` | `str` | `'light'` | Default theme name resolved by :class:`~parrot.outputs.formats.assets.design_system.DesignSystem`. |
| `layout` | `str` | `'analytics'` | Default layout name. |

### Method `InteractiveHTMLRenderer.render`

Render an envelope to a self-contained, interactive HTML ``RenderedArtifact``.

`render(envelope: CreateSurface, *, bake: bool = True) -> RenderedArtifact`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `CreateSurface` |  | The validated ``createSurface`` envelope. |
| `bake` | `bool` | `True` | Kept for ABC compatibility; this renderer always resolves ALL bindings via ``bake_envelope`` before rendering (the interactivity comes from client-side JS/day-tabs acting on the ALREADY-resolved data, not from unresolved live pointers). |

Returns: `RenderedArtifact` — A ``RenderedArtifact`` with ``mime_type="text/html"``.

## Alias `MAX_STATIC_NODES`

Re-exported from [`parrot.outputs.a2ui.graph.MAX_STATIC_NODES`](API-Reference-parrot.outputs.a2ui.graph).

## Alias `RenderedArtifact`

Re-exported from [`parrot.outputs.a2ui.artifacts.RenderedArtifact`](API-Reference-parrot.outputs.a2ui.artifacts).

## Alias `RendererCapabilities`

Re-exported from [`parrot.outputs.a2ui.renderers.RendererCapabilities`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `TabSpec`

Re-exported from [`parrot.outputs.a2ui.catalog.base.TabSpec`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `VIZ_CORE_CATALOG_ID`

Re-exported from [`parrot.outputs.a2ui.catalog.viz_core.VIZ_CORE_CATALOG_ID`](API-Reference-parrot.outputs.a2ui.catalog.viz_core).

## Alias `bake_envelope`

Re-exported from [`parrot.outputs.a2ui.baking.bake_envelope`](API-Reference-parrot.outputs.a2ui.baking).

## Alias `degradation_record`

Re-exported from [`parrot.outputs.a2ui.renderers.degrade.degradation_record`](API-Reference-parrot.outputs.a2ui.renderers.degrade).

## Alias `degrade`

Re-exported from [`parrot.outputs.a2ui.renderers.degrade.degrade`](API-Reference-parrot.outputs.a2ui.renderers.degrade).

## Alias `document_shell`

Re-exported from [`parrot.outputs.a2ui_renderers._shell.document_shell`](API-Reference-parrot.outputs.a2ui_renderers._shell).

## Alias `format_cell_html`

Re-exported from [`parrot.outputs.a2ui_renderers._table_format.format_cell_html`](API-Reference-parrot.outputs.a2ui_renderers._table_format).

## Alias `get_component`

Re-exported from [`parrot.outputs.a2ui.catalog.get_component`](API-Reference-parrot.outputs.a2ui.catalog).

## Alias `humanize_key`

Re-exported from [`parrot.outputs.a2ui_renderers._semantics.humanize_key`](API-Reference-parrot.outputs.a2ui_renderers._semantics).

## Alias `intercepts`

Re-exported from [`parrot.outputs.a2ui_renderers._intercept.intercepts`](API-Reference-parrot.outputs.a2ui_renderers._intercept).

## Alias `is_kpi_row`

Re-exported from [`parrot.outputs.a2ui_renderers._semantics.is_kpi_row`](API-Reference-parrot.outputs.a2ui_renderers._semantics).

## Alias `is_numeric_column`

Re-exported from [`parrot.outputs.a2ui_renderers._table_format.is_numeric_column`](API-Reference-parrot.outputs.a2ui_renderers._table_format).

## Alias `kpi_comparison_html`

Re-exported from [`parrot.outputs.a2ui_renderers._semantics.kpi_comparison_html`](API-Reference-parrot.outputs.a2ui_renderers._semantics).

## Alias `kpi_unit_html`

Re-exported from [`parrot.outputs.a2ui_renderers._semantics.kpi_unit_html`](API-Reference-parrot.outputs.a2ui_renderers._semantics).

## Alias `kpi_value_display`

Re-exported from [`parrot.outputs.a2ui_renderers._semantics.kpi_value_display`](API-Reference-parrot.outputs.a2ui_renderers._semantics).

## Attribute `logger`

## Alias `node_extensions`

Re-exported from [`parrot.outputs.a2ui_renderers._semantics.node_extensions`](API-Reference-parrot.outputs.a2ui_renderers._semantics).

## Alias `parrot`

Re-exported from `parrot`.

## Alias `register_a2ui_renderer`

Re-exported from [`parrot.outputs.a2ui.renderers.register_a2ui_renderer`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `render_graph_svg`

Re-exported from [`parrot.outputs.a2ui_renderers._graph_svg.render_graph_svg`](API-Reference-parrot.outputs.a2ui_renderers._graph_svg).

## Alias `semantic_card_class`

Re-exported from [`parrot.outputs.a2ui_renderers._semantics.semantic_card_class`](API-Reference-parrot.outputs.a2ui_renderers._semantics).

## Alias `semantic_text_class`

Re-exported from [`parrot.outputs.a2ui_renderers._semantics.semantic_text_class`](API-Reference-parrot.outputs.a2ui_renderers._semantics).

## Alias `to_components`

Re-exported from [`parrot.outputs.a2ui.catalog.base.to_components`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `to_mermaid`

Re-exported from [`parrot.outputs.a2ui.graph.to_mermaid`](API-Reference-parrot.outputs.a2ui.graph).

## Alias `trend_attr_html`

Re-exported from [`parrot.outputs.a2ui_renderers._semantics.trend_attr_html`](API-Reference-parrot.outputs.a2ui_renderers._semantics).
