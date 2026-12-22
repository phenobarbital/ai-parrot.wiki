# parrot.observability.subscribers.metrics

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/observability/subscribers/metrics.py)

MetricsSubscriber — OTel counters and histograms for LLM calls.

FEAT-177 TASK-1231. Separate subscriber from ``GenAIOpenTelemetrySubscriber``
so Prometheus-only deployments can receive metrics without span overhead.

Spec §2 Event → Metric mapping and §3 Module 4.

Cardinality whitelist: ONLY the attributes documented per metric may appear in
metric labels. ``user_id``, ``session_id``, prompt/completion content NEVER
appear in metric labels.

Default histogram bucket boundaries (D6): ``[0.01, 0.05, 0.1, 0.5, 1.0,
5.0, 30.0, 60.0]`` seconds — LLM-tuned. Overridable via constructor.

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientRoundEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientRoundEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `CostCalculator`

Re-exported from [`parrot.observability.cost.calculator.CostCalculator`](API-Reference-parrot.observability.cost.calculator).

## Alias `EventRegistry`

Re-exported from [`parrot.core.events.lifecycle.EventRegistry`](API-Reference-parrot.core.events.lifecycle).

## Alias `InvokeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.InvokeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Class `MetricsSubscriber`

OTel counter and histogram subscriber for LLM / tool / invoke events.

Implements ``EventProvider`` Protocol: ``register(registry)`` is
synchronous per provider.py:45.

``ClientStreamChunkEvent`` is NEVER subscribed — chunks must not update
metrics (fire-and-forget streaming path; cardinality guard).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `meter_provider` | `Optional[Any]` | `None` | Optional pre-built OTel ``MeterProvider``. When ``None``, the global provider is used. |
| `service_name` | `str` | `'ai-parrot'` | Used as the OTel meter name / ``service.name``. |
| `histogram_buckets` | `Optional[list[float]]` | `None` | Override the default LLM-tuned bucket boundaries (seconds). When ``None``, uses ``_DEFAULT_BUCKETS``. |
| `cost_calculator` | `Optional['CostCalculator']` | `None` | Optional ``CostCalculator`` for ``gen_ai.client.cost.total``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `buckets` | `list[float]` | Return the histogram bucket boundaries (seconds).  Exposed so ``setup_telemetry`` can wire OTel ``View`` objects. |

### Method `MetricsSubscriber.register`

Subscribe all metric handlers to *registry*.

`register(registry: 'EventRegistry') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `'EventRegistry'` |  | The ``EventRegistry`` to attach to. |

## Alias `TENANT_ATTR`

Re-exported from [`parrot.observability.attributes.TENANT_ATTR`](API-Reference-parrot.observability.attributes).

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ToolCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `TurnPerformanceEvent`

Re-exported from [`parrot.core.events.lifecycle.events.TurnPerformanceEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Attribute `logger`

## Alias `resolve_gen_ai_system`

Re-exported from [`parrot.observability.attributes.resolve_gen_ai_system`](API-Reference-parrot.observability.attributes).

## Alias `tenant_label`

Re-exported from [`parrot.observability.attributes.tenant_label`](API-Reference-parrot.observability.attributes).
