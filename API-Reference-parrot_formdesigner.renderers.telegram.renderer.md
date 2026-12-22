# parrot_formdesigner.renderers.telegram.renderer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/renderers/telegram/renderer.py)

Telegram form renderer.

Analyzes a FormSchema and produces either inline keyboard steps
or a WebApp URL, returned as a TelegramFormPayload inside RenderedForm.

## Alias `AbstractFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.AbstractFormRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `FallbackRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.FallbackRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `FieldOption`

Re-exported from [`parrot_formdesigner.core.options.FieldOption`](API-Reference-parrot_formdesigner.core.options).

## Alias `FieldRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.FieldRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Alias `FormField`

Re-exported from [`parrot_formdesigner.core.schema.FormField`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormFieldCallback`

Re-exported from [`parrot_formdesigner.renderers.telegram.models.FormFieldCallback`](API-Reference-parrot_formdesigner.renderers.telegram.models).

## Alias `FormSchema`

Re-exported from [`parrot_formdesigner.core.schema.FormSchema`](API-Reference-parrot_formdesigner.core.schema).

## Alias `LocalizedString`

Re-exported from [`parrot_formdesigner.core.types.LocalizedString`](API-Reference-parrot_formdesigner.core.types).

## Alias `RenderedForm`

Re-exported from [`parrot_formdesigner.core.schema.RenderedForm`](API-Reference-parrot_formdesigner.core.schema).

## Alias `StyleSchema`

Re-exported from [`parrot_formdesigner.core.style.StyleSchema`](API-Reference-parrot_formdesigner.core.style).

## Alias `TelegramFormPayload`

Re-exported from [`parrot_formdesigner.renderers.telegram.models.TelegramFormPayload`](API-Reference-parrot_formdesigner.renderers.telegram.models).

## Alias `TelegramFormStep`

Re-exported from [`parrot_formdesigner.renderers.telegram.models.TelegramFormStep`](API-Reference-parrot_formdesigner.renderers.telegram.models).

## Alias `TelegramRenderMode`

Re-exported from [`parrot_formdesigner.renderers.telegram.models.TelegramRenderMode`](API-Reference-parrot_formdesigner.renderers.telegram.models).

## Class `TelegramRenderer`

Renders FormSchema as Telegram interactions.

Supports two modes:
- **inline**: Sequential inline keyboard prompts for simple forms.
- **webapp**: A URL to a Telegram WebApp serving the full HTML form.

Auto-selects the mode based on form complexity, with explicit override.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str \| None` | `None` | Base URL for WebApp pages (e.g., "https://example.com"). Falls back to config if None. |
| `html_renderer` | `Any \| None` | `None` | Optional HTML5Renderer for WebApp mode. |

### Method `TelegramRenderer.analyze_form`

Determine optimal rendering mode for a form.

Rules:
- If any field is a text-input, file, or complex type → WEBAPP.
- If any SELECT/MULTI_SELECT has >5 options → WEBAPP.
- If all fields are SELECT (<=5), MULTI_SELECT (<=5), BOOLEAN, or HIDDEN → INLINE.

`analyze_form(form: FormSchema) -> TelegramRenderMode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  | The form schema to analyze. |

Returns: `TelegramRenderMode` — The recommended TelegramRenderMode.

### Method `TelegramRenderer.render`

Render a FormSchema for Telegram.

`render(form: FormSchema, style: StyleSchema | None = None, *, locale: str = 'en', prefilled: dict[str, Any] | None = None, errors: dict[str, str] | None = None, mode: TelegramRenderMode = TelegramRenderMode.AUTO) -> RenderedForm`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  | The form schema to render. |
| `style` | `StyleSchema \| None` | `None` | Optional style configuration (unused in Telegram renderer). |
| `locale` | `str` | `'en'` | BCP 47 locale tag for i18n. |
| `prefilled` | `dict[str, Any] \| None` | `None` | Pre-filled field values. |
| `errors` | `dict[str, str] \| None` | `None` | Validation errors. |
| `mode` | `TelegramRenderMode` | `TelegramRenderMode.AUTO` | Rendering mode. AUTO auto-detects. |

Returns: `RenderedForm` — RenderedForm with TelegramFormPayload as content.

## Attribute `logger`
