# parrot_formdesigner.tools.services

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/parrot-formdesigner/src/parrot_formdesigner/tools/services/__init__.py)

Form-source services for DatabaseFormTool.

This is **parrot_formdesigner.tools.services** (nested under tools/), NOT the
package-level parrot_formdesigner.services/ (which holds FormRegistry,
storage, cache, etc.). The two paths are distinct Python packages; they only
share the name. New form-source strategies live HERE.

Built-in services register at import time. Custom services can register via:

    from parrot_formdesigner.tools.services import register_form_service
    register_form_service("my_service", MyFormService)

before any DatabaseFormTool invocation that targets that service name.

## Alias `AbstractFormService`

Re-exported from [`parrot_formdesigner.tools.services.abstract.AbstractFormService`](API-Reference-parrot_formdesigner.tools.services.abstract).

## Alias `NetworkninjaFormService`

Re-exported from [`parrot_formdesigner.tools.services.networkninja.NetworkninjaFormService`](API-Reference-parrot_formdesigner.tools.services.networkninja).

## Alias `get_form_service`

Re-exported from [`parrot_formdesigner.tools.services.registry.get_form_service`](API-Reference-parrot_formdesigner.tools.services.registry).

## Alias `list_form_services`

Re-exported from [`parrot_formdesigner.tools.services.registry.list_form_services`](API-Reference-parrot_formdesigner.tools.services.registry).

## Alias `register_form_service`

Re-exported from [`parrot_formdesigner.tools.services.registry.register_form_service`](API-Reference-parrot_formdesigner.tools.services.registry).
