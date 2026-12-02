# parrot_tools.metrics.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/metrics/models.py)

Result models of MetricsToolkit (spec §3 M5).

## Class `MetricExplanation`

Deterministic explanation of how a metric is computed.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `lineage` | `str` |  |  |
| `source_detail` | `Any` | `None` |  |

## Class `MetricSummary`

One row of ``list_metrics``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str` |  |  |
| `unit` | `str \| None` | `None` |  |
| `default_component` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |
| `program` | `str \| None` | `None` |  |
| `dimensions` | `list[str]` |  |  |
| `source_kind` | `str` |  |  |

## Class `QueryMetricResult`

Value, comparison and ready A2UI envelope of one metric query.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |
| `period` | `ResolvedPeriod` |  |  |
| `comparison_period` | `ResolvedPeriod \| None` | `None` |  |
| `value` | `Any` | `None` |  |
| `previous` | `Any` | `None` |  |
| `delta` | `float \| None` | `None` |  |
| `delta_pct` | `float \| None` | `None` |  |
| `trend` | `Literal['up', 'down', 'flat'] \| None` | `None` |  |
| `rows` | `list[dict[str, Any]]` |  |  |
| `envelope` | `dict[str, Any]` |  |  |
| `linked` | `bool` | `False` |  |
| `surface_id` | `str \| None` | `None` |  |
| `duration_ms` | `int` | `0` |  |
