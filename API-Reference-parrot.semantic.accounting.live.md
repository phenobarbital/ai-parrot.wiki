# parrot.semantic.accounting.live

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-semantic/src/parrot/semantic/accounting/live.py)

Live validation of accounting models: drift + assertions (FEAT-713 M9). Trusted host entry point.

## Alias `AccountingToolkit`

Re-exported from [`parrot.semantic.accounting.toolkit.AccountingToolkit`](API-Reference-parrot.semantic.accounting.toolkit).

## Alias `AssertionResult`

Re-exported from [`parrot.semantic.accounting.models.AssertionResult`](API-Reference-parrot.semantic.accounting.models).

## Alias `ChartSnapshot`

Re-exported from [`parrot.semantic.accounting.models.ChartSnapshot`](API-Reference-parrot.semantic.accounting.models).

## Class `LiveValidationReport`

Live status of every configured model.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `models` | `tuple[ModelLiveStatus, ...]` |  |  |

## Class `ModelLiveStatus`

Outcome of one model's live validation; recorded as the model's catalog flags on success.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `model` | `str` |  |  |
| `drift_accounts` | `tuple[str, ...]` |  |  |
| `assertion_results` | `tuple[AssertionResult, ...]` |  |  |
| `audit_ids` | `tuple[str, ...]` |  |  |
| `blocked` | `bool` |  |  |
| `checked_at` | `datetime` |  |  |
| `error` | `str \| None` | `None` |  |

## Alias `ModelValidationError`

Re-exported from [`parrot.semantic.accounting.errors.ModelValidationError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `Period`

Re-exported from [`parrot.semantic.accounting.models.Period`](API-Reference-parrot.semantic.accounting.models).

## Alias `detect_drift`

Re-exported from [`parrot.semantic.accounting.loader.detect_drift`](API-Reference-parrot.semantic.accounting.loader).

## Function `last_closed_month`

The full natural month before *today*'s month.

`last_closed_month(today: date) -> Period`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `today` | `date` |  |  |

Returns: `Period`

## Attribute `logger`

## Function `run_live_validation`

Validate every configured model; never a tool.

`run_live_validation(toolkit: 'AccountingToolkit', *, today: date | None = None) -> LiveValidationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toolkit` | `'AccountingToolkit'` |  |  |
| `today` | `date \| None` | `None` |  |

Returns: `LiveValidationReport`
