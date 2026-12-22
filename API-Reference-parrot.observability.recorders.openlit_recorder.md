# parrot.observability.recorders.openlit_recorder

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/observability/recorders/openlit_recorder.py)

OpenLitUsageRecorder — pushes UsageRecords as GenAI SemConv OTel spans.

FEAT-462 — Unified Telemetry Bus.

Replaces the ``openlit`` SDK's usage tracking (monkey-patching) without
requiring the SDK as a dependency: this recorder owns a *private*
``TracerProvider`` + OTLP span exporter, so it can push usage spans to a
different endpoint (typically an OpenLIT collector) than the main trace
pipeline, independent of whether the main pipeline is enabled at all.

Spec §3 Module 4.

## Alias `AbstractLogger`

Re-exported from [`parrot.observability.recorders.base.AbstractLogger`](API-Reference-parrot.observability.recorders.base).

## Class `OpenLitUsageRecorder`

Push ``UsageRecord``s as GenAI SemConv OTel spans to an OTLP endpoint.

Uses a private ``TracerProvider`` (never the global one) so the recorder
can target a different endpoint (e.g. OpenLIT) than the main trace
pipeline, and so it works standalone even when the full OTel trace
pipeline is disabled.

Never includes prompt/completion content — only the fields already
present on ``UsageRecord`` (PII contract).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `endpoint` | `str` |  | OTLP base URL to push usage spans to. |
| `headers` | `dict[str, str] \| None` | `None` | Optional extra headers forwarded to the OTLP endpoint. |
| `service_name` | `str` | `'ai-parrot'` | OTel ``service.name`` resource attribute. |
| `protocol` | `str` | `'http/protobuf'` | Transport protocol — ``"http/protobuf"`` (default) or ``"grpc"``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` | Recorder identifier used in logs/diagnostics. |

### Method `OpenLitUsageRecorder.record`

Create a ``"parrot.usage"`` span with GenAI SemConv attributes.

`record(record: UsageRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `UsageRecord` |  | The per-call ``UsageRecord`` to emit as a span. Only non-content fields are used — no prompt/completion text. |

### Method `OpenLitUsageRecorder.aclose`

Flush pending spans and shut down the private provider.

``force_flush``/``shutdown`` are synchronous, network-blocking OTel
SDK calls — run them in the default executor so this coroutine never
blocks the event loop (async-first project convention).

Resilient to double-call and provider errors — logs a warning
instead of raising, matching the ``AbstractLogger`` shutdown
contract (called from best-effort shutdown paths).

`aclose() -> None`

## Alias `UsageRecord`

Re-exported from [`parrot.observability.recorders.models.UsageRecord`](API-Reference-parrot.observability.recorders.models).

## Attribute `logger`
