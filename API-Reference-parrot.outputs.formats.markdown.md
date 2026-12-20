# parrot.outputs.formats.markdown

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/markdown.py)

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Attribute `IPYTHON_AVAILABLE`

## Attribute `IPYWIDGETS_AVAILABLE`

## Class `MarkdownRenderer`

Renderer for Markdown output.
Handles PandasAgentResponse (explanation), AIMessage, and generic text.
Adapts output format to Terminal (Rich), HTML, Jupyter, and Panel.

### Method `MarkdownRenderer.render`

Render markdown content.

`render(response: Any, environment: str = 'default', **kwargs) -> Tuple[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `environment` | `str` | `'default'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[str, Any]`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Attribute `PANEL_AVAILABLE`

## Attribute `RICH_AVAILABLE`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
