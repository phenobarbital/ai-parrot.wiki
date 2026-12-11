# parrot.outputs.a2ui.catalog.parrot.report

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/report.py)

A2UI ``Report`` composite catalog component (Module 5, FEAT-470 TASK-2539).

Report is a narrative, section-structured document: title/metadata, an ordered list
of sections (heading + rich text + optional embedded catalog components + tables),
and an optional summary. Vocabulary is inspired by the legacy
``TemplateReportRenderer`` (dict/dataclass context flattened into a narrative
template) — inspiration only, no code reuse. Display-only (``requires_actions=False``).

Nested catalog children are lowered through the registry (delegation), keeping the
composite lowering deterministic. Multiple sections lower to ``Tabs`` (one tab per
section); a single section lowers to a plain ``Column``.

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `CatalogValidationError`

Re-exported from [`parrot.outputs.a2ui.catalog.base.CatalogValidationError`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Attribute `REPORT_INSTRUCTIONS`

## Attribute `REPORT_SCHEMA`

Type: `dict[str, Any]`

## Class `ReportComponent`

The ``Report`` composite catalog component (display-only).

### Method `ReportComponent.lower`

Lower a Report to a Basic Catalog ``Card`` tree.

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `TabSpec`

Re-exported from [`parrot.outputs.a2ui.catalog.base.TabSpec`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `get_component`

Re-exported from [`parrot.outputs.a2ui.catalog.get_component`](API-Reference-parrot.outputs.a2ui.catalog).

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
