# parrot.semantic.accounting.validation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-semantic/src/parrot/semantic/accounting/validation.py)

Load-time model validation (FEAT-713 M4): returns EVERY problem.

## Alias `AccountSet`

Re-exported from [`parrot.semantic.accounting.models.AccountSet`](API-Reference-parrot.semantic.accounting.models).

## Alias `AccountingModelSpec`

Re-exported from [`parrot.semantic.accounting.models.AccountingModelSpec`](API-Reference-parrot.semantic.accounting.models).

## Alias `ChartSnapshot`

Re-exported from [`parrot.semantic.accounting.models.ChartSnapshot`](API-Reference-parrot.semantic.accounting.models).

## Alias `GrammarError`

Re-exported from [`parrot.semantic.accounting.errors.GrammarError`](API-Reference-parrot.semantic.accounting.errors).

## Attribute `Interval`

## Alias `Problem`

Re-exported from [`parrot.semantic.accounting.errors.Problem`](API-Reference-parrot.semantic.accounting.errors).

## Alias `ResolvedSet`

Re-exported from [`parrot.semantic.accounting.models.ResolvedSet`](API-Reference-parrot.semantic.accounting.models).

## Function `metric_order`

Deterministic topological order of metrics; members of a cycle are appended last in name order.

`metric_order(spec: AccountingModelSpec) -> tuple[str, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `AccountingModelSpec` |  | The model as written. |

Returns: `tuple[str, ...]` — Every metric name, each after the metrics it references (except inside cycles).

## Alias `parse_assertion`

Re-exported from [`parrot.semantic.accounting.grammar.parse_assertion`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `parse_expr`

Re-exported from [`parrot.semantic.accounting.grammar.parse_expr`](API-Reference-parrot.semantic.accounting.grammar).

## Function `partition_intervals`

Half-open intervals between every valid_from / valid_to boundary, covering (-inf, +inf).

`partition_intervals(sets: Mapping[str, AccountSet]) -> tuple[Interval, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sets` | `Mapping[str, AccountSet]` |  | Account sets as written in the model. |

Returns: `tuple[Interval, ...]` — ``((None, d1), (d1, d2), ..., (dn, None))`` over the sorted distinct boundaries, or ``((None, None),)`` when no set is dated.

## Alias `references`

Re-exported from [`parrot.semantic.accounting.grammar.references`](API-Reference-parrot.semantic.accounting.grammar).

## Function `validate`

Every invariant of spec §3 M4; never stops at the first problem.

`validate(spec: AccountingModelSpec, resolved: Mapping[str, ResolvedSet], snapshot: ChartSnapshot, columns: Mapping[str, str] | None) -> list[Problem]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `AccountingModelSpec` |  | The model as written. |
| `resolved` | `Mapping[str, ResolvedSet]` |  | Every set with its selectors resolved against *snapshot*. |
| `snapshot` | `ChartSnapshot` |  | The chart of accounts the model is validated against. |
| `columns` | `Mapping[str, str] \| None` |  | Journal column name -> declared type; None skips the column checks. |

Returns: `list[Problem]` — Every problem, sorted by code, interval and accounts.
