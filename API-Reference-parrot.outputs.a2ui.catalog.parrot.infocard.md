# parrot.outputs.a2ui.catalog.parrot.infocard

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/infocard.py)

A2UI ``InfoCard`` catalog component (Module 5, FEAT-470 TASK-2539).

Renamed from the pre-v1.0 ``Card`` (spec G9) — the Basic Catalog already owns
the name ``Card`` (a single-child container primitive); this component's
lowering wraps its content in exactly that Basic ``Card`` primitive.
``metadata.extensions.parrot_variant = "card"`` records the parrot semantic
kind for renderers that want to style parrot cards distinctly.

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Attribute `INFOCARD_INSTRUCTIONS`

## Attribute `INFOCARD_SCHEMA`

Type: `dict[str, Any]`

## Class `InfoCardComponent`

The ``InfoCard`` catalog component (display-only).

### Method `InfoCardComponent.lower`

Lower an InfoCard to a Basic Catalog ``Card{child: Column}`` tree.

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `LENGTH_CAPS`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot._interactions.LENGTH_CAPS`](API-Reference-parrot.outputs.a2ui.catalog.parrot._interactions).

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
