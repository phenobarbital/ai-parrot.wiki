# parrot.semantic.accounting.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-semantic/src/parrot/semantic/accounting/cli.py)

``parrot finance`` — validate and explain accounting models (FEAT-713 M8).

## Alias `AccountingModel`

Re-exported from [`parrot.semantic.accounting.models.AccountingModel`](API-Reference-parrot.semantic.accounting.models).

## Alias `ChartSnapshot`

Re-exported from [`parrot.semantic.accounting.models.ChartSnapshot`](API-Reference-parrot.semantic.accounting.models).

## Alias `ModelLiveStatus`

Re-exported from [`parrot.semantic.accounting.live.ModelLiveStatus`](API-Reference-parrot.semantic.accounting.live).

## Alias `ModelValidationError`

Re-exported from [`parrot.semantic.accounting.errors.ModelValidationError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `Problem`

Re-exported from [`parrot.semantic.accounting.errors.Problem`](API-Reference-parrot.semantic.accounting.errors).

## Alias `audit_mode_from_env`

Re-exported from [`parrot.semantic.accounting.audit.audit_mode_from_env`](API-Reference-parrot.semantic.accounting.audit).

## Function `explain`

Print the formula, resolved accounts per set, and covering assertions.

`explain(path: Path, metric: str, snapshot_path: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `metric` | `str` |  |  |
| `snapshot_path` | `Path` |  |  |

## Function `finance`

Accounting metrics layer commands.

`finance() -> None`

## Alias `load_model`

Re-exported from [`parrot.semantic.accounting.loader.load_model`](API-Reference-parrot.semantic.accounting.loader).

## Alias `snapshot_from_manifest`

Re-exported from [`parrot.semantic.accounting.snapshot.snapshot_from_manifest`](API-Reference-parrot.semantic.accounting.snapshot).

## Function `validate`

Exit 1 on any Problem; prints the full problem list, grouped by interval.

`validate(path: Path, snapshot_path: Path, live: bool, models_dir: Path | None, journal_arrow: Path | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `snapshot_path` | `Path` |  |  |
| `live` | `bool` |  |  |
| `models_dir` | `Path \| None` |  |  |
| `journal_arrow` | `Path \| None` |  |  |
