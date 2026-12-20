# parrot.core.events.lifecycle.subscribers.webhook

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/core/events/lifecycle/subscribers/webhook.py)

FEAT-971 — the exported WebhookSubscriber never sends invoke conversation content.

navigator-eventbus's ``WebhookSubscriber`` serialises every event with ``to_dict()``. Since FEAT-971,
``AfterInvokeEvent`` / ``InvokeFailedEvent`` carry the turn's question and response for in-process
subscribers only; this subclass nulls those fields before the parent posts the event, and — when the
subscriber was built with ``forward_to_bus=True`` — before the registry forwards it to the EventBus.

## Class `WebhookSubscriber`

``navigator_eventbus`` webhook that never sends invoke conversation content (FEAT-971).

### Method `WebhookSubscriber.register`

Subscribe like the parent, plus a bus serializer that redacts invoke content.

``EventRegistry.emit`` serialises the ORIGINAL event for ``forward_to_bus`` subscriptions, so
redacting only in ``_on_event`` would still publish the question/response on the bus. The
per-subscription serializer redacts first and then defers to the registry-level serializer
(read at call time, so a later ``attach_bus(serializer=...)`` still applies), else ``to_dict``.

`register(registry: 'EventRegistry') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `'EventRegistry'` |  |  |
