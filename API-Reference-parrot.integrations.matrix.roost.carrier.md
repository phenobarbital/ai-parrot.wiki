# parrot.integrations.matrix.roost.carrier

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/matrix/roost/carrier.py)

Matrix carrier for Roost (FEAT-747 M12). One carrier among four; body is mandatory.

## Alias `AgentAddress`

Re-exported from [`parrot.roost.messages.AgentAddress`](API-Reference-parrot.roost.messages).

## Alias `Carrier`

Re-exported from [`parrot.roost.carriers.base.Carrier`](API-Reference-parrot.roost.carriers.base).

## Alias `CarrierClosed`

Re-exported from [`parrot.roost.carriers.base.CarrierClosed`](API-Reference-parrot.roost.carriers.base).

## Alias `CarrierKind`

Re-exported from [`parrot.roost.performatives.CarrierKind`](API-Reference-parrot.roost.performatives).

## Alias `FailureInfo`

Re-exported from [`parrot.roost.messages.FailureInfo`](API-Reference-parrot.roost.messages).

## Alias `Inbound`

Re-exported from [`parrot.roost.carriers.base.Inbound`](API-Reference-parrot.roost.carriers.base).

## Alias `InteractionProtocol`

Re-exported from [`parrot.roost.performatives.InteractionProtocol`](API-Reference-parrot.roost.performatives).

## Alias `LocalEnvelope`

Re-exported from [`parrot.roost.messages.LocalEnvelope`](API-Reference-parrot.roost.messages).

## Class `MatrixCarrier`

Roost carrier over ``m.parrot.roost`` room events.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `'MatrixClientWrapper'` |  | Connected Matrix client wrapper. |
| `room_id` | `str` |  | Room the carrier speaks in. |
| `agent_name` | `str` |  | Name of the local agent (used for logging and self-echo suppression). |
| `render` | `Optional[Callable[[RoostMessage], str]]` | `None` | Optional ``RoostMessage -> str`` producing the mandatory human-readable body. |

### Method `MatrixCarrier.send`

Send *msg* as an ``m.parrot.roost`` event in the carrier's room.

`send(msg: RoostMessage) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |

Raises:

- `CarrierClosed` — The carrier has been closed.
- `ValueError` — ``msg.content`` is neither JSON, a model nor a handle.

### Method `MatrixCarrier.subscribe`

Register *inbound* for messages addressed to *address* or matching *capabilities*.

`subscribe(address: AgentAddress, inbound: Inbound, *, capabilities: Sequence[str] = ()) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `address` | `AgentAddress` |  |  |
| `inbound` | `Inbound` |  |  |
| `capabilities` | `Sequence[str]` | `()` |  |

Returns: `str`

### Method `MatrixCarrier.unsubscribe`

Deactivate a subscription (the client has no handler-removal API, so a flag is flipped).

`unsubscribe(subscription_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `subscription_id` | `str` |  |  |

Returns: `bool`

### Method `MatrixCarrier.close`

Drop every subscription; later events are ignored.

`close() -> None`

### Method `MatrixCarrier.to_content`

Build the event content for *msg*.

`to_content(msg: RoostMessage, *, body: str) -> RoostEventContent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |
| `body` | `str` |  |  |

Returns: `RoostEventContent`

Raises:

- `ValueError` — ``msg.content`` is not a model, JSON value or handle.

### Method `MatrixCarrier.from_content`

Rebuild a :class:`RoostMessage` from event *content* (``event_id`` is logged for traceability).

`from_content(content: Dict[str, Any], *, event_id: str) -> RoostMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `Dict[str, Any]` |  |  |
| `event_id` | `str` |  |  |

Returns: `RoostMessage`

## Alias `MatrixClientWrapper`

Re-exported from [`parrot.integrations.matrix.client.MatrixClientWrapper`](API-Reference-parrot.integrations.matrix.client).

## Alias `ParrotEventType`

Re-exported from [`parrot.integrations.matrix.events.ParrotEventType`](API-Reference-parrot.integrations.matrix.events).

## Alias `Performative`

Re-exported from [`parrot.roost.performatives.Performative`](API-Reference-parrot.roost.performatives).

## Alias `RoostEventContent`

Re-exported from [`parrot.integrations.matrix.events.RoostEventContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `RoostMessage`

Re-exported from [`parrot.roost.messages.RoostMessage`](API-Reference-parrot.roost.messages).

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Attribute `logger`
