# parrot.outputs.a2ui_renderers._graph_svg

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-visualizations/src/parrot/outputs/a2ui_renderers/_graph_svg.py)

Shared static ``Graph`` SVG renderer (FEAT-529 Module 6).

One implementation, shared by every static lane that draws ``Graph``
inline (interactive-HTML, SSR-HTML, PDF) — spec's "one SVG implementation"
rule, so geometry, accessibility, semantic status roles, and the
degradation boundary agree everywhere instead of three renderers each
hand-rolling their own markup.

**No literal colour anywhere.** Node ``state`` (data) maps to a viz-core
semantic status role via :data:`STATE_TO_STATUS`, and each role maps to a
``DesignSystem`` CSS custom-property NAME (``--accent-green``, not
``#22c55e``) — the SVG references ``var(--token)``, the surrounding page's
own stylesheet (``DesignSystem.stylesheet()``) supplies the actual value.
No JavaScript; no external asset references (pure inline ``<svg>``).

## Attribute `STATE_TO_STATUS`

Type: `dict[str, str]`

## Function `render_graph_svg`

Render a baked ``Graph`` component's props to a static SVG string.

`render_graph_svg(props: dict[str, Any], *, theme: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `props` | `dict[str, Any]` |  | The ``Graph`` component's props — either the bare GraphSpec fields (camelCase: ``kind``, ``direction``, ``nodes``, ``edges``, ``groups``, ``layout``, ``accessibleDescription``, ...) or a whole baked ``Component.model_dump()`` dict (also carrying ``id``/``component``/``catalogId``/``action``/ ``metadata``); both shapes work — any wire Component-level key is stripped before reconstructing a ``GraphSpec``. ``data`` (an unresolved binding descriptor, or already-resolved by an upstream bake pass) is never read as a literal ``GraphSpec.data`` value here — callers that need live node-state overlays must apply them to ``nodes``/``edges`` themselves BEFORE calling this function; this renderer draws exactly what ``nodes``/ ``edges`` say. |
| `theme` | `str \| None` | `None` | Unused placeholder for a future per-call override. Every colour reference here is a ``DesignSystem`` CSS custom property NAME (``var(--accent-green)``), resolved by whatever stylesheet wraps the page — never resolved to a literal value in this function, so no theme value is needed to produce correct markup. |

Returns: `str` — A self-contained ``<svg>...</svg>`` string: one shape per node, group bounding boxes, arrow-marked edges styled by ``kind``, a ``<title>`` equal to ``accessibleDescription`` (or a generated summary), and ``data-state``/``data-status`` attributes per node.

Raises:

- `GraphTooLargeError` — When positions must be computed (none were
already supplied) and the graph exceeds
:data:`~parrot.outputs.a2ui.graph.MAX_STATIC_NODES` — the
caller (a renderer module) is expected to catch this and
degrade (spec G8).
