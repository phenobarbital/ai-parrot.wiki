# parrot.observability.recorders.logging_recorder

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/observability/recorders/logging_recorder.py)

LoggingUsageRecorder — zero-infra usage backend that logs one line per call.

The default, lowest-overhead backend: no network, no extra dependencies (stdlib
``logging`` only). Emits a single structured line per LLM call to a dedicated
logger (``parrot.usage`` by default) carrying provider, model, token counts,
estimated cost, duration, and the process-cumulative cost.

## Alias `AbstractLogger`

Re-exported from [`parrot.observability.recorders.base.AbstractLogger`](API-Reference-parrot.observability.recorders.base).

## Class `LoggingUsageRecorder`

Record usage by emitting one structured log line per LLM call.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `level` | `int` | `logging.INFO` | Logging level for the per-call line (default ``logging.INFO``). |
| `logger_name` | `str` | `'parrot.usage'` | Logger to write to (default ``"parrot.usage"``). |

### Method `LoggingUsageRecorder.record`

Emit a single line summarising *record*.

`record(record: UsageRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `UsageRecord` |  | The per-call usage record to log. |

## Alias `UsageRecord`

Re-exported from [`parrot.observability.recorders.models.UsageRecord`](API-Reference-parrot.observability.recorders.models).
