# parrot.semantic.accounting.runtime.duckdb

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-semantic/src/parrot/semantic/accounting/runtime/duckdb.py)

DuckDB target for accounting queries (FEAT-713 M6).

The module is named ``duckdb``; it never imports the ``duckdb`` package itself — DuckDB is reached only through the
core ``DuckDBEngine``.

## Alias `AccountingExecutionError`

Re-exported from [`parrot.semantic.accounting.errors.AccountingExecutionError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `AccountingModel`

Re-exported from [`parrot.semantic.accounting.models.AccountingModel`](API-Reference-parrot.semantic.accounting.models).

## Alias `CompiledMetricQuery`

Re-exported from [`parrot.semantic.accounting.models.CompiledMetricQuery`](API-Reference-parrot.semantic.accounting.models).

## Alias `DuckDBEngine`

Re-exported from [`parrot.interfaces.duckdb_engine.DuckDBEngine`](API-Reference-parrot.interfaces.duckdb_engine).

## Class `DuckDBRuntime`

Runs compiled accounting SQL over a provided frame on a shared DuckDBEngine.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `engine` | `DuckDBEngine` |  | Shared core DuckDB engine. |
| `frame_provider` | `FrameProvider` |  | Awaitable callable resolving a frame name to a pandas / polars-like / Arrow frame. |

### Method `DuckDBRuntime.execute`

Fetch the model's frame, convert, run with a per-call registration, evaluate exactly.

`execute(compiled: CompiledMetricQuery, model: AccountingModel) -> RuntimeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `compiled` | `CompiledMetricQuery` |  | The compiled query; its SQL runs unchanged. |
| `model` | `AccountingModel` |  | The accounting model whose journal source names the frame. |

Returns: `RuntimeResult` — Evaluated rows with exact ``Decimal`` amounts.

Raises:

- `AccountingExecutionError` — no dataframe source, dialect not 'duckdb', conversion or execution failure.

## Alias `FrameConversionError`

Re-exported from [`parrot.interfaces.duckdb_engine.FrameConversionError`](API-Reference-parrot.interfaces.duckdb_engine).

## Attribute `FrameProvider`

## Alias `MetricPlan`

Re-exported from [`parrot.semantic.accounting.models.MetricPlan`](API-Reference-parrot.semantic.accounting.models).

## Alias `RuntimeResult`

Re-exported from [`parrot.semantic.accounting.models.RuntimeResult`](API-Reference-parrot.semantic.accounting.models).

## Alias `evaluate_rows`

Re-exported from [`parrot.semantic.accounting.evaluation.evaluate_rows`](API-Reference-parrot.semantic.accounting.evaluation).

## Function `output_columns`

Result columns in plan order: ``bucket`` (when grained), the dimensions, then the plan output names.

`output_columns(plan: MetricPlan) -> tuple[str, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `MetricPlan` |  | The compiled metric plan. |

Returns: `tuple[str, ...]` — The ordered column names.

## Alias `to_arrow`

Re-exported from [`parrot.interfaces.duckdb_engine.to_arrow`](API-Reference-parrot.interfaces.duckdb_engine).
