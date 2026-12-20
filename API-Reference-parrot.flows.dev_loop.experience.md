# parrot.flows.dev_loop.experience

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/experience.py)

Per-attempt interception and fallback replay.

## Alias `CommandOutcome`

Re-exported from [`parrot.knowledge.wiki.experience.models.CommandOutcome`](API-Reference-parrot.knowledge.wiki.experience.models).

## Class `ExperienceInterceptor`

Fail-open command advice and missing-observation replay.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `str` |  |  |
| `cwd` | `str` |  |  |
| `seat` | `str` |  |  |

### Method `ExperienceInterceptor.after`

Observe structured run_command outcomes and return advisory data.

`after(tool_name: str, tool_args: Mapping[str, Any], tool_result: Mapping[str, Any]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `tool_args` | `Mapping[str, Any]` |  |  |
| `tool_result` | `Mapping[str, Any]` |  |  |

Returns: `list[str]`

### Method `ExperienceInterceptor.replay`

Replay only hook-missed observations and count appended events.

`replay(outcomes: Sequence[CommandOutcome]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `outcomes` | `Sequence[CommandOutcome]` |  |  |

Returns: `int`

## Alias `ExperienceService`

Re-exported from [`parrot.knowledge.wiki.experience.service.ExperienceService`](API-Reference-parrot.knowledge.wiki.experience.service).

## Alias `best_trigger`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.best_trigger`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `load_triggers`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.load_triggers`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `observation_digest`

Re-exported from [`parrot.knowledge.wiki.experience.transitions.observation_digest`](API-Reference-parrot.knowledge.wiki.experience.transitions).

## Alias `on_outcome`

Re-exported from [`parrot.knowledge.wiki.experience.transitions.on_outcome`](API-Reference-parrot.knowledge.wiki.experience.transitions).
