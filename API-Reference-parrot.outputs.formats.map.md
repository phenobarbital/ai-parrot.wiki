# parrot.outputs.formats.map

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/map.py)

## Alias `BaseChart`

Re-exported from [`parrot.outputs.formats.chart.BaseChart`](API-Reference-parrot.outputs.formats.chart).

## Attribute `FOLIUM_DATA_PROMPT`

## Attribute `FOLIUM_SYSTEM_PROMPT`

## Class `FoliumRenderer`

Renderer for Folium maps with support for DataFrames and GeoJSON

### Method `FoliumRenderer.get_expected_content_type`

This renderer can work with both string (code) and DataFrame (data).
We'll handle both in the render method.

`get_expected_content_type() -> type`

Returns: `type`

### Method `FoliumRenderer.execute_code`

Execute Folium map code and return map object.

`execute_code(code: str, pandas_tool: Any = None, execution_state: Optional[Dict[str, Any]] = None, **kwargs) -> Tuple[Any, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `pandas_tool` | `Any` | `None` |  |
| `execution_state` | `Optional[Dict[str, Any]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[Any, Optional[str]]`

### Method `FoliumRenderer.to_html`

Convert Folium map to HTML using BaseChart's standard pipeline.

`to_html(chart_obj: Any, mode: str = 'partial', **kwargs) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chart_obj` | `Any` |  |  |
| `mode` | `str` | `'partial'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `str`

### Method `FoliumRenderer.to_json`

Export map metadata as JSON.

`to_json(chart_obj: Any) -> Optional[Dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chart_obj` | `Any` |  |  |

Returns: `Optional[Dict]`

### Method `FoliumRenderer.render`

Render Folium map.

CRITICAL: Always returns (code, html) tuple
- First return (code): Python code string for response.output
- Second return (html): HTML content for response.response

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

## Attribute `GEOPANDAS_AVAILABLE`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
