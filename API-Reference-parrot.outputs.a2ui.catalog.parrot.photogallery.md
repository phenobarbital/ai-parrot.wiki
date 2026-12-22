# parrot.outputs.a2ui.catalog.parrot.photogallery

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/photogallery.py)

A2UI ``PhotoGallery`` catalog component (FEAT-981).

A captioned photo grid bound to dataset rows (``data``), with lazy-loading hints and a lightbox
contract rendered by navigator-svelte. Display-only, ungated (spec D7). The Basic Catalog
lowering is a ``Column`` of ``Image`` + caption groups, in input order (Timeline rule).

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Attribute `PHOTOGALLERY_INSTRUCTIONS`

## Attribute `PHOTOGALLERY_SCHEMA`

Type: `dict[str, Any]`

## Class `PhotoGalleryComponent`

The ``PhotoGallery`` catalog component (display-only, ungated).

### Method `PhotoGalleryComponent.lower`

Lower to ``Column`` → title ``Text`` → per photo ``Column(Image, caption Text)``, input order.

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
