# parrot.memory.episodic.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/episodic/models.py)

Episodic Memory data models, enums, and namespace types.

This module defines the foundational types for the episodic memory system:
- Episode content and classification enums
- EpisodicMemory model (main entity)
- MemoryNamespace for hierarchical scoping
- EpisodeSearchResult for ranked search returns
- ReflectionResult for LLM-generated reflections

## Class `EpisodeCategory`

Category classification for an episode.

## Class `EpisodeOutcome`

Outcome classification for an episode.

## Class `EpisodeSearchResult`

An episodic memory with a similarity score from search.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `score` | `float` |  |
| `ranking_score` | `float \| None` |  |
| `retrievability` | `float \| None` |  |
| `stability` | `float \| None` |  |
| `review_count` | `int` |  |

## Class `EpisodicMemory`

A single episodic memory record.

Captures what the agent did, what happened, and what it learned,
with dimensional namespace fields for scoped retrieval.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `episode_id` | `str` |  | Unique episode identifier (UUID) |
| `created_at` | `datetime` |  | When the episode was recorded |
| `updated_at` | `datetime` |  | When the episode was last updated |
| `expires_at` | `datetime \| None` | `None` | When the episode expires (nullable, for TTL) |
| `tenant_id` | `str` | `'default'` | Multi-tenant isolation |
| `agent_id` | `str` |  | Agent that generated the episode |
| `model_id` | `str \| None` | `None` | Model that generated the episode |
| `user_id` | `str \| None` | `None` | User the agent interacted with |
| `session_id` | `str \| None` | `None` | Conversation session |
| `room_id` | `str \| None` | `None` | Matrix/Telegram/Slack room or channel |
| `crew_id` | `str \| None` | `None` | Crew this episode belongs to |
| `situation` | `str` |  | What was happening (context) |
| `action_taken` | `str` |  | What the agent did |
| `outcome` | `EpisodeOutcome` |  | Result classification |
| `outcome_details` | `str \| None` | `None` | Detailed result description |
| `error_type` | `str \| None` | `None` | Error type if outcome is failure |
| `error_message` | `str \| None` | `None` | Error message if outcome is failure |
| `reflection` | `str \| None` | `None` | Analysis of what happened |
| `lesson_learned` | `str \| None` | `None` | Concise actionable lesson |
| `suggested_action` | `str \| None` | `None` | What to do differently next time |
| `category` | `EpisodeCategory` | `EpisodeCategory.TOOL_EXECUTION` | Episode category |
| `importance` | `int` | `5` | Importance score (1=trivial, 10=critical) |
| `is_failure` | `bool` | `False` | Whether this episode is a failure |
| `related_tools` | `list[str]` |  | Tool names involved in this episode |
| `related_entities` | `list[str]` |  | Entities mentioned (users, tables, APIs, etc.) |
| `embedding` | `list[float] \| None` | `None` | Vector embedding for similarity search |
| `metadata` | `dict[str, Any]` |  | Arbitrary additional data |

### Method `EpisodicMemory.searchable_text`

Build text for embedding generation.

Concatenates situation, action, and lesson for optimal retrieval.

`searchable_text() -> str`

Returns: `str`

### Method `EpisodicMemory.to_dict`

Serialize to dict for storage.

Includes embedding (excluded from default model_dump).
Converts datetimes to ISO strings and enums to values.

`to_dict() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `EpisodicMemory.from_dict`

Deserialize from a storage dict.

`from_dict(data: dict[str, Any]) -> EpisodicMemory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  | Dictionary with episode fields. |

Returns: `EpisodicMemory` — EpisodicMemory instance.

## Attribute `FEEDBACK_IMPORT_NAMESPACE`

## Class `MemoryNamespace`

Hierarchical namespace for isolating episodes.

Supports queries at different granularity levels:
- Global agent: (tenant_id, agent_id)
- Per-user: (tenant_id, agent_id, user_id)
- Per-room: (tenant_id, agent_id, room_id)
- Per-session: (tenant_id, agent_id, user_id, session_id)
- Per-crew: (tenant_id, crew_id)

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` | `'default'` | Multi-tenant isolation |
| `agent_id` | `str` |  | Agent identifier |
| `model_id` | `str \| None` | `None` | Model scope |
| `user_id` | `str \| None` | `None` | User scope |
| `session_id` | `str \| None` | `None` | Session scope |
| `room_id` | `str \| None` | `None` | Room/channel scope |
| `crew_id` | `str \| None` | `None` | Crew scope |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `scope_label` | `str` | Human-readable label for this namespace scope. |
| `redis_prefix` | `str` | Redis key prefix for this namespace. |

### Method `MemoryNamespace.build_filter`

Generate a filter dict for backend queries.

A set dimension is matched exactly and an unset one is left unconstrained, unless it is
named in ``null_dimensions``: then it is emitted as ``None`` and matches only episodes
that leave that dimension unset. Backends use this to build SQL WHERE clauses or
post-search filters.

`build_filter(*, null_dimensions: Collection[str] = ()) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `null_dimensions` | `Collection[str]` | `()` | Unset optional dimensions that must match only unset values. |

Returns: `dict[str, Any]` — Dict of field_name → value for filtering.

Raises:

- `ValueError` — If a named dimension is not an optional dimension, or is set on this namespace.

## Class `ReflectionResult`

Result of LLM or heuristic reflection on an episode.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `reflection` | `str` |  | Brief analysis of what happened |
| `lesson_learned` | `str` |  | Concise actionable lesson (max ~100 chars) |
| `suggested_action` | `str` |  | What to do differently next time |
