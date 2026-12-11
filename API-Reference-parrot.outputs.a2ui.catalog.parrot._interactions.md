# parrot.outputs.a2ui.catalog.parrot._interactions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/_interactions.py)

Interaction vocabulary for the Parrot A2UI catalog (FEAT-950, Module 1).

Single owner of the phase gate (``ENABLED_FEATURES``, starts closed), the
event/reaction matrix and the seven reaction :class:`FunctionDefinition`s.
Everything here is evaluated lazily: the gate is read from the module global at
call time, never snapshotted (spec D16).

## Attribute `DASHBOARD_PARITY`

Type: `Final[str]`

## Attribute `DASHBOARD_PARITY_PROPS`

Type: `Final[dict[str, tuple[str, ...]]]`

## Attribute `DATE_RECIPE_PATTERN`

Type: `Final[str]`

## Attribute `DATE_RECIPE_SCHEMA`

Type: `Final[dict[str, Any]]`

## Alias `DEFAULT_CATALOG_ID`

Re-exported from [`parrot.outputs.a2ui.catalog.base.DEFAULT_CATALOG_ID`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Attribute `DEFINED_REACTIONS`

Type: `Final[tuple[str, ...]]`

## Attribute `DRILL_SCHEMA`

Type: `Final[dict[str, Any]]`

## Attribute `ENABLED_FEATURES`

Type: `frozenset[str]`

## Attribute `EVENT_FEATURE`

Type: `Final[dict[tuple[str, str], str]]`

## Attribute `EVENT_REACTIONS`

Type: `Final[dict[str, dict[str, frozenset[str]]]]`

## Attribute `FEATURE_REACTIONS`

Type: `Final[dict[str, frozenset[str]]]`

## Attribute `FILTERBAR_V2`

Type: `Final[str]`

## Attribute `FORMAT_RECIPE_SCHEMA`

Type: `Final[dict[str, Any]]`

## Alias `FunctionDefinition`

Re-exported from [`parrot.outputs.a2ui.catalog.base.FunctionDefinition`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Attribute `GATED_COMPONENTS`

Type: `Final[dict[str, str]]`

## Attribute `GROUPED_INTERACTIONS`

Type: `Final[str]`

## Attribute `LENGTH_CAPS`

Type: `Final[dict[str, int]]`

## Attribute `MAP_PARITY`

Type: `Final[str]`

## Attribute `MAP_PARITY_LAYER_PROPS`

Type: `Final[tuple[str, ...]]`

## Attribute `MAP_PARITY_MAP_PROPS`

Type: `Final[tuple[str, ...]]`

## Attribute `MAP_REGIONS`

Type: `Final[str]`

## Attribute `MAP_REGION_PROPS`

Type: `Final[tuple[str, ...]]`

## Attribute `MAX_ACTIONS_PER_EVENT`

Type: `Final[int]`

## Attribute `MAX_OVERLAY_DEPTH`

Type: `Final[int]`

## Attribute `MICRO_CHARTS`

Type: `Final[str]`

## Attribute `MICRO_CHART_VARIANTS`

Type: `Final[tuple[str, ...]]`

## Attribute `MICRO_PIVOT_PROPS`

Type: `Final[tuple[str, ...]]`

## Attribute `POINT_CLICK_CHART_TYPES`

Type: `Final[frozenset[str]]`

## Attribute `RATIO_SUBTOTALS`

Type: `Final[str]`

## Attribute `REPORT_PARITY`

Type: `Final[str]`

## Attribute `TONE_THRESHOLDS_SCHEMA`

Type: `Final[dict[str, Any]]`

## Function `component_offered`

True unless ``name`` is a gated parrot component whose gate is closed (read at call time, D16).

`component_offered(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `bool`

## Function `interactions_schema`

Schema of ``interactions`` for ``component``.

`interactions_schema(component: str, *, enabled_only: bool = True) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `str` |  | Component name (``"Chart"``, ``"DataTable"``, ...). |
| `enabled_only` | `bool` | `True` | Drop events whose feature is not enabled. |

Returns: `dict[str, Any] | None` — The object schema, or ``None`` when the component emits nothing (or no event remains once the closed phases are dropped).

## Function `max_group_levels`

Return 4 when ``nested-grouping`` is enabled, else 2.

`max_group_levels() -> int`

Returns: `int`

## Function `offered_reaction_args`

Args schema of reaction ``name`` limited to the enabled phase (FEAT-983 D4, D6).

``back`` loses ``widget`` while ``drill`` is closed; ``clear.scope`` offers ``selection`` and ``drill``
only with their features. Read lazily from ``ENABLED_FEATURES``; never mutates ``_ARGS``.

`offered_reaction_args(name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `dict[str, Any]`

Raises:

- `KeyError` — If ``name`` is not one of :data:`DEFINED_REACTIONS`.

## Function `offered_schema`

Return the schema of ``component`` limited to what is offered in the enabled phase.

Never mutates ``schema``.

`offered_schema(component: str, schema: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `str` |  |  |
| `schema` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

## Function `reaction_args_schema`

Return a deep copy of the argument schema of reaction ``name``.

`reaction_args_schema(name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `dict[str, Any]`

Raises:

- `KeyError` — If ``name`` is not one of :data:`DEFINED_REACTIONS`.

## Alias `register_function`

Re-exported from [`parrot.outputs.a2ui.catalog.register_function`](API-Reference-parrot.outputs.a2ui.catalog).

## Function `render_instructions`

Resolve the phase-gated segments of a component's ``INSTRUCTIONS`` against the current gate.

A segment is written ``⟦feature|text⟧`` (kept when ``feature`` is enabled; ``*`` means any feature),
or ``⟦!feature|text⟧`` (kept when it is not). Terms may be joined with ``+``
(``⟦cross-filter+!grouped-interactions|text⟧``): the segment is kept when every term holds.
Read at call time, never snapshotted (D16).

`render_instructions(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`

## Function `shipped_reactions`

Reactions of the enabled features, read from ``ENABLED_FEATURES`` at call time.

`shipped_reactions() -> frozenset[str]`

Returns: `frozenset[str]`
