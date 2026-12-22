# parrot.outputs.a2ui.catalog.parrot.chart

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/chart.py)

A2UI ``Chart`` catalog component (Module 5, FEAT-470 TASK-2539 — v1.0 lowering).

Schema vocabulary is derived from ``StructuredChartConfig``
(``parrot.models.outputs`` — FEAT-218/221) via :func:`derive_schema`
(FEAT-473 G2 — schema parity by construction): every config field is a
``CHART_SCHEMA`` property, by construction. The Pydantic class is NOT
imported into the wire format; only its field vocabulary is mirrored into
the JSON Schema.

In A2UI v1.0 the config's INPUT-ONLY ``data`` array is replaced by a data-model
binding: rows are bound via a ``{"path": "/pointer"}`` expression, resolved in
the bake pass. ECharts option-building is renderer-side (satellite) — the
lowered tree here contains only Basic Catalog primitives.

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Attribute `CHART_INSTRUCTIONS`

## Attribute `CHART_SCHEMA`

Type: `dict[str, Any]`

## Class `ChartComponent`

The ``Chart`` catalog component (display-only, ``requires_actions=False``).

### Method `ChartComponent.lower`

Lower a Chart to a Basic Catalog ``Card{child: Column}`` tree.

A chart without a graphics backend degrades to its data summary: title,
a type caption, an axis line, and a series list. Any data-model binding is
passed through untouched (resolution happens in the bake pass).

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Alias `DRILL_SCHEMA`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._interactions.DRILL_SCHEMA`](API-Reference-parrot.outputs.a2ui.catalog.parrot._interactions).

## Alias `StructuredChartConfig`

Re-exported from [`parrot.models.outputs.StructuredChartConfig`](API-Reference-parrot.models.outputs).

## Alias `derive_schema`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._derive.derive_schema`](API-Reference-parrot.outputs.a2ui.catalog.parrot._derive).

## Alias `interactions_schema`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._interactions.interactions_schema`](API-Reference-parrot.outputs.a2ui.catalog.parrot._interactions).

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
