# parrot.models.token_budget

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/models/token_budget.py)

Immutable records for cumulative question token budgets (FEAT-550, spec §2).

Policy, estimate, usage, reservation, report and snapshot shapes shared by the
ledger (``parrot.clients.budget``), the scope registry
(``parrot.clients.budget_scope``) and the provider adapters. All records are
frozen, strict and forbid extra fields.

## Attribute `BudgetMode`

## Class `BudgetReport`

Informational snapshot of one operation's accounting (spec §2.3 flags).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `operation_id` | `str` |  |  |
| `policy` | `TokenBudgetPolicy` |  |  |
| `state` | `OperationState` |  |  |
| `revision` | `int` |  |  |
| `input_tokens` | `int` |  |  |
| `output_tokens` | `int` |  |  |
| `total_tokens` | `int` |  |  |
| `in_flight_tokens` | `int` |  |  |
| `uncertain_tokens` | `int` |  |  |
| `remaining_work_tokens` | `int` |  |  |
| `remaining_total_tokens` | `int` |  |  |
| `counting_methods` | `tuple[str, ...]` | `()` |  |
| `settled_estimate_input_tokens` | `int` |  | Sum of admission estimates for SETTLED reservations only.  ``settled_estimate_input_tokens - input_tokens`` is the estimation error of ``budget_mode="estimated"``: both sides describe the same requests. Released reservations are excluded on purpose — ``release_unspent`` means the request was proven never dispatched (parrot/clients/budget.py:244), so its estimate has no provider counterpart and would manufacture error out of a request that never happened (spec §10 R5). |
| `released_estimate_tokens` | `int` |  | Estimates of released reservations. An operational counter, NEVER part of the calibration comparison above. |
| `overrun_tokens` | `int` |  |  |
| `accounting_complete` | `bool` |  |  |
| `budget_exhausted` | `bool` |  |  |
| `finalization_attempted` | `bool` |  |  |
| `finalized` | `bool` |  |  |
| `answer_complete` | `bool` |  |  |
| `terminal_reason` | `Optional[str]` | `None` |  |

## Class `BudgetReservation`

One admitted attempt's allocation (spec §2.2).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `reservation_id` | `str` |  |  |
| `operation_id` | `str` |  |  |
| `call_id` | `str` |  |  |
| `round_number` | `int` |  |  |
| `attempt_number` | `int` |  |  |
| `phase` | `ReservationPhase` |  |  |
| `input_allowance` | `int` |  |  |
| `output_cap` | `int` |  |  |
| `request_fingerprint` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `total` | `int` | Reserved I + O. |

## Class `BudgetSnapshot`

Trusted, versioned transfer record exported only at quiescent suspension (spec §2.6).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `Literal[1]` | `1` |  |
| `operation_id` | `str` |  |  |
| `policy` | `TokenBudgetPolicy` |  |  |
| `settled_input_tokens` | `int` |  |  |
| `settled_output_tokens` | `int` |  |  |
| `revision` | `int` |  |  |
| `consumed_floor` | `int` |  |  |
| `resume_nonce` | `str` |  |  |
| `attempt_count` | `int` |  |  |
| `round_count` | `int` |  |  |
| `owner_call_id` | `Optional[str]` | `None` |  |
| `suspended_metadata` | `Dict[str, Any]` |  |  |

## Class `BudgetUsage`

Normalized actual usage of one physical attempt; input already sums cache categories.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `input_tokens` | `int` |  |  |
| `output_tokens` | `int` |  |  |
| `details` | `Dict[str, int]` |  | Disjoint categories, inspection only |
| `provider` | `str` |  |  |
| `model` | `str` |  |  |
| `route` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `total_tokens` | `int` | input + output; never re-add provider totals. |

## Attribute `EstimateQuality`

## Attribute `OperationState`

## Attribute `ReservationPhase`

## Class `TokenBudgetPolicy`

Immutable per-question policy (spec §2.1 table).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `token_budget` | `int` |  | Cumulative ceiling B; 0 admits no inference |
| `budget_mode` | `BudgetMode` | `'estimated'` |  |
| `final_answer_reserve` | `int \| float` |  | int = absolute tokens; float = fraction of B |
| `enforcement` | `Literal['enforce', 'observe']` | `'enforce'` | Whether this ledger may refuse work, or only account for it.  ``"observe"`` means: admit every request without consulting available funds, and return ``output_cap = max_output_tokens`` verbatim so no caller's output cap is ever rewritten. It exists so a long agent loop can be measured with the same machinery that would enforce, without the measurement perturbing the run it measures (spec §2, §10 R1-R2).  Defaults to ``"enforce"`` — every policy written before FEAT-554 keeps today's behaviour exactly. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `final_reserve_tokens` | `int` | F = floor(B * fraction) via decimal-string arithmetic, or the absolute int. |

## Class `TokenEstimate`

Counted/estimated input for one prepared request (spec §2 Data Models).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `input_tokens` | `int` |  |  |
| `method` | `str` |  |  |
| `quality` | `EstimateQuality` |  |  |
| `request_fingerprint` | `str` |  |  |
| `qualification_id` | `Optional[str]` | `None` |  |
