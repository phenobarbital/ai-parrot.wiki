# parrot.outputs.a2ui.catalog.parrot.datatable

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/datatable.py)

A2UI ``DataTable`` catalog component (Module 5, FEAT-470 TASK-2539 — v1.0 lowering).

Schema vocabulary is derived from ``StructuredTableConfig``/``TableColumn``
(``parrot.models.outputs``) via :func:`derive_schema` (FEAT-473 G2): ``columns``
(name/type/title/format), ``totalRows``, ``truncated``, ``explanation``. The
INPUT-ONLY ``data`` array is replaced by a data-model binding. (Parity note:
the derived schema was already a superset of the prior hand-written one — no
new props to surface in ``lower()``/``INSTRUCTIONS`` for this component.)

v1.0 rows are a ``ChildTemplate`` (spec §2/§5): a single row-pattern
:class:`~parrot.outputs.a2ui.catalog.base.BasicNode` (one ``Text`` cell per
declared column, bound via a column-name-RELATIVE ``{"path": "<name>"}``)
materialized once per data-model row by the bake pass (TASK-2538), instead of
this module eagerly walking an already-resolved row list.

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `ChildTemplate`

Re-exported from [`parrot.outputs.a2ui.models.ChildTemplate`](API-Reference-parrot.outputs.a2ui.models).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Attribute `DATATABLE_INSTRUCTIONS`

## Attribute `DATATABLE_SCHEMA`

Type: `dict[str, Any]`

## Alias `DATE_RECIPE_SCHEMA`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._interactions.DATE_RECIPE_SCHEMA`](API-Reference-parrot.outputs.a2ui.catalog.parrot._interactions).

## Class `DataTableComponent`

The ``DataTable`` catalog component (display-only, ``requires_actions=False``).

### Method `DataTableComponent.lower`

Lower a DataTable to a Basic Catalog ``Card`` tree with a row template.

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `StructuredTableConfig`

Re-exported from [`parrot.models.outputs.StructuredTableConfig`](API-Reference-parrot.models.outputs).

## Alias `TONE_THRESHOLDS_SCHEMA`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._interactions.TONE_THRESHOLDS_SCHEMA`](API-Reference-parrot.outputs.a2ui.catalog.parrot._interactions).

## Alias `derive_schema`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._derive.derive_schema`](API-Reference-parrot.outputs.a2ui.catalog.parrot._derive).

## Alias `interactions_schema`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._interactions.interactions_schema`](API-Reference-parrot.outputs.a2ui.catalog.parrot._interactions).

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
