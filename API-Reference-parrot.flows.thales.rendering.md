# parrot.flows.thales.rendering

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/flows/thales/rendering/__init__.py)

Deterministic deck renderer for the "Thales" research flow (FEAT-425 Module 4).

Pure Python rendering only — no LLM anywhere in this package (spec G4).
``SlideSpec`` renders to slide HTML (:mod:`.slides`); slides + a
``Bibliography`` compose one print-CSS final document, with an optional
real ``.pdf`` via lazy ``weasyprint`` (:mod:`.document`). Charts follow the
FEAT-273/SPK-1 convention: ECharts option-JSON for the browser path,
static SVG for anything that must survive weasyprint (:mod:`.charts`).

## Alias `echarts_option_block`

Re-exported from [`parrot.flows.thales.rendering.charts.echarts_option_block`](API-Reference-parrot.flows.thales.rendering.charts).

## Alias `rasterize_pdf`

Re-exported from [`parrot.flows.thales.rendering.document.rasterize_pdf`](API-Reference-parrot.flows.thales.rendering.document).

## Alias `render_document`

Re-exported from [`parrot.flows.thales.rendering.document.render_document`](API-Reference-parrot.flows.thales.rendering.document).

## Alias `render_slide`

Re-exported from [`parrot.flows.thales.rendering.slides.render_slide`](API-Reference-parrot.flows.thales.rendering.slides).

## Alias `static_svg_chart`

Re-exported from [`parrot.flows.thales.rendering.charts.static_svg_chart`](API-Reference-parrot.flows.thales.rendering.charts).
