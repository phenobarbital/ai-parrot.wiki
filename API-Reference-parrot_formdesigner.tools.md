# parrot_formdesigner.tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/parrot-formdesigner/src/parrot_formdesigner/tools/__init__.py)

Form tools for the forms abstraction layer.

These tools allow LLMs to interact with the form system:
- RequestFormTool: request a form to collect parameters for another tool
- CreateFormTool: create and register a custom form at runtime (TASK-531)
- DatabaseFormTool: generate a form schema from a database table definition (TASK-544)
- field_helpers: helper functions for supported field types and snippets

## Alias `CreateFormTool`

Re-exported from [`parrot_formdesigner.tools.create_form.CreateFormTool`](API-Reference-parrot_formdesigner.tools.create_form).

## Alias `DatabaseFormTool`

Re-exported from [`parrot_formdesigner.tools.database_form.DatabaseFormTool`](API-Reference-parrot_formdesigner.tools.database_form).

## Alias `EditToolkit`

Re-exported from [`parrot_formdesigner.tools.edit_toolkit.EditToolkit`](API-Reference-parrot_formdesigner.tools.edit_toolkit).

## Alias `RequestFormTool`

Re-exported from [`parrot_formdesigner.tools.request_form.RequestFormTool`](API-Reference-parrot_formdesigner.tools.request_form).

## Alias `get_dependency_rule_snippets`

Re-exported from [`parrot_formdesigner.tools.field_helpers.get_dependency_rule_snippets`](API-Reference-parrot_formdesigner.tools.field_helpers).

## Alias `get_form_field_schema_snippets`

Re-exported from [`parrot_formdesigner.tools.field_helpers.get_form_field_schema_snippets`](API-Reference-parrot_formdesigner.tools.field_helpers).

## Alias `list_supported_form_field_types`

Re-exported from [`parrot_formdesigner.tools.field_helpers.list_supported_form_field_types`](API-Reference-parrot_formdesigner.tools.field_helpers).
