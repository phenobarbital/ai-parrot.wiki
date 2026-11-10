# parrot.core.events.lifecycle.subscribers.opentelemetry

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/core/events/lifecycle/subscribers/opentelemetry.py)

OpenTelemetrySubscriber — maps LifecycleEvents to OTel spans.

FEAT-176 — Lifecycle Events System.

Maps ``Before*`` / ``After*`` / ``*Failed`` lifecycle events to OpenTelemetry
spans using the W3C ``TraceContext`` carried on every event.  Requires the
``otel`` extra::

    pip install 'ai-parrot[otel]'

The subscriber is lazy about OTel imports: ``import`` at module top-level is
safe; the OTel SDK is only loaded inside the constructor and callbacks.  If
the extra is not installed, constructing the subscriber raises ``ImportError``
with a clear action message.

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `InvokeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.InvokeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Class `OpenTelemetrySubscriber`

EventProvider that maps lifecycle events to OpenTelemetry spans.

Each ``Before*`` event opens a span; the matching ``After*`` or ``*Failed``
event closes it.  The ``TraceContext.parent_span_id`` is used to set the
parent span context so spans nest correctly in distributed traces.

Requires the ``otel`` extra:  ``pip install 'ai-parrot[otel]'``

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service_name` | `str` | `'parrot'` | Name used to identify the tracer (default ``"parrot"``). |
| `endpoint` | `Optional[str]` | `None` | Optional OTel collector endpoint.  When ``None``, the currently configured ``TracerProvider`` is used (falls back to the no-op provider if none is configured). |
| `tracer_provider` | `Optional[Any]` | `None` | Optional ``TracerProvider`` instance.  Pass this in tests to avoid global-state conflicts from ``set_tracer_provider()``. When ``None`` (default), the global provider is used. |

### Method `OpenTelemetrySubscriber.register`

Register all Before/After/Failed subscribers with *registry*.

`register(registry: 'EventRegistry') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `'EventRegistry'` |  | The ``EventRegistry`` to subscribe to. |

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ToolCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).
