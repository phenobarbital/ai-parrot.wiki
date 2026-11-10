# parrot.squawk.telemetry

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-squawk/src/parrot/squawk/telemetry.py)

Served-side telemetry: one CapabilityCallEvent + one recorder call per capability call (FEAT-746 M12, D13).

## Alias `AbstractLogger`

Re-exported from [`parrot.observability.recorders.AbstractLogger`](API-Reference-parrot.observability.recorders).

## Alias `CallCost`

Re-exported from [`parrot.interagent.CallCost`](API-Reference-parrot.interagent).

## Alias `CapabilityCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.CapabilityCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `CapabilityCallRecord`

Re-exported from [`parrot.observability.recorders.CapabilityCallRecord`](API-Reference-parrot.observability.recorders).

## Alias `EventRegistry`

Re-exported from [`parrot.core.events.lifecycle.EventRegistry`](API-Reference-parrot.core.events.lifecycle).

## Class `ServedTelemetry`

Emit one ``CapabilityCallEvent`` and one recorder call per served capability call.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `EventRegistry \| None` | `None` | Event registry, defaulting to the global one at emit time. |
| `recorder` | `AbstractLogger \| None` | `None` | Optional observability recorder. |

### Method `ServedTelemetry.emit`

Publish the event and record it; failures are logged, never raised into the call path.

`emit(record: CapabilityCallRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `CapabilityCallRecord` |  | Record built by :func:`record_from_call`. |

## Alias `SquawkCapability`

Re-exported from [`parrot.interagent.SquawkCapability`](API-Reference-parrot.interagent).

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Alias `get_global_registry`

Re-exported from [`parrot.core.events.lifecycle.get_global_registry`](API-Reference-parrot.core.events.lifecycle).

## Function `record_from_call`

Build a ``CapabilityCallRecord``; tokens only for llm_backed capabilities, never provider/model fields.

`record_from_call(*, side: Literal['served', 'received'], agent: str, peer: str, cap: SquawkCapability, status: str, cost: CallCost, trace_id: str, correlation_id: str | None = None, policy_applied: tuple[str, ...] = ()) -> CapabilityCallRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `side` | `Literal['served', 'received']` |  | Whether this agent served or received the call. |
| `agent` | `str` |  | This agent's id. |
| `peer` | `str` |  | The remote agent's id. |
| `cap` | `SquawkCapability` |  | Capability called. |
| `status` | `str` |  | Call status code. |
| `cost` | `CallCost` |  | Measured call cost. |
| `trace_id` | `str` |  | Distributed trace id. |
| `correlation_id` | `str \| None` | `None` | Request/response correlation id. |
| `policy_applied` | `tuple[str, ...]` | `()` | Policy rules applied to the call. |

Returns: `CapabilityCallRecord` — The telemetry record.
