# parrot.eval.regression

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/eval/regression.py)

pass^k regression gate over eval_baselines (FEAT-652, Module 6).

## Class `BaselineStore`

Latest pass^k per (dataset, tag); ``""`` is the overall figure.

### Method `BaselineStore.get_baseline`

Return the latest recorded pass^k for ``(dataset_name, tag)`` or ``None``.

`get_baseline(dataset_name: str, tag: str = OVERALL_TAG) -> float | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_name` | `str` |  |  |
| `tag` | `str` | `OVERALL_TAG` |  |

Returns: `float | None`

### Method `BaselineStore.record`

Record ``report.pass_k`` under ``""`` and every ``per_tag`` entry under its tag.

`record(report: EvalReport) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `EvalReport` |  |  |

## Alias `EvalReport`

Re-exported from [`parrot.eval.runner.EvalReport`](API-Reference-parrot.eval.runner).

## Class `InMemoryBaselineStore`

Process-local baseline store keeping the last written value per key.

### Method `InMemoryBaselineStore.get_baseline`

Return the stored baseline for ``(dataset_name, tag)``.

`get_baseline(dataset_name: str, tag: str = OVERALL_TAG) -> float | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_name` | `str` |  |  |
| `tag` | `str` | `OVERALL_TAG` |  |

Returns: `float | None`

### Method `InMemoryBaselineStore.record`

Store the overall figure and every per-tag figure of ``report``.

`record(report: EvalReport) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `EvalReport` |  |  |

## Attribute `OVERALL_TAG`

## Class `PostgresBaselineStore`

asyncpg over ``eval_baselines`` (DDL from the sink); latest row by ``captured_at``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` | `None` |  |

### Method `PostgresBaselineStore.get_baseline`

Return the latest stored pass^k for ``(dataset_name, tag)``.

`get_baseline(dataset_name: str, tag: str = OVERALL_TAG) -> float | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_name` | `str` |  |  |
| `tag` | `str` | `OVERALL_TAG` |  |

Returns: `float | None`

### Method `PostgresBaselineStore.record`

Insert one baseline row for the overall figure and one per tag.

`record(report: EvalReport) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `EvalReport` |  |  |

## Alias `PostgresEvalSink`

Re-exported from [`parrot.eval.sink.PostgresEvalSink`](API-Reference-parrot.eval.sink).

## Class `RegressionVerdict`

Outcome of comparing one report against stored baselines, per tag.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_name` | `str` |  |  |
| `tolerance` | `float` |  |  |
| `overall_baseline` | `float \| None` | `None` |  |
| `overall_candidate` | `float \| None` | `None` |  |
| `regressed_tags` | `list[str]` |  |  |
| `passed` | `bool` |  |  |

## Function `check_regression`

Compare a report with stored baselines per tag; never records.

A tag regresses iff ``baseline - candidate > tolerance``, evaluated
independently per tag. Tags without a baseline never regress.

`check_regression(report: EvalReport, store: BaselineStore, *, tolerance: float = 0.05) -> RegressionVerdict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `EvalReport` |  | The candidate evaluation report. |
| `store` | `BaselineStore` |  | Baseline store to read from. |
| `tolerance` | `float` | `0.05` | Allowed drop before a tag counts as regressed. |

Returns: `RegressionVerdict` — The per-tag verdict.

## Attribute `logger`
