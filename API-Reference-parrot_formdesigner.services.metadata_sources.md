# parrot_formdesigner.services.metadata_sources

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/services/metadata_sources.py)

Built-in resolvers for ``FormMetadataField`` sources.

This module owns the dispatch table that maps a ``MetadataSource``
literal (e.g. ``"user_id"``, ``"locale"``) to an async resolver that
extracts the corresponding value from the inbound aiohttp request,
the in-flight ``FormSubmission`` record, and the parent ``FormSchema``.

The resolvers deliberately stay tolerant of missing context (returning
``None`` rather than raising) so the enricher can apply the field's
``default`` substitution and ``required`` semantics uniformly.

## Attribute `BUILTIN_METADATA_SOURCES`

Type: `dict[str, BuiltinResolver]`

## Attribute `BuiltinResolver`

## Alias `FormMetadataField`

Re-exported from [`parrot_formdesigner.core.schema.FormMetadataField`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSchema`

Re-exported from [`parrot_formdesigner.core.schema.FormSchema`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSubmission`

Re-exported from [`parrot_formdesigner.services.submissions.FormSubmission`](API-Reference-parrot_formdesigner.services.submissions).
