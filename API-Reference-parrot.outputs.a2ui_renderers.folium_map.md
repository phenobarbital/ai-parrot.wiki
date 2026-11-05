# parrot.outputs.a2ui_renderers.folium_map

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-visualizations/src/parrot/outputs/a2ui_renderers/folium_map.py)

Folium map renderer (Module 5, satellite).

Deterministic replacement for the legacy ``formats/map.py`` ``FoliumRenderer`` (which
executed LLM-generated Python via the arbitrary-code sink). This renderer builds the map
**only through folium's Python API from the baked Map component's data** — no code
strings, no ``exec``, nothing LLM-authored.

``folium`` is imported lazily with an actionable error. Note: folium's own generated
HTML references tile-server URLs at *view* time (a runtime map-tile concern, not a
render dependency); the PDF path uses SSR alternatives (TASK-1732).

FEAT-473 (Module 5, G7): when the baked ``Map`` component's ``layers`` carry a
per-layer ``data`` binding (the structured-output adapter's
``/layers/<i>/features`` shape — resolved to an actual feature list by
``bake_envelope``), this renderer builds one ``folium.FeatureGroup`` per
layer, honouring that layer's ``markerColor``/``tooltipTemplate``/
``labelField``/``geodesic``. Older envelopes with a single top-level ``data``
binding (no per-layer ``data``) render exactly as before via the legacy
single-layer path — this is a pure additive extension, not a rewrite.

## Alias `AbstractA2UIRenderer`

Re-exported from [`parrot.outputs.a2ui.renderers.AbstractA2UIRenderer`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `CreateSurface`

Re-exported from [`parrot.outputs.a2ui.models.CreateSurface`](API-Reference-parrot.outputs.a2ui.models).

## Attribute `DEFAULT_CLUSTER_THRESHOLD`

Type: `int`

## Class `FoliumMapRenderer`

Deterministic Map-component → folium HTML renderer.

### Method `FoliumMapRenderer.render`

Render the first Map component to a folium HTML ``RenderedArtifact``.

`render(envelope: CreateSurface, *, bake: bool = True) -> RenderedArtifact`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `CreateSurface` |  | The validated envelope containing a ``Map`` component. |
| `bake` | `bool` | `True` | Bindings are always resolved (static output). |

Returns: `RenderedArtifact` — A ``RenderedArtifact`` with ``mime_type="text/html"``; any sibling component this renderer does not render is recorded in ``metadata["degraded"]`` (AC-G3 — degradation must be visible, never silent).

Raises:

- `ValueError` — If the envelope contains no ``Map`` component.
- `ImportError` — If ``folium`` is unavailable (names the extra).

## Alias `RenderedArtifact`

Re-exported from [`parrot.outputs.a2ui.artifacts.RenderedArtifact`](API-Reference-parrot.outputs.a2ui.artifacts).

## Alias `RendererCapabilities`

Re-exported from [`parrot.outputs.a2ui.renderers.RendererCapabilities`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `VENDORED_ASSET_PATHS`

Re-exported from [`parrot.outputs.a2ui_renderers._map_vendor.VENDORED_ASSET_PATHS`](API-Reference-parrot.outputs.a2ui_renderers._map_vendor).

## Alias `bake_envelope`

Re-exported from [`parrot.outputs.a2ui.baking.bake_envelope`](API-Reference-parrot.outputs.a2ui.baking).

## Function `build_map_document`

Build one folium HTML document from baked Map properties.

Synchronous by design (FEAT-522, spec §2 "Why a new shared builder"):
``InteractiveHTMLRenderer``'s internal render chain
(``_render_top``/``_render_descriptor``) is fully synchronous, so this
function — shared by both :class:`FoliumMapRenderer` (a thin async
wrapper around it) and ``InteractiveHTMLRenderer._render_map`` — must
not be ``async`` and must not ``await`` anything.

`build_map_document(props: dict[str, Any], *, cluster_threshold: int = DEFAULT_CLUSTER_THRESHOLD, cluster_threshold_by_layer: dict[str, int] | None = None) -> tuple[bytes, list[dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `props` | `dict[str, Any]` |  | The single baked ``Map`` component's own top-level props dict (what :meth:`FoliumMapRenderer.render` calls ``map_comp``). |
| `cluster_threshold` | `int` | `DEFAULT_CLUSTER_THRESHOLD` | Default marker-count threshold above which a layer's markers are wrapped in ``folium.plugins.MarkerCluster``. |
| `cluster_threshold_by_layer` | `dict[str, int] \| None` | `None` | Optional per-layer threshold override, keyed by layer name — renderer-internal only, never LLM-settable (spec §2 Data Models / Non-Goals). |

Returns: `tuple[bytes, list[dict[str, Any]]]` — ``(document_bytes, degradations)`` — ``degradations`` is always ``[]`` today (reserved for a future layer-level-skip case; the caller's own sibling-component degradations are built separately, since they need the full baked component list, not just ``props``).

## Alias `degradation_record`

Re-exported from [`parrot.outputs.a2ui.renderers.degrade.degradation_record`](API-Reference-parrot.outputs.a2ui.renderers.degrade).

## Attribute `logger`

## Alias `parrot`

Re-exported from `parrot`.

## Alias `register_a2ui_renderer`

Re-exported from [`parrot.outputs.a2ui.renderers.register_a2ui_renderer`](API-Reference-parrot.outputs.a2ui.renderers).
