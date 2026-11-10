# parrot.bots.guardrails.builtin.legacy_pipeline

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/bots/guardrails/builtin/legacy_pipeline.py)

LegacyPipelineGuardrail — wraps a bot's `PromptPipeline` as an INPUT TRANSFORM guardrail.

Lets existing `PromptPipeline` middleware registrations
(`bots/search.py`'s competitor-query pivot, `skills/mixin.py`'s
skill-trigger middleware) keep applying unchanged now that the INPUT
seam runs through the unified `GuardrailPipeline` (FEAT-396, TASK-2028).
See ``sdd/specs/guardrails-infrastructure.spec.md`` §3 Module 2.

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

## Class `LegacyPipelineGuardrail`

Adapts a `PromptPipeline` (`bots/middleware.py:23`) into the INPUT stage.

Resolves the pipeline **dynamically**, via ``get_pipeline()``, on every
``check()`` call rather than snapshotting it once at construction. This
is deliberate: `AbstractBot.__init__` registers exactly one instance of
this guardrail unconditionally (even when ``self._prompt_pipeline`` is
still ``None``), because both existing registration sites mutate
``self._prompt_pipeline`` *after* `__init__` runs
(`bots/search.py:_setup_competitor_pipeline`, called from
`WebSearchAgent.__init__` after `super().__init__()`; `skills/mixin.py`'s
`_ensure_skill_file_registry`, called on first tool setup). A one-time
snapshot at `__init__` would miss both.

A no-op (PASS) whenever the resolved pipeline is ``None`` or has no
middlewares — matches the legacy `if self.prompt_pipeline and
self._prompt_pipeline.has_middlewares:` gate exactly.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `get_pipeline` | `Callable[[], Any \| None]` |  | Zero-argument callable returning the bot's current `PromptPipeline` (or ``None``). Typically ``lambda: self._prompt_pipeline`` bound to the owning bot. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `stages` | `set` |  |

### Method `LegacyPipelineGuardrail.check`

`check(content: str, ctx: GuardrailContext) -> GuardrailResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `ctx` | `GuardrailContext` |  |  |

Returns: `GuardrailResult`

## Attribute `logger`
