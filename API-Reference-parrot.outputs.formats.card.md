# parrot.outputs.formats.card

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-visualizations/src/parrot/outputs/formats/card.py)

Card Renderer for AI-Parrot
Displays metrics in HTML card format with comparisons (vs last month, vs last year, etc.)

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Attribute `CARD_SYSTEM_PROMPT`

## Class `CardRenderer`

Renderer for metric cards with comparison data.
Extends BaseRenderer to display metrics in styled HTML cards.

### Method `CardRenderer.render`

Render card(s) as HTML.

`render(response: Any, environment: str = 'html', **kwargs) -> Tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | AIMessage with PandasAgentResponse output |
| `environment` | `str` | `'html'` | Output environment (default: 'html') |
| `**kwargs` |  | `{}` | Additional options |

Returns: `Tuple[str, str]` — Tuple[str, str]: (code, html_content)

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
