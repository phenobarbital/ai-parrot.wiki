# parrot.metrics.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/metrics/models.py)

Metric definition models (FEAT-756 §2). Pure Pydantic — no a2ui / tools imports.

## Class `ChartShape`

Configuration for a chart.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Literal['Chart']` | `'Chart'` |  |
| `chart_type` | `Literal['line', 'bar', 'area', 'pie']` | `'line'` |  |
| `x` | `str` |  |  |
| `y` | `list[str]` |  |  |
| `title` | `str \| None` | `None` |  |

## Class `ComparisonPolicy`

Comparison configuration for a metric.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `Literal['previous_period', 'same_period_last_year', 'none']` | `'previous_period'` |  |
| `label` | `str \| None` | `None` |  |

## Class `DataTableShape`

Configuration for a data table.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Literal['DataTable']` | `'DataTable'` |  |
| `columns` | `list[dict[str, Any]]` |  |  |
| `title` | `str \| None` | `None` |  |

## Class `DimensionSpec`

A breakdown axis ("by cost center").

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `column` | `str` |  |  |
| `label` | `str \| None` | `None` |  |
| `aliases` | `list[str]` |  |  |

## Attribute `Grain`

## Class `KPICardShape`

Configuration for a KPI card.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Literal['KPICard']` | `'KPICard'` |  |
| `value_column` | `str` |  |  |
| `aggregate` | `Literal['sum', 'avg', 'min', 'max', 'count', 'last', 'first', 'none']` | `'sum'` |  |
| `icon` | `str \| None` | `None` |  |
| `color` | `str \| None` | `None` |  |

## Class `MapShape`

Configuration for a map.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Literal['Map']` | `'Map'` |  |
| `lat` | `str` |  |  |
| `lon` | `str` |  |  |
| `label` | `str \| None` | `None` |  |

## Class `MetricDefinition`

A tenant-scoped metric: vocabulary, semantics, default shape and executable source.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `MetricId` |  |  |
| `name` | `str` |  |  |
| `description` | `str` | `''` |  |
| `tenant` | `str \| None` | `None` | Auth and namespace tenant; None identifies a global metric. |
| `program` | `str \| None` | `None` |  |
| `aliases` | `list[str]` |  |  |
| `example_phrases` | `list[str]` |  |  |
| `unit` | `str \| None` | `None` |  |
| `format` | `Literal['percent', 'currency', 'number'] \| None` | `None` |  |
| `higher_is_better` | `bool \| None` | `True` |  |
| `dimensions` | `list[DimensionSpec]` |  |  |
| `time` | `TimeSpec` |  |  |
| `comparison` | `ComparisonPolicy` |  |  |
| `default_shape` | `ShapeSpec` |  |  |
| `source` | `MetricSource` |  |  |
| `owner` | `str \| None` | `None` |  |
| `visibility` | `Visibility` | `'tenant'` |  |
| `allowed_groups` | `list[str]` |  | Reserved. Group-scoped visibility is not supported in v1 (``Visibility`` has no ``groups`` level), so this must stay empty; the column is persisted only for forward compatibility. |
| `global_only` | `bool` | `False` |  |
| `version` | `int` | `1` |  |
| `created_at` | `datetime \| None` | `None` |  |
| `updated_at` | `datetime \| None` | `None` |  |

### Method `MetricDefinition.matching_terms`

Return ``[name] + aliases + example_phrases`` de-duplicated, lower-cased, order-preserving.

`matching_terms() -> list[str]`

Returns: `list[str]`

### Method `MetricDefinition.dimension`

Return a dimension matching its name or alias, case-insensitively.

`dimension(name_or_alias: str) -> DimensionSpec | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name_or_alias` | `str` |  |  |

Returns: `DimensionSpec | None`

### Method `MetricDefinition.shadow_key`

Return the key a tenant definition shadows globally by.

`shadow_key() -> str`

Returns: `str`

### Method `MetricDefinition.json_schema_v1`

Return the JSON Schema served by the metric schema endpoint and docs.

`json_schema_v1() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Attribute `MetricId`

## Class `MetricMatch`

Result of metric resolution.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `MetricDefinition` |  |  |
| `score` | `float` |  |  |
| `lane` | `Literal['alias', 'embedding']` |  |  |
| `ambiguous` | `bool` | `False` |  |
| `tenant` | `str \| None` | `None` |  |
| `requested_period` | `PeriodPreset \| None` | `None` |  |
| `requested_dimension` | `str \| None` | `None` |  |

## Attribute `MetricSource`

## Class `PeriodBinding`

How a resolved period reaches the source.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `start_placeholder` | `str \| None` | `None` |  |
| `end_placeholder` | `str \| None` | `None` |  |
| `date_column` | `str \| None` | `None` |  |

## Attribute `PeriodPreset`

## Class `QuerySlugSource`

A QuerySource slug, including routing-only QuerySource tenant.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['query_slug']` | `'query_slug'` |  |
| `slug` | `str` |  |  |
| `tenant` | `str \| None` | `None` | QuerySource store tenant used for routing, not security. |
| `placeholders` | `dict[str, Any]` |  |  |
| `filter` | `dict[str, Any]` |  |  |
| `fields` | `list[str]` |  |  |
| `ordering` | `list[str]` |  |  |
| `grouping` | `list[str]` |  |  |
| `limit` | `int \| None` | `None` |  |

## Class `RecipeSource`

A published recipe and data-model pointer.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['recipe']` | `'recipe'` |  |
| `recipe_name` | `str` |  |  |
| `recipe_owner` | `str \| None` | `None` |  |
| `params` | `dict[str, Any]` |  |  |
| `data_model_path` | `str` |  |  |
| `param_map` | `dict[str, str]` |  |  |

## Class `ResolvedPeriod`

Concrete dates for one resolved period.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `preset` | `PeriodPreset` |  |  |
| `start` | `date` |  |  |
| `end` | `date` |  |  |
| `label` | `str` |  |  |
| `udf_keywords` | `dict[str, str] \| None` | `None` |  |

## Class `SemanticMetricSource`

A reserved FEAT-704 semantic metric declaration.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['semantic_metric']` | `'semantic_metric'` |  |
| `model` | `str` |  |  |
| `metric` | `str` |  |  |

## Attribute `ShapeSpec`

## Class `TimeSpec`

Time configuration for a metric.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `grain` | `Grain` | `'month'` |  |
| `default_period` | `PeriodPreset` | `'this_month'` |  |
| `binding` | `PeriodBinding` |  |  |
| `series_grain` | `Grain \| None` | `'day'` |  |

## Class `TransformerSource`

A single-input registered Python transformer over a query slug.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['transformer']` | `'transformer'` |  |
| `input` | `QuerySlugSource` |  |  |
| `transformer` | `str` |  |  |
| `params` | `dict[str, Any]` |  |  |
| `input_alias` | `str` | `'source'` |  |
| `output` | `str \| None` | `None` |  |

## Attribute `Visibility`

## Alias `validate_tenant_id`

Re-exported from [`parrot.skills.tenancy.validate_tenant_id`](API-Reference-parrot.skills.tenancy).
