# parrot.outputs.formats.structured_map

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-visualizations/src/parrot/outputs/formats/structured_map.py)

FEAT-221: Structured Map Output Mode renderer.

Deterministically converts a per-dataset ``SpatialResult`` (in ``response.data``)
into a :class:`~parrot.models.outputs.StructuredMapConfig` whose ``datasets`` key
carries the per-layer GeoJSON/rows payloads, sets ``response.data`` to the flat
tabular rows the payloads were built from, and returns
``(out_without_data, explanation)`` so the HTTP envelope mirrors the
STRUCTURED_TABLE / STRUCTURED_CHART shape (``data`` = tabular rows,
``output`` = full presentation spec including the GeoJSON).

Key design decisions (mirroring StructuredTableRenderer):
- The **deterministic layer owns data + base schema** — no LLM involvement for
  core column types.
- Presentation metadata (columns, tooltip, label) derives from ``DatasetSpatialProfile``
  registry (deterministic wins).
- An **optional LLM-refine pass** may annotate ambiguous (``string``/``integer``)
  columns with finer ``format`` hints.  Hard types (``number``, ``datetime``,
  ``boolean``) are NEVER changed by the LLM.
- If the refine pass fails/times out, the renderer falls back to the deterministic-only
  schema and never raises.
- Renderer never raises — on any error it returns ``(None, error_message)``.
- Empty layer (zero features) is still emitted as a ``MapLayer`` with an empty payload.
- Both ``data_shape="geojson"`` and ``data_shape="rows"`` are supported per-layer.

## Alias `BaseChart`

Re-exported from [`parrot.outputs.formats.chart.BaseChart`](API-Reference-parrot.outputs.formats.chart).

## Alias `MapColumn`

Re-exported from [`parrot.models.outputs.MapColumn`](API-Reference-parrot.models.outputs).

## Alias `MapLayer`

Re-exported from [`parrot.models.outputs.MapLayer`](API-Reference-parrot.models.outputs).

## Alias `MapQuery`

Re-exported from [`parrot.models.outputs.MapQuery`](API-Reference-parrot.models.outputs).

## Alias `MapViewport`

Re-exported from [`parrot.models.outputs.MapViewport`](API-Reference-parrot.models.outputs).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Attribute `STRUCTURED_MAP_REFINE_PROMPT`

## Attribute `STRUCTURED_MAP_SYSTEM_PROMPT`

## Alias `StructuredMapConfig`

Re-exported from [`parrot.models.outputs.StructuredMapConfig`](API-Reference-parrot.models.outputs).

## Class `StructuredMapRenderer`

Library-agnostic map renderer for the STRUCTURED_MAP output mode (FEAT-221).

Reads the per-dataset ``SpatialResult`` from ``response.data``, builds one
``MapLayer`` per dataset deterministically (columns from
``DatasetSpatialProfile.property_cols`` typed via
:func:`~parrot.outputs.formats.table_types.base_column_types`, tooltip from
the profile hints), optionally refines labels/format hints via a narrow LLM
pass (deterministic wins), computes the viewport from feature bounds, and
returns ``(out_without_data, explanation)``.

The renderer always:

- Sets ``response.data`` to the flat tabular rows (feature properties plus
  ``latitude``/``longitude`` for Point geometries, ``_geometry`` otherwise,
  and a ``layer`` discriminator when the result has multiple layers).
- Includes the per-layer payload list in the config's ``datasets`` key, so
  the GeoJSON travels in ``output``.
- Returns ``(out_without_data, explanation)`` — the structured-map config
  dict with the ``data`` key excluded, paired with the prose explanation.
- Returns ``(None, error_message)`` on any unrecoverable error — never raises.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` | Forwarded to the base renderer. |

### Method `StructuredMapRenderer.render`

Render a structured map configuration from the agent response.

Pipeline:
1. Capture ``explanation`` from ``response.response`` (best-effort).
2. Read the ``SpatialResult`` from ``response.data``.
3. For each dataset/layer: build ``MapColumn`` list, payload, ``MapLayer``.
4. Optional LLM-refine pass for ambiguous column format hints.
5. Compute ``MapViewport`` from feature bounds.
6. Build ``MapQuery`` from originating ``SpatialFilterSpec`` (if present).
7. Build ``StructuredMapConfig`` with the per-layer payloads in
   ``datasets``; exclude ``data`` from output.
8. Set ``response.data`` to the flat tabular rows; return ``(out, explanation)``.

On any error: return ``(None, error_message)`` — never raise.

`render(response: Any, *, environment: str = 'html', row_limit: int | None = None, **kwargs: Any) -> tuple[Any, Any | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | An AIMessage-like object with ``data``, ``output``, and ``response`` attributes. |
| `environment` | `str` | `'html'` | Rendering environment (unused; kept for protocol compat). |
| `row_limit` | `int \| None` | `None` | Optional per-layer row cap for ``data_shape="rows"`` layers. |
| `**kwargs` | `Any` | `{}` | Unused. |

Returns: `tuple[Any, Any | None]` — Tuple[Any, Optional[Any]]:
- On success: ``(config_dict_without_data, explanation_or_None)``
- On failure: ``(None, error_message_str)``

## Alias `StructuredOutputBase`

Re-exported from [`parrot.outputs.formats.structured_base.StructuredOutputBase`](API-Reference-parrot.outputs.formats.structured_base).

## Alias `base_column_types`

Re-exported from [`parrot.outputs.formats.table_types.base_column_types`](API-Reference-parrot.outputs.formats.table_types).

## Attribute `logger`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
