# parrot.outputs.a2ui.linked.conditions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/linked/conditions.py)

Canonical ``SourceRequest`` → QuerySource ``conditions`` derivation (FEAT-598 S5, spec §7).

Every executor re-implements these rules from ``contract/fixtures/conditions/*.json``.

## Attribute `LANE_TIME_KEYS`

Type: `frozenset[str]`

## Alias `LinkedDataSource`

Re-exported from [`parrot.outputs.a2ui.linked.models.LinkedDataSource`](API-Reference-parrot.outputs.a2ui.linked.models).

## Alias `SourceRequest`

Re-exported from [`parrot.outputs.a2ui.linked.models.SourceRequest`](API-Reference-parrot.outputs.a2ui.linked.models).

## Function `derive_conditions`

Return the deterministic QuerySource payload for ``request`` with ``locked`` values applied.

`derive_conditions(request: SourceRequest, *, locked: Mapping[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `SourceRequest` |  | The structured, editable request. |
| `locked` | `Mapping[str, Any]` |  | Locked parameter values; they win over same-named placeholders. |

Returns: `dict[str, Any]` — A new dict; key order is part of the contract.

## Function `locked_values`

Return ``{name: value}`` for every locked name present in ``source.conditions``.

`locked_values(source: LinkedDataSource) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `LinkedDataSource` |  |  |

Returns: `dict[str, Any]`
