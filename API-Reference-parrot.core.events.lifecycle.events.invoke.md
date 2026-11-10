# parrot.core.events.lifecycle.events.invoke

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/core/events/lifecycle/events/invoke.py)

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
