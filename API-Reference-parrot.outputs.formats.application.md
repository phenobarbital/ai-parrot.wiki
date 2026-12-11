# parrot.outputs.formats.application

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/application.py)

## Alias `AbstractAppGenerator`

Re-exported from [`parrot.outputs.formats.generators.abstract.AbstractAppGenerator`](API-Reference-parrot.outputs.formats.generators.abstract).

## Class `ApplicationRenderer`

Renderer that wraps the Agent Response into a standalone Application.
Supports: Streamlit, Panel.

### Method `ApplicationRenderer.render`

Render response using the requested Application Generator.

`render(response: Any, environment: str = 'terminal', app_type: str = 'streamlit', **kwargs) -> Tuple[Any, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `environment` | `str` | `'terminal'` |  |
| `app_type` | `str` | `'streamlit'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[Any, Any]`

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Attribute `GENERATORS`

Type: `Dict[str, Type[AbstractAppGenerator]]`

## Attribute `OUTPUT_APPLICATION_PROMPT`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `PanelGenerator`

Re-exported from [`parrot.outputs.formats.generators.panel.PanelGenerator`](API-Reference-parrot.outputs.formats.generators.panel).

## Alias `StreamlitGenerator`

Re-exported from [`parrot.outputs.formats.generators.streamlit.StreamlitGenerator`](API-Reference-parrot.outputs.formats.generators.streamlit).

## Alias `TerminalGenerator`

Re-exported from [`parrot.outputs.formats.generators.terminal.TerminalGenerator`](API-Reference-parrot.outputs.formats.generators.terminal).

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
