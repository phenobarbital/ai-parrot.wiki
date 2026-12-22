# parrot.observability.fanout

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/observability/fanout.py)

FEAT-710 — fan-out of the four usage lifecycle events to a durable EventBus.

Native ``forward_to_bus`` on top of navigator-eventbus FEAT-711. ai-parrot only
publishes; the consumer (NVP-505) lives outside this package.

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Attribute `FORWARDED_EVENTS`

Type: `tuple[type, ...]`

## Attribute `FORWARD_DENYLIST`

Type: `frozenset[str]`

## Alias `INVOKE_CONTENT_FIELDS`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.INVOKE_CONTENT_FIELDS`](API-Reference-parrot.core.events.lifecycle.events.invoke).

## Alias `InvokeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.InvokeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ensure_shared_cost_calculator`

Re-exported from [`parrot.observability.cost.ensure_shared_cost_calculator`](API-Reference-parrot.observability.cost).

## Function `get_event_fanout_bus`

Return the process fan-out bus when fan-out is enabled, else ``None``.

`get_event_fanout_bus() -> Any`

Returns: `Any`

## Alias `get_global_registry`

Re-exported from [`parrot.core.events.lifecycle.get_global_registry`](API-Reference-parrot.core.events.lifecycle).

## Attribute `logger`

## Function `redact_usage_event`

Return a safe bus payload for usage events, or ``None`` for other events.

`redact_usage_event(event: Any) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Any` |  |  |

Returns: `Optional[dict[str, Any]]`

## Function `setup_event_fanout`

Attach a dedicated Streams/publish-only bus and subscribe usage events.

`setup_event_fanout(bus: Any = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bus` | `Any` | `None` |  |

## Function `shutdown_event_fanout`

Unsubscribe, detach the bus, and close it while preserving its outbox.

`shutdown_event_fanout() -> None`
