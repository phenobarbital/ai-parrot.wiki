# parrot_tools.metrics.shapes

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/metrics/shapes.py)

KPI figures and A2UI envelopes for metric results (spec §3 M7, §7 KPICard mapping / Linked periods).

## Class `KPIFigures`

Scalar KPI figures for one period plus its comparison.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` | `None` |  |
| `previous` | `Any` | `None` |  |
| `delta` | `float \| None` | `None` |  |
| `delta_pct` | `float \| None` | `None` |  |
| `trend` | `Literal['up', 'down', 'flat'] \| None` | `None` |  |
| `comparison_label` | `str \| None` | `None` |  |
| `series` | `list[dict[str, Any]] \| None` | `None` |  |

## Alias `QuerysourceToolkit`

Re-exported from [`parrot_tools.querysource.QuerysourceToolkit`](API-Reference-parrot_tools.querysource).

## Function `aggregate`

Apply ``shape.aggregate`` to ``shape.value_column``; ``none`` requires exactly one row.

`aggregate(frame_rows: Sequence[Mapping[str, Any]], shape: KPICardShape) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `frame_rows` | `Sequence[Mapping[str, Any]]` |  |  |
| `shape` | `KPICardShape` |  |  |

Returns: `Any`

## Function `build_linked_metric_envelope`

Build a linked query-slug or transformer envelope via ``QuerysourceToolkit``.

`build_linked_metric_envelope(querysource: QuerysourceToolkit, definition: MetricDefinition, *, shape: ShapeSpec, request: dict[str, Any], comparison_request: dict[str, Any] | None, refresh: RefreshPolicy | None, snapshot: bool, surface_id: str | None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `querysource` | `QuerysourceToolkit` |  |  |
| `definition` | `MetricDefinition` |  |  |
| `shape` | `ShapeSpec` |  |  |
| `request` | `dict[str, Any]` |  |  |
| `comparison_request` | `dict[str, Any] \| None` |  |  |
| `refresh` | `RefreshPolicy \| None` |  |  |
| `snapshot` | `bool` |  |  |
| `surface_id` | `str \| None` |  |  |

Returns: `dict[str, Any]`

## Function `build_metric_envelope`

Build a baked TOOL-origin envelope for the requested shape.

`build_metric_envelope(definition: MetricDefinition, *, shape: ShapeSpec, fig: KPIFigures | None, rows: Sequence[Mapping[str, Any]], surface_id: str, title: str | None) -> CreateSurface`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `shape` | `ShapeSpec` |  |  |
| `fig` | `KPIFigures \| None` |  |  |
| `rows` | `Sequence[Mapping[str, Any]]` |  |  |
| `surface_id` | `str` |  |  |
| `title` | `str \| None` |  |  |

Returns: `CreateSurface`

## Function `figures`

Calculate delta, trend, and the comparison label for a KPI.

`figures(current: Any, previous: Any | None, *, policy: ComparisonPolicy, period: ResolvedPeriod, comparison: ResolvedPeriod | None, series: list[dict] | None) -> KPIFigures`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `current` | `Any` |  |  |
| `previous` | `Any \| None` |  |  |
| `policy` | `ComparisonPolicy` |  |  |
| `period` | `ResolvedPeriod` |  |  |
| `comparison` | `ResolvedPeriod \| None` |  |  |
| `series` | `list[dict] \| None` |  |  |

Returns: `KPIFigures`

## Function `kpicard_props`

Return schema-allowed KPICard properties with tri-state ``higherIsBetter``.

`kpicard_props(definition: MetricDefinition, fig: KPIFigures) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `fig` | `KPIFigures` |  |  |

Returns: `dict[str, Any]`

## Attribute `logger`
