# parrot.core.events.lifecycle.events.capability

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/core/events/lifecycle/events/capability.py)

Capability-call lifecycle event (FEAT-746 M12).

Emitted on both sides of a Squawk call under the caller's trace_id.

## Class `CapabilityCallEvent`

Carries one CapabilityCallRecord.

Forwarded to the bus by the FEAT-710 fan-out when subscribed with ``forward_to_bus=True``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `CapabilityCallRecord` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `CapabilityCallRecord` | `None` |  |

## Alias `CapabilityCallRecord`

Re-exported from [`parrot.observability.recorders.models.CapabilityCallRecord`](API-Reference-parrot.observability.recorders.models).
