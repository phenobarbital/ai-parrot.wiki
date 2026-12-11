# parrot.handlers.metric_definitions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/metric_definitions.py)

REST lane of the FEAT-756 metric registry: /api/v1/metrics[/schema|/{metric_id}].

## Alias `MetricDefinition`

Re-exported from [`parrot.metrics.MetricDefinition`](API-Reference-parrot.metrics).

## Class `MetricDefinitionsHandler`

REST lane of the metric registry (UISurfacesHandler idiom: one view, dispatch on match_info/path).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `store` | `PgMetricDefinitionStore` | ``app["metric_definitions_store"]`` or a lazily created ``PgMetricDefinitionStore()``. |

### Method `MetricDefinitionsHandler.post_init`

Create the handler logger.

`post_init(*args: Any, **kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `MetricDefinitionsHandler.get`

``/schema`` → JSON Schema; ``{metric_id}`` → 200 | 404; list → ``store.list_visible(scope, program=)``.

`get() -> web.Response`

Returns: `web.Response`

### Method `MetricDefinitionsHandler.post`

Create: 401/403/422 gates; tenant := scope.tenant; global needs is_superuser; 409 duplicate; 201.

`post() -> web.Response`

Returns: `web.Response`

### Method `MetricDefinitionsHandler.put`

Replace: same gates; owner or may_administer only; 404 when absent; 200.

`put() -> web.Response`

Returns: `web.Response`

## Alias `MetricVersionConflict`

Re-exported from [`parrot.handlers.models.metric_definitions.MetricVersionConflict`](API-Reference-parrot.handlers.models.metric_definitions).

## Alias `MetricView`

Re-exported from [`parrot.metrics.registry.MetricView`](API-Reference-parrot.metrics.registry).

## Alias `PgMetricDefinitionStore`

Re-exported from [`parrot.handlers.models.metric_definitions.PgMetricDefinitionStore`](API-Reference-parrot.handlers.models.metric_definitions).

## Alias `RequestScope`

Re-exported from [`parrot.handlers.scope.RequestScope`](API-Reference-parrot.handlers.scope).

## Class `UpsertMetricRequest`

``definition: dict`` — a ``MetricDefinition`` WITHOUT ``tenant`` / ``owner`` (server-set; 422 when present).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `dict[str, Any]` |  |  |

## Alias `get_scope_resolver`

Re-exported from [`parrot.handlers.scope.get_scope_resolver`](API-Reference-parrot.handlers.scope).
