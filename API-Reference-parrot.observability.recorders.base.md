# parrot.observability.recorders.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/observability/recorders/base.py)

AbstractLogger — the pluggable usage-recording interface.

Every usage backend (logging, Prometheus, …) implements this single async
surface so that swapping backends is a configuration change, not a code change.
``UsageRecordingSubscriber`` builds one ``UsageRecord`` per LLM call and calls
``record`` on each configured backend.

## Class `AbstractLogger`

Abstract base for pluggable usage/token/cost recorders.

Implementations MUST be cheap and non-blocking on the hot path: ``record``
runs inside the event-dispatch coroutine of every LLM call. Backends that
perform network I/O should buffer and flush out-of-band, or rely on a
pull-based exposition model (e.g. Prometheus).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` | Short identifier for the backend (used in logs/diagnostics). |

### Method `AbstractLogger.record`

Record a single normalized usage record.

`record(record: UsageRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `UsageRecord` |  | The per-call ``UsageRecord`` to persist/emit. |

### Method `AbstractLogger.record_capability`

Record one capability call (FEAT-746). Default is a no-op; backends opt in.

`record_capability(record: CapabilityCallRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `CapabilityCallRecord` |  | The ``CapabilityCallRecord`` to persist/emit. |

### Method `AbstractLogger.aclose`

Flush and release any resources. Default implementation is a no-op.

Stateful backends (buffered exporters, HTTP servers) override this to
flush on shutdown. Called by ``shutdown_usage_recording``.

`aclose() -> None`

## Alias `CapabilityCallRecord`

Re-exported from [`parrot.observability.recorders.models.CapabilityCallRecord`](API-Reference-parrot.observability.recorders.models).

## Alias `UsageRecord`

Re-exported from [`parrot.observability.recorders.models.UsageRecord`](API-Reference-parrot.observability.recorders.models).
