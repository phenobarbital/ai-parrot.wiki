# parrot_tools.mermaid_diagram

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/mermaid_diagram.py)

``MermaidDiagramTool`` — render Mermaid source as an inline A2UI ``MermaidDiagram`` surface (FEAT-753).

Reachable via the legacy path too (``parrot.tools`` meta_path finder):
``from parrot.tools.mermaid_diagram import MermaidDiagramTool``.

## Class `MermaidDiagramArgs`

Arguments for rendering a Mermaid diagram as an inline A2UI surface.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `source` | `str` |  |
| `title` | `str \| None` |  |
| `caption` | `str \| None` |  |
| `theme` | `str \| None` |  |
| `accessible_description` | `str \| None` |  |

## Class `MermaidDiagramTool`

Render Mermaid source as an inline A2UI ``MermaidDiagram`` surface.

Use it when the answer is best shown as a diagram (sequence, class, ER, state, flowchart, gantt, pie,
mindmap, gitGraph, C4, …). The source is validated (size cap, no init directives, no click/javascript
statements) and returned as an A2UI envelope the chat UI renders inline; text-only channels show the
source. The bot lifts the envelope only when no interactive/infographic envelope was produced in the
same turn — do not call it alongside an infographic render.
