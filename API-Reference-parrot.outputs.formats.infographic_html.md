# parrot.outputs.formats.infographic_html

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/infographic_html.py)

Infographic HTML Renderer for AI-Parrot.

Renders InfographicResponse structured output as a self-contained HTML5
document with inline CSS and (optionally) inline ECharts JS for charts.

This renderer is a sibling to InfographicRenderer (JSON); content
negotiation in get_infographic() decides which one to use.

## Attribute `ACCORDION_JS`

## Alias `AccordionBlock`

Re-exported from [`parrot.models.infographic.AccordionBlock`](ref:parrot.models.infographic).

## Alias `AccordionItem`

Re-exported from [`parrot.models.infographic.AccordionItem`](ref:parrot.models.infographic).

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](ref:parrot.outputs.formats.base).

## Alias `BlockType`

Re-exported from [`parrot.models.infographic.BlockType`](ref:parrot.models.infographic).

## Alias `BulletListBlock`

Re-exported from [`parrot.models.infographic.BulletListBlock`](ref:parrot.models.infographic).

## Alias `BulletListStyle`

Re-exported from [`parrot.models.infographic.BulletListStyle`](ref:parrot.models.infographic).

## Alias `CalloutBlock`

Re-exported from [`parrot.models.infographic.CalloutBlock`](ref:parrot.models.infographic).

## Alias `CalloutLevel`

Re-exported from [`parrot.models.infographic.CalloutLevel`](ref:parrot.models.infographic).

## Alias `CardGridBlock`

Re-exported from [`parrot.models.infographic.CardGridBlock`](ref:parrot.models.infographic).

## Alias `ChainBlock`

Re-exported from [`parrot.models.infographic.ChainBlock`](ref:parrot.models.infographic).

## Alias `ChainNode`

Re-exported from [`parrot.models.infographic.ChainNode`](ref:parrot.models.infographic).

## Alias `ChangelogEntry`

Re-exported from [`parrot.models.infographic.ChangelogEntry`](ref:parrot.models.infographic).

## Alias `ChartBlock`

Re-exported from [`parrot.models.infographic.ChartBlock`](ref:parrot.models.infographic).

## Alias `ChartDataSeries`

Re-exported from [`parrot.models.infographic.ChartDataSeries`](ref:parrot.models.infographic).

## Alias `ChartType`

Re-exported from [`parrot.models.infographic.ChartType`](ref:parrot.models.infographic).

## Alias `ChecklistBlock`

Re-exported from [`parrot.models.infographic.ChecklistBlock`](ref:parrot.models.infographic).

## Alias `ChecklistItem`

Re-exported from [`parrot.models.infographic.ChecklistItem`](ref:parrot.models.infographic).

## Alias `CodeBlock`

Re-exported from [`parrot.models.infographic.CodeBlock`](ref:parrot.models.infographic).

## Alias `ColumnDef`

Re-exported from [`parrot.models.infographic.ColumnDef`](ref:parrot.models.infographic).

## Alias `DesignSystem`

Re-exported from [`parrot.outputs.formats.assets.design_system.DesignSystem`](ref:parrot.outputs.formats.assets.design_system).

## Alias `DividerBlock`

Re-exported from [`parrot.models.infographic.DividerBlock`](ref:parrot.models.infographic).

## Alias `DocumentMeta`

Re-exported from [`parrot.models.infographic.DocumentMeta`](ref:parrot.models.infographic).

## Alias `GridCard`

Re-exported from [`parrot.models.infographic.GridCard`](ref:parrot.models.infographic).

## Alias `HeroCardBlock`

Re-exported from [`parrot.models.infographic.HeroCardBlock`](ref:parrot.models.infographic).

## Alias `ImageBlock`

Re-exported from [`parrot.models.infographic.ImageBlock`](ref:parrot.models.infographic).

## Class `InfographicHTMLRenderer`

Renders InfographicResponse as a self-contained HTML5 document.

Produces a complete HTML page with inline CSS (themed via CSS custom
properties) and optional inline ECharts JS for chart blocks.

Usage::

    renderer = InfographicHTMLRenderer()
    html = renderer.render_to_html(infographic_response, theme="dark")

### Method `InfographicHTMLRenderer.render`

