# parrot.flows.dev_loop.dispatchers.google_coding

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/google_coding.py)

GoogleCodingDispatcher — orchestration glue between AgentsFlow and the
Google Antigravity CLI console (``agy``) in headless mode.

Mirrors the public ``dispatch`` contract of :class:`ClaudeCodeDispatcher`,
:class:`CodexCodeDispatcher`, and :class:`GeminiCodeDispatcher` so
Development can choose Antigravity as a coding-agent backend without
changing the dev-loop graph.

## Alias `CONVENTIONS_PREAMBLE`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.CONVENTIONS_PREAMBLE`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `ClaudeCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.ClaudeCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `CodexCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.CodexCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchEvent`

Re-exported from [`parrot.flows.dev_loop.models.DispatchEvent`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchExecutionError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.DispatchLabels`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchOutputValidationError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchOutputValidationError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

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

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `T`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.T`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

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

## Alias `summarize_tool_input`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.summarize_tool_input`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).
