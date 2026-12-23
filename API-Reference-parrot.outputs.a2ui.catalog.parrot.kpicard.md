# parrot.outputs.a2ui.catalog.parrot.kpicard

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/kpicard.py)

A2UI ``KPICard`` catalog component (Module 5, FEAT-470 TASK-2539 — v1.0 lowering).

Net-new vocabulary (no prior KPICard model exists): ``label``, ``value``, ``unit``,
``delta``, ``trend``. Display-only (``requires_actions=False``).

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Attribute `KPICARD_INSTRUCTIONS`

## Attribute `KPICARD_SCHEMA`

Type: `dict[str, Any]`

## Class `KPICardComponent`

The ``KPICard`` catalog component (display-only).

### Method `KPICardComponent.lower`

Lower a KPICard to a Basic Catalog ``Card{child: Column}`` tree.

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `LENGTH_CAPS`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._interactions.LENGTH_CAPS`](API-Reference-parrot.outputs.a2ui.catalog.parrot._interactions).

## Alias `TONE_THRESHOLDS_SCHEMA`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._interactions.TONE_THRESHOLDS_SCHEMA`](API-Reference-parrot.outputs.a2ui.catalog.parrot._interactions).

## Alias `interactions_schema`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._interactions.interactions_schema`](API-Reference-parrot.outputs.a2ui.catalog.parrot._interactions).

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
