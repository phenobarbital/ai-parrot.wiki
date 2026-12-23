# parrot.bots.guardrails.builtin

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/guardrails/builtin/__init__.py)

Built-in guardrail plugins (FEAT-396).

Each module here defines one concrete `Guardrail` subclass, registered by
name in `parrot.bots.guardrails.registry`. Importing this package does NOT
import any individual plugin module — the registry resolves each plugin
lazily, only when it is actually requested by name (see
`registry._make_lazy_factory`), so e.g. importing `parrot.bots.guardrails`
never pulls in `pytector`/`torch` unless `PromptInjectionGuardrail` is
actually registered for a bot.

## Submodules

- [`parrot.bots.guardrails.builtin.jailbreak`](API-Reference-parrot.bots.guardrails.builtin.jailbreak)
- [`parrot.bots.guardrails.builtin.legacy_pipeline`](API-Reference-parrot.bots.guardrails.builtin.legacy_pipeline)
- [`parrot.bots.guardrails.builtin.moderation`](API-Reference-parrot.bots.guardrails.builtin.moderation)
- [`parrot.bots.guardrails.builtin.pbac`](API-Reference-parrot.bots.guardrails.builtin.pbac)
- [`parrot.bots.guardrails.builtin.prompt_injection`](API-Reference-parrot.bots.guardrails.builtin.prompt_injection)
- [`parrot.bots.guardrails.builtin.prompt_leakage`](API-Reference-parrot.bots.guardrails.builtin.prompt_leakage)
- [`parrot.bots.guardrails.builtin.secrets`](API-Reference-parrot.bots.guardrails.builtin.secrets)
