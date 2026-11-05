# parrot.observability.recorders

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/observability/recorders/__init__.py)

Pluggable usage/token/cost recording backends.

A single ``AbstractLogger`` interface fronts every backend (logging, Prometheus,
…). ``UsageRecordingSubscriber`` builds one ``UsageRecord`` per LLM call from the
FEAT-176 lifecycle events (reusing the shared ``CostCalculator``) and fans it out
to the configured recorders. Backend selection is driven by
``ObservabilityConfig.usage_backend``.

The logging path imports NO OpenTelemetry SDK and adds no third-party
dependency. ``PrometheusUsageRecorder`` lazily imports ``prometheus_client``.

FEAT-479: ``run_ledger`` adds ``RunLedgerRecorder`` — an in-memory,
append-only per-run ``AbstractLogger`` sink (a SINK, not a subscriber) plus
its report-facing ``SeatUsage`` roll-up model.

## Alias `AbstractLogger`

Re-exported from [`parrot.observability.recorders.base.AbstractLogger`](ref:parrot.observability.recorders.base).

## Alias `CapabilityCallRecord`

Re-exported from [`parrot.observability.recorders.models.CapabilityCallRecord`](ref:parrot.observability.recorders.models).

## Alias `LoggingUsageRecorder`

Re-exported from [`parrot.observability.recorders.logging_recorder.LoggingUsageRecorder`](ref:parrot.observability.recorders.logging_recorder).

## Alias `OpenLitUsageRecorder`

Re-exported from [`parrot.observability.recorders.openlit_recorder.OpenLitUsageRecorder`](ref:parrot.observability.recorders.openlit_recorder).

## Alias `RunLedgerRecorder`

Re-exported from [`parrot.observability.recorders.run_ledger.RunLedgerRecorder`](ref:parrot.observability.recorders.run_ledger).

## Alias `SeatUsage`

Re-exported from [`parrot.observability.recorders.run_ledger.SeatUsage`](ref:parrot.observability.recorders.run_ledger).

## Alias `UsageRecord`

Re-exported from [`parrot.observability.recorders.models.UsageRecord`](ref:parrot.observability.recorders.models).

## Alias `UsageRecordingSubscriber`

Re-exported from [`parrot.observability.recorders.subscriber.UsageRecordingSubscriber`](ref:parrot.observability.recorders.subscriber).

## Alias `build_recorders_from_config`

Re-exported from [`parrot.observability.recorders.factory.build_recorders_from_config`](ref:parrot.observability.recorders.factory).
