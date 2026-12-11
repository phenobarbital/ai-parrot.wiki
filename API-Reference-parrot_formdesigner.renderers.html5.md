# parrot_formdesigner.renderers.html5

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/parrot-formdesigner/src/parrot_formdesigner/renderers/html5.py)

HTML5 form renderer for FormSchema.

Renders FormSchema + StyleSchema as HTML5 <form> fragments using Jinja2 templates.
Output is a form fragment (not a full page) ready to be embedded in a web application.

## Alias `AbstractFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.AbstractFormRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `AudioFieldRenderer`

Re-exported from [`parrot_formdesigner.renderers.fields.audio.AudioFieldRenderer`](API-Reference-parrot_formdesigner.renderers.fields.audio).

## Alias `DependencyRule`

Re-exported from [`parrot_formdesigner.core.constraints.DependencyRule`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `FallbackRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.FallbackRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `FieldOption`

Re-exported from [`parrot_formdesigner.core.options.FieldOption`](API-Reference-parrot_formdesigner.core.options).

## Alias `FieldRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.FieldRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Alias `FormEventsConfig`

Re-exported from [`parrot_formdesigner.core.events.FormEventsConfig`](API-Reference-parrot_formdesigner.core.events).

## Alias `FormField`

Re-exported from [`parrot_formdesigner.core.schema.FormField`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSchema`

Re-exported from [`parrot_formdesigner.core.schema.FormSchema`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSubsection`

Re-exported from [`parrot_formdesigner.core.schema.FormSubsection`](API-Reference-parrot_formdesigner.core.schema).

## Class `HTML5Renderer`

Renders FormSchema as an HTML5 <form> fragment.

Uses Jinja2 templates (with autoescape=True) to produce HTML that can
be served via API and embedded in any web page.

Output:
- A <form> fragment (no <html>, <head>, <body>)
- HTML5 validation attributes (required, minlength, maxlength, min, max, pattern, step)
- data-depends-on attributes for conditional visibility rules
- CSS classes for layout (form-layout--single_column, form-layout--two_column, etc.)
- content_type="text/html"

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `template_dir` | `str \| Path \| None` | `None` | Optional path to Jinja2 templates directory. Defaults to the bundled templates/ directory via PackageLoader. |

### Method `HTML5Renderer.render`

Render a FormSchema as an HTML5 form fragment.

`render(form: FormSchema, style: StyleSchema | None = None, *, locale: str = 'en', prefilled: dict[str, Any] | None = None, errors: dict[str, str] | None = None, csrf_token: str | None = None) -> RenderedForm`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  | The form schema. |
| `style` | `StyleSchema \| None` | `None` | Style configuration. |
| `locale` | `str` | `'en'` | Locale for i18n label resolution. |
| `prefilled` | `dict[str, Any] \| None` | `None` | Pre-filled field values (field_id -> value). |
| `errors` | `dict[str, str] \| None` | `None` | Field-level error messages (field_id -> message). |
| `csrf_token` | `str \| None` | `None` | Optional per-session CSRF token for the remote event bridge. When provided and the form has lifecycle events, a ``<meta name="parrot-csrf-token">`` tag is prepended to the output and the inline lifecycle script reads it. |

Returns: `RenderedForm` — RenderedForm with HTML string as content and content_type="text/html".

## Alias `LocalizedString`

Re-exported from [`parrot_formdesigner.core.types.LocalizedString`](API-Reference-parrot_formdesigner.core.types).

## Alias `RenderWarning`

Re-exported from [`parrot_formdesigner.core.schema.RenderWarning`](API-Reference-parrot_formdesigner.core.schema).

## Alias `RenderedForm`

Re-exported from [`parrot_formdesigner.core.schema.RenderedForm`](API-Reference-parrot_formdesigner.core.schema).

## Alias `SnippetBundle`

Re-exported from [`parrot_formdesigner.core.snippets.SnippetBundle`](API-Reference-parrot_formdesigner.core.snippets).

## Alias `StyleSchema`

Re-exported from [`parrot_formdesigner.core.style.StyleSchema`](API-Reference-parrot_formdesigner.core.style).

## Attribute `logger`

## Alias `render_worker_boot_block`

Re-exported from [`parrot_formdesigner.renderers.worker_bridge.render_worker_boot_block`](API-Reference-parrot_formdesigner.renderers.worker_bridge).
