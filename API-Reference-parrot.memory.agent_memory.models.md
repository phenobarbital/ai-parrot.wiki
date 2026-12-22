# parrot.memory.agent_memory.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/agent_memory/models.py)

Independent persistent-memory configuration and trusted invocation data.

## Class `AgentMemoryConfig`

Configure capabilities without coupling user knowledge to episodes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**data` | `Any` | `{}` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enable_episodic_memory` | `bool` | `False` |  |
| `enable_user_memory` | `bool` | `False` |  |
| `enable_brain` | `bool` | `False` |  |
| `memory_dynamics` | `bool` | `False` | Enable explicit operator reviews through the toolkit/CLI; does not toggle store dynamics |
| `max_context_tokens` | `int` | `2000` |  |
| `episodic_context_tokens` | `int` | `600` | Relative allocation for episodic context |
| `user_context_tokens` | `int` | `600` | Relative allocation and hard token ceiling for user knowledge |
| `user_memory_priority` | `Literal['high', 'normal']` | `'high'` |  |
| `brain_context_tokens` | `int` | `400` | Relative allocation for brain context |
| `skills_context_tokens` | `int` | `400` | Relative allocation for skill context |
| `include_relevant_skills` | `bool` | `False` | Recall skills from an injected registry or the host's configured skill registry |
| `episodic_backend` | `Literal['sqlite']` | `'sqlite'` |  |
| `episodic_embedding` | `EpisodicEmbeddingConfig \| None` | `None` | Opt-in local semantic recall; the model is shared and preloaded during configuration |
| `storage_path` | `str \| None` | `None` |  |
| `enable_reflection` | `bool` | `True` | Unsupported compatibility setting; non-default values warn and have no effect |
| `max_episodic_warnings` | `int` | `3` |  |
| `max_episodic_recall` | `int` | `3` |  |
| `max_user_records` | `int` | `20` |  |
| `enable_user_memory_tools` | `bool` | `False` | Register confirm/reject/list-pending user-memory tools |
| `enable_intentions` | `bool` | `False` | Enable time-triggered user intentions and their context section |
| `intention_context_tokens` | `int` | `200` | Fixed token cap of the pending_intentions section |
| `intention_horizon_hours` | `int` | `24` | Upcoming intentions due within this many hours are delivered |
| `intention_grace_hours` | `int` | `72` | Hours after due_at before an intention expires into a fact |
| `enable_user_consolidation` | `bool` | `False` | Run the deterministic gate over user atoms after extraction |
| `user_consolidation` | `GateConfig` |  | Gate thresholds (provisional v1 defaults) |
| `user_embedding` | `EpisodicEmbeddingConfig \| None` | `None` | Opt-in vectors for the gate only, never recall |
| `enable_user_schemas` | `bool` | `False` | Enable user schemas (Phase 3) |
| `schema_context_tokens` | `int` | `200` | Fixed token cap of the user_schemas section |
| `max_schema_llm_calls_per_day` | `int` | `20` | Per-tenant daily induction call budget (Phase 3) |
| `suppress_trivial_tools` | `bool` | `True` | Unsupported compatibility setting; non-default values warn and have no effect |
| `flush_on_startup` | `bool` | `False` | Unsupported compatibility setting; non-default values warn and have no effect |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `effective_episodic_memory` | `bool` | Return whether episodic storage is required by enabled capabilities. |

## Attribute `CHAT_STORAGE_REF_PREFIX`

## Class `ChatStorageEvidenceRef`

Name one ChatStorage turn together with the tenant that owns it (spec F7).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**data` | `Any` | `{}` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `agent_name` | `str` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turn_id` | `str` |  |  |

### Method `ChatStorageEvidenceRef.to_reference`

Render the reference string stored in ``MemoryEvent.evidence_refs``.

`to_reference() -> str`

Returns: `str`

### Method `ChatStorageEvidenceRef.parse`

Parse a reference string; a missing tenant or wrong arity is an error.

`parse(reference: str) -> 'ChatStorageEvidenceRef'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reference` | `str` |  |  |

Returns: `'ChatStorageEvidenceRef'`

## Attribute `EVENT_REF_PREFIX`

## Alias `EpisodicEmbeddingConfig`

Re-exported from [`parrot.memory.episodic.local_embedding.EpisodicEmbeddingConfig`](API-Reference-parrot.memory.episodic.local_embedding).

## Alias `GateConfig`

Re-exported from [`parrot.memory.gate.GateConfig`](API-Reference-parrot.memory.gate).

## Class `MemoryEvent`

Identify one observed tool attempt, response or knowledge event.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**data` | `Any` | `{}` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_id` | `str` |  |  |
| `kind` | `Literal['tool', 'response', 'user_knowledge']` |  |  |
| `scope` | `MemoryRequestScope` |  |  |
| `observed_at` | `datetime` |  |  |
| `evidence_refs` | `tuple[str, ...]` | `(` |  |
| `payload` | `dict[str, Any]` |  |  |

## Class `MemoryRequestScope`

Carry immutable runtime-derived identity; missing identity never names a profile.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**data` | `Any` | `{}` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `user_id` | `str \| None` | `None` |  |
| `session_id` | `str \| None` | `None` |  |
| `room_id` | `str \| None` | `None` |  |
| `crew_id` | `str \| None` | `None` |  |
| `model_id` | `str \| None` | `None` |  |
| `execution_id` | `str \| None` | `None` |  |
| `turn_id` | `str` |  |  |
| `identity_provenance` | `Literal['server_resolved', 'runtime_derived']` |  |  |

### Method `MemoryRequestScope.response_event_id`

Derive the retry-stable response event ID (spec F3).

The ID is a pure function of ``(agent_id, user_id, session_id, turn_id)``, so a retried
turn is the same event. Each field is length-prefixed and an absent ``user_id`` or
``session_id`` is encoded distinctly from an empty value, so no two tuples collide.

`response_event_id() -> str`

Returns: `str`

## Class `MemoryWriteReceipt`

Report committed effects and constituent failures without false acknowledgement.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_id` | `str` |  |  |
| `scope` | `MemoryRequestScope` |  |  |
| `status` | `Literal['applied', 'duplicate', 'conflict', 'ignored', 'storage_unavailable']` |  |  |
| `episode_ids` | `tuple[str, ...]` | `()` |  |
| `knowledge_ids` | `tuple[str, ...]` | `()` |  |
| `review_ids` | `tuple[str, ...]` | `()` |  |
| `failures` | `tuple[str, ...]` | `()` |  |

## Function `response_episode_id`

Derive the episode ID a response event is recorded under (spec F3).

It is a pure function of the event ID, so a retried turn is written once, and an ``event:<id>``
evidence reference of an extracted fact names the episode of the turn it came from.

`response_episode_id(event_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event_id` | `str` |  | The response event's retry-stable ID. |

Returns: `str` — The episode ID, a UUID string.
