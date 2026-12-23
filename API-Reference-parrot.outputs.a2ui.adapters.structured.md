# parrot.outputs.a2ui.adapters.structured

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/adapters/structured.py)

``StructuredXConfig`` → A2UI v1.0 ``CreateSurface`` adapter (FEAT-473 Module 2).

Bridges the deterministic STRUCTURED_CHART / STRUCTURED_TABLE / STRUCTURED_MAP
output path (:mod:`parrot.models.outputs`, FEAT-215/218/221) to the A2UI
``Chart``/``DataTable``/``Map`` parrot-catalog components (FEAT-470), so every
structured response additionally carries a spec-conformant v1.0
``CreateSurface`` alongside its existing ``response.output``/``response.data``
contract (spec §1 G1).

The three ``*_to_surface`` functions are **pure and deterministic**: same
config + rows → byte-identical envelope. No clocks, no uuids inside the
component tree, no network, no LLM tokens (spec D1). Every surface is built
with ``origin=ProducerOrigin.TOOL`` (rows/features may be inlined into the
data model directly — the ``origin=LLM`` inline-data guard, FEAT-473 G8, does
not apply to tool-built surfaces) and validated against BOTH the catalog
allowlist (:func:`~parrot.outputs.a2ui.catalog.validate_envelope`, on the raw
Parrot-catalog surface) and the official jsonschema wire spec
(:func:`~parrot.outputs.a2ui.catalog.validate_message`, on its LOWERED,
Basic-catalog-only form — the vendored ``agent_to_renderer.json``'s
``Component``/``anyComponent`` definition enumerates only the 18 official
Basic Catalog primitives, so a raw ``Chart``/``DataTable``/``Map`` component
cannot validate directly; this is the same two-layer conformance pattern
``tests/outputs/a2ui/conformance/test_all_emitters.py`` established for every
other emitter in this codebase).

One-way import rule (D4): this module imports only the a2ui core plus pure
``parrot.models.outputs`` config models — never agents, ``DatasetManager``,
LLM clients, or ``SpatialResult``. Callers (the satellite
``StructuredOutputBase._route_envelope`` hook, TASK-2563) hand over plain
rows / per-layer feature-dict lists, already canonicalised
(``canonical_records()``, satellite-side).

## Attribute `DEFAULT_ROW_LIMIT`

## Attribute `LAYER_FEATURES_PATH`

## Attribute `ROWS_PATH`

## Attribute `SCHEMA_VERSION`

## Function `chart_to_surface`

Convert a ``StructuredChartConfig`` + rows into a v1.0 ``CreateSurface``.

`chart_to_surface(cfg: StructuredChartConfig, rows: list[dict[str, Any]], *, surface_id: str, row_limit: int = DEFAULT_ROW_LIMIT) -> CreateSurface`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `StructuredChartConfig` |  | The chart configuration (rows/``data`` are ignored — passed separately as ``rows``). |
| `rows` | `list[dict[str, Any]]` |  | The chart's data rows, already canonicalised (JSON-ready). |
| `surface_id` | `str` |  | The surface id to mint (caller-supplied — the satellite mints ``f"{mode}-{uuid4().hex[:8]}"``, FEAT-224 pattern). |
| `row_limit` | `int` | `DEFAULT_ROW_LIMIT` | Maximum rows placed in the data model (``response.data``, set by the caller, keeps the full set regardless). |

Returns: `CreateSurface` — A ``CreateSurface`` with root component ``id="root"``, ``component="Chart"``, every config field as a top-level camelCase prop, ``data={"path": "/rows"}``, and ``dataModel.rows`` (capped).

## Function `config_to_component_props`

Dump a structured config model to top-level, camelCase component props.

