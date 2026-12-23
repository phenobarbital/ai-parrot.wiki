# parrot.outputs.a2ui.catalog.parrot.form

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/form.py)

``build_form()`` — v1.0 form composition helper (Module 5, FEAT-470 TASK-2540).

``Form`` is NOT a registered catalog component in v1.0 (spec G6, retired in
TASK-2539): a form is composed directly from Basic Catalog input primitives
(``TextField``/``CheckBox``/``ChoicePicker``/``DateTimeInput``) plus a
``Button`` whose ``action.event`` carries the submit event name and a
``context`` binding every field's current value. This keeps forms fully
interactive on any v1.0-compliant renderer — no bespoke ``Form`` schema, no
degraded "not available" notice.

``build_form()`` is ``ProducerOrigin.TOOL``-only by construction: it emits a
``Button.action``, which the LLM-origin gate (spec G2/D10b) always rejects.

## Class `FormField`

One field in a composed form.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The field's data-model key (bound at ``/<id_prefix>/<name>``). |
| `label` | `str` |  | The field's display label. |
| `input` | `FormFieldInput` |  | Which Basic Catalog input primitive to compose. |
| `required` | `bool` | `False` | Whether a ``required`` check is attached. |
| `options` | `list[dict[str, str]] \| None` | `None` | Required for ``input="select"`` — ``[{"label", "value"}, ...]``. |

## Class `FormSubmit`

The form's submit action descriptor.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  | The submit button's label. |
| `action` | `str` |  | The event name dispatched on submit (``Button.action.event.name``). |

## Function `build_form`

Compose a form from Basic Catalog primitives (spec §2 ``build_form``).

`build_form(*, id_prefix: str, title: str | None, fields: list[FormField], submit: FormSubmit) -> list[Component]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `id_prefix` | `str` |  | Prefix for every generated component id (the returned root ``Column`` itself uses ``id_prefix`` verbatim — pass ``"root"`` to make the form the surface's own root). |
| `title` | `str \| None` |  | Optional form title (rendered as a ``Text``). |
| `fields` | `list[FormField]` |  | The form's fields, in display order. |
| `submit` | `FormSubmit` |  | The submit button's label + dispatched event name. |

Returns: `list[Component]` — A flat list of v1.0 :class:`Component` instances — the root ``Column`` FIRST, followed by every field/title/button component (a valid v1.0 adjacency-list fragment, ready to splice into ``CreateSurface.components``).
