# parrot.observability.provider

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/observability/provider.py)

ParrotTelemetryProvider — EventProvider bundle for parrot.observability.

FEAT-177 TASK-1233.

Implements FEAT-176's ``EventProvider`` Protocol. Bundles the trace and metrics
subscribers into a single object so ``setup_telemetry`` can register them with
``get_global_registry().add_provider(ParrotTelemetryProvider(...))`` via one call.

``CostCalculator`` is NOT a subscriber — it is injected into the two subscribers
at construction time; ``register()`` is never called on it.

Spec §3 Module 6, §2 Component Diagram.

## Alias `EventRegistry`

Re-exported from [`parrot.core.events.lifecycle.EventRegistry`](API-Reference-parrot.core.events.lifecycle).

## Alias `GenAIOpenTelemetrySubscriber`

Re-exported from [`parrot.observability.subscribers.trace.GenAIOpenTelemetrySubscriber`](API-Reference-parrot.observability.subscribers.trace).

## Alias `MetricsSubscriber`

Re-exported from [`parrot.observability.subscribers.metrics.MetricsSubscriber`](API-Reference-parrot.observability.subscribers.metrics).

## Class `ParrotTelemetryProvider`

Bundles trace + metrics subscribers for one-call registration.

Either subscriber may be ``None`` (e.g., trace-only or metrics-only
deployments). If both are ``None``, ``register`` is a no-op.

Implements the ``EventProvider`` Protocol (``provider.py:45``): the
``register`` method is synchronous.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `trace_subscriber` | `Optional[GenAIOpenTelemetrySubscriber]` | `None` | Optional ``GenAIOpenTelemetrySubscriber``. |
| `metrics_subscriber` | `Optional[MetricsSubscriber]` | `None` | Optional ``MetricsSubscriber``. |

### Method `ParrotTelemetryProvider.register`

Register all non-None subscribers with *registry*.

`register(registry: 'EventRegistry') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `'EventRegistry'` |  | The ``EventRegistry`` to subscribe to. Call must be synchronous per ``EventProvider`` Protocol (provider.py:45). |
