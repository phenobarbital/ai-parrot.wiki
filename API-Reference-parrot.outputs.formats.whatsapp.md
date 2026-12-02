# parrot.outputs.formats.whatsapp

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/whatsapp.py)

WhatsApp output renderer.

Lightweight renderer that extracts plain text for WhatsApp delivery.
WhatsApp-specific formatting (bold, italic, monospace) is handled
downstream by `convert_markdown_to_whatsapp` in the bridge wrapper.

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Attribute `WHATSAPP_SYSTEM_PROMPT`

## Class `WhatsAppRenderer`

Renderer for WhatsApp output — returns plain text.

### Method `WhatsAppRenderer.render`

Render response as plain text for WhatsApp.

`render(response: Any, environment: str = 'default', export_format: str = 'html', include_code: bool = False, **kwargs) -> Tuple[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `environment` | `str` | `'default'` |  |
| `export_format` | `str` | `'html'` |  |
| `include_code` | `bool` | `False` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[str, Any]`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
