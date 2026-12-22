# parrot.e2e.watchdog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/e2e/watchdog.py)

Separate watchdog process: heartbeat/lease enforcement and crash recovery (FEAT-581, M3).

Implements the spec §2 "Process Lifecycle and Worktree Isolation" contract this
task (TASK-3528) owns:

    A separate watchdog monitors supervisor identity and a 5-second heartbeat;
    15 seconds without a heartbeat, controller death for a foreground `run`, or
    absolute deadline expiry starts teardown. Detached `up` intentionally
    survives launcher exit but always expires at a default 600-second lease
    (maximum 3600). The watchdog inherits the run manifest/control information
    before target spawn.

    Startup registration uses a watchdog acknowledgement handshake: target
    identity must be acknowledged before readiness can be reported. An
    interrupted startup is reconciled by scanning only the recorded
    supervisor's descendants/group; no global process-name matching.
    Simultaneous watchdog/host destruction cannot guarantee cleanup;
    next-invocation stale reconciliation is the recovery path and must be
    documented.

The fixed entry point (spec §3 "M3") is::

    python -m parrot.e2e.watchdog --state-dir PATH --run-id ID

``--state-dir`` is the *worktree root* -- the same value every other
``parrot.e2e`` module accepts as ``worktree=``, not the leaf
``sdd/state/e2e`` directory. Every helper this module reuses
(:mod:`parrot.e2e.state`) is keyed off the worktree root (it is also
:class:`~parrot.e2e.models.RunState.worktree`'s own recorded value); accepting
the leaf directory here would force this module to re-derive the worktree
root by hardcoding the ``sdd/state/e2e`` suffix a second time, for no benefit.

This module runs in its own OS process (spawned by
:class:`parrot.e2e.supervisor.E2ESupervisor`, never the reverse -- this module
never imports ``parrot.e2e.supervisor``, to keep the two sides of the
handshake decoupled and importable independently) and communicates with the
supervisor only through:

1. Three small marker files inside the run's private, mode-0700 run
   directory (:func:`parrot.e2e.state.run_dir`) -- never a bare PID file
   (spec §2: "Never expose raw stdio through a PID file", generalized here
   to "never a bare, unverified PID file for anything"):

   - :data:`ACK_FILENAME` -- written once, immediately on watchdog startup.
     Its mere existence is this watchdog's own startup acknowledgement
     ("inherits the run manifest/control information before target spawn").
   - :data:`REGISTERED_FILENAME` -- written with the currently-registered
     target's ``ProcessIdentity.pid`` as soon as (and every time) this
     watchdog observes a (new) persisted :class:`~parrot.e2e.models.RunState`.
     This is the "target identity must be acknowledged before readiness can
     be reported" handshake the supervisor blocks on
     (:meth:`WatchdogHandle.wait_for_registration_ack`) before it ever polls
     target readiness.
   - :data:`HEARTBEAT_FILENAME` -- an empty file this watchdog only ever
     reads the *mtime* of; the supervisor "touches" it every
     :data:`HEARTBEAT_INTERVAL_S` seconds (:func:`record_heartbeat`).

2. The run's own persisted :class:`~parrot.e2e.models.RunState`
   (:mod:`parrot.e2e.state`) -- the only source of truth this watchdog ever
   signals against. It never accepts an arbitrary PID from its own CLI
   arguments, and it never matches a process by name: every kill this
   module ever issues is preceded by an immediate, live re-verification via
   :func:`parrot.e2e.state.is_authorized_to_signal` /
   :func:`parrot.e2e.state.process_identity_matches` (the same discipline
   :meth:`parrot.e2e.supervisor.E2ESupervisor.stop` already applies,
   duplicated here on purpose -- this module runs in a different OS process
   and cannot share that method's in-process state).

Unavoidable limit, documented per spec §2's own requirement: if the
supervisor is killed simultaneously with (or strictly before registering)
this watchdog, there is nothing signed, verified or even persisted yet for
this process to safely act on -- it is not a "kill the process tree blindly"
situation, it is "there is nothing here yet". :func:`reconcile_stale_run` is
the documented next-invocation recovery path for exactly that case, once a
:class:`~parrot.e2e.models.RunState` does exist to reconcile against.

## Attribute `ACK_FILENAME`

## Attribute `HEARTBEAT_EXPIRY_S`

## Attribute `HEARTBEAT_FILENAME`

## Attribute `HEARTBEAT_INTERVAL_S`

## Attribute `REGISTERED_FILENAME`

## Class `WatchdogHandle`

The supervisor's own handle onto one run's spawned, ack'd watchdog process.

Every method here only ever touches this run's own private marker
files/subprocess handle -- never another run's, and never a bare PID.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `process` | `'asyncio.subprocess.Process'` |  | The spawned watchdog subprocess. |
| `run_id` | `str` |  | The run this watchdog instance monitors. |
| `worktree` | `Path` |  | The owning worktree root. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `run_id` |  | The run this watchdog instance monitors. |
| `worktree` |  | The owning worktree root. |
| `pid` | `int` | This watchdog subprocess's own OS process ID. |

### Method `WatchdogHandle.send_heartbeat`

Record a fresh heartbeat for this handle's run (spec §2: every 5 seconds).

`send_heartbeat() -> None`

### Method `WatchdogHandle.wait_for_registration_ack`

Block until the watchdog acknowledges ``expected_pid`` as the current target identity.

Spec §2: "target identity must be acknowledged before readiness can
be reported." Called once per
:meth:`parrot.e2e.supervisor.E2ESupervisor.start` attempt,
immediately after that attempt's target identity is registered
(persisted), and always before that attempt's own readiness polling
begins.

`wait_for_registration_ack(expected_pid: int, *, timeout_s: float) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expected_pid` | `int` |  | The just-registered target's ``ProcessIdentity.pid``. |
| `timeout_s` | `float` |  | Maximum seconds to wait for the acknowledgement. |

Raises:

- `WatchdogSpawnError` — If the watchdog process has already exited,
or the acknowledgement does not arrive within ``timeout_s``.

### Method `WatchdogHandle.stop`

Best-effort, idempotent TERM-then-KILL of the watchdog subprocess itself.

Called once this run no longer needs monitoring (a normal
``stop()``, or a ``start()`` failure that has already torn down
everything else). Never raises.

`stop() -> None`

## Class `WatchdogSpawnError`

The watchdog subprocess failed to start or acknowledge registration.

Maps to exit code 1 (inherited from :class:`E2ETargetError`) -- the same
class of failure as any other target that never became ready.

## Function `main`

CLI entry point: ``python -m parrot.e2e.watchdog --state-dir PATH --run-id ID``.

`main(argv: Optional[list[str]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Optional[list[str]]` | `None` | Argument list to parse; defaults to ``sys.argv[1:]``. |

Returns: `int` — Process exit code: ``0`` on a clean exit, ``1`` if ``--state-dir`` does not resolve to a valid worktree.

## Function `reconcile_stale_run`

Reconcile one run's possibly stale/orphaned state when no watchdog is monitoring it.

Spec §2: "Simultaneous watchdog/host destruction cannot guarantee
cleanup; next-invocation stale reconciliation is the recovery path and
must be documented." This is that recovery path -- a later invocation
(e.g. a future CLI ``down --stale``, out of this task's own file scope)
can call this directly against a run's persisted
:class:`~parrot.e2e.models.RunState` with no watchdog process required
to be alive at all.

Idempotent and never speculative: a run that is not stale
(:func:`parrot.e2e.state.is_stale`), or is already ``cleanup_complete``,
is returned unchanged -- this never signals a process it has not first
independently confirmed is stale.

`reconcile_stale_run(run_id: str, *, worktree: Path) -> RunState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID. |
| `worktree` | `Path` |  | The owning worktree root. |

Returns: `RunState` — The current (if not stale) or newly reconciled class:`~parrot.e2e.models.RunState`.

## Function `record_heartbeat`

Persist a fresh heartbeat for ``run_id`` (spec §2: every 5 seconds).

A lightweight liveness signal only -- never a persisted evidence field
(this task's file scope never modifies
:class:`parrot.e2e.models.RunState`): a zero-byte marker file inside the
run's private, mode-0700 run directory, whose *mtime* alone carries the
signal (``Path.touch()`` updates it even if the file already exists,
exactly like the POSIX ``touch`` utility).

`record_heartbeat(run_id: str, *, worktree: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID. |
| `worktree` | `Path` |  | The owning worktree root. |

## Function `run_watchdog`

Run this run's full watchdog lifecycle: ack, monitor, teardown-on-trigger, exit.

See the module docstring for the end-to-end spec §2 contract this
implements. Exits cleanly (without touching anything) once the run's
own ``RunState`` reports ``cleanup_complete`` -- a normal
:meth:`parrot.e2e.supervisor.E2ESupervisor.stop` already handled it.

`run_watchdog(run_id: str, *, worktree: Path, heartbeat_expiry_s: float = HEARTBEAT_EXPIRY_S, poll_interval_s: float = _DEFAULT_MONITOR_POLL_INTERVAL_S, bootstrap_timeout_s: float = _DEFAULT_BOOTSTRAP_TIMEOUT_S) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID. |
| `worktree` | `Path` |  | The owning worktree root. |
| `heartbeat_expiry_s` | `float` | `HEARTBEAT_EXPIRY_S` | Seconds of heartbeat silence before assuming the supervisor is gone (default: :data:`HEARTBEAT_EXPIRY_S`). |
| `poll_interval_s` | `float` | `_DEFAULT_MONITOR_POLL_INTERVAL_S` | Seconds between monitor-loop iterations. |
| `bootstrap_timeout_s` | `float` | `_DEFAULT_BOOTSTRAP_TIMEOUT_S` | Seconds to wait for the first ``RunState`` before giving up (see the module docstring's documented limit). |

## Function `spawn_watchdog`

Spawn this run's separate watchdog process and wait for its startup acknowledgement.

Spec §2: "The watchdog inherits the run manifest/control information
before target spawn." Called by
:meth:`parrot.e2e.supervisor.E2ESupervisor.start` before its own target
adapter ever runs -- the watchdog exists and is already watching
``run_id`` before the target it will one day need to reconcile is even
spawned.

`spawn_watchdog(run_id: str, *, worktree: Path, ack_timeout_s: float = _DEFAULT_ACK_TIMEOUT_S, heartbeat_expiry_s: Optional[float] = None, poll_interval_s: Optional[float] = None, bootstrap_timeout_s: Optional[float] = None) -> WatchdogHandle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID (the watchdog's own ``--run-id``). |
| `worktree` | `Path` |  | The owning worktree root (the watchdog's own ``--state-dir``). |
| `ack_timeout_s` | `float` | `_DEFAULT_ACK_TIMEOUT_S` | Maximum seconds to wait for the watchdog's own startup acknowledgement (:data:`ACK_FILENAME`) -- distinct from the later, per-attempt target-identity acknowledgement (:meth:`WatchdogHandle.wait_for_registration_ack`). |
| `heartbeat_expiry_s` | `Optional[float]` | `None` | Optional override of :data:`HEARTBEAT_EXPIRY_S`, forwarded to the spawned process. Test-only knob; production callers leave this unset. |
| `poll_interval_s` | `Optional[float]` | `None` | Optional override of the watchdog's own monitor poll interval, forwarded to the spawned process. Test-only knob. |
| `bootstrap_timeout_s` | `Optional[float]` | `None` | Optional override of the watchdog's own registration-wait bound, forwarded to the spawned process. Test-only knob. |

Returns: `WatchdogHandle` — A live :class:`WatchdogHandle` for this run.

Raises:

- `WatchdogSpawnError` — If the watchdog process cannot be spawned, exits
before acknowledging, or does not acknowledge within
``ack_timeout_s``.
