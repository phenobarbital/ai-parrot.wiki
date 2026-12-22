# parrot.roost.carriers.inprocess

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/roost/carriers/inprocess.py)

In-process carrier: one asyncio.Queue per address, payloads by reference (FEAT-747 M7, resolved U5).

## Alias `AgentAddress`

Re-exported from [`parrot.roost.messages.AgentAddress`](API-Reference-parrot.roost.messages).

## Alias `Carrier`

Re-exported from [`parrot.roost.carriers.base.Carrier`](API-Reference-parrot.roost.carriers.base).

## Alias `CarrierClosed`

Re-exported from [`parrot.roost.carriers.base.CarrierClosed`](API-Reference-parrot.roost.carriers.base).

## Alias `CarrierKind`

Re-exported from [`parrot.roost.performatives.CarrierKind`](API-Reference-parrot.roost.performatives).

## Class `InProcessCarrier`

Shared by every RoostEndpoint in the process. Never copies ``content``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `maxsize` | `int` | `1024` |  |

### Method `InProcessCarrier.send`

Put the same message object on every matching subscriber queue.

`send(msg: RoostMessage) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |

### Method `InProcessCarrier.subscribe`

Create a queue and consumer task for *address*.

`subscribe(address: AgentAddress, inbound: Inbound, *, capabilities: Sequence[str] = ()) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `address` | `AgentAddress` |  |  |
| `inbound` | `Inbound` |  |  |
| `capabilities` | `Sequence[str]` | `()` |  |

Returns: `str`

### Method `InProcessCarrier.unsubscribe`

Cancel the consumer task of a subscription.

`unsubscribe(subscription_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `subscription_id` | `str` |  |  |

Returns: `bool`

### Method `InProcessCarrier.close`

Cancel every consumer; subsequent sends raise CarrierClosed.

`close() -> None`

### Method `InProcessCarrier.pending`

Queue depth for *name* (tests and the L-S1 metric).

`pending(name: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `int`

## Alias `Inbound`

Re-exported from [`parrot.roost.carriers.base.Inbound`](API-Reference-parrot.roost.carriers.base).

## Alias `RoostMessage`

Re-exported from [`parrot.roost.messages.RoostMessage`](API-Reference-parrot.roost.messages).

## Alias `Undeliverable`

Re-exported from [`parrot.roost.carriers.base.Undeliverable`](API-Reference-parrot.roost.carriers.base).
