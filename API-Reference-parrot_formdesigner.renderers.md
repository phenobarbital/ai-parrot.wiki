# parrot_formdesigner.renderers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/parrot-formdesigner/src/parrot_formdesigner/renderers/__init__.py)

Form renderers for the forms abstraction layer.

Renderers convert FormSchema + StyleSchema into platform-specific output:
- AdaptiveCardRenderer: Adaptive Card JSON for MS Teams
- HTML5Renderer: HTML5 form fragment for web
- JsonSchemaRenderer: JSON Schema output for custom frontends
- TelegramRenderer: Telegram inline keyboards / WebApp for Telegram bots
- TeamsFormRenderer: MS Teams Adaptive Card with submit envelope
- A2UIFormRenderer: A2UI v1.0 createSurface envelope (requires the
  ``ai-parrot`` extra — FEAT-544)

## Alias `A2UIFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.a2ui.A2UIFormRenderer`](API-Reference-parrot_formdesigner.renderers.a2ui).

## Alias `AbstractFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.AbstractFormRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `AdaptiveCardRenderer`

Re-exported from [`parrot_formdesigner.renderers.adaptive_card.AdaptiveCardRenderer`](API-Reference-parrot_formdesigner.renderers.adaptive_card).

## Alias `HTML5Renderer`

Re-exported from [`parrot_formdesigner.renderers.html5.HTML5Renderer`](API-Reference-parrot_formdesigner.renderers.html5).

## Alias `JsonSchemaRenderer`

Re-exported from [`parrot_formdesigner.renderers.jsonschema.JsonSchemaRenderer`](API-Reference-parrot_formdesigner.renderers.jsonschema).

## Alias `TeamsFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.teams.TeamsFormRenderer`](API-Reference-parrot_formdesigner.renderers.teams).

## Alias `TeamsSubmitEnvelope`

Re-exported from [`parrot_formdesigner.renderers.teams.TeamsSubmitEnvelope`](API-Reference-parrot_formdesigner.renderers.teams).

## Alias `TelegramRenderer`

Re-exported from [`parrot_formdesigner.renderers.telegram.TelegramRenderer`](API-Reference-parrot_formdesigner.renderers.telegram).
