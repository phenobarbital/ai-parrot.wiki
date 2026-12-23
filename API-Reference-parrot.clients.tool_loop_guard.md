# parrot.clients.tool_loop_guard

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/clients/tool_loop_guard.py)

Per-request tool-loop spiral guards shared by every LLM client (FEAT-1013).

Pure, synchronous state machine: classifies tool outcomes, refuses exact repeats of failed or empty calls,
exhausts a tool after N consecutive failures and tells a client when every call of a round was refused.
Never import ``parrot.clients.base`` here: ``base`` imports this module.

## Class `ToolEfficiencyPolicy`

Validated, immutable tool-efficiency settings (FEAT-1036). Invalid settings fail at configuration time.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `Literal['fast', 'balanced', 'thorough']` | `'balanced'` |  |
| `max_tool_rounds` | `Optional[int]` | `None` |  |
| `prefer_specialized_tools` | `bool` | `True` |  |

## Class `ToolGuardDecision`

Immutable per-tool-call guard verdict.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `is_error` | `bool` |  |  |
| `is_empty` | `bool` |  |  |
| `duplicate_blocked` | `bool` |  |  |
| `consecutive_failures` | `int` |  |  |
| `exhausted` | `bool` |  |  |
| `reason` | `str` |  |  |
| `call_signature` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `is_error` | `bool` |  |  |
| `is_empty` | `bool` |  |  |
| `duplicate_blocked` | `bool` |  |  |
| `consecutive_failures` | `int` |  |  |
| `exhausted` | `bool` |  |  |
| `reason` | `str` |  |  |
| `call_signature` | `str` | `''` |  |

## Class `ToolLoopGuard`

Per-request stateful tool-loop spiral guard (one instance per ``ask()`` / ``ask_stream()`` call).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[ToolLoopGuardConfig]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enabled` | `bool` | Return ``True`` when the config is enabled and the guard was not suspended. |
| `has_efficiency` | `bool` | Return ``True`` when request-local efficiency state is attached (whatever ``enabled`` says). |
| `config` | `ToolLoopGuardConfig` | Return the active ``ToolLoopGuardConfig``. |

### Method `ToolLoopGuard.suspend`

Turn this instance into a no-op for the rest of the request (computer-use loops).

`suspend() -> None`

### Method `ToolLoopGuard.check_blocked`

Return an in-band refusal dict when the call must not run, else ``None`` (see Implementation Notes).

`check_blocked(tool_name: str, args: Mapping[str, Any]) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `args` | `Mapping[str, Any]` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `ToolLoopGuard.record_outcome`

Update streak, failure cache and exhaustion for one call; append the decision to the current round.

A neutral outcome (``authorization_required``) is recorded in the round but neither caches the signature nor
changes the tool's consecutive-failure streak.

`record_outcome(tool_name: str, args: Mapping[str, Any], result: Any, *, was_blocked: bool = False) -> ToolGuardDecision`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `args` | `Mapping[str, Any]` |  |  |
| `result` | `Any` |  |  |
| `was_blocked` | `bool` | `False` |  |

Returns: `ToolGuardDecision`

### Method `ToolLoopGuard.drain_round_decisions`

Return the decisions recorded since the last drain and start a new round.

`drain_round_decisions() -> List[ToolGuardDecision]`

Returns: `List[ToolGuardDecision]`

### Method `ToolLoopGuard.should_halt_tools`

Return ``True`` when every decision of a non-empty round was refused or exhausted.

