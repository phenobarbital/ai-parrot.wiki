# parrot.semantic.accounting.errors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-semantic/src/parrot/semantic/accounting/errors.py)

Accounting-layer error taxonomy (FEAT-713 M2). Standard library and pydantic only.

## Class `AccountingAuditError`

Durable audit append failed under FINANCE_AUDIT_MODE=required.

## Class `AccountingError`

Base of every accounting-layer error.

## Class `AccountingExecutionError`

Runtime failed or the result was truncated; ``audit_id`` is set when the attempt was audited.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  | Failure description. |
| `audit_id` | `str \| None` | `None` | Identifier of the audit entry for the attempt, when audited. |

## Class `GrammarError`

Expression syntax error at ``position`` (0-based character offset).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  | Human-readable syntax error. |
| `position` | `int` |  | 0-based character offset of the error. |

## Class `ModelValidationError`

Model failed load-time validation; ``problems`` carries EVERY problem, never only the first.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `problems` | `list[Problem]` |  | Every validation problem found (never only the first). |
| `message` | `str \| None` | `None` | Optional explicit message; defaults to a count plus the distinct problem codes. |

## Class `PeriodSpansMembershipChange`

Requested period or cumulative window crosses a membership boundary.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `boundary` | `date` |  | Date at which set membership changes. |
| `suggestion` | `str` |  | How to split or adjust the request. |

## Class `Problem`

One load-time validation problem.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `ProblemCode` |  |  |
| `message` | `str` |  |  |
| `interval` | `tuple[date \| None, date \| None] \| None` | `None` |  |
| `accounts` | `tuple[str, ...]` | `()` |  |

## Attribute `ProblemCode`

## Class `RequestValidationError`

Unknown metric/dimension/filter, cumulative/grain mismatch, bad assertion index.
