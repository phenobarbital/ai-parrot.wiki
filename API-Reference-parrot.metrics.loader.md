# parrot.metrics.loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/metrics/loader.py)

metrics.yaml seed lane: agent-level and FEAT-707 tenant trees (FEAT-756 M2).

## Attribute `METRICS_FILENAME`

## Alias `MetricDefinition`

Re-exported from [`parrot.metrics.models.MetricDefinition`](API-Reference-parrot.metrics.models).

## Alias `MetricStore`

Re-exported from [`parrot.metrics.store.MetricStore`](API-Reference-parrot.metrics.store).

## Class `MetricsYamlReport`

Configure-time audit of one YAML file's loaded and dropped metrics.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |
| `loaded` | `list[str]` |  |  |
| `dropped` | `list[dict[str, str]]` |  |  |
| `notes` | `list[str]` |  |  |

## Alias `TENANTS_DIRNAME`

Re-exported from [`parrot.skills.tenancy.TENANTS_DIRNAME`](API-Reference-parrot.skills.tenancy).

## Function `load_agent_metrics`

Load global and valid tenant metrics from an agent's YAML tree.

`load_agent_metrics(agent_root: Path, *, logger: logging.Logger | None = None) -> dict[str | None, list[MetricDefinition]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_root` | `Path` |  |  |
| `logger` | `logging.Logger \| None` | `None` |  |

Returns: `dict[str | None, list[MetricDefinition]]`

## Function `load_metrics_yaml`

Load valid definitions from one metrics YAML file without raising for bad rows.

`load_metrics_yaml(path: Path, *, tenant: str | None = None, logger: logging.Logger | None = None) -> tuple[list[MetricDefinition], MetricsYamlReport]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `tenant` | `str \| None` | `None` |  |
| `logger` | `logging.Logger \| None` | `None` |  |

Returns: `tuple[list[MetricDefinition], MetricsYamlReport]`

## Alias `secure_path`

Re-exported from [`parrot.utils.paths.secure_path`](API-Reference-parrot.utils.paths).

## Function `seed_store`

Persist definitions and return the count written, skipping duplicate inserts.

`seed_store(store: MetricStore, definitions: Mapping[str | None, Iterable[MetricDefinition]], *, overwrite: bool = False) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `MetricStore` |  |  |
| `definitions` | `Mapping[str \| None, Iterable[MetricDefinition]]` |  |  |
| `overwrite` | `bool` | `False` |  |

Returns: `int`

## Alias `validate_tenant_id`

Re-exported from [`parrot.skills.tenancy.validate_tenant_id`](API-Reference-parrot.skills.tenancy).
