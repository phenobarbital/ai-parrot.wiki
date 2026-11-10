# parrot_formdesigner.api

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/api/__init__.py)

parrot_formdesigner.api — JSON REST surface.

Public API:

    from parrot_formdesigner.api import setup_form_api

Importing this package triggers two side effects:

1. ``parrot_formdesigner.controls.builtin`` is imported, seeding the
   form-control registry with one entry per ``FieldType``.
2. ``navigator_auth.decorators`` is imported (HARD dependency).

If ``navigator-auth`` is not installed, ``import parrot_formdesigner.api``
raises ``ImportError``.

## Alias `SubmittedCallback`

Re-exported from [`parrot_formdesigner.api.submission_events.SubmittedCallback`](API-Reference-parrot_formdesigner.api.submission_events).

## Alias `SubmittedEvent`

Re-exported from [`parrot_formdesigner.api.submission_events.SubmittedEvent`](API-Reference-parrot_formdesigner.api.submission_events).

## Alias `setup_form_api`

Re-exported from [`parrot_formdesigner.api.routes.setup_form_api`](API-Reference-parrot_formdesigner.api.routes).
