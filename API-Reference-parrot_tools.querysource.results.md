# parrot_tools.querysource.results

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/querysource/results.py)

Shape QuerySource results into bounded, JSON-safe Pydantic models (spec §3 M5, S8/S9).

## Alias `ExecutionResult`

Re-exported from [`parrot_tools.querysource.models.ExecutionResult`](API-Reference-parrot_tools.querysource.models).

## Alias `MultiQueryResult`

Re-exported from [`parrot_tools.querysource.models.MultiQueryResult`](API-Reference-parrot_tools.querysource.models).

## Function `frame_to_result`

DataFrame → ExecutionResult: head(max_rows) rows, honest counts, status 'empty' for zero rows.

`frame_to_result(result: Any, *, slug: str | None, max_rows: int, applied: dict[str, Any], rejected: list[str], started: float) -> ExecutionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |
| `slug` | `str \| None` |  |  |
| `max_rows` | `int` |  |  |
| `applied` | `dict[str, Any]` |  |  |
| `rejected` | `list[str]` |  |  |
| `started` | `float` |  |  |

Returns: `ExecutionResult`

## Function `json_safe`

Convert pandas/numpy/datetime scalars and containers into json.dumps-able Python values.

`json_safe(value: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `Any`

## Function `multi_to_result`

MultiQS output (DataFrame | dict[str, DataFrame]) → MultiQueryResult keyed by frame name ('result' when single).

`multi_to_result(result: Any, *, max_rows: int, started: float) -> MultiQueryResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |
| `max_rows` | `int` |  |  |
| `started` | `float` |  |  |

Returns: `MultiQueryResult`
