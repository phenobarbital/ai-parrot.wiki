# parrot.observability.cost.policy

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/observability/cost/policy.py)

PricingPolicy — derived per-seat cost policy (FEAT-783 M9, U4).

## Attribute `PolicyKind`

## Class `PricingPolicy`

Derived per-seat cost policy for billed, subscription, or estimated usage.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `PolicyKind` | `'billed'` |  |

### Method `PricingPolicy.from_label`

Parse an event pricing-policy label, defaulting unknown values to billed.

`from_label(label: Optional[str]) -> 'PricingPolicy'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `Optional[str]` |  | Policy label emitted by the usage origin. |

Returns: `'PricingPolicy'` — The parsed policy, or the billed policy for missing/unknown labels.

### Method `PricingPolicy.apply`

Apply this policy to an already-computed USD value.

Deliberate deviation from the FEAT-783 spec signature
``apply(priced: PricedCost)``: the policy only needs the USD amount, and
the price revision travels separately on the event, so taking the scalar
keeps this module free of a calculator import. Behaviour matches AC-13.

`apply(usd: Optional[float]) -> tuple[Optional[float], Optional[float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `usd` | `Optional[float]` |  | The list-price cost computed at the usage origin or subscriber. |

Returns: `tuple[Optional[float], Optional[float]]` — A pair of reported USD and equivalent list-price USD.

## Attribute `logger`
