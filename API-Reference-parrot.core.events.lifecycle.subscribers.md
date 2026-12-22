# parrot.core.events.lifecycle.subscribers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/core/events/lifecycle/subscribers/__init__.py)

Built-in lifecycle event subscribers.

FEAT-176 — Lifecycle Events System.

FEAT-317: ``LoggingSubscriber`` and ``WebhookSubscriber`` moved to
``navigator_eventbus.lifecycle.subscribers`` (FEAT-313).
``OpenTelemetrySubscriber`` stays local — it depends on ai-parrot's typed
lifecycle events.

Available subscribers:

- :class:`~navigator_eventbus.lifecycle.subscribers.logging.LoggingSubscriber`
  — logs every lifecycle event via the standard logging framework.
- :class:`~parrot.core.events.lifecycle.subscribers.opentelemetry.OpenTelemetrySubscriber`
  — maps lifecycle events to OpenTelemetry spans (requires ``otel`` extra).
- :class:`~parrot.core.events.lifecycle.subscribers.webhook.WebhookSubscriber`
  — HTTP POSTs event payloads to a configured endpoint (invoke question/response sent as null).

## Alias `LoggingSubscriber`

Re-exported from `navigator_eventbus.lifecycle.subscribers.logging.LoggingSubscriber`.

## Alias `WebhookSubscriber`

Re-exported from [`parrot.core.events.lifecycle.subscribers.webhook.WebhookSubscriber`](API-Reference-parrot.core.events.lifecycle.subscribers.webhook).
