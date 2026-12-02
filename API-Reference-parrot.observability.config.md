# parrot.observability.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/observability/config.py)

ObservabilityConfig — single global configuration for parrot.observability.

FEAT-177 — OpenTelemetry + Cost Observability.
Spec §2 Data Models.

## Class `ObservabilityConfig`

Single global configuration for the parrot.observability stack.

All environment variable lookups are performed by ``setup_telemetry`` via
navconfig; this model is the authoritative Pydantic-validated shape.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `False` | Master switch. When ``False``, ``setup_telemetry`` is a no-op and returns ``None`` immediately — no OTel SDK imports triggered. |
| `service_name` | `str` | `'ai-parrot'` | OTel ``service.name`` resource attribute. |
| `service_version` | `Optional[str]` | `None` | OTel ``service.version`` resource attribute. Defaults to the installed ``ai-parrot`` package version at boot. |
| `service_instance_id` | `Optional[str]` | `None` | OTel ``service.instance.id`` resource attribute. When ``None``, ``setup_telemetry`` uses ``f"{hostname}-{pid}"``. |
| `otlp_endpoint` | `str` | `'http://localhost:4318'` | Base URL of the OTLP collector. Default: ``http://localhost:4318`` (OpenLIT UI / OTel Collector). |
| `otlp_protocol` | `Literal['http/protobuf', 'grpc']` | `'http/protobuf'` | Transport protocol. ``"http/protobuf"`` (default) or ``"grpc"``. gRPC requires the ``observability`` extra. |
| `otlp_headers` | `dict[str, str]` |  | Optional extra headers forwarded to the OTLP endpoint (e.g. ``{"Authorization": "Bearer <token>"}``. |
| `otlp_targets` | `list[OtlpTarget]` |  | FEAT-462 — list of additional ``OtlpTarget`` export destinations for multi-endpoint OTLP export (e.g. one target for OpenLIT, one for Grafana Tempo). All targets share this config's ``otlp_protocol``, ``sampling_ratio``, and batch settings. When empty (the default), ``otlp_endpoint`` is used as the single implicit target (backward compat). |
| `openlit_recorder_endpoint` | `str \| None` | `None` | FEAT-462 — OTLP endpoint for the ``OpenLitUsageRecorder`` ``AbstractLogger`` backend. When set (together with ``OBSERVABILITY_OPENLIT_RECORDER=true``), ``UsageRecord`` data is pushed as GenAI SemConv OTel spans to this endpoint. |
| `enable_traces` | `bool` | `True` | Subscribe ``GenAIOpenTelemetrySubscriber``. |
| `enable_metrics` | `bool` | `True` | Subscribe ``MetricsSubscriber``. |
| `enable_cost_tracking` | `bool` | `True` | Build a ``CostCalculator`` and pass it to both subscribers. |
| `enable_openlit` | `bool` | `False` | **Deprecated (FEAT-462)** — previously called ``openlit.init()`` after setting up OTel providers. Configure an OTLP target instead. Kept for backward compatibility; setting it to ``True`` now only emits a ``DeprecationWarning`` and has no other effect. |
| `enable_traceloop` | `bool` | `False` | **Deprecated (FEAT-462)** — previously activated the OpenLLMetry (Traceloop) backend. Configure an OTLP target instead. Kept for backward compatibility; setting it to ``True`` now only emits a ``DeprecationWarning`` and has no other effect. |
| `openlit_disabled_instrumentors` | `list[str]` |  |  |
| `openlit_log_level` | `int` | `logging.WARNING` |  |
| `openlit_disable_metrics` | `bool` | `True` |  |
| `sampling_ratio` | `float` | `1.0` | ``TraceIdRatioBased`` sampler rate. Range [0.0, 1.0]. Default ``1.0`` (sample everything). |
| `capture_prompts` | `bool` | `False` | When ``True``, raw system-prompt hash values are included in span attributes. Default ``False`` (PII guard). |
| `capture_completions` | `bool` | `False` | When ``True``, per-chunk span events are added by ``GenAIOpenTelemetrySubscriber`` for streaming calls. Default ``False`` (PII guard). |
| `metric_export_interval_ms` | `int` | `60000` | ``PeriodicExportingMetricReader`` interval in milliseconds. Default 60 000 ms (1 min). |
| `histogram_buckets` | `Optional[list[float]]` | `None` | Override the default LLM-tuned histogram bucket boundaries (seconds). ``None`` → use ``[0.01, 0.05, 0.1, 0.5, 1.0, 5.0, 30.0, 60.0]``. |
| `pricing_override_path` | `Optional[str]` | `None` | Path to a directory whose ``<provider>.json`` files are deep-merged over bundled pricing. When ``None``, ``setup_telemetry`` reads the ``PARROT_PRICING_PATH`` env var. |
| `spec_usage_root` | `Optional[str]` | `None` | Explicit absolute durable root for the ``spec_usage`` backend, or ``None`` to derive it from the main checkout. |
| `usage_backend` | `UsageBackend` | `'none'` | Selects the pluggable usage/token/cost recording path. ``"none"`` (default) records nothing. ``"logging"`` emits one structured log line per LLM call (zero infra). ``"prometheus"`` exposes counters/histograms on an HTTP endpoint. ``"otel"`` delegates to ``setup_telemetry`` (full OTLP traces + metrics). ``"spec_usage"`` appends attributed rows to a durable per-feature JSONL file. The auto-boot (``ensure_observability_bootstrapped``) resolves ``"none"`` to ``"logging"`` when ``enabled`` is ``True``. |
| `usage_log_level` | `int` | `logging.INFO` | Logging level for the ``logging`` backend's per-call line. Default ``logging.INFO``. |
| `usage_log_logger_name` | `str` | `'parrot.usage'` | Logger name for the ``logging`` backend. Default ``"parrot.usage"`` (kept distinct from ``parrot.lifecycle`` so the cost line is independently filterable). |
| `prometheus_port` | `int` | `9464` | TCP port for the ``prometheus`` backend's exposition HTTP server. Default ``9464``. |
| `prometheus_addr` | `str` | `'0.0.0.0'` | Bind address for the ``prometheus`` backend's HTTP server. Default ``"0.0.0.0"``. |

### Method `ObservabilityConfig.from_env`

Build an ``ObservabilityConfig`` from environment variables.

Reads values via ``navconfig`` when importable, falling back to
``os.environ`` so the logging-only path carries no hard navconfig
dependency. Absent variables use the model defaults.

Recognised variables:

===========================  ==============================
Env var                      Field
===========================  ==============================
``OBSERVABILITY_ENABLED``    ``enabled``
``OBSERVABILITY_BACKEND``    ``usage_backend``
``OBSERVABILITY_SERVICE_NAME``  ``service_name``
``OBSERVABILITY_COST``       ``enable_cost_tracking``
``OBSERVABILITY_LOG_LEVEL``  ``usage_log_level``
``OBSERVABILITY_SAMPLING``   ``sampling_ratio``
``OBSERVABILITY_OPENLIT``    ``enable_openlit``
``OBSERVABILITY_OPENLIT_DISABLE``  ``openlit_disabled_instrumentors``
``OBSERVABILITY_OPENLIT_LOG_LEVEL``  ``openlit_log_level``
``OBSERVABILITY_TRACELOOP``  ``enable_traceloop``
``OBSERVABILITY_CAPTURE_CONTENT``  ``capture_prompts`` + ``capture_completions``
``OTEL_EXPORTER_OTLP_ENDPOINT``  ``otlp_endpoint``
``OBSERVABILITY_PROM_PORT``  ``prometheus_port``
``OBSERVABILITY_PROM_ADDR``  ``prometheus_addr``
``OBSERVABILITY_TRACES``     ``enable_traces`` (FEAT-705)
``OBSERVABILITY_METRICS``    ``enable_metrics`` (FEAT-705)
``OBSERVABILITY_METRIC_EXPORT_INTERVAL_MS``  ``metric_export_interval_ms``
                              (FEAT-705; positive int, else the
                              default plus one warning)
``PARROT_PRICING_PATH``      ``pricing_override_path``
``OTLP_TARGETS``             ``otlp_targets`` (FEAT-462, JSON list)
``OBSERVABILITY_OPENLIT_RECORDER``  ``openlit_recorder_endpoint``
                              (FEAT-462; boolean enable switch —
                              parsed with the same truthy/falsy
                              rules as every other boolean env var
                              here, e.g. ``"true"``/``"1"``; when
                              truthy, defaults the endpoint to
                              ``otlp_endpoint``)
``OBSERVABILITY_OPENLIT_RECORDER_ENDPOINT``  ``openlit_recorder_endpoint``
                              (FEAT-462; explicit endpoint URL —
                              overrides the ``otlp_endpoint``
                              default above; setting this alone,
                              without the boolean switch, also
                              enables the recorder)
===========================  ==============================

`from_env() -> 'ObservabilityConfig'`

Returns: `'ObservabilityConfig'` — A validated ``ObservabilityConfig``.

## Class `OtlpTarget`

One OTLP export destination.

FEAT-462 — Unified Telemetry Bus. Holds the per-target endpoint/headers
for multi-endpoint OTLP export (e.g. one target for OpenLIT, one for
Grafana Tempo). All targets share the global ``otlp_protocol``,
``sampling_ratio``, and batch settings declared on ``ObservabilityConfig``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Human label for the target (e.g. ``"openlit"``, ``"tempo"``). |
| `endpoint` | `str` |  | OTLP base URL for this target. |
| `headers` | `dict[str, str]` |  | Optional extra headers forwarded to this target's OTLP endpoint (e.g. ``{"Authorization": "Bearer <token>"}``). |

## Attribute `UsageBackend`

## Attribute `logger`
