# parrot.metrics.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/metrics/store.py)

MetricStore protocol and the in-memory backend (FEAT-756 M2).

## Class `InMemoryMetricStore`

Dict-backed ``MetricStore`` for tests, notebooks and agents without Postgres.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definitions` | `Iterable[MetricDefinition]` | `()` |  |

### Method `InMemoryMetricStore.get`

Return a deep copy of a metric definition in its exact namespace.

`get(metric_id: str, *, tenant: str | None) -> MetricDefinition | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `MetricDefinition | None`

### Method `InMemoryMetricStore.list`

Return sorted deep copies of definitions in one namespace.

`list(*, tenant: str | None, program: str | None = None) -> list[MetricDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  |  |
| `program` | `str \| None` | `None` |  |

Returns: `list[MetricDefinition]`

### Method `InMemoryMetricStore.save`

Insert or upsert a definition.

`save(definition: MetricDefinition, *, overwrite: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `overwrite` | `bool` | `False` |  |

Returns: `str`

### Method `InMemoryMetricStore.delete`

Remove one definition and report whether it was present.

`delete(metric_id: str, *, tenant: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `bool`

## Alias `MetricDefinition`

Re-exported from [`parrot.metrics.models.MetricDefinition`](API-Reference-parrot.metrics.models).

## Class `MetricStore`

Persistence boundary for tenant-scoped metric definitions.

### Method `MetricStore.get`

Return one definition in exactly that namespace, or ``None``.

`get(metric_id: str, *, tenant: str | None) -> MetricDefinition | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `MetricDefinition | None`

### Method `MetricStore.list`

Return every definition of one namespace without visibility filtering.

`list(*, tenant: str | None, program: str | None = None) -> list[MetricDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  |  |
| `program` | `str \| None` | `None` |  |

Returns: `list[MetricDefinition]`

### Method `MetricStore.save`

Insert or upsert a definition and return its identifier.

`save(definition: MetricDefinition, *, overwrite: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |
| `overwrite` | `bool` | `False` |  |

Returns: `str`

### Method `MetricStore.delete`

Remove one definition and report whether it was present.

`delete(metric_id: str, *, tenant: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric_id` | `str` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `bool`