Render an AIMessage containing InfographicResponse as HTML.

`render(response: Any, environment: str = 'terminal', export_format: str = 'html', include_code: bool = False, **kwargs) -> Tuple[str, Optional[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | AIMessage with structured_output or output. |
| `environment` | `str` | `'terminal'` | Ignored (always produces HTML). |
| `export_format` | `str` | `'html'` | Ignored. |
| `include_code` | `bool` | `False` | Ignored. |
| `**kwargs` |  | `{}` | May include ``theme`` (str) and ``layout`` (str, ``"analytics"`` \| ``"report"`` \| ``"print"``). |

Returns: `Tuple[str, Optional[Any]]` — Tuple of (html_string, html_string).

### Method `InfographicHTMLRenderer.render_to_html`

Convert InfographicResponse to a complete HTML document.

This method is usable outside the renderer pipeline (e.g. for
PDF export, email embedding, file saving).

`render_to_html(data: Union[InfographicResponse, dict], theme: Optional[str] = None, layout: str = 'analytics') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Union[InfographicResponse, dict]` |  | An ``InfographicResponse`` model or a raw dict. |
| `theme` | `Optional[str]` | `None` | Theme name (falls back to response.theme, then ``"light"``). |
| `layout` | `str` | `'analytics'` | Design-system layout name (FEAT-493 TASK-2712) — one of :attr:`~parrot.outputs.formats.assets.design_system.DesignSystem.LAYOUTS`. Defaults to ``"analytics"`` (the new default look-and-feel); pass ``"report"`` to reproduce this renderer's previous appearance (the legacy ``BASE_CSS``, now ``layout-report.css``). |

Returns: `str` — Complete HTML5 string with inline CSS.

## Alias `InfographicResponse`

Re-exported from [`parrot.models.infographic.InfographicResponse`](ref:parrot.models.infographic).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](ref:parrot.models.outputs).

## Alias `ProgressBlock`

Re-exported from [`parrot.models.infographic.ProgressBlock`](ref:parrot.models.infographic).

## Alias `QuoteBlock`

Re-exported from [`parrot.models.infographic.QuoteBlock`](ref:parrot.models.infographic).

## Attribute `SETLANG_JS`

## Alias `StepItem`

Re-exported from [`parrot.models.infographic.StepItem`](ref:parrot.models.infographic).

## Alias `StepsBlock`

Re-exported from [`parrot.models.infographic.StepsBlock`](ref:parrot.models.infographic).

## Alias `SummaryBlock`

Re-exported from [`parrot.models.infographic.SummaryBlock`](ref:parrot.models.infographic).

## Attribute `TAB_JS`

## Alias `TabPane`

Re-exported from [`parrot.models.infographic.TabPane`](ref:parrot.models.infographic).

## Alias `TabViewBlock`

Re-exported from [`parrot.models.infographic.TabViewBlock`](ref:parrot.models.infographic).

## Alias `TableBlock`

Re-exported from [`parrot.models.infographic.TableBlock`](ref:parrot.models.infographic).

## Alias `TableStyle`

Re-exported from [`parrot.models.infographic.TableStyle`](ref:parrot.models.infographic).

## Alias `ThemeConfig`

Re-exported from [`parrot.models.infographic.ThemeConfig`](ref:parrot.models.infographic).

## Alias `TimelineBlock`

Re-exported from [`parrot.models.infographic.TimelineBlock`](ref:parrot.models.infographic).

## Alias `TitleBlock`

Re-exported from [`parrot.models.infographic.TitleBlock`](ref:parrot.models.infographic).

## Alias `TrendDirection`

Re-exported from [`parrot.models.infographic.TrendDirection`](ref:parrot.models.infographic).

## Alias `format_cell`

Re-exported from [`parrot.outputs.a2ui_renderers._table_format.format_cell`](ref:parrot.outputs.a2ui_renderers._table_format).

## Alias `is_numeric_column`

Re-exported from [`parrot.outputs.a2ui_renderers._table_format.is_numeric_column`](ref:parrot.outputs.a2ui_renderers._table_format).

## Attribute `logger`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](ref:parrot.outputs.formats).

## Alias `theme_registry`

Re-exported from [`parrot.models.infographic.theme_registry`](ref:parrot.models.infographic).
