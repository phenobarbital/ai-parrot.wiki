# parrot_tools.hooba.bank.bbva

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/hooba/bank/bbva.py)

BBVA movements export → :class:`BbvaStatement` (FEAT-602 M8).

## Alias `BankExpenseRow`

Re-exported from [`parrot_tools.hooba.models.BankExpenseRow`](API-Reference-parrot_tools.hooba.models).

## Alias `BbvaStatement`

Re-exported from [`parrot_tools.hooba.models.BbvaStatement`](API-Reference-parrot_tools.hooba.models).

## Attribute `HEADER_TOKENS`

## Alias `compute_statement_digest`

Re-exported from [`parrot_tools.business_automation.ingest.compute_statement_digest`](API-Reference-parrot_tools.business_automation.ingest).

## Attribute `logger`

## Function `parse_bbva_statement`

Parse a BBVA export off the event loop and cross-check its row count with ExcelLoader.

`parse_bbva_statement(path: Union[str, Path], *, sheet: Optional[str] = None) -> BbvaStatement`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Union[str, Path]` |  |  |
| `sheet` | `Optional[str]` | `None` |  |

Returns: `BbvaStatement`

## Function `parse_es_amount`

``-1.234,56`` / ``1.234,56 €`` / numeric → Decimal; blank → None.

`parse_es_amount(value: Any) -> Optional[Decimal]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `Optional[Decimal]`

## Function `parse_es_date`

datetime/date cell or ``dd/mm/yyyy`` → date; blank → None.

`parse_es_date(value: Any) -> Optional[dt.date]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `Optional[dt.date]`
