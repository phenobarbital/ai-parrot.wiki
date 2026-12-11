# parrot.core.events.lifecycle.events.invoke

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/core/events/lifecycle/events/invoke.py)

Invocation lifecycle events.

FEAT-176 — Lifecycle Events System.

Covers: before/after/failed agent invocations (ask, ask_stream, conversation).

## Class `AfterInvokeEvent`

Emitted after a successful agent invocation completes.

NOT emitted when the invocation fails (InvokeFailedEvent is used instead).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` |  |
| `method` | `str` | `''` |  |
| `duration_ms` | `float` | `0.0` |  |
| `input_tokens` | `Optional[int]` | `None` |  |
| `output_tokens` | `Optional[int]` | `None` |  |
| `tenant` | `Optional[str]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `question` | `Optional[str]` | `None` |  |
| `response` | `Optional[str]` | `None` |  |
| `turn_id` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` | Name of the invoking agent. |
| `method` | `str` | `''` | The method that was called. |
| `duration_ms` | `float` | `0.0` | Wall-clock time in milliseconds. |
| `input_tokens` | `Optional[int]` | `None` | Input token count (if available from the LLM response). |
| `output_tokens` | `Optional[int]` | `None` | Output token count (if available from the LLM response). |
| `tenant` | `Optional[str]` | `None` | Optional server-resolved tenant identifier. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for usage attribution. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for correlation. |
| `question` | `Optional[str]` | `None` | Full question of the turn (FEAT-971); in-process only. |
| `response` | `Optional[str]` | `None` | Persisted answer text, None for structured-only output (FEAT-971); in-process only. |
| `turn_id` | `Optional[str]` | `None` | Turn identifier, equal to the persisted turn's id (FEAT-971). |

## Class `BeforeInvokeEvent`

Emitted just before an agent invocation begins.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` |  |
| `method` | `str` | `''` |  |
| `question` | `str` | `''` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` | Name of the invoking agent. |
| `method` | `str` | `''` | The method being called (``"ask"``, ``"ask_stream"``, ``"conversation"``). |
| `question` | `str` | `''` | The user's input question (may be truncated for safety). |
| `user_id` | `Optional[str]` | `None` | Optional user identifier. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier. |

## Attribute `INVOKE_CONTENT_EVENTS`

Type: `tuple[type, ...]`

## Attribute `INVOKE_CONTENT_FIELDS`

Type: `frozenset[str]`

## Class `InvokeFailedEvent`

Emitted when an agent invocation raises an unhandled exception.

AfterInvokeEvent is NOT emitted when this event fires.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` |  |
| `method` | `str` | `''` |  |
| `duration_ms` | `float` | `0.0` |  |
| `error_type` | `str` | `''` |  |
| `error_message` | `str` | `''` |  |
| `tenant` | `Optional[str]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `question` | `Optional[str]` | `None` |  |
| `turn_id` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` | Name of the invoking agent. |
| `method` | `str` | `''` | The method that was called. |
| `duration_ms` | `float` | `0.0` | Wall-clock time in milliseconds until failure. |
| `error_type` | `str` | `''` | ``type(exc).__name__`` of the exception. |
| `error_message` | `str` | `''` | String representation of the exception. |
| `tenant` | `Optional[str]` | `None` | Optional server-resolved tenant identifier. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for usage attribution. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for correlation. |
| `question` | `Optional[str]` | `None` | Full question of the failed turn (FEAT-971); in-process only. |
| `turn_id` | `Optional[str]` | `None` | Turn identifier when assigned before the failure, else None (FEAT-971). |
