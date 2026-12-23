# parrot.bots.guardrails

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/guardrails/__init__.py)

Unified guardrails infrastructure for AI-Parrot bots (FEAT-396).

Provides one pluggable ``Guardrail`` abstraction with four stages
(INPUT, TOOL_OUTPUT, OUTPUT, OUTPUT_STREAM) and four verdicts
(PASS, TRANSFORM, FLAG, BLOCK) that PII, prompt-injection, secrets,
moderation, and future controls plug into.

This module currently exposes the core data models, enums, the
``Guardrail`` ABC, the ``StreamingGuardrail`` adapter contract (TASK-2024),
the ``GuardrailPipeline`` execution engine (TASK-2025), and the named
registry + config coercion used to build a bot's per-stage pipelines
(TASK-2026). Built-in plugins are added by later tasks in this feature.

## Alias `Guardrail`

Re-exported from [`parrot.bots.guardrails.base.Guardrail`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailAction`

Re-exported from [`parrot.bots.guardrails.base.GuardrailAction`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailActionEvent`

Re-exported from [`parrot.bots.guardrails.events.GuardrailActionEvent`](API-Reference-parrot.bots.guardrails.events).

## Alias `GuardrailContext`

Re-exported from [`parrot.bots.guardrails.base.GuardrailContext`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailPipeline`

Re-exported from [`parrot.bots.guardrails.pipeline.GuardrailPipeline`](API-Reference-parrot.bots.guardrails.pipeline).

## Alias `GuardrailResult`

Re-exported from [`parrot.bots.guardrails.base.GuardrailResult`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailStage`

Re-exported from [`parrot.bots.guardrails.base.GuardrailStage`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailTelemetryEntry`

Re-exported from [`parrot.bots.guardrails.pipeline.GuardrailTelemetryEntry`](API-Reference-parrot.bots.guardrails.pipeline).

## Alias `PipelineOutcome`

Re-exported from [`parrot.bots.guardrails.pipeline.PipelineOutcome`](API-Reference-parrot.bots.guardrails.pipeline).

## Alias `StreamingGuardrail`

Re-exported from [`parrot.bots.guardrails.streaming.StreamingGuardrail`](API-Reference-parrot.bots.guardrails.streaming).

## Alias `build_guardrails`

Re-exported from [`parrot.bots.guardrails.registry.build_guardrails`](API-Reference-parrot.bots.guardrails.registry).

## Alias `build_pipelines_from_config`

Re-exported from [`parrot.bots.guardrails.config.build_pipelines_from_config`](API-Reference-parrot.bots.guardrails.config).

## Alias `register_guardrail`

Re-exported from [`parrot.bots.guardrails.registry.register_guardrail`](API-Reference-parrot.bots.guardrails.registry).
