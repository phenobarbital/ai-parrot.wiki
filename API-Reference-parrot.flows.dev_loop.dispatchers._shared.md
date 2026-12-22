# parrot.flows.dev_loop.dispatchers._shared

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/_shared.py)

Shared exceptions, protocol, and session-host dual-publish shim for the
dev-loop code-agent dispatchers (FEAT-129/322).

Split out of the former monolithic ``dispatcher.py`` so each LLM client's
dispatcher lives in its own module; every per-provider module in this
package imports ``_SESSION_HOST_CTX`` / ``_apply_to_session_host`` from
here to fold ``DispatchEvent``s into the run's ``SessionHost``.

## Class `DevLoopCodeDispatcher`

Shared dispatch contract consumed by dev-loop code-agent nodes.

### Method `DevLoopCodeDispatcher.dispatch`

Dispatch a code-agent run and return validated structured output.

`dispatch(*, brief: BaseModel, profile: BaseModel, output_model: Type[T], run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, labels: Optional[DispatchLabels] = None) -> T`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `profile` | `BaseModel` |  |  |
| `output_model` | `Type[T]` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `T`

## Alias `DispatchEvent`

Re-exported from [`parrot.flows.dev_loop.models.DispatchEvent`](API-Reference-parrot.flows.dev_loop.models).

## Class `DispatchExecutionError`

Raised when the Claude Code session fails before producing a result.

Wraps any exception raised by ``ClaudeAgentClient.ask_stream`` plus
misconfiguration errors caught before SDK invocation (e.g.
``cwd`` outside ``WORKTREE_BASE_PATH``).

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.DispatchLabels`](API-Reference-parrot.flows.dev_loop.models).

## Class `DispatchOutputValidationError`

Raised when the final ResultMessage payload fails to validate.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
| `raw_payload` | `str` | `''` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `raw_payload` |  | The concatenated assistant text that failed ``output_model.model_validate_json``. Surfaced so the audit log / failure handler can capture it verbatim. |

## Attribute `SUMMARY_MAX_CHARS`

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Attribute `T`

## Attribute `TEXT_MAX_CHARS`

## Attribute `TOOL_INPUT_MAX_CHARS`

## Alias `action_from_dispatch_event`

Re-exported from [`parrot.flows.dev_loop.session_state.action_from_dispatch_event`](API-Reference-parrot.flows.dev_loop.session_state).

## Function `bind_labels`

Bind labels for the duration of one ``dispatch()`` call.

Callers MUST reset the returned token in a ``finally:`` block, mirroring
the ``_SESSION_HOST_CTX.set(...)`` / ``.reset(token)`` discipline already
used for the session host.

`bind_labels(labels: Optional[DispatchLabels]) -> 'contextvars.Token'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `labels` | `Optional[DispatchLabels]` |  | The identity of the work this dispatch is doing, or ``None``. |

Returns: `'contextvars.Token'` — A ``contextvars.Token`` to pass to ``_DISPATCH_LABELS_CTX.reset()``.

## Alias `classify_delta_content`

Re-exported from [`parrot.flows.dev_loop.session_state.classify_delta_content`](API-Reference-parrot.flows.dev_loop.session_state).

## Function `current_labels`

Return the labels bound by the active ``dispatch()`` call, if any.

`current_labels() -> Optional[DispatchLabels]`

Returns: `Optional[DispatchLabels]` — The bound :class:`DispatchLabels`, or ``None`` when no dispatch has bound one (legacy callers, or callers that omit ``labels=``).

## Function `normalize_payload`

Return ``payload`` plus the guaranteed display keys and active labels.

`normalize_payload(kind: str, payload: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | The ``DispatchEvent.kind`` this payload belongs to. |
| `payload` | `Any` |  | The backend-specific payload dict (or any malformed value — this function is total). |

Returns: `Dict[str, Any]` — A new dict; the input is never mutated.

## Function `summarize_tool_input`

Compact one-line digest of a tool's arguments.

Recognises the common shapes (a Grep-style ``pattern``[+``path``], a
shell ``command``/``cmd``, a file ``file_path``/``path``/
``notebook_path``, a ``url``, a ``prompt``/``description``) and falls
back to ``"<first key>=<value>"``. Never raises.

`summarize_tool_input(tool_name: str, tool_input: Any, *, max_chars: int = TOOL_INPUT_MAX_CHARS) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  | The tool's name. Unused today beyond documenting intent; kept so a future per-tool digesting strategy has a hook. |
| `tool_input` | `Any` |  | A dict of tool arguments, a JSON-encoded string, or anything else. |
| `max_chars` | `int` | `TOOL_INPUT_MAX_CHARS` | Maximum length of the returned digest. |

Returns: `str` — A compact digest string, or ``""`` when the shape is not recognised.
