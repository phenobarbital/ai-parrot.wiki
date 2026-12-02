# parrot.semantic.accounting.loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-semantic/src/parrot/semantic/accounting/loader.py)

Accounting model loader (FEAT-713 M4): selectors, resolved natures, validation, hashing.

## Alias `AccountSet`

Re-exported from [`parrot.semantic.accounting.models.AccountSet`](API-Reference-parrot.semantic.accounting.models).

## Alias `AccountingModel`

Re-exported from [`parrot.semantic.accounting.models.AccountingModel`](API-Reference-parrot.semantic.accounting.models).

## Alias `AccountingModelSpec`

Re-exported from [`parrot.semantic.accounting.models.AccountingModelSpec`](API-Reference-parrot.semantic.accounting.models).

## Alias `ChartSnapshot`

Re-exported from [`parrot.semantic.accounting.models.ChartSnapshot`](API-Reference-parrot.semantic.accounting.models).

## Alias `ModelValidationError`

Re-exported from [`parrot.semantic.accounting.errors.ModelValidationError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `Problem`

Re-exported from [`parrot.semantic.accounting.errors.Problem`](API-Reference-parrot.semantic.accounting.errors).

## Alias `ResolvedSet`

Re-exported from [`parrot.semantic.accounting.models.ResolvedSet`](API-Reference-parrot.semantic.accounting.models).

## Function `canonical_json`

Sorted keys, no whitespace, Decimals as strings — the hashing representation.

`canonical_json(obj: BaseModel) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `obj` | `BaseModel` |  |  |

Returns: `str`

## Function `detect_drift`

Accounts in *fresh* that no set of *model* covers and no exclusion lists, sorted.

`detect_drift(model: AccountingModel, fresh: ChartSnapshot) -> tuple[str, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `AccountingModel` |  |  |
| `fresh` | `ChartSnapshot` |  |  |

Returns: `tuple[str, ...]`

## Function `load_model`

Resolve selectors, partition intervals, validate (ALL problems), hash. Raises ModelValidationError.

`load_model(source: Path | dict, snapshot: ChartSnapshot, *, columns: Mapping[str, str] | None = None) -> AccountingModel`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Path \| dict` |  |  |
| `snapshot` | `ChartSnapshot` |  |  |
| `columns` | `Mapping[str, str] \| None` | `None` |  |

Returns: `AccountingModel`

## Function `load_spec`

Parse a model YAML (or dict) into an ``AccountingModelSpec``.

`load_spec(source: Path | dict) -> AccountingModelSpec`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Path \| dict` |  | A YAML file path or an already-parsed mapping. |

Returns: `AccountingModelSpec` — The validated spec.

Raises:

- `ModelValidationError` — On unreadable/non-mapping YAML or any schema error (one problem per error).

## Alias `partition_intervals`

Re-exported from [`parrot.semantic.accounting.validation.partition_intervals`](API-Reference-parrot.semantic.accounting.validation).

## Alias `validate`

Re-exported from [`parrot.semantic.accounting.validation.validate`](API-Reference-parrot.semantic.accounting.validation).
