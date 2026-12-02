# parrot.outputs.formats.jinja2

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/jinja2.py)

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Class `Jinja2Renderer`

Renders the output using a Jinja2 template.

### Method `Jinja2Renderer.render`

Renders data using a Jinja2 template asynchronously.

`render(data: Any, **kwargs: Any) -> Tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  | The data to render. |
| `**kwargs` | `Any` | `{}` | Must contain 'env' (a Jinja2 Environment) and 'template' (the template name). |

Returns: `Tuple[str, str]` — A tuple containing the rendered content and the guessed MIME type.

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
