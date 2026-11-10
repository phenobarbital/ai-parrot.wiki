# parrot.core.events.lifecycle.events.memory

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/core/events/lifecycle/events/memory.py)

Conversation-memory lifecycle events.

FEAT-525 — Per-Turn Conversation Compaction.

Covers: the deterministic (Stage 0/0.5/1) retention pipeline signaling
that it can no longer fit a session's history within its budget.

## Class `Stage2CompactionNeededEvent`

Emitted once per session when deterministic pruning can no longer fit the history.

Emitted from ``AbstractBot.save_conversation_turn`` on the first
``False → True`` flip of the persisted ``stage2_needed`` flag (spec
§2 "Component Diagram", read path). Stage 2 (LLM summary turns) is
out of scope for this feature; this event is the reserved trigger
surface a future summarization stage would subscribe to.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` |  |
| `session_id` | `str` | `''` |  |
| `history_estimate` | `int` | `0` |  |
| `available` | `int` | `0` |  |
| `dropped_turns` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` | Name of the agent whose history overflowed. |
| `session_id` | `str` | `''` | The session that needs Stage 2 summarization. |
| `history_estimate` | `int` | `0` | The compacted history's total estimated token size for this round. |
| `available` | `int` | `0` | The bot's context budget's available token count at the time of the flip. |
| `dropped_turns` | `int` | `0` | Number of turns dropped (beyond pruning) in the round that triggered this event. |
