# parrot.observability.recorders.prometheus_recorder

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/observability/recorders/prometheus_recorder.py)

PrometheusUsageRecorder — pull-based metrics backend (described, lazy-loaded).

A lightweight, low-latency backend for usage/token/cost metrics. Uses
``prometheus_client`` directly (not the OTel→Prometheus exporter) so the
logging-first design never drags in the OTel SDK. Metrics are updated in-process
(counter ``.inc`` / histogram ``.observe`` — no network on the hot path) and
exposed on an HTTP endpoint that Prometheus scrapes, so request latency is
unaffected.

Install with: ``pip install 'ai-parrot[observability-prometheus]'``.

Cardinality contract: labels are limited to ``provider`` (bounded ~10 values)
and ``model``. NEVER ``trace_id``/``user_id``/``session_id``/prompt content.

## Alias `AbstractLogger`

Re-exported from [`parrot.observability.recorders.base.AbstractLogger`](API-Reference-parrot.observability.recorders.base).

## Class `PrometheusUsageRecorder`

Record usage as Prometheus counters/histograms exposed over HTTP.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `port` | `int` | `9464` | Exposition HTTP server port (default ``9464``). |
| `addr` | `str` | `'0.0.0.0'` | Bind address (default ``"0.0.0.0"``). |
| `start_server` | `bool` | `True` | When ``True`` (default), start the exposition server. Pass ``False`` in tests that scrape the default registry directly. |

### Method `PrometheusUsageRecorder.record`

Update Prometheus instruments from *record* (no network in hot path).

`record(record: UsageRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `UsageRecord` |  |  |

## Alias `UsageRecord`

Re-exported from [`parrot.observability.recorders.models.UsageRecord`](API-Reference-parrot.observability.recorders.models).

## Attribute `logger`
