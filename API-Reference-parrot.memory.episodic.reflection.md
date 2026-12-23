# parrot.memory.episodic.reflection

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/episodic/reflection.py)

Reflection engine for episodic memory.

LLM-powered reflection with heuristic fallback. Analyzes agent interactions
and extracts actionable lessons to store alongside episodes.

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Attribute `REFLECTION_PROMPT`

## Class `ReflectionEngine`

LLM-powered reflection engine with heuristic fallback.

When an LLM client is available, uses structured prompting to generate
reflections. Falls back to pattern-matching heuristics when the LLM
is unavailable or fails.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `llm_client` | `AbstractClient \| None` | `None` | Optional AbstractClient instance for LLM-powered reflection. |
| `llm_provider` | `str` | `'google'` | Provider name (used for selecting model). |
| `model` | `str` | `'gemini-3.8-flash'` | Model identifier for reflection calls. |
| `fallback_to_heuristic` | `bool` | `True` | If True, use heuristic when LLM is unavailable or fails. |

### Method `ReflectionEngine.reflect`

Generate a reflection for an episode.

Tries LLM first (if client available), then falls back to heuristics.

`reflect(situation: str, action_taken: str, outcome: EpisodeOutcome | str, error_message: str | None = None) -> ReflectionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `situation` | `str` |  | What the agent was trying to do. |
| `action_taken` | `str` |  | What action was executed. |
| `outcome` | `EpisodeOutcome \| str` |  | The outcome of the action. |
| `error_message` | `str \| None` | `None` | Error message if the outcome was a failure. |

Returns: `ReflectionResult` — ReflectionResult with reflection, lesson_learned, and suggested_action.

## Alias `ReflectionResult`

Re-exported from [`parrot.memory.episodic.models.ReflectionResult`](API-Reference-parrot.memory.episodic.models).

## Attribute `logger`
