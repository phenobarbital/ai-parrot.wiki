# parrot_formdesigner.controls

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/controls/__init__.py)

Form-control registry — extensible toolbar metadata.

Public API:

    from parrot_formdesigner.controls import (
        register_field_control, get_controls, iter_controls,
        FieldControlMetadata,
    )

Importing ``parrot_formdesigner.controls.builtin`` seeds the registry with
one entry per ``FieldType`` value. The default seed is loaded by
``parrot_formdesigner.api.__init__`` so that ``GET /api/v1/form-controls``
returns the full list from day one.

## Alias `FieldControlMetadata`

Re-exported from [`parrot_formdesigner.controls.registry.FieldControlMetadata`](API-Reference-parrot_formdesigner.controls.registry).

## Alias `get_controls`

Re-exported from [`parrot_formdesigner.controls.registry.get_controls`](API-Reference-parrot_formdesigner.controls.registry).

## Alias `iter_controls`

Re-exported from [`parrot_formdesigner.controls.registry.iter_controls`](API-Reference-parrot_formdesigner.controls.registry).

## Alias `register_field_control`

Re-exported from [`parrot_formdesigner.controls.registry.register_field_control`](API-Reference-parrot_formdesigner.controls.registry).
