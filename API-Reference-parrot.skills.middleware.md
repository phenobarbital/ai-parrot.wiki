# parrot.skills.middleware

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/skills/middleware.py)

Skill trigger middleware for the prompt pipeline.

Factory function that creates a PromptMiddleware detecting /trigger patterns
at the start of user messages, stripping the prefix, setting the activated
SkillDefinition on the bot instance, and handling reserved /skills and /help
triggers.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `PromptMiddleware`

Re-exported from [`parrot.bots.middleware.PromptMiddleware`](API-Reference-parrot.bots.middleware).

## Alias `SkillFileRegistry`

Re-exported from [`parrot.skills.file_registry.SkillFileRegistry`](API-Reference-parrot.skills.file_registry).

## Function `create_skill_trigger_middleware`

Create a PromptMiddleware that detects /trigger patterns.

The middleware intercepts user messages starting with ``/``, looks up the
trigger in the registry, and if found:
- Sets the request-local active skill to the matching SkillDefinition
- Preserves ``bot._active_skill`` for legacy bot implementations
- Returns the remaining text after the trigger

Reserved triggers ``/skills`` and ``/help`` return a formatted listing
of available skills.

`create_skill_trigger_middleware(registry: SkillFileRegistry, bot: AbstractBot, priority: int = -10, *, view_provider: Optional[Callable[[], Any]] = None) -> PromptMiddleware`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `SkillFileRegistry` |  | The SkillFileRegistry to look up triggers in. |
| `bot` | `AbstractBot` |  | The bot instance — used to set ``_active_skill`` via closure. |
| `priority` | `int` | `-10` | Middleware priority (lower runs first). Default ``-10``. |
| `view_provider` | `Optional[Callable[[], Any]]` | `None` | Optional callable returning the current per-request SkillView (FEAT-707). The constructor registry is used when it returns ``None`` or is not provided. |

Returns: `PromptMiddleware` — A configured PromptMiddleware instance.

## Alias `current_active_skill`

Re-exported from [`parrot.skills.tenancy.current_active_skill`](API-Reference-parrot.skills.tenancy).

## Alias `detect_trigger`

Re-exported from [`parrot.skills.resolver.detect_trigger`](API-Reference-parrot.skills.resolver).

## Alias `set_active_skill`

Re-exported from [`parrot.skills.tenancy.set_active_skill`](API-Reference-parrot.skills.tenancy).
