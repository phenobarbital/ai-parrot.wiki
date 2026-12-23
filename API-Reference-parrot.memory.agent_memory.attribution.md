# parrot.memory.agent_memory.attribution

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/agent_memory/attribution.py)

Admit only runtime-observed evidence for actually delivered memory versions.

## Alias `ChatStorageEvidenceRef`

Re-exported from [`parrot.memory.agent_memory.models.ChatStorageEvidenceRef`](API-Reference-parrot.memory.agent_memory.models).

## Alias `MemoryCitation`

Re-exported from [`parrot.memory.dynamics.models.MemoryCitation`](API-Reference-parrot.memory.dynamics.models).

## Alias `MemoryEvent`

Re-exported from [`parrot.memory.agent_memory.models.MemoryEvent`](API-Reference-parrot.memory.agent_memory.models).

## Alias `MemoryExposure`

Re-exported from [`parrot.memory.dynamics.models.MemoryExposure`](API-Reference-parrot.memory.dynamics.models).

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Alias `ReviewSignal`

Re-exported from [`parrot.memory.dynamics.models.ReviewSignal`](API-Reference-parrot.memory.dynamics.models).

## Class `ToolAttempt`

Describe one tool body that actually ran at the manager boundary.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `call_id` | `str` |  |  |
| `terminal` | `Literal['returned', 'raised', 'cancelled']` |  |  |
| `observed_at` | `datetime` |  |  |
| `first_attempt` | `bool` |  |  |
| `correction_count` | `int` |  |  |
| `exception_class` | `str \| None` | `None` |  |
| `exception_message` | `str \| None` | `None` |  |
| `returned` | `Any` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `call_id` | `str` |  |  |
| `terminal` | `Literal['returned', 'raised', 'cancelled']` |  |  |
| `observed_at` | `datetime` |  |  |
| `first_attempt` | `bool` |  |  |
| `correction_count` | `int` |  |  |
| `exception_class` | `str \| None` | `None` |  |
| `exception_message` | `str \| None` | `None` |  |
| `returned` | `Any` | `None` |  |

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Function `bind_tool_event_capture`

Start an isolated tool-attempt buffer for one agent invocation.

`bind_tool_event_capture(scope: MemoryRequestScope, manager: Any | None) -> Token`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `MemoryRequestScope` |  |  |
| `manager` | `Any \| None` |  |  |

Returns: `Token`

## Function `build_tool_signal`

Translate one runtime-observed attempt into the accepted evidence schema.

`build_tool_signal(attempt: ToolAttempt, *, scope: MemoryRequestScope, evidence_ref: str) -> ReviewSignal | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt` | `ToolAttempt` |  |  |
| `scope` | `MemoryRequestScope` |  |  |
| `evidence_ref` | `str` |  |  |

Returns: `ReviewSignal | None`

## Function `capture_tool_attempt`

Build and buffer one record for a body that actually executed.

`capture_tool_attempt(tool_name: str, *, terminal: Literal['returned', 'raised', 'cancelled'], returned: Any = None, exception: BaseException | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `terminal` | `Literal['returned', 'raised', 'cancelled']` |  |  |
| `returned` | `Any` | `None` |  |
| `exception` | `BaseException \| None` | `None` |  |

## Alias `current_memory_exposure`

Re-exported from [`parrot.memory.agent_memory.runtime.current_memory_exposure`](API-Reference-parrot.memory.agent_memory.runtime).

## Function `flush_tool_events`

Admit buffered attempts only after the provider produced a completed response.

`flush_tool_events() -> None`

## Attribute `logger`

## Function `note_memory_exposure`

Associate the final packed manifest with the current invocation capture.

`note_memory_exposure(exposure_id: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exposure_id` | `str \| None` |  |  |

## Function `record_tool_event`

Record an actual execution attempt once for post-provider admission.

`record_tool_event(event: MemoryEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `MemoryEvent` |  |  |

## Function `reset_tool_event_capture`

Drop invocation-local attempts and invalidate unfinished exposure manifests.

`reset_tool_event_capture(token: Token) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `Token` |  |  |

## Function `tool_error_signature`

Return the normalized failure signature a runtime review signal carries for this attempt.

The tool-episode recorder stores a digest of this same value on a text-redacted episode, so both sides of a
review derive it in one place (issue:c7ba5f8de8ab).

`tool_error_signature(attempt: ToolAttempt) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt` | `ToolAttempt` |  | One runtime-observed tool attempt. |

Returns: `str | None` — The signature of a raised attempt or an explicit ``ToolResult`` failure; ``None`` for a cancelled attempt or a returned value that set no failure field.

## Function `validate_citation`

Reject cross-scope and non-delivered references before outcome admission.

`validate_citation(citation: MemoryCitation, exposure: MemoryExposure, *, scope: MemoryRequestScope) -> MemoryCitation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `citation` | `MemoryCitation` |  |  |
| `exposure` | `MemoryExposure` |  |  |
| `scope` | `MemoryRequestScope` |  |  |

Returns: `MemoryCitation`

## Alias `visible_to_scope`

Re-exported from [`parrot.memory.episodic.visibility.visible_to_scope`](API-Reference-parrot.memory.episodic.visibility).
