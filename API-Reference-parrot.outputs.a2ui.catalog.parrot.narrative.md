# parrot.outputs.a2ui.catalog.parrot.narrative

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/narrative.py)

A2UI ``Narrative`` catalog component (FEAT-985 D16; gated by ``dashboard-parity``).

Static report text (sections with an accent tone) or an agent-generated analysis that the renderer runs only when the
viewer presses Generate. Display-only: no events. The catalog names no agent, URL or credential — the renderer takes the
agent from the host's allow-listed ``explain`` capability.

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Alias `INVALID_PROP_VALUE`

Re-exported from [`parrot.outputs.a2ui.catalog.base.INVALID_PROP_VALUE`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Attribute `NARRATIVE_INSTRUCTIONS`

## Attribute `NARRATIVE_SCHEMA`

Type: `dict[str, Any]`

## Class `NarrativeComponent`

The ``Narrative`` catalog component (display-only; gated by ``dashboard-parity``).

### Method `NarrativeComponent.lower`

Lower to a ``Column`` of plain ``Text`` nodes (title, sections, disclaimer; placeholder for agent-only).

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
