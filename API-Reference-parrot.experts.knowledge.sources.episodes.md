# parrot.experts.knowledge.sources.episodes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/experts/knowledge/sources/episodes.py)

Per-expert episodic memory in the wiki namespace (FEAT-890 M7).

Episodes are short records of one expert stage run (input digest, outcome, gate
resolution, lesson). They are written into the expert's own wiki namespace
``expert-<slug>`` through the wiki toolkit's ``remember`` API (category ``note``,
title prefixed ``episode:``) and served back by :class:`EpisodeSource` as a
retrieval layer whose content is wrapped as untrusted data.

## Attribute `EPISODE_CATEGORY`

Type: `Final[str]`

## Attribute `EPISODE_TITLE_PREFIX`

Type: `Final[str]`

## Attribute `EPISODE_TOP_K`

Type: `Final[int]`

## Class `Episode`

One recorded expert stage run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str \| None` |  |  |
| `stage` | `str \| None` |  |  |
| `input_digest` | `str` |  |  |
| `outcome` | `str` |  |  |
| `gate_resolution` | `str \| None` | `None` |  |
| `lesson` | `str` | `''` |  |

## Class `EpisodeSource`

Retrieval source over episode notes in expert-<slug>.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wiki_toolkit` | `Any` |  | Host wiki toolkit; ``None`` makes the source empty. |
| `top_k` | `int` | `EPISODE_TOP_K` | Maximum number of episodes served per resolution. |

### Method `EpisodeSource.layers`

Top-k relevant episodes as untrusted-data layers; [] when the wiki is unavailable.

Relevance is recency: the most recently written episodes of this expert
are served, newest first. Optional ``spec.filter`` entries ``stage`` and
``outcome`` restrict the episodes to the listed values.

`layers(spec: KnowledgeSourceSpec, bundle: ExpertBundle, *, workspace: Path | None, counter: TokenCounter) -> list[KnowledgeLayer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `KnowledgeSourceSpec` |  | Episodes source declaration from the expert manifest. |
| `bundle` | `ExpertBundle` |  | Expert bundle being resolved. |
| `workspace` | `Path \| None` |  | Optional workspace root; unused for episode retrieval. |
| `counter` | `TokenCounter` |  | Resolver token counter. |

Returns: `list[KnowledgeLayer]` — A single retrieval layer with wrapped episodes, or ``[]``.

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](API-Reference-parrot.experts.models).

## Alias `KnowledgeLayer`

Re-exported from [`parrot.experts.models.KnowledgeLayer`](API-Reference-parrot.experts.models).

## Alias `KnowledgeMode`

Re-exported from [`parrot.experts.models.KnowledgeMode`](API-Reference-parrot.experts.models).

## Alias `KnowledgeSourceKind`

Re-exported from [`parrot.experts.models.KnowledgeSourceKind`](API-Reference-parrot.experts.models).

## Alias `KnowledgeSourceSpec`

Re-exported from [`parrot.experts.models.KnowledgeSourceSpec`](API-Reference-parrot.experts.models).

## Alias `PROBE_LIMIT`

Re-exported from [`parrot.experts.knowledge.sources.wiki.PROBE_LIMIT`](API-Reference-parrot.experts.knowledge.sources.wiki).

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).

## Attribute `UNTRUSTED_TAG`

Type: `Final[str]`

## Alias `WikiSource`

Re-exported from [`parrot.experts.knowledge.sources.wiki.WikiSource`](API-Reference-parrot.experts.knowledge.sources.wiki).

## Function `episode_namespace`

Return the wiki namespace that holds an expert's episodes.

`episode_namespace(slug: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  | Expert manifest name. |

Returns: `str` — The ``expert-<slug>`` wiki namespace.

## Function `episode_title_prefix`

Return the title prefix shared by every episode of one expert.

`episode_title_prefix(slug: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  | Expert manifest name. |

Returns: `str` — The ``episode:<slug>:`` title prefix.

## Attribute `logger`

## Function `record_episode`

Write one episode; enforce the per-expert cap (oldest first). Never raises: logs and returns.

`record_episode(wiki_toolkit: Any, slug: str, episode: Episode, *, cap: int = 200) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wiki_toolkit` | `Any` |  | Wiki toolkit exposing ``remember`` and ``delete_page``; ``None`` disables recording. |
| `slug` | `str` |  | Expert manifest name; episodes land in ``expert-<slug>``. |
| `episode` | `Episode` |  | The episode to record. |
| `cap` | `int` | `200` | Maximum number of episodes retained for the expert (minimum 1). |

## Alias `sha256_revision`

Re-exported from [`parrot.experts.knowledge.budget.sha256_revision`](API-Reference-parrot.experts.knowledge.budget).
