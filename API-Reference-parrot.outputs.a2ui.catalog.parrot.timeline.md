# parrot.outputs.a2ui.catalog.parrot.timeline

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/timeline.py)

A2UI ``Timeline`` catalog component (Module 5, FEAT-470 TASK-2539 — v1.0 lowering).

Net-new vocabulary: an ordered list of ``events`` each with ``timestamp``, ``title``,
``description``. Lowering keeps events in INPUT order (never re-sorted — determinism
and author intent). Display-only (``requires_actions=False``).

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Attribute `TIMELINE_INSTRUCTIONS`

## Attribute `TIMELINE_SCHEMA`

Type: `dict[str, Any]`

## Class `TimelineComponent`

The ``Timeline`` catalog component (display-only).

### Method `TimelineComponent.lower`

Lower a Timeline to a Basic Catalog ``Column`` tree (title + event rows).

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
