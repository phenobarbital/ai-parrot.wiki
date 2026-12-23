# parrot.outputs.formats

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/formats/__init__.py)

## Attribute `RENDERERS`

Type: `dict[OutputMode, type[Renderer]]`

## Alias `RenderError`

Re-exported from [`parrot.outputs.formats.base.RenderError`](API-Reference-parrot.outputs.formats.base).

## Alias `RenderResult`

Re-exported from [`parrot.outputs.formats.base.RenderResult`](API-Reference-parrot.outputs.formats.base).

## Class `Renderer`

Protocol for output renderers.

### Method `Renderer.render`

`render(data: Any, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Any`

## Function `get_infographic_html_renderer`

Return ``InfographicHTMLRenderer`` with its concrete type preserved.

Use this instead of ``get_renderer(OutputMode.INFOGRAPHIC)`` when you
need to call ``render_to_html()``, which is not part of the base
``Renderer`` Protocol.

This is the HTML sibling emission of the A2UI Infographic lane (FEAT-527):
``InfographicToolkit`` renders through this class first and then — by
default — additionally builds a validated A2UI envelope. Neither path is
deprecated; they are permanent, parallel emissions of the same render.

`get_infographic_html_renderer()`

Raises:

- `ImportError` — If the ``ai-parrot-visualizations`` package is not
installed — the renderer moved there in FEAT-200; the message
names the exact pip extra to install.

## Function `get_output_prompt`

Get system prompt for mode.

`get_output_prompt(mode: OutputMode) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `OutputMode` |  |  |

Returns: `str | None`

## Function `get_renderer`

Get the renderer class for the given output mode.

`get_renderer(mode: OutputMode) -> type[Renderer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `OutputMode` |  |  |

Returns: `type[Renderer]`

## Function `has_system_prompt`

Check if mode has a registered system prompt.

`has_system_prompt(mode: OutputMode) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `OutputMode` |  |  |

Returns: `bool`

## Function `register_renderer`

Decorator to register a renderer class and optionally its system prompt.

`register_renderer(mode: OutputMode, system_prompt: str | None = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `OutputMode` |  | OutputMode enum value |
| `system_prompt` | `str \| None` | `None` | Optional system prompt to inject when using this mode |
