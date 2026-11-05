# parrot.outputs.a2ui.catalog.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/base.py)

A2UI component catalog — contract types and registry internals (Module 2).

The catalog is the security allowlist at the heart of spec goal **G1**: only
components with a registered :class:`ComponentDefinition` may appear in an
envelope, so nothing unknown ever reaches a renderer. It also carries:

* the **mandatory lowering contract** (G4/D8) — every registrable component ships
  a pure, deterministic ``lower(component, data_model) -> BasicTree``, enforced at
  registration time (not by convention); and
* the ``requires_actions`` gate (G2/D10b) — LLM-produced envelopes may not contain
  action-bearing components in v1.

This module holds the low-level types and the registry dict. The public decorator
and validation entry points live in :mod:`parrot.outputs.a2ui.catalog` (``__init__``).

## Attribute `ACTION_NOT_ALLOWED_FOR_LLM`

## Class `BasicNode`

A node in a lowered A2UI v1.0 *Basic Catalog* tree.

The output of a component's ``lower()`` is a nested tree of Basic Catalog
primitives (e.g. ``Column``, ``Row``, ``Text``, ``Image``). Unlike the wire
:class:`~parrot.outputs.a2ui.models.Component` (a FLAT adjacency list keyed
by id, ``child``/``children`` referencing OTHER ids in the same list), a
lowered tree nests ``child``/``children`` directly as :class:`BasicNode`
objects — this is an internal, render-facing representation, not a wire
message. :func:`to_components` flattens it (spec §2/§5, TASK-2539).

Props are top-level (``extra="allow"``), mirroring the wire
:class:`~parrot.outputs.a2ui.models.Component` — NOT nested under a
``properties`` key. Presentation semantics that aren't part of the
official wire (parrot's role hints, its own component's original id)
belong in ``metadata.extensions.parrot_role``/``parrot_component_id``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str \| None` | `None` | Optional explicit id. When omitted, :func:`to_components` generates a deterministic ``f"{id_prefix}-{n}"`` id. |
| `component` | `str` |  | Basic Catalog (or Parrot) component name. |
| `child` | `BasicNode \| None` | `None` | A single nested child (for single-child primitives like ``Card``/``Button``). |
| `children` | `list[BasicNode] \| ChildTemplate \| None` | `None` | Nested children (for multi-child primitives like ``Column``/``Row``/``List``), OR a ``ChildTemplate`` referencing ``template_source`` by its id. |
| `template_source` | `BasicNode \| None` | `None` | When ``children`` is a ``ChildTemplate``, the template pattern node it refers to (``componentId``). Flattened as its own top-level component alongside this node, but never nested under it directly. |
| `tabs` | `list[TabSpec] \| None` | `None` |  |
| `metadata` | `ComponentMetadata \| None` | `None` | Component-level metadata (``extensions.parrot_*``). |

## Attribute `BasicTree`

## Attribute `CATALOG_UNRESOLVED`

## Class `CatalogError`

Base class for catalog errors.

## Class `CatalogValidationError`

Raised when an envelope/catalog-id fails v1.0 catalog validation.

Two usage shapes:

* A single structured error (e.g. :func:`resolve_catalog`): pass ``code``.
  ``.code``/``.issues`` are populated from it.
* An aggregate error reporting EVERY problem found (e.g.
  :func:`validate_envelope`, spec §7 "reporta TODOS los errores"): pass
  ``issues`` directly — a list of ``{"code": ..., "message": ...,
  "path": ...}`` dicts. ``.code`` then reflects the FIRST issue.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
| `code` | `str \| None` | `None` |  |
| `issues` | `list[dict[str, Any]] \| None` | `None` |  |
| `unknown_components` | `list[str] \| None` | `None` |  |
| `action_components` | `list[str] \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `issues` | `list[dict[str, Any]]` | The full list of structured issues found. |
| `code` | `str \| None` | The (first) structured error code — one of the ``base.py`` module constants (``CATALOG_UNRESOLVED``, ``UNALLOWED_PARENT``, ...). |
| `unknown_components` |  | Component names not present in the catalog (kept for backward-compat call sites; also present in ``issues``). |
| `action_components` |  | Action-bearing component names rejected for an LLM-produced envelope (kept for backward-compat call sites; also present in ``issues``). |

## Class `ComponentContractError`

Raised when a component class violates the registration contract.

