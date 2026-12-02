# parrot.flows.thales.rendering.slides

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/thales/rendering/slides.py)

Slide rendering for the "Thales" deck renderer (FEAT-425 Module 4).

Pure, deterministic rendering: a :class:`~parrot.flows.thales.models.SlideSpec`
always renders to byte-identical HTML for the same input. No LLM anywhere in
this module (spec G4).

## Alias `SlideSpec`

Re-exported from [`parrot.flows.thales.models.SlideSpec`](API-Reference-parrot.flows.thales.models).

## Alias `TemplateEngine`

Re-exported from [`parrot.template.engine.TemplateEngine`](API-Reference-parrot.template.engine).

## Alias `echarts_option_block`

Re-exported from [`parrot.flows.thales.rendering.charts.echarts_option_block`](API-Reference-parrot.flows.thales.rendering.charts).

## Function `render_slide`

Render one :class:`SlideSpec` into deterministic HTML.

Charts are only emitted when ``spec.charts`` is non-empty; the template
falls back to the table/quote regions otherwise.

`render_slide(spec: SlideSpec) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `SlideSpec` |  | The slide's structured content (LLM-filled, never HTML). |

Returns: `str` — Deterministic HTML for one slide — the same ``spec`` always renders to byte-identical output.

## Alias `static_svg_chart`

Re-exported from [`parrot.flows.thales.rendering.charts.static_svg_chart`](API-Reference-parrot.flows.thales.rendering.charts).