`config_to_component_props(cfg: BaseModel, *, exclude: frozenset[str] = _DEFAULT_EXCLUDE) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `BaseModel` |  | A ``StructuredChartConfig``/``StructuredTableConfig``/ ``StructuredMapConfig`` instance. |
| `exclude` | `frozenset[str]` | `_DEFAULT_EXCLUDE` | Field names to drop entirely (the INPUT-ONLY row/feature lists — their data lives in the data model instead, bound via a ``{"path": ...}`` descriptor the caller adds separately). |

Returns: `dict[str, Any]` — A dict of camelCase prop name → JSON-ready value, with ``None`` values dropped (matching the satellite's existing ``exclude={"data"}`` dump convention).

## Function `map_to_surface`

Convert a ``StructuredMapConfig`` + per-layer features into a ``CreateSurface``.

`map_to_surface(cfg: StructuredMapConfig, layer_features: list[list[dict[str, Any]]], *, surface_id: str, row_limit: int = DEFAULT_ROW_LIMIT) -> CreateSurface`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `StructuredMapConfig` |  | The map configuration (``data``/``datasets`` are ignored — per-layer features are passed separately as ``layer_features``, ordered as ``cfg.layers``). Each ``cfg.layers[i].total_count``, when it exceeds ``len(layer_features[i])``, is treated as a more authoritative true count (e.g. a prior spatial-query-level cap distinct from this adapter's own ``row_limit``) and preserved — see the "Known bug fixed" note below. |
| `layer_features` | `list[list[dict[str, Any]]]` |  | One feature-dict list per ``cfg.layers`` entry, ideally the FULL (uncapped) per-layer set so this function's own ``row_limit`` can accurately detect overflow (never ``SpatialResult`` — D4 one-way import rule). |
| `surface_id` | `str` |  | The surface id to mint. |
| `row_limit` | `int` | `DEFAULT_ROW_LIMIT` | Maximum features placed in the data model PER LAYER; overflow sets that layer's ``capped=True`` and bumps ``totalCount`` to at least ``len(features)``. |

Returns: `CreateSurface` — A ``CreateSurface`` with root component ``id="root"``, ``component="Map"``, each ``layers[i]`` binding ``data={"path": "/layers/{i}/features"}``, and ``dataModel.layers[i].features`` (capped).

## Function `root_component`

Return a serialized envelope's root component (``createSurface.components[0]``).

`root_component(envelope: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `dict[str, Any]` |  | A ``serialize()``-shaped dict: ``{"version": "v1.0", "createSurface": {"components": [...], ...}}``. |

Returns: `dict[str, Any]` — The first (and, for surfaces built here, only) component dict — ``id == "root"``.

Raises:

- `KeyError` — If ``envelope`` is not a ``createSurface`` envelope.
- `IndexError` — If ``createSurface.components`` is empty.

## Function `table_to_surface`

Convert a ``StructuredTableConfig`` + rows into a v1.0 ``CreateSurface``.

`table_to_surface(cfg: StructuredTableConfig, rows: list[dict[str, Any]], *, surface_id: str, row_limit: int = DEFAULT_ROW_LIMIT) -> CreateSurface`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `StructuredTableConfig` |  | The table configuration (rows/``data`` are ignored — passed separately as ``rows``). If ``cfg.total_rows`` is set, it is treated as the caller's own true pre-cap count (e.g. a satellite renderer that already capped ``rows`` upstream via its own ``row_limit`` before calling this adapter) and takes precedence over ``len(rows)`` — see the "Known bug fixed" note below. |
| `rows` | `list[dict[str, Any]]` |  | The table's data rows, already canonicalised (JSON-ready). May already be capped by the caller (in which case ``cfg.total_rows``/``cfg.truncated`` must carry the true values) or the full, uncapped set (in which case ``cfg.total_rows`` is typically unset/``None`` and this function computes truth from ``len(rows)`` itself). |
| `surface_id` | `str` |  | The surface id to mint. |
| `row_limit` | `int` | `DEFAULT_ROW_LIMIT` | Maximum rows placed in the data model; overflow sets ``truncated=True``/``totalRows`` accordingly (``response.data`` keeps the full set). |

Returns: `CreateSurface` — A ``CreateSurface`` with root component ``id="root"``, ``component="DataTable"``, ``data={"path": "/rows"}``, and ``dataModel.rows`` (capped).
