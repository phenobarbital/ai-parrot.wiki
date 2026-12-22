# parrot.bots.mixins.roost

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/mixins/roost.py)

Opt-in Roost peer hosting for core bots (FEAT-1009).

## Alias `Carrier`

Re-exported from [`parrot.roost.carriers.base.Carrier`](API-Reference-parrot.roost.carriers.base).

## Alias `CarrierKind`

Re-exported from [`parrot.roost.performatives.CarrierKind`](API-Reference-parrot.roost.performatives).

## Alias `InProcessCarrier`

Re-exported from [`parrot.roost.carriers.inprocess.InProcessCarrier`](API-Reference-parrot.roost.carriers.inprocess).

## Alias `RoostEndpoint`

Re-exported from [`parrot.roost.endpoint.RoostEndpoint`](API-Reference-parrot.roost.endpoint).

## Class `RoostPeerMixin`

Place before the bot class in the MRO. Opt-in peer consultation over Roost.

Usage::

    class MyAgent(RoostPeerMixin, SomeAgentBase):
        enable_roost = True

On ``configure()`` the mixin builds a :class:`RoostEndpoint` from the bot's
registry Roost advert, starts it and publishes it as ``self.roost_endpoint``
(the attribute ``AgentTool`` reads). On ``shutdown()`` the endpoint is stopped
and cleared before the bot itself shuts down. Without a registry advert the
mixin logs one INFO line and leaves ``roost_endpoint`` as ``None``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enable_roost` | `bool` |  |
| `roost_wake_timeout` | `float` |  |
| `roost_endpoint` | `Optional[RoostEndpoint]` |  |

### Method `RoostPeerMixin.roost_carriers`

Carriers for this agent's endpoint. Default: the process-wide in-process carrier.

`roost_carriers() -> Mapping[CarrierKind, Carrier]`

Returns: `Mapping[CarrierKind, Carrier]`

### Method `RoostPeerMixin.configure`

Configure the bot, then build, start and publish its Roost endpoint. Idempotent.

`configure(app: Any = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` | `None` |  |

### Method `RoostPeerMixin.shutdown`

Stop and clear the Roost endpoint, then shut the bot down.

`shutdown(**kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

## Alias `build_bot_endpoint`

Re-exported from [`parrot.roost.hosting.build_bot_endpoint`](API-Reference-parrot.roost.hosting).
