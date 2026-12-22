# parrot.auth.oauth2.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/auth/oauth2/events.py)

Connection lifecycle events (FEAT-773 M4): notifier registry + audit + optional bus.

## Alias `AuditLedger`

Re-exported from [`parrot.security.audit_ledger.AuditLedger`](API-Reference-parrot.security.audit_ledger).

## Class `ChannelNotifier`

Delivers a connection event to the user on one channel (may raise; the publisher logs).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `channel` | `str` |  |

### Method `ChannelNotifier.notify`

`notify(event: ConnectionEvent, state_payload: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `ConnectionEvent` |  |  |
| `state_payload` | `Dict[str, Any]` |  |  |

## Class `ChannelNotifierRegistry`

Process-wide singleton: one notifier per channel.

### Method `ChannelNotifierRegistry.register`

Register (or replace) the notifier for ``notifier.channel``.

`register(notifier: ChannelNotifier) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `notifier` | `ChannelNotifier` |  |  |

### Method `ChannelNotifierRegistry.get`

Return the notifier registered for ``channel``, if any.

`get(channel: str) -> Optional[ChannelNotifier]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |

Returns: `Optional[ChannelNotifier]`

### Method `ChannelNotifierRegistry.all`

Return all registered notifiers in insertion order.

`all() -> List[ChannelNotifier]`

Returns: `List[ChannelNotifier]`

## Class `ConnectionEvent`

A connection state change. Never carries token material.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `ConnectionEventKind` |  |  |
| `user_id` | `str` |  |  |
| `canonical_identity` | `Optional[str]` | `None` |  |
| `tenant_id` | `Optional[str]` | `None` |  |
| `provider` | `str` |  |  |
| `account_id` | `str` | `''` |  |
| `display_name` | `str` | `''` |  |
| `channel` | `str` |  |  |
| `occurred_at` | `float` |  |  |
| `reason` | `Optional[str]` | `None` |  |

## Attribute `ConnectionEventKind`

## Class `ConnectionEventPublisher`

notifier (load-bearing) → audit ledger → publish-only bus (additive). Never raises.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `notifiers` | `Optional[ChannelNotifierRegistry]` | `None` |  |
| `audit_ledger` | `Optional[AuditLedger]` | `None` |  |
| `bus` | `Any` | `None` |  |

### Method `ConnectionEventPublisher.add_sink`

Register a channel-independent sink, called for every published event.

Order inside :meth:`publish`: notifier → sinks → audit → bus. Adding the same
instance twice registers it once.

`add_sink(sink: ConnectionEventSink) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sink` | `ConnectionEventSink` |  |  |

### Method `ConnectionEventPublisher.attach_bus`

Attach a validated publish-only Streams bus.

`attach_bus(bus: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bus` | `Any` |  |  |

### Method `ConnectionEventPublisher.publish`

Deliver ``event``; every stage's failure is logged and swallowed.

`publish(event: ConnectionEvent, state_payload: Optional[Dict[str, Any]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `ConnectionEvent` |  |  |
| `state_payload` | `Optional[Dict[str, Any]]` | `None` |  |

### Method `ConnectionEventPublisher.shutdown`

Close the attached bus defensively, then detach it.

`shutdown() -> None`

## Class `ConnectionEventSink`

Receives every connection event regardless of ``event.channel`` (FEAT-777 M1).

May raise; the publisher logs the failure and continues with the next stage.

### Method `ConnectionEventSink.deliver`

`deliver(event: ConnectionEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `ConnectionEvent` |  |  |

## Attribute `logger`

## Function `setup_connection_fanout`

Validate ``bus`` and optionally attach it to ``publisher``.

`setup_connection_fanout(bus: Any, publisher: Optional[ConnectionEventPublisher] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bus` | `Any` |  |  |
| `publisher` | `Optional[ConnectionEventPublisher]` | `None` |  |
