# parrot.outputs.a2ui.compat

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/outputs/a2ui/compat.py)

Read-only compatibility layer: legacy (pre-v1.0) dialect → A2UI v1.0.

Per spec FEAT-470 G5, this module is **read-only**: it normalizes an
incoming legacy-dialect payload (``messageType`` + nested ``properties`` +
``{"$bind": ...}`` bindings) into the equivalent A2UI v1.0 envelope-by-key
shape. No emitter in this codebase uses it — it exists purely so
:func:`parrot.outputs.a2ui.serialization.deserialize` can keep accepting
data produced by pre-FEAT-470 callers while every new payload is emitted
strictly as v1.0.

Supported legacy ``messageType`` values: ``createSurface``,
``updateComponents``, ``updateDataModel``, ``callFunction``. Any other
legacy message type raises a clear ``ValueError`` — this module never
guesses at an unsupported shape (spec §7 Known Risks).

One-way import rule (G8): this module MUST NEVER import from
``parrot.bots``, ``parrot.clients``, agents, or DatasetManager.

## Function `artifact_definition_to_legacy`

Degrade a v2 ``artifacts[]`` entry's ``definition`` to the FEAT-224 v1 shape.

The v2 ``definition`` is a v1.0 wire :class:`~parrot.outputs.a2ui.models.Component`
node (``id``, ``component``, ``catalogId``, config props top-level, ``data``
a ``{"path": ...}`` binding). The v1 shape is a bare camelCase config dict
with none of those wire-only keys and no row/feature binding.

`artifact_definition_to_legacy(entry: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `dict[str, Any]` |  | A v2 ``artifacts[]`` entry (``{"type", "artifactId", "surfaceId", "schemaVersion": 2, "definition": {...}}``). |

Returns: `dict[str, Any]` — The equivalent FEAT-224 v1 ``definition`` dict (no ``id``/ ``component``/``catalogId``/``data``/``datasets``).

## Function `is_legacy_artifact`

Return whether an ``artifacts[]`` entry is FEAT-224 v1-shaped.

`is_legacy_artifact(entry: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `dict[str, Any]` |  | A single ``response.artifacts[]`` dict. |

Returns: `bool` — ``True`` when ``schemaVersion`` is absent or ``1``; ``False`` for ``schemaVersion == 2`` (FEAT-473).

## Function `is_legacy_envelope`

Return whether ``data`` looks like a pre-v1.0 dialect envelope.

The legacy dialect always carries a ``messageType`` key; the v1.0 wire
never does (it uses envelope-by-key: ``{"version", "<messageKey>"}``).

`is_legacy_envelope(data: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  | A candidate wire payload. |

Returns: `bool` — ``True`` if ``data`` is a legacy-dialect envelope.

## Function `normalize_legacy`

Normalize a legacy-dialect envelope to its A2UI v1.0 equivalent.

`normalize_legacy(data: dict[str, Any]) -> dict[str, Any] | list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  | A legacy-dialect envelope (``"messageType" in data``). |

Returns: `dict[str, Any] | list[dict[str, Any]]` — The v1.0 envelope dict, OR (only for a legacy ``updateDataModel`` whose ``contents`` has more than one key) a list of v1.0 envelope dicts — one per ``contents`` entry, in insertion order.

Raises:

- `ValueError` — If ``messageType`` is missing or not a supported legacy
message type. This module never guesses at an unsupported shape.

## Function `normalize_legacy_component`

Normalize a single legacy (or already-v1.0) component dict.

Heuristic (spec §7 Known Risks): a component carrying a ``properties``
key is legacy-dialect; one without it is assumed already v1.0-shaped and
is passed through unchanged (a genuine v1.0 ``Card`` with ``child`` is
NEVER renamed — only a legacy ``Card`` that carried ``properties`` is).

`normalize_legacy_component(comp: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `comp` | `dict[str, Any]` |  | A single component dict from a legacy (or v1.0) envelope. |

Returns: `dict[str, Any]` — The equivalent v1.0 component dict (top-level props, ``Card`` -> ``InfoCard``, ``$bind``/``optional`` -> ``path``/ ``metadata.extensions.parrot_optional``, legacy ``role`` -> ``metadata.extensions.parrot_role``).
