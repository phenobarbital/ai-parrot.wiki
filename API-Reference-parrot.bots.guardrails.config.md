# parrot.bots.guardrails.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/guardrails/config.py)

Guardrail configuration coercion — legacy-flag mapping + pipeline building.

Builds the four stage-keyed ``GuardrailPipeline`` instances a bot uses from
two sources: the explicit ``guardrails=[...]`` kwarg and the legacy ctor
flags (``strict_mode``, ``block_on_threat``, ``injection_detection``,
``injection_probability_threshold``, ``enable_redaction``). See
``sdd/specs/guardrails-infrastructure.spec.md`` §2/§3 Module 1 (FEAT-396).

## Alias `Guardrail`

Re-exported from [`parrot.bots.guardrails.base.Guardrail`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailPipeline`

Re-exported from [`parrot.bots.guardrails.pipeline.GuardrailPipeline`](API-Reference-parrot.bots.guardrails.pipeline).

## Alias `GuardrailStage`

Re-exported from [`parrot.bots.guardrails.base.GuardrailStage`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailTelemetryEntry`

Re-exported from [`parrot.bots.guardrails.pipeline.GuardrailTelemetryEntry`](API-Reference-parrot.bots.guardrails.pipeline).

## Alias `build_guardrails`

Re-exported from [`parrot.bots.guardrails.registry.build_guardrails`](API-Reference-parrot.bots.guardrails.registry).

## Function `build_pipelines_from_config`

Build one ``GuardrailPipeline`` per stage from bot configuration.

The explicit ``guardrails`` kwarg does NOT disable legacy flags — both
are combined. If a guardrail name is present in both, it is registered
only once (the explicit entry wins; the legacy mapping is skipped for
that name).

`build_pipelines_from_config(guardrails: list[str | dict[str, Any] | Guardrail] | None = None, legacy_flags: dict[str, Any] | None = None, on_telemetry: Callable[[GuardrailTelemetryEntry], None] | None = None) -> dict[GuardrailStage, GuardrailPipeline]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `guardrails` | `list[str \| dict[str, Any] \| Guardrail] \| None` | `None` | Explicit guardrail spec list (names / config dicts / ``Guardrail`` instances), or ``None``. |
| `legacy_flags` | `dict[str, Any] \| None` | `None` | Mapping of the legacy ctor flag names to their current values, or ``None`` (treated as all-falsy/defaults). |
| `on_telemetry` | `Callable[[GuardrailTelemetryEntry], None] \| None` | `None` | Optional callback forwarded to every constructed ``GuardrailPipeline`` (see `GuardrailPipeline.__init__`) — e.g. a bot's `_on_guardrail_telemetry` forwarding each `GuardrailTelemetryEntry` to a FEAT-176 observer. |

Returns: `dict[GuardrailStage, GuardrailPipeline]` — A dict with exactly one ``GuardrailPipeline`` per ``GuardrailStage``, containing every guardrail routed to that stage (a guardrail registered for multiple stages is added to each pipeline it declares).

Raises:

- `NotImplementedError` — A reserved guardrail name was requested.
- `ValueError` — An unknown guardrail name was requested.

## Alias `expand_presets`

Re-exported from [`parrot.bots.guardrails.registry.expand_presets`](API-Reference-parrot.bots.guardrails.registry).
