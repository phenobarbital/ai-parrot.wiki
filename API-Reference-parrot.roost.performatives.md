# parrot.roost.performatives

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/roost/performatives.py)

Roost speech acts, protocols, failure codes and reply obligations (FEAT-747 M1).

## Class `CarrierKind`

The four local carriers (spec L9 / G7).

## Class `FailureCode`

Typed reasons carried by a ``failure`` act.

## Class `InteractionProtocol`

Per-conversation state machines enforced by the harness.

## Attribute `OBLIGATIONS`

Type: `Final[dict[Performative, ReplyObligation]]`

## Attribute `ORIGIN_TOOL_MAP`

Type: `Final[dict[str, Performative]]`

## Class `Performative`

The twelve Roost speech acts (FIPA-ACL subset, spec L2).

## Class `ReplyObligation`

Whether a reply is owed, which acts may answer, and when the receiver's LLM wakes.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `owed` | `bool` |  |  |
| `allowed_replies` | `tuple[Performative, ...]` | `()` |  |
| `wakes_receiver` | `WakeRule` | `'never'` |  |

## Attribute `WakeRule`

## Function `obligation_for`

Return the reply obligation and wake rule for *performative* (never raises).

`obligation_for(performative: Performative) -> ReplyObligation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `performative` | `Performative` |  |  |

Returns: `ReplyObligation`
