# parrot_formdesigner.renderers.pdf

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/parrot-formdesigner/src/parrot_formdesigner/renderers/pdf.py)

PDF AcroForm fillable renderer for ``FormSchema`` (FEAT-152 Wave 2b).

Uses ``reportlab.pdfgen.canvas.Canvas`` + ``canvas.acroForm`` to emit a
fillable PDF (AcroForm). Layout: vertical single-column with section
headers and label-above-input blocks.

Per Q4 (resolved): fields not natively expressible in AcroForm
(``FILE``, ``IMAGE``, ``ARRAY``, ``GROUP``) become flat textfield
placeholders with a form-level meta note listing them.

Output format: ``RenderedForm(content=<pdf-bytes>, content_type="application/pdf",
metadata={"unsupported_fields": [...]})``.

## Alias `AbstractFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.AbstractFormRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Alias `FallbackRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.FallbackRenderer`](API-Reference-parrot_formdesigner.renderers.base).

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

## Class `PdfRenderer`

Render a ``FormSchema`` as a fillable PDF (AcroForm).

Layout: single-column vertical, A4 portrait. Section headers in bold,
label above each input. ``style`` / ``prefilled`` / ``errors`` are
accepted (per the base contract) but only ``prefilled`` is used to
seed default values on textfields where supported.

The renderer logs warnings for unsupported field types
(``FILE``/``IMAGE``/``ARRAY``/``GROUP``) and includes them in
``RenderedForm.metadata["unsupported_fields"]``.

### Method `PdfRenderer.render`

Render ``form`` as a fillable PDF.

`render(form: FormSchema, style: StyleSchema | None = None, *, locale: str = 'en', prefilled: dict[str, Any] | None = None, errors: dict[str, str] | None = None) -> RenderedForm`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  | The form schema. |
| `style` | `StyleSchema \| None` | `None` | Ignored. |
| `locale` | `str` | `'en'` | BCP 47 locale tag for label resolution. |
| `prefilled` | `dict[str, Any] \| None` | `None` | Optional initial values keyed by ``field_id``. |
| `errors` | `dict[str, str] \| None` | `None` | Ignored. |

Returns: `RenderedForm` — ``RenderedForm`` carrying the PDF bytes, ``content_type="application/pdf"``, and a ``metadata["unsupported_fields"]`` list.

## Alias `RenderWarning`

Re-exported from [`parrot_formdesigner.core.schema.RenderWarning`](API-Reference-parrot_formdesigner.core.schema).

## Alias `RenderedForm`

Re-exported from [`parrot_formdesigner.core.schema.RenderedForm`](API-Reference-parrot_formdesigner.core.schema).

## Alias `StyleSchema`

Re-exported from [`parrot_formdesigner.core.style.StyleSchema`](API-Reference-parrot_formdesigner.core.style).

## Alias `UPLOAD_FIELD_TYPES`

Re-exported from [`parrot_formdesigner.core.file_envelope.UPLOAD_FIELD_TYPES`](API-Reference-parrot_formdesigner.core.file_envelope).

## Attribute `logger`