`should_halt_tools(round_decisions: Sequence[ToolGuardDecision]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `round_decisions` | `Sequence[ToolGuardDecision]` |  |  |

Returns: `bool`

### Method `ToolLoopGuard.attach_efficiency`

Attach request-local efficiency state; ``max_rounds`` is already the minimum of every ceiling.

`attach_efficiency(policy: ToolEfficiencyPolicy, *, max_rounds: int, coverage: Optional[Callable[[Sequence[Tuple[Any, ToolResult]]], bool]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `ToolEfficiencyPolicy` |  |  |
| `max_rounds` | `int` |  |  |
| `coverage` | `Optional[Callable[[Sequence[Tuple[Any, ToolResult]]], bool]]` |  |  |

### Method `ToolLoopGuard.memo_get`

Return a deep copy of a stored successful read, or ``None`` (no state, disabled, or miss).

`memo_get(key: str) -> Optional[ToolResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |

Returns: `Optional[ToolResult]`

### Method `ToolLoopGuard.memo_put`

Store a qualifying result; return ``False`` when it is not stored (unsafe, oversized or unserializable).

`memo_put(key: str, result: ToolResult) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `result` | `ToolResult` |  |  |

Returns: `bool`

### Method `ToolLoopGuard.memo_invalidate`

Drop every stored read (a mutation, manifest or scope change happened).

`memo_invalidate() -> None`

### Method `ToolLoopGuard.record_round_result`

Record one dispatch of the current round; a non-ToolResult is recorded as untrusted (``None``).

`record_round_result(tool: Any, result: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `Any` |  |  |
| `result` | `Any` |  |  |

### Method `ToolLoopGuard.close_efficiency_round`

Return ``(complete, pending_required)`` for the round just executed and start a new round.

``expected`` is the number of calls the model requested this round. A call that never reached the
recording point (refused, blocked, raised or unknown) leaves fewer records than ``expected``: that
is a partial round and is never complete.

`close_efficiency_round(expected: Optional[int] = None) -> Tuple[bool, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expected` | `Optional[int]` | `None` |  |

Returns: `Tuple[bool, bool]`

### Method `ToolLoopGuard.final_round_verdict`

Verdict for the request's last round: close pending records, else reuse the last closed verdict.

`final_round_verdict() -> Tuple[bool, bool]`

Returns: `Tuple[bool, bool]`

### Method `ToolLoopGuard.should_synthesize`

Return ``True`` when tools must be disabled for one final synthesis generation.

Honors stricter ceilings and pending actions. Never converts a refusal or a pending approval into success.

`should_synthesize(*, round_number: int, complete: bool, pending_required: bool) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `round_number` | `int` |  |  |
| `complete` | `bool` |  |  |
| `pending_required` | `bool` |  |  |

Returns: `bool`

### Method `ToolLoopGuard.build_loop_note`

Build the in-band ``loop_note`` for a dict tool-response payload, or ``None`` when no nudge applies.

Returns ``None`` only when ``iteration < config.nudge_from_iteration`` and ``decision`` is ``None`` or
carries no failure (``is_error``, ``is_empty``, ``duplicate_blocked``, ``exhausted`` all false).
Escalates to the urgent wording when ``max_iterations - iteration <= 1`` or the decision is
``exhausted`` / ``duplicate_blocked``. The ``data_variable`` sentence is appended only when
``include_data_variable_hint=True``; ``config.extra_loop_hint`` is appended whenever it is set.

`build_loop_note(iteration: int, max_iterations: int, decision: Optional[ToolGuardDecision] = None, *, include_data_variable_hint: bool = False) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `iteration` | `int` |  |  |
| `max_iterations` | `int` |  |  |
| `decision` | `Optional[ToolGuardDecision]` | `None` |  |
| `include_data_variable_hint` | `bool` | `False` |  |

Returns: `Optional[str]`

### Method `ToolLoopGuard.build_forced_synthesis_prompt`

Return the tool-free final synthesis prompt shared by ``ask()`` and ``ask_stream()``.

`build_forced_synthesis_prompt(*, reason: Literal['max_iterations', 'spiral_guard'] = 'max_iterations', include_data_variable_hint: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `Literal['max_iterations', 'spiral_guard']` | `'max_iterations'` |  |
| `include_data_variable_hint` | `bool` | `False` |  |

Returns: `str`

## Class `ToolLoopGuardConfig`

Validated configuration for per-request tool-loop guards (``extra="forbid"``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | Master toggle for tool-loop spiral guards. |
| `dedup_identical_failures` | `bool` | `True` | Block re-execution of identical (tool_name, args) calls that failed or were empty. |
| `max_consecutive_tool_failures` | `int` | `5` | Consecutive error/empty outcomes on one tool before it is exhausted. |
| `force_synthesis_on_spiral` | `bool` | `True` | Disable tool calls when every call of a round is blocked or exhausted. |
| `nudge_from_iteration` | `int` | `2` | 1-based tool round from which the budget loop_note is attached. |
| `extra_loop_hint` | `Optional[str]` | `None` | Domain-specific suffix for notes and prompts. |

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Function `active_efficiency_guard`

Return the guard of the current dispatch only when it carries enabled efficiency state.

`active_efficiency_guard() -> Optional[ToolLoopGuard]`

Returns: `Optional[ToolLoopGuard]`

## Function `bind_active_guard`

Expose ``guard`` to ToolManager for one dispatch; return the reset token.

`bind_active_guard(guard: Optional[ToolLoopGuard]) -> Token`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `guard` | `Optional[ToolLoopGuard]` |  |  |

Returns: `Token`

## Function `canonical_call_signature`

Return a deterministic key for ``(tool_name, args)``; nested key order never changes it.

`canonical_call_signature(tool_name: str, args: Mapping[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `args` | `Mapping[str, Any]` |  |  |

Returns: `str`

## Function `classify_tool_outcome`

Classify a raw tool result as ``(is_error, is_empty, reason)``.

Error: an ``Exception``, ``ToolResult(status="error")`` or a dict with a truthy ``error``.
Neutral: a ``ToolResult`` whose status is in ``_NEUTRAL_TOOL_STATUSES`` (``authorization_required``) returns
``(False, False, <status>)`` without looking at ``.result``.
``ToolResult`` with any other status is unwrapped to ``.result`` before the empty checks.
Empty: ``None``, a whitespace-only ``str``, an empty ``list``/``dict``/``tuple``, or a dict envelope where at
least one of ``_COLLECTION_KEYS`` / ``total`` is present, every present collection key is empty and ``total``
(when present) is ``0``. Anything else is ``(False, False, "ok")``.

`classify_tool_outcome(result: Any) -> Tuple[bool, bool, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |

Returns: `Tuple[bool, bool, str]`

## Function `reset_active_guard`

Restore the previous active guard; tolerate a token from another context.

`reset_active_guard(token: Token) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `Token` |  |  |

## Function `take_round_decision`

Return the round decision recorded for one call, matched on its canonical signature.

Parallel calls finish (and are recorded) in completion order, so a provider loop cannot pair decisions with its
calls by position or by tool name alone. The first decision whose ``call_signature`` equals
``canonical_call_signature(tool_name, args)`` is removed from ``pending`` and returned, so two identical calls
consume one decision each.

`take_round_decision(pending: List[ToolGuardDecision], tool_name: str, args: Any) -> Optional[ToolGuardDecision]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pending` | `List[ToolGuardDecision]` |  | The round's not-yet-matched decisions (a copy of ``drain_round_decisions()``); mutated in place. |
| `tool_name` | `str` |  | The real (unsanitized) tool name the call was dispatched under. |
| `args` | `Any` |  | The arguments the call was dispatched with. |

Returns: `Optional[ToolGuardDecision]` — The matched decision. Without an exact match (the gate recorded rewritten arguments) the latest decision for ``tool_name`` is returned and left in ``pending``; ``None`` when the tool has no decision this round.

## Function `tool_loop_guard_entry`

Bind one fresh ``ToolLoopGuard`` for the duration of a client ``ask()`` / ``ask_stream()`` call.

A coroutine is bound for its whole duration; an async generator around each ``__anext__()`` and
``aclose()``, never across a ``yield``. A guard already bound in the current context (nested call)
is reused, not reset. The wrapper is marked ``__tool_loop_guarded__ = True`` so it is never applied
twice. The owner methods (``bind_tool_loop_guard`` / ``reset_tool_loop_guard`` /
``_current_tool_loop_guard``) are provided by ``AbstractClient`` (TASK-6362); this adapter only calls
them through ``self`` and never imports ``parrot.clients.base``.

`tool_loop_guard_entry(method: Callable) -> Callable`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `Callable` |  |  |

Returns: `Callable`
