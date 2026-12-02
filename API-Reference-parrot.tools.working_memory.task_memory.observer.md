# parrot.tools.working_memory.task_memory.observer

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/tools/working_memory/task_memory/observer.py)

The single canonical invocation observer (FEAT-538, decision D5).

One observer wraps the manager's dispatch, and it is the only place tool
activity is captured. Everything downstream — the journal, and
``ConversationTurn.tool_invocations`` — derives from the *same*
:class:`InvocationRecord`, so the two can never disagree about what
happened.

Ordering is the whole design, and it is not negotiable:

``tool_started`` is persisted **after** authorization and **immediately
before** an actual execution attempt.
    Persisting it earlier would record starts for calls a guard was about
    to refuse. Persisting it later would let an external effect happen
    with no durable record that it might have.

The terminal result is persisted **before** success is reported.
    If the effect ran but the terminal write failed, the caller is told
    the outcome is *unknown* — never that it succeeded. Reporting success
    on an unpersisted terminal is what makes a crash indistinguishable
    from a clean run, and it is what invites an automatic retry of an
    effect that may already have happened.

Failure modes, made explicit (D8):

- **Durable mode.** If ``tool_started`` cannot be persisted, the call does
  not run: :class:`TaskMemoryUnavailable` is raised *before* dispatch.
  This is fail-closed on purpose — an untracked external effect is worse
  than a refused one.
- **Best-effort mode.** Only with an explicit opt-in. The call proceeds,
  but the result carries ``tracking_degraded`` so nobody mistakes it for
  tracked work.

Denials and unknown tools are classified as unsuccessful *dispatch*
outcomes with ``executed=False``. They never get a fictitious
``tool_started``, because no tool body ran.

Cancellation is recorded on a shielded, bounded path and then re-raised.
Swallowing a ``CancelledError`` to finish bookkeeping would turn a
cancelled call into a completed one.

Read-only commands — recall and the listing tools — are exempt: they
append nothing, so repeated reads cannot change a task's sequence or fill
its journal (AC10).

Fenced call ownership (Delivery B)
----------------------------------

When an ownership store is wired in, ``begin`` also claims per-call
ownership in Redis and ``finish`` re-checks it *before* writing the
terminal event. The claim is heartbeated for as long as the call runs, so
a legitimately slow call keeps it; the short append lease is unrelated
and is expected to lapse constantly.

If the claim is gone by the time the call returns, this process has been
fenced out: a reconciler already decided the outcome. The terminal event
is then **not** written, and the caller is told ``UNKNOWN``. Writing it
anyway would let a stale owner overwrite a newer decision, and reporting
success would invite retrying an external effect that a reconciler has
already recorded as unresolved.

Fencing applies only to a call that actually *took* ownership. If Redis
was unreachable at ``begin`` there is no claim to lose, so there is
nothing to be fenced out of, and behaviour is unchanged.

## Class `FencedCallError`

A terminal result arrived from an owner that had been fenced out.

Raised only by callers that ask for it; the observer's own path
returns an ``UNKNOWN`` outcome instead, because a fenced call is a
fact to report rather than an exception to unwind. Either way the
condition is **non-retryable**: the external effect may already have
happened, and a reconciler has already recorded that it might have.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `call_id` | `str` |  | The fenced attempt. |
| `detail` | `str` | `''` | Optional extra explanation. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `call_id` |  | The fenced attempt. |

## Class `InvocationObserver`

Captures every dispatch once, and journals it in the right order.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `TurnTaskSession` |  | The per-turn session that owns the declaration registry and mints call ids. |
| `append` | `Optional[AppendEvents]` | `None` | Callable that appends events to a task's journal. ``None`` disables journalling entirely — the collector still captures records for the conversation turn, which is what the disabled-but-observed configuration needs. |
| `mode` | `str` | `ObserverMode.DURABLE` | :data:`ObserverMode.DURABLE` (fail closed) or :data:`ObserverMode.BEST_EFFORT` (opt-in, reports degraded). |
| `read_only_tools` | `Optional[Set[str]]` | `None` | Tool names that must never append events. |
| `ownership` | `Optional[Any]` | `None` | Optional per-call ownership store (the association store). ``None`` disables fencing entirely, which is the Delivery A / single-process configuration. |
| `owner` | `Optional[str]` | `None` | This worker's identity. Defaults to the session's, so two processes are distinguishable without extra wiring. |
| `heartbeat_interval` | `Optional[float]` | `None` | Seconds between ownership renewals. Defaults to a third of the configured lease TTL, so two consecutive missed beats still do not expire a healthy call. |
| `ownership_ttl` | `Optional[int]` | `None` | TTL override for the ownership claim, in seconds. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `records` | `Sequence[InvocationRecord]` | Every record captured this turn, in dispatch order.  This is the single source for ``ConversationTurn.tool_invocations``: the enabled path **replaces** the legacy ``AIMessage.tool_calls`` conversion rather than appending to it, so an observed turn cannot end up with each call listed twice. |

