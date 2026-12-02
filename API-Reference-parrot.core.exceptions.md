# parrot.core.exceptions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/core/exceptions.py)

Exception Definitions for Parrot Core.

This module contains custom exceptions used by the autonomous orchestrator
and core agent runtimes.

## Class `BudgetAccountingError`

Contradictory settlement, malformed usage, or strict reservation violation.

## Class `BudgetError`

Base for question-token-budget control errors (FEAT-550, spec §2 Data Models).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Any` |  |  |
| `operation_id` | `Optional[str]` | `None` |  |
| `report` | `Optional[dict]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `code` | `str` | Stable machine-readable code (class attribute, overridden per subclass). |
| `operation_id` |  | The ``budget_operation_id`` this error belongs to, if known. |
| `report` |  | Optional serialized ``BudgetReport`` (a plain dict — no model import here). |

## Class `BudgetExhausted`

Ordinary admission denied / forced termination — translated to a partial result at the bot boundary.

## Class `BudgetRegistryFull`

Registry retention capacity exhausted; call ``release()`` first.

## Class `BudgetResumeConflict`

Suspension nonce already consumed (duplicate/concurrent resume).

## Class `BudgetScopeConflict`

A child call tried to disable or replace the active question policy.

## Class `BudgetSnapshotInvalid`

Snapshot identity/policy/nonce/floor check failed.

## Class `BudgetStateMissing`

Resume without a live ledger or an admissible snapshot.

## Class `BudgetUnsupported`

Provider/method/strict-combination cannot honour a requested or inherited budget.

## Class `HumanInteractionInterrupt`

Raised when an agent tool requests human interaction to continue.

This interrupt is meant to be caught by the orchestrator so it can suspend
the current execution state and propagate the prompt out to the user via
a chat integration.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The text prompt the agent wants to send to the human. |
| `interaction_id` | `Optional[str]` | `None` | Optional UUID of the persisted interaction in parrot.human. |
| `policy_id` | `Optional[str]` | `None` | Optional ID of the escalation policy to follow. |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

## Alias `ParrotError`

Re-exported from [`parrot.exceptions.ParrotError`](API-Reference-parrot.exceptions).
