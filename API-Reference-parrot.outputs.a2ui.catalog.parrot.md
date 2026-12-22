# parrot.outputs.a2ui.catalog.parrot

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/__init__.py)

A2UI v1.0 parrot catalog components (Module 5, FEAT-470 TASK-2539).

Importing this package runs each component module's ``@register_component``
side-effect, populating the catalog allowlist under
:data:`~parrot.outputs.a2ui.catalog.base.DEFAULT_CATALOG_ID`
(``https://parrot.dev/catalogs/v1``).

``form`` is intentionally NOT imported here — ``Form`` is retired as a
registered component (spec G6); ``build_form()`` (TASK-2540) replaces it with
a composition helper over Basic Catalog primitives.

## Alias `DEFAULT_CATALOG_ID`

Re-exported from [`parrot.outputs.a2ui.catalog.base.DEFAULT_CATALOG_ID`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `log_catalog_summary`

Re-exported from [`parrot.outputs.a2ui.catalog.log_catalog_summary`](API-Reference-parrot.outputs.a2ui.catalog).
