# parrot.integrations.matrix.crew.session_models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/session_models.py)

Session state data models for collaborative multi-agent investigation sessions.

Pydantic v2 models for tracking the lifecycle, per-agent round results, and
overall state of a ``MatrixCollaborativeSession``. These are pure data models
with no Matrix I/O.

## Class `AgentRoundResult`

Result from one agent for one investigation round.

Stores the text response and the Matrix event ID of the message
posted to the room (used for ``m.in_reply_to`` threading in
cross-pollination rounds).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Internal agent name (key in crew config). |
| `display_name` | `str` |  | Human-readable agent display name. |
| `mxid` | `str` |  | Full Matrix user ID of the virtual agent. |
| `round_number` | `int` |  | Round index (0 = investigation, 1..N = cross-pollination). |
| `result_text` | `str` |  | Agent's response text. |
| `event_id` | `str` |  | Matrix event ID of the posted message (for reply-to threading). |
| `timestamp` | `datetime` |  | When the result was produced. |

## Class `CollaborativeSessionState`

Full state of a collaborative investigation session.

Tracks all phase transitions, per-agent results across rounds, and
the final synthesized answer. Serializable for archiving.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | Unique session identifier (UUID). |
| `room_id` | `str` |  | Matrix room where the session takes place. |
| `question` | `str` |  | The original question from the ``!investigate`` command. |
| `phase` | `SessionPhase` | `SessionPhase.CREATED` | Current lifecycle phase. |
| `current_round` | `int` | `0` | Current cross-pollination round (0 = investigation). |
| `max_rounds` | `int` | `1` | Configured maximum cross-pollination rounds. |
| `agent_results` | `Dict[str, List[AgentRoundResult]]` |  | Per-agent results keyed by agent_name, list by round. |
| `started_at` | `Optional[datetime]` | `None` | When the session started (None if not yet started). |
| `completed_at` | `Optional[datetime]` | `None` | When the session ended (None if not yet ended). |
| `final_synthesis` | `Optional[str]` | `None` | Summarizer's final answer text (None until synthesized). |

## Class `SessionPhase`

Phase in the collaborative session lifecycle.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `CREATED` |  | Session created but not yet started. |
| `INVESTIGATING` |  | All agents investigating the question in parallel. |
| `CROSS_POLLINATING` |  | Agents refining answers using peers' findings. |
| `SYNTHESIZING` |  | Dedicated summarizer agent producing the final answer. |
| `COMPLETED` |  | Session finished successfully. |
| `FAILED` |  | Session encountered an unrecoverable error. |
