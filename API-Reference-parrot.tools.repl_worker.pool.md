# parrot.tools.repl_worker.pool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/repl_worker/pool.py)

Worker pool lifecycle: prewarm, TTL eviction, ceiling, crash restart (FEAT-380 Module 4).

``WorkerPool`` sits on top of ``WorkerHandle`` (TASK-1941) and owns
everything about *which* worker serves *which* session, and for how long:

- **Session mapping** (G7): one worker per ``session_id``.
- **Prewarm pool (v1, G4/AC10)**: ``WorkerConfig.prewarm_pool_size`` workers
  started in the background with pandas/numpy/matplotlib already imported,
  assigned on demand instead of paying the 1-3s import cost on a session's
  first call.
- **Concurrency ceiling** (AC12): ``max_workers`` if set, else
  ``max(4, cpu_count())`` capped at 16. At the ceiling, :meth:`acquire`
  raises :class:`WorkerPoolExhaustedError` immediately — no queueing.
- **Admission** (FEAT-1046): every worker holds one pool slot and one
  process-wide slot from before its spawn until its exit is confirmed.
- **Idle TTL** (AC12): a session's worker idle longer than
  ``idle_ttl_seconds`` is killed and unmapped; a later ``acquire`` for that
  session spawns fresh (the namespace is intentionally gone). Once the pool
  holds no session and has been unused for that long, its prewarmed spares
  are killed too; the next `acquire` tops them up again. A borrowed worker
  (acquired, not yet released) is never evicted.
- **Crash restart**: a session whose worker died gets a fresh one on its
  next ``acquire`` — the *interrupted* call's namespace-loss error was
  already reported by ``WorkerHandle.execute()`` at the time of the crash;
  this class's job is to make the session usable again, not to resurface
  that error a second time.
- **Orphan reaping** (AC12): :meth:`shutdown` kills every worker (bound and
  prewarmed) — zero live workers survive a clean host shutdown on any
  platform. `PR_SET_PDEATHSIG` (Linux-only, applied worker-side in
  ``worker.py``) is the portable backstop for an UNCLEAN host death.

## Alias `ReplWorkerBudget`

Re-exported from [`parrot.tools.repl_worker.registry.ReplWorkerBudget`](API-Reference-parrot.tools.repl_worker.registry).

## Alias `WorkerBootstrapError`

Re-exported from [`parrot.tools.repl_worker.handle.WorkerBootstrapError`](API-Reference-parrot.tools.repl_worker.handle).

## Alias `WorkerConfig`

Re-exported from [`parrot.tools.repl_worker.protocol.WorkerConfig`](API-Reference-parrot.tools.repl_worker.protocol).

## Alias `WorkerHandle`

Re-exported from [`parrot.tools.repl_worker.handle.WorkerHandle`](API-Reference-parrot.tools.repl_worker.handle).

## Class `WorkerPool`

Prewarmed pool + lifecycle (TTL eviction, ceiling, orphan reaping).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[WorkerConfig]` | `None` | Resource-limit / lifecycle configuration shared by every worker this pool spawns. Defaults to ``WorkerConfig()``. |
| `output_dir` | `Optional[str]` | `None` | Shared output directory for plots/reports, passed to every spawned :class:`WorkerHandle`. |
| `repl_kwargs` | `Optional[dict[str, Any]]` | `None` | Extra ``PythonREPLTool`` constructor kwargs mirrored on every worker's internal instance (e.g. ``return_plot_as_base64``, TASK-1943). |
| `executor` | `Optional[concurrent.futures.Executor]` | `None` | Dedicated executor passed through to every :class:`WorkerHandle` this pool spawns (code-review fix, AC1). When ``None`` (default), each spawned handle creates its own small self-owned executor instead — either way, no worker's blocking I/O ever touches the event loop's shared default executor. Pass ``PythonREPLTool._repl_executor`` here to route an entire session's worker I/O through one specific dedicated pool. |
| `clock` | `Callable[[], float]` | `time.monotonic` | Monotonic clock driving idle TTL and the restart window. Retirement deadlines always use ``time.monotonic()``, which is what :class:`WorkerHandle` compares them against. |

### Method `WorkerPool.memory_summary`

Aggregate memory telemetry across every live worker (spec §2).

`memory_summary() -> dict[str, int]`

Returns: `dict[str, int]` — ``{"workers": n, "rss_total": bytes, "host_available": bytes}`` — ``rss_total`` sums each live worker's last observed RSS sample (0 for a worker whose observer has no sample yet, e.g. still booting, or is ``"unavailable"``); ``host_available`` is the same cgroup-aware figure the reserve checks use.

### Method `WorkerPool.restart_count`

How many times ``session_id``'s worker restarted recently.

Observability only — nothing in the pool branches on this value.

`restart_count(session_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session to report on. |

Returns: `int` — Restarts within the last `_RESTART_WINDOW_S` seconds (0 if the session is unknown or has never restarted).

### Method `WorkerPool.acquire`

Return the live worker for ``session_id``, binding/spawning one if needed.

`acquire(session_id: str) -> WorkerHandle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | Caller-provided session key. One worker per session (G7) — the namespace of one session is never reachable from another. |

Returns: `WorkerHandle` — A live :class:`WorkerHandle` bound to ``session_id``.

Raises:

- `RuntimeError` — The pool has been shut down and admits no sessions.
- `WorkerPoolExhaustedError` — The concurrency ceiling is reached and
``session_id`` doesn't already have a live worker.

### Method `WorkerPool.retire_session`

Retire only the matching generation or defer until release. Propagate teardown errors.

`retire_session(session_id: str) -> Literal['retired', 'scheduled', 'no_worker']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session whose worker is retired. |

Returns: `Literal['retired', 'scheduled', 'no_worker']` — ``"retired"`` for an idle worker (exit confirmed), ``"scheduled"`` when it is borrowed (retired at the last release) and ``"no_worker"`` for an unknown session.

### Method `WorkerPool.release`

Return one borrow and reset the TTL clock of ``session_id``'s worker.

When this was the last borrow, a generation scheduled by
:meth:`retire_session` is detached and retired. Retirement failures are
logged, never raised: a release must not mask the operation's result.

`release(session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session releasing its worker back to idle. |

### Method `WorkerPool.shutdown`

Fence admission, retire healthy workers via EOF, escalate on deadline and join cleanup once.

Leaves zero live workers behind, on any platform (AC12). The first
call creates one retained cleanup task and every caller awaits it
through :func:`asyncio.shield`, so a cancelled caller — or a second
concurrent/repeated close — can never interrupt or duplicate the
sweep. The `_started = False` guard against in-flight top-ups stays:
a top-up cancelled mid-spawn observes it and kills its own worker
rather than resurrecting it into an already-closed pool.

`shutdown(*, deadline: Optional[float] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `deadline` | `Optional[float]` | `None` | Absolute ``time.monotonic()`` drain deadline already running for the caller; defaults to a full budget from now. Only the first call's deadline applies. |

## Class `WorkerPoolExhaustedError`

Raised by :meth:`WorkerPool.acquire` when the worker ceiling is reached.

Per spec (AC12): the pool never queues past the ceiling — it rejects
immediately with a clear, catchable error naming the current limit.

## Attribute `logger`
