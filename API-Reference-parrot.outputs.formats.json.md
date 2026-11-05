# parrot.outputs.formats.json

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/outputs/formats/json.py)

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Class `JSONRenderer`

Renderer for JSON output.
Handles PandasAgentResponse, DataFrames, Pydantic models, and generic content.
Adapts output format to Terminal (Rich), HTML (Pygments), and Jupyter (Widgets).

### Method `JSONRenderer.render`

Render response as JSON.

`render(response: Any, environment: str = 'default', **kwargs) -> Tuple[Any, Optional[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `environment` | `str` | `'default'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[Any, Optional[Any]]` — Tuple[str, Any]: (json_string, wrapped_content)

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
