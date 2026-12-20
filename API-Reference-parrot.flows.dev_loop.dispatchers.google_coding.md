# parrot.flows.dev_loop.dispatchers.google_coding

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/google_coding.py)

GoogleCodingDispatcher — orchestration glue between AgentsFlow and the
Google Antigravity CLI console (``agy``) in headless mode.

Mirrors the public ``dispatch`` contract of :class:`ClaudeCodeDispatcher`,
:class:`CodexCodeDispatcher`, and :class:`GeminiCodeDispatcher` so
Development can choose Antigravity as a coding-agent backend without
changing the dev-loop graph.

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Class `AgyToolStep`

One agy ``step_update`` tool step (``step_type: "tool"``, agy >= 1.5.8).

A tool call arrives twice with the same ``step_index``: ``ACTIVE`` (name and
parameters only), then ``DONE`` (adds ``tool_info.output`` when the tool ran;
a command agy refused has no output).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `step_index` | `Optional[int]` | `None` | The step index shared by the ``ACTIVE`` and ``DONE`` updates. |
| `state` | `str` | `''` | The step state as agy sent it (``"ACTIVE"`` / ``"DONE"`` observed). |
| `name` | `str` | `''` | The tool name, e.g. ``run_command`` or ``read_file``. |
| `parameters` | `Dict[str, Any]` |  | The tool parameters as agy sent them (``CommandLine``, ``Path``, ...). |
| `output` | `Optional[str]` | `None` | ``tool_info.output``; ``None`` when absent. |
| `exit_code` | `Optional[int]` | `None` | Parsed from ``Command exited with code N.`` in ``output``; ``None`` when the output carries no exit code. |
| `command_output` | `Optional[str]` | `None` | The text after ``Command output:`` in ``output``, stripped; ``None`` when the marker is absent. Locale-dependent. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `command` | `Optional[str]` | The ``run_command`` command line, or ``None`` for any other tool. |
| `done` | `bool` | Whether this is the step's terminal ``DONE`` update. |
| `is_error` | `Optional[bool]` | ``True`` for a non-zero exit code, ``None`` when no exit code was reported. |

## Alias `AgyUsageCodec`

Re-exported from [`parrot.flows.dev_loop.dispatchers.agy_usage.AgyUsageCodec`](API-Reference-parrot.flows.dev_loop.dispatchers.agy_usage).

## Alias `AttemptTelemetry`

Re-exported from [`parrot.flows.dev_loop.models.telemetry.AttemptTelemetry`](API-Reference-parrot.flows.dev_loop.models.telemetry).

## Alias `CONVENTIONS_PREAMBLE`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.CONVENTIONS_PREAMBLE`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `ClaudeCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.ClaudeCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `CodexCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.CodexCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `CommandOutcome`

Re-exported from [`parrot.knowledge.wiki.experience.models.CommandOutcome`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `DispatchEvent`

Re-exported from [`parrot.flows.dev_loop.models.DispatchEvent`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchExecutionError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.DispatchLabels`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchOutputValidationError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchOutputValidationError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `ExperienceInterceptor`

Re-exported from [`parrot.flows.dev_loop.experience.ExperienceInterceptor`](API-Reference-parrot.flows.dev_loop.experience).

## Alias `GeminiCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.GeminiCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `GeminiCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.gemini.GeminiCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.gemini).

## Alias `GoogleCodingDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.GoogleCodingDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Class `GoogleCodingDispatcher`

Thin orchestration class over ``agy --print ... --output-format stream-json``.

The class mirrors the public ``dispatch`` contract of
:class:`ClaudeCodeDispatcher`, :class:`CodexCodeDispatcher`, and
:class:`GeminiCodeDispatcher` so Development can choose a Google
Antigravity CLI console in headless mode as a coding-agent backend
without changing the dev-loop graph.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  |  |
| `redis_url` | `str` |  |  |
| `stream_ttl_seconds` | `int` |  |  |
| `agy_bin` | `str` | `'agy'` |  |

### Method `GoogleCodingDispatcher.dispatch`

Dispatch a single agy CLI session and return its parsed output.

`dispatch(*, brief: BaseModel, profile: Any, output_model: Type[T], run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, labels: Optional[DispatchLabels] = None) -> T`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `profile` | `Any` |  |  |
| `output_model` | `Type[T]` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `T`

### Method `GoogleCodingDispatcher.set_event_registry_resolver`

Wire a ``run_id -> EventRegistry`` lookup for harvested usage.

`set_event_registry_resolver(resolver: Callable[[str], Optional[Any]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `Callable[[str], Optional[Any]]` |  |  |

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `T`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.T`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Alias `agy_exit_code`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.agy_exit_code`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `bind_labels`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.bind_labels`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `conf`

Re-exported from [`parrot.conf`](API-Reference-parrot).

## Alias `load_project_conventions`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.load_project_conventions`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `load_subagent_definition`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.load_subagent_definition`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `normalize_payload`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.normalize_payload`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Function `parse_agy_tool_step`

Parse one agy ``step_update`` payload into an :class:`AgyToolStep`.

Shared by the dispatcher's event mapping and by any consumer of agy
stream-json command outcomes. Never raises.

`parse_agy_tool_step(step_update: Any) -> Optional[AgyToolStep]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_update` | `Any` |  | The ``event["step_update"]`` value of an agy stream-json event. |

Returns: `Optional[AgyToolStep]` — The parsed step when ``step_update`` is a dict with ``step_type == "tool"``; ``None`` for any other step or an unparseable payload.

## Alias `redact`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.redact`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `summarize_tool_input`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.summarize_tool_input`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `usage_attribution`

Re-exported from [`parrot.observability.context.usage_attribution`](API-Reference-parrot.observability.context).
