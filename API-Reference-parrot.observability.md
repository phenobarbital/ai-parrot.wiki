# parrot.observability

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/observability/__init__.py)

parrot.observability — OpenTelemetry + Cost Observability for AI-Parrot.

FEAT-177. Provides a one-call boot helper ``setup_telemetry(ObservabilityConfig)``
that wires GenAI SemConv-compliant spans, OTel metrics (counters/histograms),
and USD cost tracking against FEAT-176's lifecycle events.

Pluggable usage-logging layer (no OpenTelemetry SDK required for the logging
path):
  * ``AbstractLogger`` — the pluggable recorder interface.
  * ``UsageRecord`` — normalized, PII-free per-call record.
  * ``LoggingUsageRecorder`` — zero-infra structured-log backend.
  * ``UsageRecordingSubscriber`` — builds records + fans out to recorders.
  * ``ensure_observability_bootstrapped`` / ``shutdown_usage_recording`` —
    env-driven auto-boot helpers.
  * ``shutdown_observability`` — aggregate flush/teardown for any active backend
    (registered automatically via ``atexit`` on first boot).

FEAT-462 — Unified Telemetry Bus: OpenLIT and Traceloop are no longer
monkey-patching SDK dependencies. They are deployment-time OTLP endpoint
configurations instead — configure ``ObservabilityConfig.otlp_targets``
(multi-endpoint OTLP export) or the ``OpenLitUsageRecorder`` (usage-only
spans) rather than the removed ``init_traceloop``/``setup_traceloop``/
``shutdown_traceloop`` and ``init_openlit`` helpers.
``enable_traceloop``/``enable_openlit`` remain on ``ObservabilityConfig``
for backward compat but now only emit a ``DeprecationWarning`` and have no
other effect.

Per-agent attribution (FEAT-228):
  * ``current_agent_name`` — task-local ``ContextVar[Optional[str]]`` holding
    the invoking agent's ``self.name``.
  * ``agent_identity(name)`` — context-manager that binds the active agent name
    for the duration of a bot invocation (token-based; nested-safe).

Per-run/seat attribution (FEAT-479):
  * ``current_run_id`` / ``current_seat`` — task-local ``ContextVar``s
    carrying the dev-loop / dev-flow run id and accounting seat.
  * ``usage_attribution(run_id, seat)`` — context-manager that binds both
    (token-based; nested-safe).

## Alias `AbstractLogger`

Re-exported from [`parrot.observability.recorders.AbstractLogger`](API-Reference-parrot.observability.recorders).

## Alias `ConfigurationError`

Re-exported from [`parrot.observability.errors.ConfigurationError`](API-Reference-parrot.observability.errors).

## Alias `CostCalculator`

Re-exported from [`parrot.observability.cost.calculator.CostCalculator`](API-Reference-parrot.observability.cost.calculator).

## Alias `GenAIOpenTelemetrySubscriber`

Re-exported from [`parrot.observability.subscribers.trace.GenAIOpenTelemetrySubscriber`](API-Reference-parrot.observability.subscribers.trace).

## Alias `LoggingUsageRecorder`

Re-exported from [`parrot.observability.recorders.LoggingUsageRecorder`](API-Reference-parrot.observability.recorders).

## Alias `MetricsSubscriber`

Re-exported from [`parrot.observability.subscribers.metrics.MetricsSubscriber`](API-Reference-parrot.observability.subscribers.metrics).

## Alias `ObservabilityConfig`

Re-exported from [`parrot.observability.config.ObservabilityConfig`](API-Reference-parrot.observability.config).

## Alias `OpenLitUsageRecorder`

Re-exported from [`parrot.observability.recorders.OpenLitUsageRecorder`](API-Reference-parrot.observability.recorders).

## Alias `OtlpTarget`

Re-exported from [`parrot.observability.config.OtlpTarget`](API-Reference-parrot.observability.config).

## Alias `ParrotTelemetryProvider`

Re-exported from [`parrot.observability.provider.ParrotTelemetryProvider`](API-Reference-parrot.observability.provider).

## Alias `UsageRecord`

Re-exported from [`parrot.observability.recorders.UsageRecord`](API-Reference-parrot.observability.recorders).

## Alias `UsageRecordingSubscriber`

Re-exported from [`parrot.observability.recorders.UsageRecordingSubscriber`](API-Reference-parrot.observability.recorders).

## Alias `agent_identity`

Re-exported from [`parrot.observability.context.agent_identity`](API-Reference-parrot.observability.context).

## Alias `current_agent_name`

Re-exported from [`parrot.observability.context.current_agent_name`](API-Reference-parrot.observability.context).

## Alias `current_run_id`

Re-exported from [`parrot.observability.context.current_run_id`](API-Reference-parrot.observability.context).

## Alias `current_seat`

Re-exported from [`parrot.observability.context.current_seat`](API-Reference-parrot.observability.context).

## Alias `ensure_observability_bootstrapped`

Re-exported from [`parrot.observability.bootstrap.ensure_observability_bootstrapped`](API-Reference-parrot.observability.bootstrap).

## Alias `setup_telemetry`

Re-exported from [`parrot.observability.setup.setup_telemetry`](API-Reference-parrot.observability.setup).

## Alias `shutdown_observability`

Re-exported from [`parrot.observability.bootstrap.shutdown_observability`](API-Reference-parrot.observability.bootstrap).

## Alias `shutdown_telemetry`

Re-exported from [`parrot.observability.setup.shutdown_telemetry`](API-Reference-parrot.observability.setup).

## Alias `shutdown_usage_recording`

Re-exported from [`parrot.observability.bootstrap.shutdown_usage_recording`](API-Reference-parrot.observability.bootstrap).

## Alias `usage_attribution`

Re-exported from [`parrot.observability.context.usage_attribution`](API-Reference-parrot.observability.context).
