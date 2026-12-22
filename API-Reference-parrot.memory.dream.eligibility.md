# parrot.memory.dream.eligibility

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/dream/eligibility.py)

Eligibility — which episodes may be consolidated into a brain (FEAT-889 M2).

A conversation turn has no verified outcome (FEAT-571 M0), so it is not evidence; personal
preferences never enter a brain shared by a tenant's users. See spec §2 "Eligibility".

## Alias `DreamConfig`

Re-exported from [`parrot.memory.dream.models.DreamConfig`](API-Reference-parrot.memory.dream.models).

## Alias `EpisodeCategory`

Re-exported from [`parrot.memory.episodic.models.EpisodeCategory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Function `is_eligible`

Apply the four rules of spec §2 "Eligibility". Pure; never raises.

Rule 1 also excludes an episode cited by a fact its user forgot (``metadata["forgotten"]``,
FEAT-889 R7): forgotten evidence never becomes brain knowledge.

`is_eligible(episode: EpisodicMemory, config: DreamConfig) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  | Candidate episode. |
| `config` | `DreamConfig` |  | Dream tunables (threshold, excluded categories, unverified-turn flag). |

Returns: `bool` — True only when all four rules hold.
