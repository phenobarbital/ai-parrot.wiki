# parrot.outputs.formats.echarts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-visualizations/src/parrot/outputs/formats/echarts.py)

## Alias `BaseChart`

Re-exported from [`parrot.outputs.formats.chart.BaseChart`](API-Reference-parrot.outputs.formats.chart).

## Attribute `ECHARTS_BASE_PROMPT`

## Attribute `ECHARTS_SYSTEM_PROMPT`

## Alias `EChartsMapsMixin`

Re-exported from [`parrot.outputs.formats.mixins.emaps.EChartsMapsMixin`](API-Reference-parrot.outputs.formats.mixins.emaps).

## Class `EChartsRenderer`

Renderer for Apache ECharts (JSON Configuration)

### Method `EChartsRenderer.execute_code`

Parse and validate ECharts JSON configuration.

`execute_code(code: str, pandas_tool: Any = None, **kwargs) -> Tuple[Any, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `pandas_tool` | `Any` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[Any, Optional[str]]`

### Method `EChartsRenderer.to_html`

Convert ECharts to HTML.

`to_html(chart_obj: Any, mode: str = 'partial', **kwargs) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chart_obj` | `Any` |  |  |
| `mode` | `str` | `'partial'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `str`

### Method `EChartsRenderer.render`

Render ECharts visualization.

`render(response: Any, theme: str = 'monokai', environment: str = 'html', include_code: bool = False, html_mode: str = 'partial', **kwargs) -> Tuple[Any, Optional[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `theme` | `str` | `'monokai'` |  |
| `environment` | `str` | `'html'` |  |
| `include_code` | `bool` | `False` |  |
| `html_mode` | `str` | `'partial'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[Any, Optional[Any]]`

## Attribute `IPYWIDGETS_AVAILABLE`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Attribute `RICH_AVAILABLE`

## Alias `get_echarts_system_prompt_with_geo`

Re-exported from [`parrot.outputs.formats.mixins.emaps.get_echarts_system_prompt_with_geo`](API-Reference-parrot.outputs.formats.mixins.emaps).

## Attribute `logger`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
