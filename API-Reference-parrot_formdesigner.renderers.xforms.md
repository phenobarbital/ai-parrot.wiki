# parrot_formdesigner.renderers.xforms

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/renderers/xforms.py)

XForms 1.1 (W3C) exporter for ``FormSchema``.

Maps a ``FormSchema`` to a W3C XForms 1.1 document using ``lxml``. The
output declares ``xmlns:xf="http://www.w3.org/2002/xforms"`` and
``xmlns:xs="http://www.w3.org/2001/XMLSchema"``. Per Q5 (resolved), V1
emits structural model + UI bindings AND ``<xf:bind>`` constraint
expressions derived from ``FieldConstraints``.

Output format: ``RenderedForm(content=<xml-bytes>,
content_type="application/xml")``.

Limitations:
- ``style`` / ``prefilled`` / ``errors`` arguments are accepted (per the
  base contract) but ignored; they are HTML-only concerns.
- ``DependencyRule`` mapping covers only the simple ``field_id == value``
  case; more complex AND/OR trees fall back to no ``relevant`` attribute.
- ``XFormsRenderer`` does NOT round-trip — there is no parser back to
  ``FormSchema`` (Non-Goal of FEAT-152).

## Alias `AbstractFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.AbstractFormRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `ConditionOperator`

Re-exported from [`parrot_formdesigner.core.constraints.ConditionOperator`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `DependencyRule`

Re-exported from [`parrot_formdesigner.core.constraints.DependencyRule`](API-Reference-parrot_formdesigner.core.constraints).

## Attribute `EV_NS`

## Alias `FallbackRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.FallbackRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `FieldConstraints`

Re-exported from [`parrot_formdesigner.core.constraints.FieldConstraints`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `FieldOption`

Re-exported from [`parrot_formdesigner.core.options.FieldOption`](API-Reference-parrot_formdesigner.core.options).

## Alias `FieldRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.FieldRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Alias `FormField`

Re-exported from [`parrot_formdesigner.core.schema.FormField`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSchema`

Re-exported from [`parrot_formdesigner.core.schema.FormSchema`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSection`

Re-exported from [`parrot_formdesigner.core.schema.FormSection`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSubsection`

Re-exported from [`parrot_formdesigner.core.schema.FormSubsection`](API-Reference-parrot_formdesigner.core.schema).

## Alias `LocalizedString`

Re-exported from [`parrot_formdesigner.core.types.LocalizedString`](API-Reference-parrot_formdesigner.core.types).

## Attribute `NSMAP`

## Alias `RenderedForm`

Re-exported from [`parrot_formdesigner.core.schema.RenderedForm`](API-Reference-parrot_formdesigner.core.schema).

## Alias `StyleSchema`

Re-exported from [`parrot_formdesigner.core.style.StyleSchema`](API-Reference-parrot_formdesigner.core.style).

## Attribute `XF_NS`

## Class `XFormsRenderer`

Render a ``FormSchema`` as an XForms 1.1 (W3C) document.

Output: ``RenderedForm(content=<xml-bytes>, content_type="application/xml")``.

The renderer ignores ``style`` / ``prefilled`` / ``errors`` parameters
(HTML-only concerns) but preserves them for base-class compatibility.

### Method `XFormsRenderer.render`

Render ``form`` as an XForms 1.1 XML document.

`render(form: FormSchema, style: StyleSchema | None = None, *, locale: str = 'en', prefilled: dict[str, Any] | None = None, errors: dict[str, str] | None = None) -> RenderedForm`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  | The form schema. |
| `style` | `StyleSchema \| None` | `None` | Ignored (HTML concern). |
| `locale` | `str` | `'en'` | BCP 47 locale tag for label resolution. |
| `prefilled` | `dict[str, Any] \| None` | `None` | Ignored. |
| `errors` | `dict[str, str] \| None` | `None` | Ignored. |

Returns: `RenderedForm` — ``RenderedForm`` carrying the XML bytes and ``application/xml``.

## Attribute `XS_NS`

## Attribute `logger`
