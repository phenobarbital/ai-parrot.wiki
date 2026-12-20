# parrot.e2e.supervisor

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/e2e/supervisor.py)

Own target subprocesses and bounded readiness/teardown (FEAT-581, M3).

Implements the spec §2 "Process Lifecycle and Worktree Isolation" contract for
:class:`E2ESupervisor`, the fixed interface from spec §2 "New Public Interfaces":

    class E2ESupervisor:
        async def start(self, target_id, config) -> RunState: ...
        async def request_stdio(self, run_id, payload) -> dict: ...
        async def stop(self, run_id) -> RunState: ...

Every started target runs in its own process group (``start_new_session=True``,
matching the existing :class:`parrot.mcp.obscura.ObscuraProcessManager`
pattern). Its :class:`parrot.e2e.models.ProcessIdentity` is captured and its
:class:`parrot.e2e.models.RunState` is persisted (spec §2's "registration")
*before* any readiness polling begins — the TASK-3517 research spike measured
this ordering is required, not incidental, for a watchdog to later reconcile a
supervisor crash during startup (``sdd/state/FEAT-581/research/lifecycle.md``
§1.1, §5 item 1).

Scope boundaries this module deliberately keeps:

- **Target adapters** (concrete ``mcp-toolkit``/``mcp-stdio``/``mcp-agent``/
  ``botmanager``/``ui``/``browser`` implementations, M4) are consumed only
  through the already-frozen :class:`parrot.e2e.targets.base.TargetAdapter`
  protocol (``prepare``/``ready``), resolved lazily via
  :func:`parrot.e2e.targets.get_target_adapter` (overridable via
  ``adapter_resolver`` for tests). This module never hardcodes a target kind.
- **stdio protocol readiness.** ``TargetAdapter.ready(state)`` only takes a
  :class:`RunState` — it cannot poll a pipe it has no handle to. Per spec §2's
  target table ("Supervisor retains pipes"), *this* module is the only thing
  holding a stdio target's pipes, so it treats "process alive past one full
  poll interval" as supervisor-level readiness for a ``stdio`` launch and
  leaves *protocol*-level readiness (``initialize``/``tools/list``/...) to the
  caller's own subsequent :meth:`E2ESupervisor.request_stdio` exchange — the
  concrete MCP wire content is an M4/M5 concern this task's Codebase Contract
  does not fix.
- **``RunState.endpoint``.** Neither ``TargetAdapter.prepare()`` (returns a
  :class:`~parrot.e2e.targets.base.LaunchSpec` with no endpoint field) nor
  ``ready()`` (returns only ``bool``) gives this module an HTTP endpoint to
  record. Population of that field is left to future (M4-adjacent) work; it
  is always persisted as ``None`` here, which is one of its two documented
  valid meanings ("None before readiness / for non-networked targets").
- **The watchdog (TASK-3528).** Every :meth:`start` spawns a separate
  :mod:`parrot.e2e.watchdog` process before its own target (spec §2: "The
  watchdog inherits the run manifest/control information before target
  spawn."), waits for its per-attempt target-identity acknowledgement before
  ever polling readiness, and keeps a background heartbeat running for the
  run's lifetime (:meth:`_heartbeat_loop`). Absolute-lease *extension* (the
  detached ``up`` CLI's job, spec §3 "M3" ``cli.py``/``runner.py`` — not this
  module's own file scope) is still not implemented here; the watchdog only
  ever enforces whatever lease :meth:`start` already recorded at
  registration. What this module implements is the *handshake surface* the
  watchdog reconciles against: an atomically-written, mode-0600
  :class:`RunState` per run, updated at every lifecycle transition
  (``starting`` → ``ready``/``failed`` → ``stopping`` → ``stopped``/
  ``failed``), plus a private per-run :class:`parrot.e2e.control.ControlServer`
  exposing ``status``/``stop``/``stdio`` operations so an out-of-process
  caller (the watchdog, or a future `down`/`status` CLI) can reach this same
  running supervisor without ever re-deriving pipe/process ownership from a
  bare PID.

## Attribute `AdapterResolver`

## Class `E2ESupervisor`

Own targets, subprocess probes, leases and bounded teardown for one run (spec §2/§3 "M3").

One instance may supervise several concurrently started targets (each its
own :class:`RunState`/``run_id``) within one worktree/owner. Every method
below only ever acts on a run this same instance started (or, for
:meth:`stop`, a run whose persisted identity it can independently
reauthorize) — never on a bare PID.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | The owning worktree root; must already exist. |
| `owner_id` | `str` |  | This supervisor's own stable identity, recorded on every :class:`RunState` it creates and checked before signaling any run (including one it did not itself start). |
| `feature_id` | `str` |  | The owning feature's stable ID, recorded on every :class:`RunState`. |
| `adapter_resolver` | `AdapterResolver` | `get_target_adapter` | Resolves a :class:`TargetConfig.kind` to its concrete :class:`TargetAdapter`. Defaults to the real lazy registry (:func:`parrot.e2e.targets.get_target_adapter`); tests inject a fake resolver. |
| `request_deadline_s` | `float` | `DEFAULT_REQUEST_DEADLINE_S` | Default per-request deadline for this run's private :class:`ControlServer`/stdio exchanges. |
| `logger` | `Optional[logging.Logger]` | `None` | Optional logger; defaults to a module-level logger. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `worktree` | `Path` | The canonical (resolved) worktree root this supervisor operates in. |

### Method `E2ESupervisor.start`

Start the target or raise a typed configuration/readiness error.

Spawns this run's separate watchdog process before the target itself
(spec §2), registers this target's :class:`ProcessIdentity` and
persists its initial :class:`RunState` (status ``starting``)
*before* polling for readiness, and blocks on the watchdog's
per-attempt target-identity acknowledgement before that polling
begins. Retries exactly once, within the original
``config.startup_timeout_s`` deadline, if the child exits early with
a verified port-collision signature (spec §2).

`start(target_id: str, config: TargetConfig) -> RunState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_id` | `str` |  | This target's stable key (used to build its run ID). |
| `config` | `TargetConfig` |  | The target's launch/readiness configuration. |

Returns: `RunState` — The final, persisted :class:`RunState` (status ``ready``).

Raises:

- `E2EConfigError` — If ``target_id`` is unsafe, or ``config.kind``
does not resolve to a known adapter.
- `E2EPrerequisiteError` — If the resolved adapter is unavailable, or
a required prerequisite for this target is missing.
- `E2ETargetError` — If the target fails to spawn, exits early
without a retryable port collision, or never becomes ready
within its startup deadline.
- `parrot.e2e.watchdog.WatchdogSpawnError` — If the separate watchdog
process cannot be spawned, or never acknowledges (a subclass
of :class:`E2ETargetError`).

### Method `E2ESupervisor.request_stdio`

Exchange one JSON-RPC request over supervisor-owned stdio pipes.

`request_stdio(run_id: str, payload: dict[str, JsonValue]) -> dict[str, JsonValue]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID; must be a locally owned, currently live ``stdio``-launched run. |
| `payload` | `dict[str, JsonValue]` |  | The JSON-RPC-shaped request object to forward verbatim. |

Returns: `dict[str, JsonValue]` — The parsed JSON object read from the target's stdout.

Raises:

- `E2EConfigError` — If ``run_id`` is unsafe, unknown to this
instance, or is not a ``stdio``-launched target.
- `E2ETargetError` — See :meth:`_StdioChannel.request`.

### Method `E2ESupervisor.stop`

Idempotently terminate owned processes and persist verified cleanup state.

TERM, wait up to :data:`_TERM_WAIT_S`, then KILL and bounded reaping
(spec §2). Revalidates process identity/ownership immediately before
*every* signal — a foreign, adopted or already-reused-PID run is
never signaled (spec §2), and an unresolved cleanup is persisted as
``failed``, never silently reported as ``stopped``.

`stop(run_id: str) -> RunState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID. |

Returns: `RunState` — The final, persisted :class:`RunState`.

Raises:

- `E2EConfigError` — If ``run_id`` is unsafe or has no persisted
:class:`RunState` in this worktree.
