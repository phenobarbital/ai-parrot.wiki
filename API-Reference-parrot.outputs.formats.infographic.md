# parrot.outputs.formats.infographic

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-visualizations/src/parrot/outputs/formats/infographic.py)

Infographic Renderer for AI-Parrot.

Renders InfographicResponse structured output as JSON suitable
for frontend consumption. The renderer validates the block structure
and serializes it; the frontend handles all visual rendering.

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Attribute `INFOGRAPHIC_SYSTEM_PROMPT`

## Class `InfographicRenderer`

Renderer for structured infographic output.

Validates and serializes InfographicResponse blocks as JSON.
The frontend is responsible for visual rendering.

### Method `InfographicRenderer.render`

Render infographic response as structured JSON.

`render(response: Any, environment: str = 'default', **kwargs) -> Tuple[str, Optional[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | AIMessage containing InfographicResponse data. |
| `environment` | `str` | `'default'` | Output environment ('default', 'html', 'terminal'). |
| `**kwargs` |  | `{}` | Additional rendering options. |

Returns: `Tuple[str, Optional[Any]]` — Tuple[str, Any]: (json_string, wrapped_content)

## Alias `InfographicResponse`

Re-exported from [`parrot.models.infographic.InfographicResponse`](API-Reference-parrot.models.infographic).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Function `extract_infographic_data`

Extract infographic data from the AIMessage response.

Module-level extraction shared by both infographic renderers.

Handles multiple scenarios:
1. response.structured_output is an InfographicResponse
2. response.output is an InfographicResponse
3. response.output is a dict with blocks
4. Raw dict/string fallback

`extract_infographic_data(response: Any) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | The AIMessage or raw data. |

Returns: `dict` — Dict representation of the InfographicResponse.

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
