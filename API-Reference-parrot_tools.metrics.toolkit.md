# parrot_tools.metrics.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/metrics/toolkit.py)

MetricsToolkit — tenant-scoped metric registry tools (FEAT-756, spec §3 M5).

## Alias `KPIFigures`

Re-exported from [`parrot_tools.metrics.shapes.KPIFigures`](API-Reference-parrot_tools.metrics.shapes).

## Alias `MetricExplanation`

Re-exported from [`parrot_tools.metrics.models.MetricExplanation`](API-Reference-parrot_tools.metrics.models).

## Alias `MetricSummary`

Re-exported from [`parrot_tools.metrics.models.MetricSummary`](API-Reference-parrot_tools.metrics.models).

## Class `MetricsToolkit`

Tenant-scoped metric registry tools: list, describe, query (default-shape A2UI envelope) and explain.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `MetricRegistry \| None` | `None` |  |
| `store` | `MetricStore \| None` | `None` |  |
| `querysource` | `QuerysourceToolkit \| None` | `None` |  |
| `recipe_runner` | `RecipeRunner \| None` | `None` |  |
| `pctx_provider` | `Callable[[], Any] \| None` | `None` |  |
| `default_tenant` | `str \| None` | `None` |  |
| `max_rows` | `int` | `200` |  |
| `allow_pin` | `bool` | `True` |  |
| `publish_tool` | `PublishSurfaceTool \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `exclude_tools` | `tuple[str, ...]` |  |

### Method `MetricsToolkit.list_metrics`

List the metrics visible in this tenant.

``search`` filters name, aliases, and description case-insensitively.

`list_metrics(search: str | None = None, program: str | None = None) -> list[MetricSummary]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search` | `str \| None` | `None` |  |
| `program` | `str \| None` | `None` |  |

Returns: `list[MetricSummary]`

### Method `MetricsToolkit.describe_metric`

Return the full definition of one metric (source, unit, dimensions, default period and shape).

`describe_metric(metric_id: str) -> MetricDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |

Returns: `MetricDefinition`

### Method `MetricsToolkit.query_metric`

Execute a metric and return its value plus a ready A2UI envelope.

The metric's default shape is used unless overridden; ``by`` uses a
declared dimension and derives a chart from a KPI metric.

`query_metric(metric_id: str, period: PeriodPreset | None = None, by: str | None = None, filters: dict[str, Any] | None = None, compare: bool | None = None, shape: Literal['KPICard', 'Chart', 'DataTable', 'Map'] | None = None, linked: bool = False, pin: bool = False, title: str | None = None) -> QueryMetricResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |
| `period` | `PeriodPreset \| None` | `None` |  |
| `by` | `str \| None` | `None` |  |
| `filters` | `dict[str, Any] \| None` | `None` |  |
| `compare` | `bool \| None` | `None` |  |
| `shape` | `Literal['KPICard', 'Chart', 'DataTable', 'Map'] \| None` | `None` |  |
| `linked` | `bool` | `False` |  |
| `pin` | `bool` | `False` |  |
| `title` | `str \| None` | `None` |  |

Returns: `QueryMetricResult`

### Method `MetricsToolkit.explain_metric`

Explain how a metric is computed without calling an LLM.

`explain_metric(metric_id: str) -> MetricExplanation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |

Returns: `MetricExplanation`

## Alias `PublishSurfaceTool`

Re-exported from [`parrot_tools.ui_surfaces.PublishSurfaceTool`](API-Reference-parrot_tools.ui_surfaces).

## Alias `QueryMetricResult`

Re-exported from [`parrot_tools.metrics.models.QueryMetricResult`](API-Reference-parrot_tools.metrics.models).

## Alias `QuerysourceToolkit`

Re-exported from [`parrot_tools.querysource.QuerysourceToolkit`](API-Reference-parrot_tools.querysource).

## Alias `aggregate`

Re-exported from [`parrot_tools.metrics.shapes.aggregate`](API-Reference-parrot_tools.metrics.shapes).

## Alias `build_linked_metric_envelope`

Re-exported from [`parrot_tools.metrics.shapes.build_linked_metric_envelope`](API-Reference-parrot_tools.metrics.shapes).

## Alias `build_metric_envelope`

Re-exported from [`parrot_tools.metrics.shapes.build_metric_envelope`](API-Reference-parrot_tools.metrics.shapes).

## Alias `comparison_period`

Re-exported from [`parrot_tools.metrics.periods.comparison_period`](API-Reference-parrot_tools.metrics.periods).

## Alias `executor_for`

Re-exported from [`parrot_tools.metrics.executors.executor_for`](API-Reference-parrot_tools.metrics.executors).

## Alias `figures`

Re-exported from [`parrot_tools.metrics.shapes.figures`](API-Reference-parrot_tools.metrics.shapes).

## Alias `resolve_period`

Re-exported from [`parrot_tools.metrics.periods.resolve_period`](API-Reference-parrot_tools.metrics.periods).

## Alias `series_buckets`

Re-exported from [`parrot_tools.metrics.periods.series_buckets`](API-Reference-parrot_tools.metrics.periods).
