# parrot.observability.subscribers.trace

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/observability/subscribers/trace.py)

GenAIOpenTelemetrySubscriber — rich GenAI SemConv span subscriber.

FEAT-177 TASK-1230. Maps 12 of FEAT-176's lifecycle events to OTel spans with
full GenAI Semantic Conventions attributes. Coexists with FEAT-176's stub
``OpenTelemetrySubscriber`` via a distinct class name.

Design points:
- Each span is keyed by ``event.trace_context.span_id`` in ``_active_spans``.
- ``asyncio.Lock`` guards concurrent access to ``_active_spans``.
- An end event that arrives before its start event is buffered in
  ``_pending_ends`` (FIFO-capped) and applied when the start arrives. The
  client forwards ``BeforeClientCallEvent`` to the global registry
  fire-and-forget but awaits the after/failed forward, so a call that never
  yields to the event loop delivers its end first.
- ``MessageAddedEvent`` and ``AgentStatusChangedEvent`` attach *span events*
  (not spans) to the currently-active span.
- ``ClientStreamChunkEvent`` is a no-op unless ``capture_completions=True``.
- Never import ``opentelemetry`` at module top-level — lazy import on
  construction so users without the SDK are not forced to install it.

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AgentStatusChangedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AgentStatusChangedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientStreamChunkEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientStreamChunkEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `CostCalculator`

Re-exported from [`parrot.observability.cost.calculator.CostCalculator`](API-Reference-parrot.observability.cost.calculator).

## Alias `EventRegistry`

Re-exported from [`parrot.core.events.lifecycle.EventRegistry`](API-Reference-parrot.core.events.lifecycle).

## Class `GenAIOpenTelemetrySubscriber`

Rich OTel span subscriber implementing GenAI Semantic Conventions.

Subscribes to 12 FEAT-176 lifecycle event classes and maps them to OTel
spans. Use ``register(registry)`` to attach to an ``EventRegistry``.

This class is distinct from FEAT-176's ``OpenTelemetrySubscriber`` stub,
which it coexists with. Never rename it to ``OpenTelemetrySubscriber``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service_name` | `str` | `'ai-parrot'` | Used as the OTel tracer name / ``service.name``. |
| `tracer_provider` | `Optional[Any]` | `None` | Optional pre-built OTel ``TracerProvider``. When ``None``, the global provider is used. |
| `cost_calculator` | `Optional['CostCalculator']` | `None` | Optional ``CostCalculator`` for attaching USD cost to ``AfterClientCallEvent`` spans and span attributes. |
| `capture_completions` | `bool` | `False` | When ``True``, each ``ClientStreamChunkEvent`` adds a span *event* to the active span. Default ``False`` (PII). |

### Method `GenAIOpenTelemetrySubscriber.register`

Subscribe all handlers to *registry*.

`register(registry: 'EventRegistry') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `'EventRegistry'` |  | The ``EventRegistry`` to attach to. Call is synchronous per ``EventProvider`` Protocol (provider.py:45). |

## Alias `InvokeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.InvokeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `LifecycleEvent`

Re-exported from [`parrot.core.events.lifecycle.LifecycleEvent`](API-Reference-parrot.core.events.lifecycle).

## Alias `MessageAddedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.MessageAddedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ToolCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `build_after_client_attrs`

Re-exported from [`parrot.observability.attributes.build_after_client_attrs`](API-Reference-parrot.observability.attributes).

## Alias `build_after_invoke_attrs`

Re-exported from [`parrot.observability.attributes.build_after_invoke_attrs`](API-Reference-parrot.observability.attributes).

## Alias `build_after_tool_attrs`

Re-exported from [`parrot.observability.attributes.build_after_tool_attrs`](API-Reference-parrot.observability.attributes).

## Alias `build_before_client_attrs`

Re-exported from [`parrot.observability.attributes.build_before_client_attrs`](API-Reference-parrot.observability.attributes).

## Alias `build_before_invoke_attrs`

Re-exported from [`parrot.observability.attributes.build_before_invoke_attrs`](API-Reference-parrot.observability.attributes).

## Alias `build_before_tool_attrs`

Re-exported from [`parrot.observability.attributes.build_before_tool_attrs`](API-Reference-parrot.observability.attributes).

## Alias `build_client_failed_attrs`

Re-exported from [`parrot.observability.attributes.build_client_failed_attrs`](API-Reference-parrot.observability.attributes).

## Alias `build_invoke_failed_attrs`

Re-exported from [`parrot.observability.attributes.build_invoke_failed_attrs`](API-Reference-parrot.observability.attributes).

## Alias `build_message_event_attrs`

Re-exported from [`parrot.observability.attributes.build_message_event_attrs`](API-Reference-parrot.observability.attributes).

## Alias `build_tool_failed_attrs`

Re-exported from [`parrot.observability.attributes.build_tool_failed_attrs`](API-Reference-parrot.observability.attributes).

## Attribute `logger`

## Alias `resolve_gen_ai_system`

Re-exported from [`parrot.observability.attributes.resolve_gen_ai_system`](API-Reference-parrot.observability.attributes).