The canonical trigger is a missing/uncallable ``lower()`` — a component
cannot register without a lowering (spec G4, enforced not conventional).

## Class `ComponentDefinition`

Metadata describing a registered catalog component (spec §2 Data Models).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Component type name (e.g. ``"Infographic"``). |
| `catalog_id` | `str` | `DEFAULT_CATALOG_ID` | Owning catalog id; defaults to the Parrot custom catalog. |
| `schema_` | `dict[str, Any]` |  | JSON-Schema for the component payload (wire/dump alias ``schema``). |
| `instructions` | `str` | `''` | Embedded LLM guidance for producing this component (A2UI spec). |
| `requires_actions` | `bool` | `False` | Whether the component is action-bearing (D10b gate). |
| `is_primitive` | `bool` | `False` | ``True`` for the 18 official Basic Catalog primitives — these register WITHOUT a ``lower()`` (they ARE the lowering target, not something that lowers further). Every non-primitive component MUST still supply ``lower()`` (G4). |
| `allowed_parents` | `list[str] \| None` | `None` | If set, the type names this component may appear under (``child``/``children`` of). ``None`` means unrestricted. |
| `allowed_children` | `list[str] \| None` | `None` | If set, the type names allowed as this component's ``child``/``children``. ``None`` means unrestricted. |
| `tool_only` | `bool` | `False` | Only deterministic tool producers may emit this component; LLM-origin envelopes containing it fail validation (FEAT-527, same D10b-style gate mechanism as ``requires_actions``). |

## Attribute `DANGLING_CHILD`

## Attribute `DEFAULT_CATALOG_ID`

## Attribute `DUPLICATE_ID`

## Class `FunctionDefinition`

Metadata describing a registered catalog function (spec §2 Data Models).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Function name (e.g. ``"formatString"``, ``"and"``). |
| `catalog_id` | `str` |  | Owning catalog id. |
| `args_schema` | `dict[str, Any]` |  | JSON-Schema for the function's ``args`` object. |
| `return_type` | `str` | `'any'` | The function's declared return type (informational). |
| `allowed_callers` | `Literal['rendererOnly', 'agentOnly', 'rendererOrAgent']` | `'rendererOnly'` | Who may invoke this function in a ``FunctionCall``. |
| `requires_user_activation` | `bool` | `False` | Whether invoking this function requires a direct user gesture (e.g. ``openUrl``). |

## Attribute `INLINE_DATA_NOT_ALLOWED_FOR_LLM`

## Attribute `INVALID_FUNCTION_CALL`

## Attribute `MISSING_ROOT`

## Class `ProducerOrigin`

Origin of an envelope, controlling ``requires_actions`` enforcement.

Tool builders emit envelopes deterministically and MAY include action-bearing
components (they degrade to deep links at render time). The LLM producer path
is display-only in v1 and MUST NOT emit ``requires_actions`` components.

## Class `RegisteredComponent`

A catalog entry: the component's definition plus its implementing class.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `ComponentDefinition` |  |  |
| `component_cls` | `type` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `ComponentDefinition` |  |  |
| `component_cls` | `type` | `field(repr=False)` |  |

## Class `TabSpec`

One ``{title, child}`` pair for a lowered ``Tabs`` :class:`BasicNode`.

Mirrors the wire ``Tabs.tabs[]`` shape, but ``child`` is a nested
:class:`BasicNode` (flattened by :func:`to_components`, not yet an id).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `Any` |  |  |
| `child` | `BasicNode` |  |  |

## Attribute `UNALLOWED_CHILD`

## Attribute `UNALLOWED_PARENT`

## Attribute `UNKNOWN_COMPONENT`

## Function `to_components`

Flatten a lowered :class:`BasicNode` tree into a v1.0 flat adjacency list.

Every node gets a deterministic id: its own ``id`` if set, else
``f"{id_prefix}-{n}"`` (depth-first, post-order counter). A node's
``template_source`` (if any) is flattened alongside it as its own
top-level component, matching whatever id a sibling ``ChildTemplate``
references via ``componentId``.

`to_components(tree: BasicNode, *, id_prefix: str = 'blk') -> list[Component]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `BasicNode` |  | The root of a lowered Basic Catalog tree. |
| `id_prefix` | `str` | `'blk'` | Prefix for auto-generated ids. |

Returns: `list[Component]` — A flat list of v1.0 :class:`Component` instances — the wire adjacency list (order is a valid topological walk, root last).
