# parrot.outputs.a2ui.catalog.parrot.mermaiddiagram

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/mermaiddiagram.py)

A2UI ``MermaidDiagram`` catalog component (FEAT-753, Module 2).

The second opaque Parrot-catalog component after ``HtmlDocument`` — with the opposite trust posture:
Mermaid source is a declarative text DSL, so the component is LLM-authorable (NOT ``tool_only``). Safety
lives in :func:`~parrot.outputs.a2ui.graph.mermaid_source.check_mermaid_source`, run by
``validate_envelope`` for every origin. Python never draws: ``lower()`` emits a readable Basic tree whose
last Text carries the exact source under ``parrot_role: "mermaid-source"``.

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `BasicTree`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicTree`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Attribute `MERMAIDDIAGRAM_INSTRUCTIONS`

## Attribute `MERMAIDDIAGRAM_SCHEMA`

Type: `dict[str, Any]`

## Alias `MERMAID_DIAGRAM_TYPES`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.MERMAID_DIAGRAM_TYPES`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `MERMAID_SOURCE_MAX_BYTES`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.MERMAID_SOURCE_MAX_BYTES`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `MERMAID_THEMES`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.MERMAID_THEMES`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Class `MermaidDiagramComponent`

The ``MermaidDiagram`` Parrot-catalog component: opaque, display-only Mermaid source.

### Method `MermaidDiagramComponent.lower`

Lower to ``Card{Column[description, title?, caption?, source]}`` (spec §2 "Lowered tree").

Deterministic: identical input -> byte-identical tree. Never validates (``validate_envelope`` did).

`lower(component: Component, data_model: dict[str, Any]) -> BasicTree`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |
| `data_model` | `dict[str, Any]` |  |  |

Returns: `BasicTree`

## Alias `detect_diagram_type`

Re-exported from [`parrot.outputs.a2ui.graph.mermaid_source.detect_diagram_type`](API-Reference-parrot.outputs.a2ui.graph.mermaid_source).

## Alias `register_component`

Re-exported from [`parrot.outputs.a2ui.catalog.register_component`](API-Reference-parrot.outputs.a2ui.catalog).
