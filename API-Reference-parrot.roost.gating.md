# parrot.roost.gating

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/roost/gating.py)

LLM-free gating: decide who wakes from performative, address and protocol state (FEAT-747 M5).

## Class `Dispatch`

The deterministic result that an endpoint must execute.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `decision` | `DispatchDecision` |  |  |
| `transition` | `Optional[Transition]` | `None` |  |
| `emit` | `list[RoostMessage]` |  |  |
| `handler` | `Any` | `None` |  |

## Class `DispatchDecision`

Actions an endpoint may take after deterministic gating.

## Class `GatingDispatcher`

Apply address, state and decision gates without invoking an LLM.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `self_name` | `str` |  |  |
| `config` | `Optional[RoostAgentConfig]` |  |  |
| `engine` | `ProtocolEngine` |  |  |
| `handlers` | `HandlerRegistry` |  |  |
| `grant` | `GrantPolicy` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `wakes` | `int` | Return the number of LLM or replanning wake decisions emitted. |

### Method `GatingDispatcher.addressed`

Return whether the message names this endpoint or matches one advertised capability.

`addressed(msg: RoostMessage) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |

Returns: `bool`

### Method `GatingDispatcher.dispatch`

Apply address, protocol-state, and decision gates without executing their result.

`dispatch(msg: RoostMessage, *, hops: int = 0) -> Dispatch`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |
| `hops` | `int` | `0` |  |

Returns: `Dispatch`

## Alias `GrantPolicy`

Re-exported from [`parrot.roost.grant.GrantPolicy`](API-Reference-parrot.roost.grant).

## Class `Handler`

Asynchronous content handler retained by the endpoint after dispatch.

## Class `HandlerRegistry`

Handlers keyed by ``content_type`` (dotted class name or media type; ``"*"`` wildcard).

### Method `HandlerRegistry.register`

Register a handler and whether its messages need an LLM decision.

`register(content_type: str, handler: Handler, *, needs_decision: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content_type` | `str` |  |  |
| `handler` | `Handler` |  |  |
| `needs_decision` | `bool` | `False` |  |

### Method `HandlerRegistry.resolve`

Return an exact handler first, then the wildcard handler if registered.

`resolve(content_type: Optional[str]) -> Optional[tuple[Handler, bool]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content_type` | `Optional[str]` |  |  |

Returns: `Optional[tuple[Handler, bool]]`

## Alias `InteractionProtocol`

Re-exported from [`parrot.roost.performatives.InteractionProtocol`](API-Reference-parrot.roost.performatives).

## Alias `Performative`

Re-exported from [`parrot.roost.performatives.Performative`](API-Reference-parrot.roost.performatives).

## Alias `ProtocolEngine`

Re-exported from [`parrot.roost.protocols.ProtocolEngine`](API-Reference-parrot.roost.protocols).

## Alias `RoostAgentConfig`

Re-exported from [`parrot.roost.directory.RoostAgentConfig`](API-Reference-parrot.roost.directory).

## Alias `RoostMessage`

Re-exported from [`parrot.roost.messages.RoostMessage`](API-Reference-parrot.roost.messages).

## Alias `Transition`

Re-exported from [`parrot.roost.protocols.Transition`](API-Reference-parrot.roost.protocols).
