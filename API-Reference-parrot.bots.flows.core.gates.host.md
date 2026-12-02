# parrot.bots.flows.core.gates.host

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/bots/flows/core/gates/host.py)

Generic gate host (FEAT-890 M1).

## Attribute `AUTO_APPROVER`

## Alias `GateError`

Re-exported from [`parrot.bots.flows.core.gates.models.GateError`](API-Reference-parrot.bots.flows.core.gates.models).

## Alias `GateErrorCode`

Re-exported from [`parrot.bots.flows.core.gates.models.GateErrorCode`](API-Reference-parrot.bots.flows.core.gates.models).

## Alias `GateEvent`

Re-exported from [`parrot.bots.flows.core.gates.models.GateEvent`](API-Reference-parrot.bots.flows.core.gates.models).

## Class `GateHost`

Open, resolve, expire and recover gates over a GateStore.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `GateStore` |  | Durable storage for gate records. |
| `notifier` | `'HumanInteractionManager \| None'` | `None` | Optional manager for non-blocking human delivery. |
| `pre_reviewer` | `Callable[[GateRecord], Awaitable[PreReviewVerdict]] \| None` | `None` | Optional advisory reviewer invoked for requested reviews. |

### Method `GateHost.subscribe`

Register an async listener for GateEvent.

`subscribe(listener: Listener) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `listener` | `Listener` |  | Listener called after each persisted lifecycle event. |

### Method `GateHost.open`

Persist a pending gate, run pre-review, and notify humans.

`open(spec: GateSpec, *, owner: str, payload_ref: str = '') -> GateRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `GateSpec` |  | Definition of the requested gate. |
| `owner` | `str` |  | Flow run or node identifier that owns the gate. |
| `payload_ref` | `str` | `''` | Optional reference to supporting evidence. |

Returns: `GateRecord` — The newly persisted gate record.

Raises:

- `GateError` — If the requested gate kind was not registered.

### Method `GateHost.resolve`

Resolve a pending gate.

`resolve(gate_id: str, resolution: Literal['approved', 'rejected'], *, resolved_by: str, comment: str = '', answers: Mapping[str, str] | None = None) -> GateRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `gate_id` | `str` |  | Identifier of the gate to resolve. |
| `resolution` | `Literal['approved', 'rejected']` |  | Human approval or rejection. |
| `resolved_by` | `str` |  | Identity of the resolving actor. |
| `comment` | `str` | `''` | Optional explanatory comment. |
| `answers` | `Mapping[str, str] \| None` | `None` | Optional answers to the gate's questions. |

Returns: `GateRecord` — The updated gate record.

Raises:

- `GateError` — If the gate is missing or no longer pending, including when a concurrent resolver or
``recover()`` transitioned it between this call's read and its write.

### Method `GateHost.recover`

Apply expiry policies to elapsed pending gates.

`recover(*, now: float | None = None) -> list[GateRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `now` | `float \| None` | `None` | Optional clock value used to make recovery deterministic. |

Returns: `list[GateRecord]` — Records transitioned by this recovery pass. A gate resolved concurrently, after this pass read it as pending, is skipped: it is not written, emitted or returned.

## Alias `GateRecord`

Re-exported from [`parrot.bots.flows.core.gates.models.GateRecord`](API-Reference-parrot.bots.flows.core.gates.models).

## Alias `GateSpec`

Re-exported from [`parrot.bots.flows.core.gates.models.GateSpec`](API-Reference-parrot.bots.flows.core.gates.models).

## Alias `GateStore`

Re-exported from [`parrot.bots.flows.core.gates.models.GateStore`](API-Reference-parrot.bots.flows.core.gates.models).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanInteractionManager`

Re-exported from [`parrot.human.HumanInteractionManager`](API-Reference-parrot.human).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Attribute `Listener`

## Alias `PreReviewVerdict`

Re-exported from [`parrot.bots.flows.core.gates.models.PreReviewVerdict`](API-Reference-parrot.bots.flows.core.gates.models).

## Alias `is_registered`

Re-exported from [`parrot.bots.flows.core.gates.kinds.is_registered`](API-Reference-parrot.bots.flows.core.gates.kinds).
