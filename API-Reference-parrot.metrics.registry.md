# parrot.metrics.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/metrics/registry.py)

Tenant-aware metric registry: MetricView overlay + MetricRegistry service (FEAT-756 M3).

## Alias `MetricDefinition`

Re-exported from [`parrot.metrics.models.MetricDefinition`](API-Reference-parrot.metrics.models).

## Alias `MetricMatch`

Re-exported from [`parrot.metrics.models.MetricMatch`](API-Reference-parrot.metrics.models).

## Alias `MetricMatcher`

Re-exported from [`parrot.metrics.matching.MetricMatcher`](API-Reference-parrot.metrics.matching).

## Alias `MetricNotFound`

Re-exported from [`parrot.metrics.errors.MetricNotFound`](API-Reference-parrot.metrics.errors).

## Class `MetricRegistry`

List, describe, and resolve metrics for one tenant-aware agent.

Effective views are cached per tenant (and per caller when the tenant has ``private``
metrics) for ``cache_ttl`` seconds, so definitions written through another lane (e.g. the
``/api/v1/metrics`` REST handler) reach running agents without a restart. ``cache_ttl=None``
caches until :meth:`invalidate` is called.

``private`` metrics are visible only to their owner: every read takes the caller's
``user_id`` and hides another user's private metrics (no caller → no private metrics).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `MetricStore` |  |  |
| `matcher` | `MetricMatcher \| None` | `None` |  |
| `default_tenant` | `str \| None` | `None` |  |
| `visibility_filter` | `Callable[[MetricDefinition], bool] \| None` | `None` |  |
| `cache_ttl` | `float \| None` | `60.0` |  |
| `logger` | `logging.Logger \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `max_cached_views` | `int` |  |

### Method `MetricRegistry.view`

Compose and cache the caller's effective metric view for ``tenant``.

`view(tenant: str | None, *, user_id: str | None = None) -> MetricView`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  |  |
| `user_id` | `str \| None` | `None` |  |

Returns: `MetricView`

### Method `MetricRegistry.list`

Return metrics visible to ``user_id`` in the effective tenant namespace.

`list(*, tenant: str | None = None, program: str | None = None, user_id: str | None = None) -> list[MetricDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` | `None` |  |
| `program` | `str \| None` | `None` |  |
| `user_id` | `str \| None` | `None` |  |

Returns: `list[MetricDefinition]`

### Method `MetricRegistry.describe`

Return one effective, caller-visible metric or raise ``MetricNotFound``.

`describe(metric_id: str, *, tenant: str | None = None, user_id: str | None = None) -> MetricDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |
| `user_id` | `str \| None` | `None` |  |

Returns: `MetricDefinition`

### Method `MetricRegistry.resolve`

Resolve a question through the matcher without allowing failures to escape.

`resolve(question: str, *, tenant: str | None = None, user_id: str | None = None) -> MetricMatch | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |
| `user_id` | `str \| None` | `None` |  |

Returns: `MetricMatch | None`

### Method `MetricRegistry.invalidate`

Drop the cached views of one tenant, or every cached view when tenant is omitted.

`invalidate(tenant: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` | `None` |  |

## Alias `MetricStore`

Re-exported from [`parrot.metrics.store.MetricStore`](API-Reference-parrot.metrics.store).

## Class `MetricView`

Read-only overlay of a tenant namespace over the global one (SkillView twin, tenancy.py:146).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `global_defs` | `Sequence[MetricDefinition]` |  |  |
| `tenant_defs` | `Sequence[MetricDefinition]` | `()` |  |
| `tenant` | `str \| None` | `None` |  |
| `logger` | `logging.Logger \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `report` | `dict[str, list[str]]` |  |

### Method `MetricView.compose`

Compose C1/C2/C3 tenant overlays without mutating source definitions.

`compose() -> 'MetricView'`

Returns: `'MetricView'`

### Method `MetricView.get`

Return the effective metric identified by ``metric_id``.

`get(metric_id: str) -> MetricDefinition | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |

Returns: `MetricDefinition | None`

### Method `MetricView.list`

Return effective metrics, optionally restricted to one program.

`list(*, program: str | None = None) -> list[MetricDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `str \| None` | `None` |  |

Returns: `list[MetricDefinition]`

### Method `MetricView.terms`

Return ``{metric_id: matching_terms()}`` for the matcher bank.

`terms() -> dict[str, list[str]]`

Returns: `dict[str, list[str]]`
