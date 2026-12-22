# parrot.memory.episodic.scoring

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/memory/episodic/scoring.py)

Pluggable importance scoring strategies for episodic memory.

Defines the ImportanceScorer protocol and provides two implementations:
- HeuristicScorer: normalized version of the original inline logic in store.py
- ValueScorer: port of AgentCoreMemory's ValueScorer, adapted for EpisodicMemory

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Class `HeuristicScorer`

Heuristic importance scorer based on outcome and error type.

Mirrors the inline logic in EpisodicMemoryStore.record_episode() and
normalizes the 1-10 scale to [0.0, 1.0].

Episodes with FAILURE or TIMEOUT outcome score higher (0.6-1.0),
PARTIAL scores mid-range (0.4-0.8), and SUCCESS scores lower (0.2-0.5).
Known error types (timeout, rate_limit, etc.) add a bonus.

### Method `HeuristicScorer.score`

Compute normalized [0.0, 1.0] importance from outcome and error type.

`score(episode: EpisodicMemory) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  | The episode to score. |

Returns: `float` — Importance score in [0.0, 1.0].

## Class `ImportanceScorer`

Protocol for pluggable importance scoring strategies.

Implementations return a float in [0.0, 1.0] representing the
importance of an episode (0 = trivial, 1 = critical).

### Method `ImportanceScorer.score`

Return importance score for the given episode.

`score(episode: EpisodicMemory) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  | The episode to score. |

Returns: `float` — Importance score in [0.0, 1.0].

## Class `ValueScorer`

Heuristic interaction value scorer ported from AgentCoreMemory.

Assesses the value of an interaction using weighted signals:
- Outcome (SUCCESS adds value, FAILURE subtracts)
- Tool usage (non-conversational interactions add value)
- Query length (longer queries are typically more substantive)
- Response length (longer outcome_details indicate richer interactions)
- Implicit feedback from outcome details

All weights are configurable. Score is clamped to [0.0, 1.0].
Scores below ``threshold`` are considered low-value.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `outcome_weight` | `float` | `0.3` |  |
| `tool_usage_weight` | `float` | `0.2` |  |
| `query_length_weight` | `float` | `0.1` |  |
| `response_length_weight` | `float` | `0.2` |  |
| `feedback_weight` | `float` | `0.3` |  |
| `threshold` | `float` | `0.4` |  |

### Method `ValueScorer.score`

Compute interaction value score for the given episode.

`score(episode: EpisodicMemory) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  | The episode to score. |

Returns: `float` — Value score in [0.0, 1.0].

### Method `ValueScorer.is_valuable`

Return True if the episode's value score meets the threshold.

`is_valuable(episode: EpisodicMemory) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  | The episode to evaluate. |

Returns: `bool` — True if score >= threshold.
