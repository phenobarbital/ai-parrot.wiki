# parrot.clients.budget

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/clients/budget.py)

Question token budget ledger and public feature entry point (FEAT-550, spec §2.2/§2.3/§3 M1).

## Attribute `AttemptStatus`

## Alias `BudgetAccountingError`

Re-exported from [`parrot.core.exceptions.BudgetAccountingError`](API-Reference-parrot.core.exceptions).

## Alias `BudgetError`

Re-exported from [`parrot.core.exceptions.BudgetError`](API-Reference-parrot.core.exceptions).

## Alias `BudgetExhausted`

Re-exported from [`parrot.core.exceptions.BudgetExhausted`](API-Reference-parrot.core.exceptions).

## Alias `BudgetMode`

Re-exported from [`parrot.models.token_budget.BudgetMode`](API-Reference-parrot.models.token_budget).

## Alias `BudgetRegistryFull`

Re-exported from [`parrot.core.exceptions.BudgetRegistryFull`](API-Reference-parrot.core.exceptions).

## Alias `BudgetReport`

Re-exported from [`parrot.models.token_budget.BudgetReport`](API-Reference-parrot.models.token_budget).

## Alias `BudgetReservation`

Re-exported from [`parrot.models.token_budget.BudgetReservation`](API-Reference-parrot.models.token_budget).

## Alias `BudgetResumeConflict`

Re-exported from [`parrot.core.exceptions.BudgetResumeConflict`](API-Reference-parrot.core.exceptions).

## Alias `BudgetScopeConflict`

Re-exported from [`parrot.core.exceptions.BudgetScopeConflict`](API-Reference-parrot.core.exceptions).

## Alias `BudgetSnapshot`

Re-exported from [`parrot.models.token_budget.BudgetSnapshot`](API-Reference-parrot.models.token_budget).

## Alias `BudgetSnapshotInvalid`

Re-exported from [`parrot.core.exceptions.BudgetSnapshotInvalid`](API-Reference-parrot.core.exceptions).

## Alias `BudgetStateMissing`

Re-exported from [`parrot.core.exceptions.BudgetStateMissing`](API-Reference-parrot.core.exceptions).

## Alias `BudgetUnsupported`

Re-exported from [`parrot.core.exceptions.BudgetUnsupported`](API-Reference-parrot.core.exceptions).

## Alias `BudgetUsage`

Re-exported from [`parrot.models.token_budget.BudgetUsage`](API-Reference-parrot.models.token_budget).

## Alias `EstimateQuality`

Re-exported from [`parrot.models.token_budget.EstimateQuality`](API-Reference-parrot.models.token_budget).

## Alias `OperationState`

Re-exported from [`parrot.models.token_budget.OperationState`](API-Reference-parrot.models.token_budget).

## Class `QuestionBudget`

Mutable ledger for one question on one event loop.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `TokenBudgetPolicy` |  |  |
| `operation_id` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `operation_id` | `str` |  |
| `policy` | `TokenBudgetPolicy` |  |
| `state` | `OperationState` |  |
| `revision` | `int` |  |
| `attempt_count` | `int` | Total attempts recorded on this ledger, including a restored floor. |
| `round_count` | `int` | Distinct rounds observed on this ledger, including a restored floor. |

### Method `QuestionBudget.reserve`

Reserve I+O or raise typed denial; final requires the owner claim.

`reserve(estimate: TokenEstimate, *, max_output_tokens: int, min_output_tokens: int, call_id: str, round_number: int, attempt_number: int, phase: ReservationPhase) -> BudgetReservation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `estimate` | `TokenEstimate` |  |  |
| `max_output_tokens` | `int` |  |  |
| `min_output_tokens` | `int` |  |  |
| `call_id` | `str` |  |  |
| `round_number` | `int` |  |  |
| `attempt_number` | `int` |  |  |
| `phase` | `ReservationPhase` |  |  |

Returns: `BudgetReservation`

### Method `QuestionBudget.settle`

Reconcile actual usage once; identical duplicate settlement is inert.

`settle(reservation_id: str, usage: BudgetUsage) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reservation_id` | `str` |  |  |
| `usage` | `BudgetUsage` |  |  |

### Method `QuestionBudget.mark_uncertain`

Retain the entire admitted debit when actual usage is unknown.

`mark_uncertain(reservation_id: str, reason: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reservation_id` | `str` |  |  |
| `reason` | `str` |  |  |

### Method `QuestionBudget.release_unspent`

Release only a request proven not to have been dispatched/consumed.

`release_unspent(reservation_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reservation_id` | `str` |  |  |

### Method `QuestionBudget.claim_finalization`

Claim the one final attempt after draining; false if already claimed.

Spec §2.1: "Zero disables finalization" — a zero `final_answer_reserve`
must refuse the claim outright, not merely rely on the remaining
balance also happening to be zero (an ordinary round that underspends
could otherwise still leave room for a closing attempt, contradicting
the documented "zero disables" guarantee — code-reviewer finding,
FEAT-550 wrap-up).

`claim_finalization(owner_call_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner_call_id` | `str` |  |  |

Returns: `bool`

### Method `QuestionBudget.report`

Return an immutable consistent snapshot of current accounting.

`report() -> BudgetReport`

Returns: `BudgetReport`

### Method `QuestionBudget.close`

Mark the operation closed (idempotent); late descendants can no longer spend.

`close(*, terminal_reason: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `terminal_reason` | `Optional[str]` | `None` |  |

### Method `QuestionBudget.set_answer_complete`

Record whether the terminal answer is complete (provider cutoff, parse failure, final tool call → False).

`set_answer_complete(value: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `bool` |  |  |

### Method `QuestionBudget.restore_settled`

Seed a fresh ledger from a trusted snapshot (registry-only; spec §2.6).

`restore_settled(*, input_tokens: int, output_tokens: int, revision: int, attempt_count: int, round_count: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `input_tokens` | `int` |  |  |
| `output_tokens` | `int` |  |  |
| `revision` | `int` |  |  |
| `attempt_count` | `int` |  |  |
| `round_count` | `int` |  |  |

## Alias `ReservationPhase`

Re-exported from [`parrot.models.token_budget.ReservationPhase`](API-Reference-parrot.models.token_budget).

## Alias `TokenBudgetPolicy`

Re-exported from [`parrot.models.token_budget.TokenBudgetPolicy`](API-Reference-parrot.models.token_budget).

## Alias `TokenEstimate`

Re-exported from [`parrot.models.token_budget.TokenEstimate`](API-Reference-parrot.models.token_budget).
