# parrot.memory.dream.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/dream/models.py)

Dream-cycle data models and JSON sidecar state persistence.

Provides the Pydantic v2 models that back the episodic-to-wiki brain
consolidation pipeline (FEAT-390):

- ``DreamState``: persisted scheduler/runner state (JSON sidecar file,
  written atomically). NOT a table in the wiki database.
- ``DreamConfig``: tunables for the dream cycle (thresholds, caps, model).
- ``DistilledKnowledge``: output contract of one distill LLM call.
- ``DreamCycleReport``: structured result of one cycle run.

This module is intentionally import-light: it only depends on
``parrot.memory.gate`` (pure data models), Pydantic and the standard library.
No wiki or episodic-store imports belong here.

## Attribute `DistilledCategory`

## Class `DistilledKnowledge`

Output contract of one distill LLM call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | Short title for the distilled knowledge page. |
| `body` | `str` |  | Full distilled text body. |
| `category` | `DistilledCategory` | `'lesson'` | One of ``lesson \| decision \| concept \| note``. |
| `confidence` | `float` | `0.5` | Model confidence in [0, 1]. |
| `personal_data` | `StrictBool` |  | Whether the model could not avoid personal data. Required and strictly boolean: a reply without it is invalid, never "safe". |

## Class `DreamConfig`

Tunables for the dream-cycle consolidation pipeline.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `importance_threshold` | `int` | `5` | Minimum episode importance to be eligible for consolidation (episodes with a non-empty ``lesson_learned`` are always eligible regardless of this threshold). |
| `similarity_threshold` | `float` | `0.75` | Cosine-similarity threshold for clustering episodes by embedding. |
| `max_groups_per_cycle` | `int` | `20` | Maximum number of groups distilled per cycle; excess groups are deferred to the next cycle. |
| `org_promotion_cycles` | `int` | `3` | Minimum number of distinct-cycle reinforcements before a page is promoted to the org wiki. |
| `distill_model` | `str` | `'gemini-3.5-flash-lite'` | Default LLM model used for the distill step. |
| `startup_jitter_seconds` | `int` | `60` | Maximum random jitter applied before a catch-up cycle at scheduler startup. |
| `failure_backoff_divisor` | `int` | `4` | Divisor applied to ``interval_hours`` when rescheduling after a store failure (backoff = interval / divisor). |
| `excluded_categories` | `list[str]` |  | Episode categories that are never consolidated. |
| `include_unverified_turns` | `bool` | `False` | Whether ``query_resolution`` / ``partial`` conversation turns retain the FEAT-390 eligibility behaviour. |
| `lease_retry_seconds` | `int` | `300` | Standby retry interval for the scheduler lease. |
| `heuristic_distill` | `bool` | `True` | Whether a runner without an LLM client copies lessons into pages with the deterministic heuristic. When False, such a runner consolidates nothing: only the LLM distill checks a group for personal data. |
| `deterministic_clustering` | `bool` | `False` | Whether embedding clustering uses connected components at ``similarity_threshold`` instead of the greedy single pass. |

## Class `DreamCycleReport`

Structured result of one dream cycle (logged + returned by run_now).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `started_at` | `datetime` |  | Cycle start timestamp. |
| `finished_at` | `datetime \| None` | `None` | Cycle completion timestamp (None if aborted early). |
| `episodes_collected` | `int` | `0` | Number of episodes collected for this cycle. |
| `groups_formed` | `int` | `0` | Number of clusters formed from collected episodes. |
| `groups_distilled` | `int` | `0` | Number of groups successfully distilled. |
| `groups_skipped` | `int` | `0` | Number of groups skipped due to LLM failure (retried next cycle). |
| `pages_written` | `list[str]` |  | Page ids written/updated in the brain wiki. |
| `pages_promoted` | `list[str]` |  | Page ids promoted to the org wiki this cycle. |
| `aborted` | `bool` | `False` | True if the cycle was aborted before completion. |
| `abort_reason` | `str \| None` | `None` | Human-readable reason for the abort, if any. |
| `tenant_id` | `str \| None` | `None` | Tenant scope the cycle ran for. |
| `groups_rejected_privacy` | `int` | `0` | Groups not archived because they reported personal data. |
| `gate_receipts` | `list[GateReceipt]` |  | Receipts of the gate stages run this cycle; empty unless ``DreamConfig.deterministic_clustering`` is enabled. |

## Class `DreamState`

Persisted scheduler/runner state (JSON sidecar, atomic write).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | Owning agent identifier. |
| `last_run` | `datetime \| None` | `None` | Watermark — created_at of the newest consolidated episode. |
| `next_due` | `datetime \| None` | `None` | Timestamp of the next scheduled dream cycle. |
| `interval_hours` | `float` | `24.0` | Configured interval between cycles. |
| `running` | `bool` | `False` | Lock flag — True while a cycle is in progress. |
| `running_since` | `datetime \| None` | `None` | Timestamp the lock was acquired (stale-lock detection). |
| `cycles_completed` | `int` | `0` | Total number of completed cycles. |
| `episodes_consolidated` | `int` | `0` | Total number of episodes marked consolidated. |
| `reinforcement_counts` | `dict[str, int]` |  | Maps page_id to the number of distinct cycles that reinforced it (used for org-promotion eligibility). |
| `promoted_pages` | `list[str]` |  | Page ids already copied into the org wiki. |

## Alias `GateReceipt`

Re-exported from [`parrot.memory.gate.GateReceipt`](API-Reference-parrot.memory.gate).

## Attribute `brain_admin_grant`

Type: `ContextVar[bool]`

## Function `load_state`

Load ``DreamState`` from a JSON sidecar, tolerant of failures.

Never raises: a missing file, invalid JSON, or a schema mismatch all
result in a fresh default ``DreamState`` for ``agent_id`` (with a
WARNING logged for the latter two cases).

`load_state(path: Path | str, agent_id: str) -> DreamState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path \| str` |  | Path to the JSON sidecar file. |
| `agent_id` | `str` |  | Agent identifier used to build the default state when the file is missing or unreadable. |

Returns: `DreamState` — The loaded ``DreamState``, or a fresh default one on any failure.

## Attribute `logger`

## Function `save_state`

Atomically persist ``DreamState`` as JSON.

Writes to a temporary file in the same directory then ``os.replace``s
it over the target path, so readers never observe a partially written
file.

`save_state(state: DreamState, path: Path | str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `DreamState` |  | The dream state to persist. |
| `path` | `Path \| str` |  | Destination path of the JSON sidecar file. |
