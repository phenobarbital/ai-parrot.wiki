# parrot.observability.recorders.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/observability/recorders/factory.py)

build_recorders_from_config — map an ObservabilityConfig to recorder backends.

Used by the auto-boot (``ensure_observability_bootstrapped``) to instantiate the
pluggable recorders for the selected ``usage_backend`` without the caller knowing
about concrete backend classes.

## Alias `AbstractLogger`

Re-exported from [`parrot.observability.recorders.base.AbstractLogger`](API-Reference-parrot.observability.recorders.base).

## Alias `LoggingUsageRecorder`

Re-exported from [`parrot.observability.recorders.logging_recorder.LoggingUsageRecorder`](API-Reference-parrot.observability.recorders.logging_recorder).

## Alias `ObservabilityConfig`

Re-exported from [`parrot.observability.config.ObservabilityConfig`](API-Reference-parrot.observability.config).

## Function `build_recorders_from_config`

Return the recorder backends for ``config.usage_backend``.

Only the lightweight (non-OTel) backends are built here: ``"logging"``,
``"prometheus"``, and ``"spec_usage"``. The ``"otel"`` and ``"none"``
backends are handled by the bootstrap (delegate to ``setup_telemetry`` / no-op
respectively) and yield no recorders.

`build_recorders_from_config(config: 'ObservabilityConfig') -> 'list[AbstractLogger]'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `'ObservabilityConfig'` |  | The observability configuration. |

Returns: `'list[AbstractLogger]'` — A list of ``AbstractLogger`` instances (possibly empty).

## Attribute `logger`
