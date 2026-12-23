# parrot.outputs.formats.chart

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-visualizations/src/parrot/outputs/formats/chart.py)

## Class `BaseChart`

Base class for chart renderers - extends BaseRenderer with chart-specific methods

### Method `BaseChart.to_html`

Convert chart object to HTML.

`to_html(chart_obj: Any, mode: str = 'partial', include_code: bool = False, code: Optional[str] = None, theme: str = 'monokai', title: str = 'AI-Parrot Chart', **kwargs) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chart_obj` | `Any` |  | Chart object to render |
| `mode` | `str` | `'partial'` | 'partial' for embeddable HTML or 'complete' for full document |
| `include_code` | `bool` | `False` | Whether to include code section |
| `code` | `Optional[str]` | `None` | Python code to display |
| `theme` | `str` | `'monokai'` | Code highlighting theme |
| `title` | `str` | `'AI-Parrot Chart'` | Document title (for complete mode) |
| `**kwargs` |  | `{}` | Additional parameters passed to _render_chart_content |

Returns: `str` — HTML string based on mode

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Attribute `IPYWIDGETS_AVAILABLE`
