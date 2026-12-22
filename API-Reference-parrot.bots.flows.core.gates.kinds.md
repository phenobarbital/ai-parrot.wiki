# parrot.bots.flows.core.gates.kinds

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/flows/core/gates/kinds.py)

Process-wide registry of string gate kinds.

## Alias `GateError`

Re-exported from [`parrot.bots.flows.core.gates.models.GateError`](API-Reference-parrot.bots.flows.core.gates.models).

## Alias `GateErrorCode`

Re-exported from [`parrot.bots.flows.core.gates.models.GateErrorCode`](API-Reference-parrot.bots.flows.core.gates.models).

## Function `is_registered`

Return True when ``kind`` was registered.

`is_registered(kind: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |

Returns: `bool`

## Function `register_gate_kind`

Register ``kind``; idempotent for an identical description, GATE_KIND_CONFLICT otherwise.

`register_gate_kind(kind: str, *, description: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `description` | `str` | `''` |  |

## Function `registered_kinds`

Return a copy of the registry.

`registered_kinds() -> dict[str, str]`

Returns: `dict[str, str]`
