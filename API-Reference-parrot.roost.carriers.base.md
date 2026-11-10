# parrot.roost.carriers.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/roost/carriers/base.py)

Carrier contract (FEAT-747 M7). The protocol is identical on every carrier; only payload passing differs.

## Alias `AgentAddress`

Re-exported from [`parrot.roost.messages.AgentAddress`](API-Reference-parrot.roost.messages).

## Class `Carrier`

Transport contract implemented by every Roost carrier.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `CarrierKind` |  |

### Method `Carrier.send`

Deliver to every receiver (or every subscriber matching ``capability_filter``). Raises Undeliverable.

`send(msg: RoostMessage) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |

### Method `Carrier.subscribe`

Register *inbound* for *address*; return a subscription id.

`subscribe(address: AgentAddress, inbound: Inbound, *, capabilities: Sequence[str] = ()) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `address` | `AgentAddress` |  |  |
| `inbound` | `Inbound` |  |  |
| `capabilities` | `Sequence[str]` | `()` |  |

Returns: `str`

### Method `Carrier.unsubscribe`

Remove a subscription; return whether it existed.

`unsubscribe(subscription_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `subscription_id` | `str` |  |  |

Returns: `bool`

### Method `Carrier.close`

Release every resource held by the carrier.

`close() -> None`

## Class `CarrierClosed`

The carrier has been closed.

## Class `CarrierError`

Base class for carrier failures.

## Alias `CarrierKind`

Re-exported from [`parrot.roost.performatives.CarrierKind`](API-Reference-parrot.roost.performatives).

## Attribute `Inbound`

## Alias `RoostMessage`

Re-exported from [`parrot.roost.messages.RoostMessage`](API-Reference-parrot.roost.messages).

## Class `Undeliverable`

No recipient could be found for a message.
