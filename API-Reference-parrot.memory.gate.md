# parrot.memory.gate

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/gate.py)

Deterministic consolidation gate (FEAT-942): decides what may reach a consolidation LLM.

Pure: no I/O, no clock, no randomness. Each executed stage emits a ``GateReceipt`` holding a reason
code and integer counts only — never content or record ids.

## Class `GateAnchor`

An existing consolidated unit a new cluster may attach to.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `anchor_id` | `str` |  |  |
| `partition` | `str` |  |  |
| `group_key` | `str` |  |  |
| `vector` | `tuple[float, ...] \| None` | `None` |  |

## Class `GateCluster`

An admitted cluster.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `item_ids` | `tuple[str, ...]` |  |  |
| `partition` | `str` |  |  |
| `sessions` | `int` |  |  |
| `span_days` | `int` |  |  |

## Class `GateConfig`

Thresholds of the gate. Provisional v1 defaults (spec §8 Q1), tunable per agent.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `min_new_items` | `int` | `3` |  |
| `min_support` | `int` | `3` |  |
| `min_sessions` | `int` | `2` |  |
| `min_span_days` | `int` | `7` |  |
| `dup_threshold` | `float` | `0.92` |  |
| `link_threshold` | `float` | `0.75` |  |
| `attach_threshold` | `float` | `0.8` |  |
| `max_clusters` | `int` | `5` |  |

## Class `GateItem`

One candidate item; ``vector`` is optional.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `item_id` | `str` |  |  |
| `dedup_key` | `str` |  |  |
| `group_key` | `str` |  |  |
| `partition` | `str` |  |  |
| `session_key` | `str` |  |  |
| `observed_at` | `datetime` |  |  |
| `vector` | `tuple[float, ...] \| None` | `None` |  |

## Class `GateReceipt`

Reason code and integer counts of one executed stage.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `stage` | `GateStage` |  |  |
| `reason` | `str` |  |  |
| `counts` | `dict[str, int]` |  |  |

## Class `GateResult`

Outcome of one gate run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |
| `admitted` | `tuple[GateCluster, ...]` | `()` |  |
| `attached` | `dict[str, tuple[str, ...]]` |  |  |
| `receipts` | `tuple[GateReceipt, ...]` | `()` |  |

## Attribute `GateStage`

## Function `connected_components`

Group indices whose cosine similarity is >= threshold, transitively (union-find).

Independent of input order: each component is sorted and components are ordered by their
smallest index.

`connected_components(vectors: Sequence[Sequence[float]], threshold: float) -> list[list[int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vectors` | `Sequence[Sequence[float]]` |  |  |
| `threshold` | `float` |  |  |

Returns: `list[list[int]]`

## Function `run_gate`

Run triage, dedup, cluster, attach, admission and budget; stop when no cluster remains.

No I/O, no clock, no randomness: the same items in any order give the same result.
Reason codes and counts are listed in the task's Implementation Notes table.

`run_gate(items: Sequence[GateItem], config: GateConfig, *, anchors: Sequence[GateAnchor] = (), run_id: str) -> GateResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `Sequence[GateItem]` |  |  |
| `config` | `GateConfig` |  |  |
| `anchors` | `Sequence[GateAnchor]` | `()` |  |
| `run_id` | `str` |  |  |

Returns: `GateResult`