### Method `InvocationObserver.is_read_only`

Whether a tool is exempt from journalling.

`is_read_only(tool_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  | The tool being dispatched. |

Returns: `bool` — ``True`` when observing it must append nothing.

### Method `InvocationObserver.begin`

Open an observation, persisting ``tool_started`` first.

Call this **after** every guard has passed and **immediately
before** the actual execution attempt.

`begin(tool_name: str, *, attempt: int = 1, parent_call_id: Optional[str] = None, **correlation: Any) -> ObservedCall`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  | The tool about to run. |
| `attempt` | `int` | `1` | 1-based physical attempt number. |
| `parent_call_id` | `Optional[str]` | `None` | Parent aggregate, for a nested plan call. |
| `**correlation` | `Any` | `{}` | Plan run/node/item/attempt and mapped-step correlation, forwarded to the session. |

Returns: `ObservedCall` — The open observation.

Raises:

- `TaskMemoryUnavailable` — In durable mode, when the start cannot
be persisted. Raised **before** the call runs, so no
untracked external effect occurs.

### Method `InvocationObserver.finish`

Close an observation, persisting the terminal event first.

The terminal event is written **before** the caller is told the
call succeeded. If the effect ran but this write fails, the
outcome is downgraded to ``unknown`` and marked degraded — never
reported as a success, and never as safe to retry.

`finish(call: ObservedCall, *, value: Any = None, exception: Optional[BaseException] = None, invocation: Any = None, artifact_receipts: Sequence[EvidenceRef] = ()) -> DispatchOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `call` | `ObservedCall` |  | The open observation. |
| `value` | `Any` | `None` | The dispatch's return value, when it returned. |
| `exception` | `Optional[BaseException]` | `None` | The exception it raised, when it raised. |
| `invocation` | `Any` | `None` | The canonical compaction ``ToolInvocation``. |
| `artifact_receipts` | `Sequence[EvidenceRef]` | `()` | Artifact versions this attempt produced. |

Returns: `DispatchOutcome` — The classified :class:`DispatchOutcome`, downgraded to ``unknown`` when its terminal event could not be persisted.

### Method `InvocationObserver.cancelled`

Record a cancellation, shielded and bounded, then let it propagate.

The caller re-raises. Swallowing a ``CancelledError`` to finish
bookkeeping would turn a cancelled call into a completed one, so
the recording is shielded and bounded rather than merely awaited.

`cancelled(call: ObservedCall) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `call` | `ObservedCall` |  | The open observation. |

### Method `InvocationObserver.not_executed`

Record a dispatch that never reached a tool body.

Unknown tools, guardrail and grant denials, and authorization
requirements all land here. They get **no** ``tool_started``: a
fictitious start would claim an execution that never occurred and
would make the journal's attempt counts wrong.

`not_executed(tool_name: str, *, value: Any = None, exception: Optional[BaseException] = None, attempt: int = 1) -> DispatchOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  | The tool that was refused. |
| `value` | `Any` | `None` | The early-return envelope, when there was one. |
| `exception` | `Optional[BaseException]` | `None` | The exception, when there was one. |
| `attempt` | `int` | `1` | The attempt number. |

Returns: `DispatchOutcome` — The classified outcome, always with ``executed=False``.

## Class `ObservedCall`

One in-flight observation.

Returned by :meth:`InvocationObserver.begin` and handed back to
:meth:`InvocationObserver.finish`. Holding the record here rather than
in a ContextVar is what lets a *nested* plan call keep its own
identity while its parent is still open.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `InvocationRecord` |  | The canonical record. |
| `degraded` | `bool` | `False` | Whether tracking is degraded for this call. |
| `journalled` | `bool` | `True` | Whether the start was persisted. |
| `owned` | `bool` | `False` | Whether a per-call ownership claim was taken. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `record` |  | The canonical invocation record. |
| `started_at` |  | Monotonic start, for the elapsed measurement. |
| `degraded` |  | Whether the start could not be persisted. |
| `journalled` |  | Whether a ``tool_started`` actually reached the journal. A terminal event is only meaningful if it did. |
| `owned` |  | Whether this process holds a per-call ownership claim. Only an owned call can be fenced out — a call that never took a claim has none to lose. |
| `heartbeat` | `Optional['asyncio.Task[None]']` | The background renewal task, when one is running. |
| `call_id` | `str` | This physical attempt's identity. |

### Method `ObservedCall.elapsed_ms`

Return the elapsed wall time in milliseconds.

`elapsed_ms() -> int`

Returns: `int`

## Class `ObserverMode`

How the observer behaves when the journal is unavailable.

## Attribute `READ_ONLY_TOOLS`

Type: `Set[str]`
