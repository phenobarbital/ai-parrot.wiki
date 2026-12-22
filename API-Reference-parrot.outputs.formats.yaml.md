# parrot.outputs.formats.yaml

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/outputs/formats/yaml.py)

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Class `YAMLRenderer`

Renderer for YAML output using yaml-rs (Rust) or PyYAML fallback

### Method `YAMLRenderer.render`

Render response as YAML.

`render(response: Any, environment: str = 'default', **kwargs) -> Tuple[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `environment` | `str` | `'default'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[str, Any]` — Tuple[str, Any]: (yaml_string, wrapped_content)

## Attribute `YAML_RS_AVAILABLE`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
