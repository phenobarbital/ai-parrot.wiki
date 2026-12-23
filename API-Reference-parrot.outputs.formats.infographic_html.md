# parrot.outputs.formats.infographic_html

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-visualizations/src/parrot/outputs/formats/infographic_html.py)

Infographic HTML Renderer for AI-Parrot.

Renders InfographicResponse structured output as a self-contained HTML5
document with inline CSS and (optionally) inline ECharts JS for charts.

This renderer is a sibling to InfographicRenderer (JSON); content
negotiation in get_infographic() decides which one to use.

## Attribute `ACCORDION_JS`

## Alias `AccordionBlock`

Re-exported from [`parrot.models.infographic.AccordionBlock`](API-Reference-parrot.models.infographic).

## Alias `AccordionItem`

Re-exported from [`parrot.models.infographic.AccordionItem`](API-Reference-parrot.models.infographic).

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Alias `BlockType`

Re-exported from [`parrot.models.infographic.BlockType`](API-Reference-parrot.models.infographic).

## Alias `BulletListBlock`

Re-exported from [`parrot.models.infographic.BulletListBlock`](API-Reference-parrot.models.infographic).

## Alias `BulletListStyle`

Re-exported from [`parrot.models.infographic.BulletListStyle`](API-Reference-parrot.models.infographic).

## Alias `CalloutBlock`

Re-exported from [`parrot.models.infographic.CalloutBlock`](API-Reference-parrot.models.infographic).

## Alias `CalloutLevel`

Re-exported from [`parrot.models.infographic.CalloutLevel`](API-Reference-parrot.models.infographic).

## Alias `CardGridBlock`

Re-exported from [`parrot.models.infographic.CardGridBlock`](API-Reference-parrot.models.infographic).

## Alias `ChainBlock`

Re-exported from [`parrot.models.infographic.ChainBlock`](API-Reference-parrot.models.infographic).

## Alias `ChainNode`

Re-exported from [`parrot.models.infographic.ChainNode`](API-Reference-parrot.models.infographic).

## Alias `ChangelogEntry`

Re-exported from [`parrot.models.infographic.ChangelogEntry`](API-Reference-parrot.models.infographic).

## Alias `ChartBlock`

Re-exported from [`parrot.models.infographic.ChartBlock`](API-Reference-parrot.models.infographic).

## Alias `ChartDataSeries`

Re-exported from [`parrot.models.infographic.ChartDataSeries`](API-Reference-parrot.models.infographic).

## Alias `ChartType`

Re-exported from [`parrot.models.infographic.ChartType`](API-Reference-parrot.models.infographic).

## Alias `ChecklistBlock`

Re-exported from [`parrot.models.infographic.ChecklistBlock`](API-Reference-parrot.models.infographic).

## Alias `ChecklistItem`

Re-exported from [`parrot.models.infographic.ChecklistItem`](API-Reference-parrot.models.infographic).

## Alias `CodeBlock`

Re-exported from [`parrot.models.infographic.CodeBlock`](API-Reference-parrot.models.infographic).

## Alias `ColumnDef`

Re-exported from [`parrot.models.infographic.ColumnDef`](API-Reference-parrot.models.infographic).

## Alias `DesignSystem`

Re-exported from [`parrot.outputs.formats.assets.design_system.DesignSystem`](API-Reference-parrot.outputs.formats.assets.design_system).

## Alias `DividerBlock`

Re-exported from [`parrot.models.infographic.DividerBlock`](API-Reference-parrot.models.infographic).

## Alias `DocumentMeta`

Re-exported from [`parrot.models.infographic.DocumentMeta`](API-Reference-parrot.models.infographic).

## Alias `GridCard`

Re-exported from [`parrot.models.infographic.GridCard`](API-Reference-parrot.models.infographic).

## Alias `HeroCardBlock`

Re-exported from [`parrot.models.infographic.HeroCardBlock`](API-Reference-parrot.models.infographic).

## Alias `ImageBlock`

Re-exported from [`parrot.models.infographic.ImageBlock`](API-Reference-parrot.models.infographic).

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

Re-exported from [`parrot.models.infographic.InfographicResponse`](API-Reference-parrot.models.infographic).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `ProgressBlock`

Re-exported from [`parrot.models.infographic.ProgressBlock`](API-Reference-parrot.models.infographic).

## Alias `QuoteBlock`

Re-exported from [`parrot.models.infographic.QuoteBlock`](API-Reference-parrot.models.infographic).

## Attribute `SETLANG_JS`

## Alias `StepItem`

Re-exported from [`parrot.models.infographic.StepItem`](API-Reference-parrot.models.infographic).

## Alias `StepsBlock`

Re-exported from [`parrot.models.infographic.StepsBlock`](API-Reference-parrot.models.infographic).

## Alias `SummaryBlock`

Re-exported from [`parrot.models.infographic.SummaryBlock`](API-Reference-parrot.models.infographic).

## Attribute `TAB_JS`

## Alias `TabPane`

Re-exported from [`parrot.models.infographic.TabPane`](API-Reference-parrot.models.infographic).

## Alias `TabViewBlock`

Re-exported from [`parrot.models.infographic.TabViewBlock`](API-Reference-parrot.models.infographic).

## Alias `TableBlock`

Re-exported from [`parrot.models.infographic.TableBlock`](API-Reference-parrot.models.infographic).

## Alias `TableStyle`

Re-exported from [`parrot.models.infographic.TableStyle`](API-Reference-parrot.models.infographic).

## Alias `ThemeConfig`

Re-exported from [`parrot.models.infographic.ThemeConfig`](API-Reference-parrot.models.infographic).

## Alias `TimelineBlock`

Re-exported from [`parrot.models.infographic.TimelineBlock`](API-Reference-parrot.models.infographic).

## Alias `TitleBlock`

Re-exported from [`parrot.models.infographic.TitleBlock`](API-Reference-parrot.models.infographic).

## Alias `TrendDirection`

Re-exported from [`parrot.models.infographic.TrendDirection`](API-Reference-parrot.models.infographic).

## Alias `format_cell`

Re-exported from [`parrot.outputs.a2ui_renderers._table_format.format_cell`](API-Reference-parrot.outputs.a2ui_renderers._table_format).

## Alias `is_numeric_column`

Re-exported from [`parrot.outputs.a2ui_renderers._table_format.is_numeric_column`](API-Reference-parrot.outputs.a2ui_renderers._table_format).

## Attribute `logger`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).

## Alias `theme_registry`

Re-exported from [`parrot.models.infographic.theme_registry`](API-Reference-parrot.models.infographic).
