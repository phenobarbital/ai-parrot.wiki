# parrot.flows.dev_loop.dispatchers.codex

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/codex.py)

CodexCodeDispatcher — orchestration glue between AgentsFlow and Codex CLI.

Mirrors the public ``dispatch`` contract of :class:`ClaudeCodeDispatcher`
so Development can choose a coding-agent backend without changing the
dev-loop graph. Shells out to ``codex exec --json`` and streams its
stdout events the same way the Claude dispatcher streams SDK events.

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `CONVENTIONS_PREAMBLE`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.CONVENTIONS_PREAMBLE`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `CodexAdversarialReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.CodexAdversarialReviewProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `CodexCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.CodexCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Class `CodexCodeDispatcher`

Thin orchestration class over ``codex exec --json``.

The class mirrors the public ``dispatch`` contract of
:class:`ClaudeCodeDispatcher` so Development can choose a coding-agent
backend without changing the dev-loop graph.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  |  |
| `redis_url` | `str` |  |  |
| `stream_ttl_seconds` | `int` |  |  |
| `codex_bin` | `str` | `'codex'` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `event_registry_resolver` | `Optional[Callable[[str], Optional[Any]]]` | Return the wired ``run_id -> EventRegistry`` lookup, if any. |

### Method `CodexCodeDispatcher.set_event_registry_resolver`

Wire a ``run_id -> EventRegistry`` lookup for harvested usage.

`set_event_registry_resolver(resolver: Callable[[str], Optional[Any]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `Callable[[str], Optional[Any]]` |  |  |

### Method `CodexCodeDispatcher.dispatch`

Dispatch a single Codex CLI session and return parsed output.

`dispatch(*, brief: BaseModel, profile: CodexCodeDispatchProfile, output_model: Type[T], run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, labels: Optional[DispatchLabels] = None) -> T`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `profile` | `CodexCodeDispatchProfile` |  |  |
| `output_model` | `Type[T]` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `T`

## Alias `CodexUsageCodec`

Re-exported from [`parrot.flows.dev_loop.dispatchers.codex_usage.CodexUsageCodec`](API-Reference-parrot.flows.dev_loop.dispatchers.codex_usage).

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

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `T`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.T`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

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

## Alias `observation_digest`

Re-exported from [`parrot.knowledge.wiki.experience.transitions.observation_digest`](API-Reference-parrot.knowledge.wiki.experience.transitions).

## Alias `redact`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.redact`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `summarize_tool_input`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.summarize_tool_input`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `usage_attribution`

Re-exported from [`parrot.observability.context.usage_attribution`](API-Reference-parrot.observability.context).
