# parrot.bots.guardrails.builtin.prompt_leakage

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/guardrails/builtin/prompt_leakage.py)

PromptLeakageGuardrail — system-prompt extraction attempts (INPUT) and disclosures (OUTPUT). FEAT-761.

OUTPUT detection is deterministic: canary -> word-shingle overlap ->
rapidfuzz segment alignment, against the turn's rendered system prompt in
``ctx.extras["system_prompt"]``. Streaming turns are checked on the final
message only (v1): chunks already sent cannot be retracted — reports carry
``stream_checked: "final_only"``.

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

## Class `LeakagePolicy`

Policy for :class:`PromptLeakageGuardrail` (registry dict config keys).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ngram_size` | `int` | `8` |  |
| `min_prompt_shingles` | `int` | `12` |  |
| `shingle_hit_threshold` | `float` | `0.12` |  |
| `fuzzy_threshold` | `int` | `85` |  |
| `canary` | `str \| None` | `None` |  |
| `block_on_threat` | `bool` | `False` |  |
| `strict_mode` | `bool` | `True` |  |

## Alias `PromptInjectionGuardrail`

Re-exported from [`parrot.bots.guardrails.builtin.prompt_injection.PromptInjectionGuardrail`](API-Reference-parrot.bots.guardrails.builtin.prompt_injection).

## Class `PromptLeakageGuardrail`

System-prompt extraction (INPUT) and disclosure (OUTPUT) guardrail.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**policy` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `stages` | `set` |  |
| `requires_system_prompt` | `bool` |  |

### Method `PromptLeakageGuardrail.check`

Dispatch to INPUT heuristics or OUTPUT matcher; never puts text in reports/logs.

`check(content: str, ctx: GuardrailContext) -> GuardrailResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `ctx` | `GuardrailContext` |  |  |

Returns: `GuardrailResult`

## Attribute `REDACTION_MARKER`

## Alias `SecurityEventLogger`

Re-exported from [`parrot.security.prompt_injection.SecurityEventLogger`](API-Reference-parrot.security.prompt_injection).

## Alias `ThreatLevel`

Re-exported from [`parrot.security.prompt_injection.ThreatLevel`](API-Reference-parrot.security.prompt_injection).

## Attribute `logger`
