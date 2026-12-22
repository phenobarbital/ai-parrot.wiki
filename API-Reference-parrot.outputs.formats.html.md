# parrot.outputs.formats.html

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/outputs/formats/html.py)

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Class `HTMLRenderer`

Renderer for HTML output using Panel or simple HTML fallback

### Method `HTMLRenderer.render`

Render response as HTML, returning a primary content object and a wrapped HTML string.

`render(response: Any, **kwargs) -> Tuple[Any, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[Any, Optional[str]]`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Attribute `PANEL_AVAILABLE`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
