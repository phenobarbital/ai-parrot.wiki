# parrot.flows.dev_loop.dispatchers.llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/llm.py)

LLMCodeDispatcher — local coding-agent loop for OpenAI-compatible clients.

CLI-backed dispatchers (Claude, Codex, Gemini) delegate filesystem and
command execution to their external runtime. This dispatcher keeps that
runtime in-process: the model drives a local tool loop (read/write/edit/
run_command) against ``cwd`` via any OpenAI-compatible ``AbstractClient``
resolved through :class:`parrot.clients.factory.LLMFactory`. Backend-
specific dispatchers (Grok, Z.ai, Moonshot) subclass this to reuse the
loop, Redis event streaming, cwd-safety guard, and output validation.

## Alias `AttemptTelemetry`

Re-exported from [`parrot.flows.dev_loop.models.telemetry.AttemptTelemetry`](API-Reference-parrot.flows.dev_loop.models.telemetry).

## Alias `BudgetRegistryFull`

Re-exported from [`parrot.core.exceptions.BudgetRegistryFull`](API-Reference-parrot.core.exceptions).

## Alias `CONVENTIONS_PREAMBLE`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.CONVENTIONS_PREAMBLE`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `ClaudeCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.claude.ClaudeCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.claude).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.basic.CompletionUsage`](API-Reference-parrot.models.basic).

## Alias `DispatchEvent`

Re-exported from [`parrot.flows.dev_loop.models.DispatchEvent`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchExecutionError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.DispatchLabels`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchOutputValidationError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchOutputValidationError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `EventRegistry`

Re-exported from [`parrot.core.events.lifecycle.EventRegistry`](API-Reference-parrot.core.events.lifecycle).

## Alias `ExperienceInterceptor`

Re-exported from [`parrot.flows.dev_loop.experience.ExperienceInterceptor`](API-Reference-parrot.flows.dev_loop.experience).

## Alias `GuardOutcome`

Re-exported from [`parrot.flows.dev_loop.test_scope.guard.GuardOutcome`](API-Reference-parrot.flows.dev_loop.test_scope.guard).

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Class `LLMCodeDispatcher`

Local coding-agent loop for OpenAI-compatible LLM clients.

CLI-backed dispatchers delegate filesystem and command execution to their
external runtime. This dispatcher keeps that runtime in-process: the model
receives a small OpenAI-style tool surface, every tool is cwd-confined, and
the final payload is validated against the requested Pydantic model.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  |  |
| `redis_url` | `str` |  |  |
| `stream_ttl_seconds` | `int` |  |  |
| `client_factory` | `Callable[..., Any]` | `LLMFactory.create` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `event_registry_resolver` | `Optional[Callable[[str], Optional['EventRegistry']]]` | The wired ``run_id -> EventRegistry`` lookup, if any.  Public so an owner that was handed ONE wired dispatcher can pass the same lookup on to dispatchers it did not build itself — the dev-agent pool's workers, which ``agent_builder.build_dispatcher`` constructs with no knowledge of the run. |

### Method `LLMCodeDispatcher.set_event_registry_resolver`

Wire a ``run_id -> EventRegistry`` lookup (FEAT-479 M5).

Called once by the owning :class:`DevLoopRunner` so
:meth:`_create_client` can inject the run's per-run registry into
every client it builds for that run, instead of letting the client
lazily self-create an isolated one (which would degrade delivery to
fire-and-forget — see spec §2 Exactness).

`set_event_registry_resolver(resolver: Callable[[str], Optional['EventRegistry']]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `Callable[[str], Optional['EventRegistry']]` |  | A callable returning the live :class:`EventRegistry` for a given ``run_id``, or ``None`` if that run has no tracked registry (e.g. never wired, or already closed). |

### Method `LLMCodeDispatcher.set_validation_runner`

Bind (or unbind with ``None``) the validation capability (FEAT-709).

The binding is stored in a ContextVar, so it applies to the calling
asyncio context and the dispatches awaited from it, never to other
concurrent dispatches served by this dispatcher.

`set_validation_runner(capability: Optional[ValidationCapability]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `capability` | `Optional[ValidationCapability]` |  | Object whose ``run(targets=...)`` returns a verdict dict. |

### Method `LLMCodeDispatcher.dispatch`

`dispatch(*, brief: BaseModel, profile: LLMCodeDispatchProfile, output_model: Type[T], run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, labels: Optional[DispatchLabels] = None) -> T`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `profile` | `LLMCodeDispatchProfile` |  |  |
| `output_model` | `Type[T]` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `T`

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `MAX_TURN_SERIES`

Re-exported from [`parrot.flows.dev_loop.models.telemetry.MAX_TURN_SERIES`](API-Reference-parrot.flows.dev_loop.models.telemetry).

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `T`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.T`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `TokenBudgetPolicy`

Re-exported from [`parrot.models.token_budget.TokenBudgetPolicy`](API-Reference-parrot.models.token_budget).

## Alias `TurnUsage`

Re-exported from [`parrot.flows.dev_loop.models.telemetry.TurnUsage`](API-Reference-parrot.flows.dev_loop.models.telemetry).

## Class `ValidationCapability`

Engine-injected task-tier validation runner (FEAT-709).

The dispatcher never imports the engine: the owner binds an object with
this shape through :meth:`LLMCodeDispatcher.set_validation_runner`.

### Method `ValidationCapability.run`

Run the task's validation and return a structured verdict dict.

`run(*, targets: Sequence[str]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `targets` | `Sequence[str]` |  |  |

Returns: `Dict[str, Any]`

## Alias `bind_labels`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.bind_labels`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `command_policy_error`

Re-exported from `parrot.flows.dev_loop.worktree_environment.command_policy_error`.

## Alias `conf`

Re-exported from [`parrot.conf`](API-Reference-parrot).

## Alias `get_default_registry`

Re-exported from [`parrot.clients.budget_scope.get_default_registry`](API-Reference-parrot.clients.budget_scope).

## Alias `guard_argv`

Re-exported from [`parrot.flows.dev_loop.test_scope.guard.guard_argv`](API-Reference-parrot.flows.dev_loop.test_scope.guard).

## Alias `load_project_conventions`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.load_project_conventions`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `load_subagent_definition`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.load_subagent_definition`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `normalize_payload`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.normalize_payload`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `protected_argv`

Re-exported from `parrot.flows.dev_loop.worktree_environment.protected_argv`.

## Alias `refuse_protected_write`

Re-exported from [`parrot.flows.dev_loop.protected_paths.refuse_protected_write`](API-Reference-parrot.flows.dev_loop.protected_paths).

## Alias `usage_attribution`

Re-exported from [`parrot.observability.context.usage_attribution`](API-Reference-parrot.observability.context).

## Alias `validate_write_path`

Re-exported from `parrot.flows.dev_loop.worktree_environment.validate_write_path`.
