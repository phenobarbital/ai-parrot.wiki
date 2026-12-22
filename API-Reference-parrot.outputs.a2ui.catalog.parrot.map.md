# parrot.outputs.a2ui.catalog.parrot.map

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/map.py)

A2UI ``Map`` catalog component (Module 5, FEAT-470 TASK-2539 — v1.0 lowering).

Schema vocabulary is derived from ``StructuredMapConfig``/``MapLayer``/
``MapViewport``/``MapQuery`` (``parrot.models.outputs``) via
:func:`derive_schema` (FEAT-473 G2): ``layers`` (full ``MapLayer`` vocabulary —
``layer``, ``columns``, ``tooltipTemplate``, ``labelField``, ``dataShape``,
``totalCount``, ``capped``, ``geodesic``, ``markerColor``), ``viewport``,
``query``, ``baseLayer``, ``title``, ``description``. The INPUT-ONLY ``data``/
``datasets`` arrays are replaced by data-model bindings.

``lower()`` degrades a Map to a static-friendly Basic tree (title/description Text
plus a layer-summary Column). Interactive tiles are the folium-map renderer's native
path (Module 7, satellite) — no geo/folium markup appears in the lowered tree.

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Attribute `MAP_INSTRUCTIONS`

## Attribute `MAP_SCHEMA`

Type: `dict[str, Any]`

## Class `MapComponent`

The ``Map`` catalog component (display-only, ``requires_actions=False``).

### Method `MapComponent.lower`

Lower a Map to a static-friendly Basic Catalog ``Card{child: Column}`` tree.

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `StructuredMapConfig`

Re-exported from [`parrot.models.outputs.StructuredMapConfig`](API-Reference-parrot.models.outputs).

## Alias `derive_schema`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._derive.derive_schema`](API-Reference-parrot.outputs.a2ui.catalog.parrot._derive).

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
