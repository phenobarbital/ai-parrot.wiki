# parrot.bots.guardrails.builtin.jailbreak

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/guardrails/builtin/jailbreak.py)

JailbreakGuardrail — INPUT detection of boundary-bypass attempts (FEAT-761).

Engine resolution follows ``PARROT_JAILBREAK_ONNX_DIR`` -> cached Hugging Face
snapshot -> a local heuristic floor. Construction never downloads a model; hosts
may call :func:`warmup_jailbreak_model` during startup.

## Alias `EngineSpec`

Re-exported from [`parrot.bots.guardrails.builtin._engine_chassis.EngineSpec`](API-Reference-parrot.bots.guardrails.builtin._engine_chassis).

## Alias `Guardrail`

Re-exported from [`parrot.bots.guardrails.base.Guardrail`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailAction`

Re-exported from [`parrot.bots.guardrails.base.GuardrailAction`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailContext`

Re-exported from [`parrot.bots.guardrails.base.GuardrailContext`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailResult`

Re-exported from [`parrot.bots.guardrails.base.GuardrailResult`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailStage`

Re-exported from [`parrot.bots.guardrails.base.GuardrailStage`](API-Reference-parrot.bots.guardrails.base).

## Class `JailbreakGuardrail`

INPUT guardrail for jailbreak attempts; policy parity with prompt injection.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `strict_mode` | `bool` | `True` |  |
| `block_on_threat` | `bool` | `False` |  |
| `jailbreak_probability_threshold` | `float` | `_DEFAULT_THRESHOLD` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `stages` | `set` |  |

### Method `JailbreakGuardrail.check`

Return PASS, TRANSFORM, or BLOCK without placing content in telemetry.

`check(content: str, ctx: GuardrailContext) -> GuardrailResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `ctx` | `GuardrailContext` |  |  |

Returns: `GuardrailResult`

## Alias `PromptInjectionDetector`

Re-exported from [`parrot.security.prompt_injection.PromptInjectionDetector`](API-Reference-parrot.security.prompt_injection).

## Alias `PromptInjectionGuardrail`

Re-exported from [`parrot.bots.guardrails.builtin.prompt_injection.PromptInjectionGuardrail`](API-Reference-parrot.bots.guardrails.builtin.prompt_injection).

## Alias `SecurityEventLogger`

Re-exported from [`parrot.security.prompt_injection.SecurityEventLogger`](API-Reference-parrot.security.prompt_injection).

## Alias `ThreatLevel`

Re-exported from [`parrot.security.prompt_injection.ThreatLevel`](API-Reference-parrot.security.prompt_injection).

## Attribute `logger`

## Alias `max_threat_level`

Re-exported from [`parrot.security.prompt_injection.max_threat_level`](API-Reference-parrot.security.prompt_injection).

## Alias `resolve_engine`

Re-exported from [`parrot.bots.guardrails.builtin._engine_chassis.resolve_engine`](API-Reference-parrot.bots.guardrails.builtin._engine_chassis).

## Alias `score_async`

Re-exported from [`parrot.bots.guardrails.builtin._engine_chassis.score_async`](API-Reference-parrot.bots.guardrails.builtin._engine_chassis).

## Function `warmup_jailbreak_model`

Warm the configured model, returning ``"onnx"`` or ``"none"`` without raising.

`warmup_jailbreak_model(force_download: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `force_download` | `bool` | `False` |  |

Returns: `str`

## Alias `warmup_model`

Re-exported from [`parrot.bots.guardrails.builtin._engine_chassis.warmup_model`](API-Reference-parrot.bots.guardrails.builtin._engine_chassis).
