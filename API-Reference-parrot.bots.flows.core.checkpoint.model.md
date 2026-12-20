# parrot.bots.flows.core.checkpoint.model

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/flows/core/checkpoint/model.py)

Checkpoint data models for AgentsFlow state checkpointing (FEAT-399).

Defines the Pydantic v2 models that make up a `FlowCheckpoint` — the unit
stored by every `CheckpointStore`, assembled by `FlowCheckpointer`, and
loaded by `AgentsFlow.resume()`.

These models are pure data: no I/O, no logging. Serialization to
ormsgpack lives in `serializer.py` (TASK-2047).

## Class `CheckpointInputMetadata`

Immutable input-fingerprint metadata for a checkpointed run (spec §2).

Carried on `FlowCheckpoint.input_metadata` so `AgentsFlow.resume(
expected_input=...)` can refuse to resume a `run_id` whose recorded
input no longer matches the caller's current input — e.g. the workflow
kind, topology, or normalized brief changed since the checkpoint was
written. The digest itself (``input_fingerprint``) is computed by the
dev recovery adapter (spec §3 Module 3); this model only carries the
already-computed value through the checkpoint plane.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `workflow` | `Literal['dev-loop', 'dev-flow']` |  | Which dev workflow produced this checkpoint |
| `topology_version` | `str` |  | Version tag of the explicit-edge graph topology |
| `input_fingerprint` | `str` |  | SHA-256 digest over deterministic JSON of the normalized brief, repository identity, and execution policy |

## Class `ContextSnapshot`

Serialized snapshot of a `FlowContext` at checkpoint time.

`agent_registry`, `synthesis_client`, and `trace_context` are
intentionally excluded — they are not serializable and are
re-bound/re-seeded by `AgentsFlow.resume()`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `initial_task` | `str` |  | Original task/prompt for the flow |
| `results` | `dict[str, Any]` |  | Extracted per-node results, serialized via FlowStateSerializer |
| `responses` | `dict[str, Any] \| None` | `None` | Raw per-node responses; only populated when checkpoint_include_responses=True |
| `completed_tasks` | `list[str]` |  | Node ids that have completed |
| `completion_order` | `list[str]` |  | Node ids in the order they completed |
| `shared_data` | `dict[str, Any]` |  | Flow-level shared data dictionary |
| `errors` | `dict[str, dict[str, str]]` |  | node_id -> {type, message, repr}; FlowContext.errors holds live Exception instances which are never serialized directly |

## Class `FlowCheckpoint`

A single point-in-time checkpoint of an AgentsFlow run.

Embeds the full `FlowDefinition` graph snapshot (not a path or hash)
so a checkpoint is self-contained and can rebuild the flow via
`AgentsFlow.from_definition()` on resume.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | Unique identifier of the flow run |
| `flow_name` | `str` |  | Flow name |
| `checkpoint_id` | `int` |  | Monotonic checkpoint id per flow_id |
| `parent_checkpoint_id` | `int \| None` | `None` | Previous checkpoint id in the time-travel chain, if any |
| `created_at` | `datetime` |  | Checkpoint creation timestamp |
| `status` | `Literal['running', 'suspended', 'completed', 'failed']` |  | Run status at checkpoint time |
| `definition` | `FlowDefinition` |  | Embedded graph snapshot (full FlowDefinition) |
| `context` | `ContextSnapshot` |  | Serialized FlowContext snapshot |
| `node_states` | `list[NodeStateSnapshot]` |  | Per-node FSM states at checkpoint time |
| `memory_refs` | `MemoryRefs` |  | References to conversational memory (not the content) |
| `lossy` | `bool` | `False` | True if any value degraded to a tagged repr during serialization |
| `input_metadata` | `CheckpointInputMetadata \| None` | `None` | Immutable input-fingerprint metadata (spec §2). None for checkpoints written before this field existed, and for any generic (non-required-mode) checkpoint — old checkpoints still load and resume normally. |

## Alias `FlowDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.FlowDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Class `MemoryRefs`

References to conversational memory — never the memory content itself.

Checkpoints reference memory by id so `resume()` can re-attach the
live memory backend instead of duplicating conversation history.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str \| None` | `None` | Conversation/session id to re-attach on resume |
| `chatbot_id` | `str \| None` | `None` | Chatbot/bot id owning the memory |
| `user_id` | `str \| None` | `None` | User id associated with the flow run |

## Class `NodeStateSnapshot`

Per-node FSM state at checkpoint time.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | Node identifier |
| `fsm_state` | `str` |  | AgentTaskMachine state name (e.g. running/completed/failed) |
| `completed_at` | `datetime \| None` | `None` | Timestamp the node reached a terminal state, if any |
