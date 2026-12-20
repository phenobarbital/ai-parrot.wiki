# parrot_tools.metrics.executors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/metrics/executors.py)

Source executors: MetricDefinition + period → rows (spec §3 M6).

## Class `QuerySlugExecutor`

``query_slug``: placeholders ← period binding, filters ← filter grammar, grouping ← dimension.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `querysource` | `QuerysourceToolkit` |  |  |

### Method `QuerySlugExecutor.fetch`

``execute_slug`` with the built request (QuerySource tenant = ``source.tenant``).

`fetch(definition: MetricDefinition, *, period: ResolvedPeriod, dimension: DimensionSpec | None, filters: Mapping[str, Any], tenant: str | None) -> SourceFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `period` | `ResolvedPeriod` |  |  |
| `dimension` | `DimensionSpec \| None` |  |  |
| `filters` | `Mapping[str, Any]` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `SourceFrame`

### Method `QuerySlugExecutor.linked_request`

Request dict for ``build_linked_surface`` (UDF keywords when expressible, else ISO dates).

`linked_request(definition: MetricDefinition, *, period: ResolvedPeriod) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `period` | `ResolvedPeriod` |  |  |

Returns: `dict[str, Any]`

## Alias `QuerysourceToolkit`

Re-exported from [`parrot_tools.querysource.QuerysourceToolkit`](API-Reference-parrot_tools.querysource).

## Class `RecipeExecutor`

``recipe``: replay a published recipe and read ``source.data_model_path`` from its envelope.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `RecipeRunner` |  |  |
| `pctx_provider` | `Callable[[], Any]` |  |  |

### Method `RecipeExecutor.fetch`

Run the recipe with a real pctx (fail closed) and convert the pointer value to rows.

`fetch(definition: MetricDefinition, *, period: ResolvedPeriod, dimension: DimensionSpec | None, filters: Mapping[str, Any], tenant: str | None) -> SourceFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `period` | `ResolvedPeriod` |  |  |
| `dimension` | `DimensionSpec \| None` |  |  |
| `filters` | `Mapping[str, Any]` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `SourceFrame`

## Class `SourceExecutor`

Protocol implemented by every per-kind source executor.

### Method `SourceExecutor.fetch`

Fetch the rows for one period.

`fetch(definition: MetricDefinition, *, period: ResolvedPeriod, dimension: DimensionSpec | None, filters: Mapping[str, Any], tenant: str | None) -> SourceFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `period` | `ResolvedPeriod` |  |  |
| `dimension` | `DimensionSpec \| None` |  |  |
| `filters` | `Mapping[str, Any]` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `SourceFrame`

## Class `SourceFrame`

Rows fetched for one period, plus the linked request when the source can be linked.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `list[dict[str, Any]]` |  |  |
| `columns` | `list[str]` |  |  |
| `applied_conditions` | `dict[str, Any]` |  |  |
| `truncated` | `bool` | `False` |  |
| `linked_request` | `dict[str, Any] \| None` | `None` |  |

## Class `TransformerExecutor`

``transformer``: fetch ``source.input`` then ``apply_python_transform`` by registered name.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `querysource` | `QuerysourceToolkit` |  |  |
| `max_rows` | `int` | `5000` |  |

### Method `TransformerExecutor.fetch`

Validate the transform, fetch the input slug, apply the transformer.

`fetch(definition: MetricDefinition, *, period: ResolvedPeriod, dimension: DimensionSpec | None, filters: Mapping[str, Any], tenant: str | None) -> SourceFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `period` | `ResolvedPeriod` |  |  |
| `dimension` | `DimensionSpec \| None` |  |  |
| `filters` | `Mapping[str, Any]` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `SourceFrame`

## Function `executor_for`

Dispatch on ``source.kind``; ``semantic_metric`` raises ``MetricSourceUnavailable`` (FEAT-704).

`executor_for(source: MetricSource, *, querysource: QuerysourceToolkit | None, runner: RecipeRunner | None, pctx_provider: Callable[[], Any] | None) -> SourceExecutor`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `MetricSource` |  |  |
| `querysource` | `QuerysourceToolkit \| None` |  |  |
| `runner` | `RecipeRunner \| None` |  |  |
| `pctx_provider` | `Callable[[], Any] \| None` |  |  |

Returns: `SourceExecutor`

## Attribute `logger`
