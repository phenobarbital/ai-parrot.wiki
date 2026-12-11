# parrot_formdesigner.controls.builtin

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/parrot-formdesigner/src/parrot_formdesigner/controls/builtin.py)

Built-in form-control seed.

Importing this module registers one ``FieldControlMetadata`` entry per
``FieldType`` enum value with the form-control registry. Snippet seeds are
sourced from ``tools.field_helpers.get_form_field_schema_snippets()``;
per-type categorization (``category``, ``icon``, ``render_hint``,
``is_container``, ``supports_constraints``) is encoded as a constant in
this module.

This module is meant to be imported once for its side effect — typically by
``parrot_formdesigner.api.__init__`` so the registry is seeded before any
request hits ``GET /api/v1/form-controls``.

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Alias `get_form_field_schema_snippets`

Re-exported from [`parrot_formdesigner.tools.field_helpers.get_form_field_schema_snippets`](API-Reference-parrot_formdesigner.tools.field_helpers).

## Alias `register_field_control`

Re-exported from [`parrot_formdesigner.controls.registry.register_field_control`](API-Reference-parrot_formdesigner.controls.registry).

## Alias `type_level_value_shape`

Re-exported from [`parrot_formdesigner.renderers.jsonschema.type_level_value_shape`](API-Reference-parrot_formdesigner.renderers.jsonschema).
