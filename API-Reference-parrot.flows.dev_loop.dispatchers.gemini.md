# parrot.flows.dev_loop.dispatchers.gemini

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/gemini.py)

GeminiCodeDispatcher — orchestration glue between AgentsFlow and Gemini CLI.

Mirrors the public ``dispatch`` contract of :class:`ClaudeCodeDispatcher`
and :class:`CodexCodeDispatcher` so Development can choose the Google
Gemini Agent (headless CLI, ``--output-format stream-json``) as a
coding-agent backend without changing the dev-loop graph.

## Alias `ClaudeCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.ClaudeCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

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

## Class `GeminiCodeDispatcher`

Thin orchestration class over ``gemini --output-format stream-json``.

The class mirrors the public ``dispatch`` contract of
:class:`ClaudeCodeDispatcher` and :class:`CodexCodeDispatcher` so
Development can choose a coding-agent backend without changing the
dev-loop graph.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  |  |
| `redis_url` | `str` |  |  |
| `stream_ttl_seconds` | `int` |  |  |
| `gemini_bin` | `str` | `'gemini'` |  |

### Method `GeminiCodeDispatcher.dispatch`

Dispatch a single Gemini CLI session and return its parsed output.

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

## Alias `load_subagent_definition`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.load_subagent_definition`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `normalize_payload`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.normalize_payload`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `redact`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.redact`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `summarize_tool_input`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.summarize_tool_input`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).
