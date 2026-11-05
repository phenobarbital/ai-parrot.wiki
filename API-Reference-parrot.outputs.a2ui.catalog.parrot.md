# parrot.outputs.a2ui.catalog.parrot

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/__init__.py)

A2UI v1.0 parrot catalog components (Module 5, FEAT-470 TASK-2539).

Importing this package runs each component module's ``@register_component``
side-effect, populating the catalog allowlist under
:data:`~parrot.outputs.a2ui.catalog.base.DEFAULT_CATALOG_ID`
(``https://parrot.dev/catalogs/v1``).

``form`` is intentionally NOT imported here — ``Form`` is retired as a
registered component (spec G6); ``build_form()`` (TASK-2540) replaces it with
a composition helper over Basic Catalog primitives.

## Submodules

- [`parrot.outputs.a2ui.catalog.parrot.chart`](API-Reference-parrot.outputs.a2ui.catalog.parrot.chart)
- [`parrot.outputs.a2ui.catalog.parrot.datatable`](API-Reference-parrot.outputs.a2ui.catalog.parrot.datatable)
- [`parrot.outputs.a2ui.catalog.parrot.filterbar`](API-Reference-parrot.outputs.a2ui.catalog.parrot.filterbar)
- [`parrot.outputs.a2ui.catalog.parrot.form`](API-Reference-parrot.outputs.a2ui.catalog.parrot.form)
- [`parrot.outputs.a2ui.catalog.parrot.htmldocument`](API-Reference-parrot.outputs.a2ui.catalog.parrot.htmldocument)
- [`parrot.outputs.a2ui.catalog.parrot.infocard`](API-Reference-parrot.outputs.a2ui.catalog.parrot.infocard)
- [`parrot.outputs.a2ui.catalog.parrot.infographic`](API-Reference-parrot.outputs.a2ui.catalog.parrot.infographic)
- [`parrot.outputs.a2ui.catalog.parrot.kpicard`](API-Reference-parrot.outputs.a2ui.catalog.parrot.kpicard)
- [`parrot.outputs.a2ui.catalog.parrot.map`](API-Reference-parrot.outputs.a2ui.catalog.parrot.map)
- [`parrot.outputs.a2ui.catalog.parrot.mermaiddiagram`](API-Reference-parrot.outputs.a2ui.catalog.parrot.mermaiddiagram)
- [`parrot.outputs.a2ui.catalog.parrot.report`](API-Reference-parrot.outputs.a2ui.catalog.parrot.report)
- [`parrot.outputs.a2ui.catalog.parrot.timeline`](API-Reference-parrot.outputs.a2ui.catalog.parrot.timeline)
