# parrot.outputs.a2ui.catalog._conformance

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/_conformance.py)

Pure conformance validation for the Parrot A2UI catalog (FEAT-950, Module 3).

This module holds the *props* half of the conformance layer: checking the
cosmetic props of the four components FEAT-950 describes (``KPICard``,
``InfoCard``, ``DataTable``, ``Chart``) plus the LLM-only ``Text`` extension
allow-list, and the matching ``strip_unknown_props`` repair. Both run one shared
analysis, so a validated surface and a stripped one always agree on which
catalog and which schema apply to a component (spec D23).

Nothing here logs: callers (the envelope boundary, the producer) decide whether
a finding is logged, stripped or raised.

## Attribute `COMMON_PROPS`

Type: `Final[frozenset[str]]`

## Attribute `STRIP_COMPONENTS`

Type: `Final[frozenset[str]]`

## Function `component_refs`

Every component id ``component`` references.

``child``/``children`` (via ``_child_ids``) plus ``Tabs.tabs[].child`` and
``Modal.content``.

`component_refs(component: Component) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Component` |  |  |

Returns: `list[str]`

## Function `overlay_chain_issues`

Longest ``openOverlay.contentId`` chain through component subtrees (D7).

A chain is a content id opened from a component, whose subtree (walked through
:func:`component_refs`, so ``Tabs`` and ``Modal`` count) holds a component that
opens another content id, and so on. More than :data:`MAX_OVERLAY_DEPTH` levels is
``OVERLAY_DEPTH_EXCEEDED``; re-opening a content id already on the chain is
``OVERLAY_CYCLE``.

`overlay_chain_issues(components: Sequence[Component]) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `components` | `Sequence[Component]` |  |  |

Returns: `list[dict[str, Any]]`

## Function `strip_unknown_props`

Repair cosmetic findings instead of raising (D18).

Acts only on :data:`STRIP_COMPONENTS` (plus the LLM-origin ``Text`` extension
rule). Unknown props, out-of-enum literals, inverted thresholds and unknown
``Text`` extensions are dropped; over-long strings and ``groupBy`` are
truncated. ``interactions`` is never touched, except ``back.widget`` while ``drill`` is closed (FEAT-983 D4);
structural fields and bindings are never touched
and the inputs are never mutated.

`strip_unknown_props(components: Sequence[Component | dict[str, Any]], *, origin: ProducerOrigin, surface_catalog_id: str | None) -> tuple[list[Component | dict[str, Any]], list[dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `components` | `Sequence[Component \| dict[str, Any]]` |  |  |
| `origin` | `ProducerOrigin` |  |  |
| `surface_catalog_id` | `str \| None` |  |  |

Returns: `tuple[list[Component | dict[str, Any]], list[dict[str, Any]]]` — ``(components, warnings)`` where each warning is ``{code, component, path, prop, action}``.

## Function `validate_components`

Check props, interactions and aggregates of ``components``; return every issue (never logs).

`validate_components(components: Sequence[Component], *, origin: ProducerOrigin, surface_catalog_id: str | None, is_update: bool = False, existing_components: Mapping[str, Component] | None = None, props_mode: Literal['report', 'raise'] = 'report', allow_interactions: bool = True, data_model: Mapping[str, Any] | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `components` | `Sequence[Component]` |  | The proposed (or patch) components. |
| `origin` | `ProducerOrigin` |  | Who authored them; the ``Text`` extension allow-list binds ``LLM`` only. |
| `surface_catalog_id` | `str \| None` |  | The surface's default catalog id. |
| `is_update` | `bool` | `False` | Whether ``components`` is a partial ``UpdateComponents`` patch. |
| `existing_components` | `Mapping[str, Component] \| None` | `None` | Trusted id->component snapshot of the surface (requires ``is_update``). |
| `props_mode` | `Literal['report', 'raise']` | `'report'` | ``"report"`` keeps cosmetic findings ``soft``; ``"raise"`` marks them ``hard``. Diagnostics are never upgraded. |
| `allow_interactions` | `bool` | `True` | ``False`` (inline surfaces) rejects ``interactions`` on incoming components. |
| `data_model` | `Mapping[str, Any] \| None` | `None` | The envelope's data model, when it carries one (checks ``aggregate.source`` paths). |

Returns: `list[dict[str, Any]]` — Issues ``{code, message, path, severity}``.

Raises:

- `ValueError` — If ``existing_components`` is given without ``is_update=True``.
