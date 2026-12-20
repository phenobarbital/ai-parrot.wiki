# parrot.knowledge.wiki.usage_operations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/usage_operations.py)

usage_report — per-spec token/cost report over SpecUsageRecorder rows (FEAT-783 M8).

## Alias `OperationResult`

Re-exported from [`parrot.knowledge.wiki.operations.OperationResult`](API-Reference-parrot.knowledge.wiki.operations).

## Attribute `USAGE_REPORT_DESCRIPTION`

## Class `UsageReportInput`

Input for usage_report.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feat_id` | `str` |  |  |
| `by` | `Literal['task', 'model', 'seat']` | `'task'` |  |

## Function `op_usage_report`

Build a structured per-feature usage report.

`op_usage_report(params: UsageReportInput, *, root: Any = None) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `UsageReportInput` |  | Feature identifier and grouping dimension. |
| `root` | `Any` | `None` | Optional explicit durable usage root. |

Returns: `OperationResult` — The report payload, or a transport-neutral error result.
