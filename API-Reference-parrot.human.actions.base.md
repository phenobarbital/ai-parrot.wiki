# parrot.human.actions.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/human/actions/base.py)

Base class for escalation actions.

## Class `EscalationAction`

Abstract base for escalation logic that triggers external systems.

### Method `EscalationAction.execute`

Execute the escalation action.

Returns metadata to be attached to the interaction/result.

`execute(interaction: HumanInteraction, tier: EscalationTier) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  |  |
| `tier` | `EscalationTier` |  |  |

Returns: `Dict[str, Any]`

## Alias `EscalationTier`

Re-exported from [`parrot.human.models.EscalationTier`](API-Reference-parrot.human.models).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).
