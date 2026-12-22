# parrot.e2e.state

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/e2e/state.py)

Worktree-local run-state persistence and process-identity validation (FEAT-581, M3).

Implements the spec §2 "Process Lifecycle and Worktree Isolation" contract for
:class:`parrot.e2e.models.RunState`:

    State is worktree-local ``sdd/state/e2e/<run-id>.json``, mode 0600; sockets
    and private profiles reside in a mode-0700 run directory. ... Atomic
    replacement and advisory file locks serialize state changes and concurrent
    down/stale commands. ... Revalidate boot ID/process creation time and
    ownership before every signal. ... Adopted browser processes are never
    signaled.

This module owns exactly three responsibilities, no more:

1. **Storage** — ``read_state``/``write_state`` (the task's fixed interfaces)
   plus the small set of path helpers (`state_dir`, `state_path`, `run_dir`,
   `list_run_ids`, `delete_state`) and the advisory lock (`locked_run`) that
   together implement mode-0600 atomic state files and mode-0700 run
   directories, safe against symlink/traversal attacks and concurrent
   competing commands (spec §2; research contract item 8,
   ``sdd/state/FEAT-581/research/lifecycle.md`` §5).
2. **Identity** — reading a live process's boot ID, PID, PGID and creation
   time (`get_boot_id`, `capture_process_identity`, `process_identity_matches`)
   per :class:`parrot.e2e.models.ProcessIdentity`'s frozen field contract
   (research contract item 10).
3. **Authorization** — a pure predicate (`is_authorized_to_signal`) that
   combines (1) and (2) to decide whether a recorded run may safely be acted
   on, *before* any signal is sent. This module never calls ``os.kill``
   itself: sending the signal is the supervisor/watchdog's job (a separate,
   not-yet-implemented M3 file); this module only ever refuses or authorizes.

Every persisted field comes from ``parrot.e2e.models`` (schema-frozen by
TASK-3520); this module adds no new persisted field and no new public class.

## Attribute `RUN_DIR_MODE`

## Attribute `STATE_FILE_MODE`

## Function `capture_process_identity`

Capture a verifiable :class:`ProcessIdentity` for a live process.

`capture_process_identity(pid: int, *, owned: bool) -> ProcessIdentity`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pid` | `int` |  | The OS process ID to capture identity for. |
| `owned` | `bool` |  | Whether this process was spawned by the supervisor (``True``) or is an adopted/foreign endpoint (``False``). Spec §2: "Adopted browser processes are never signaled" — this flag is what a later authorization check gates on. |

Returns: `ProcessIdentity` — The captured :class:`ProcessIdentity`.

Raises:

- `E2EConfigError` — If ``pid`` does not name a live, inspectable process.

## Function `delete_state`

Remove a run's persisted state file, if present (idempotent).

`delete_state(run_id: str, *, worktree: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID. |
| `worktree` | `Path` |  | The owning worktree root. |

Raises:

- `E2EConfigError` — If ``run_id``/``worktree`` is invalid, or the
existing path is a symlink (refused rather than unlinked blindly).

## Function `get_boot_id`

Read the host's boot identifier (spec §2 `ProcessIdentity.boot_id`).

Used to detect a reboot that invalidates every previously-recorded PID on
this host, guarding against a stale ``RunState`` surviving across a
restart (research contract item 3, `sdd/state/FEAT-581/research/lifecycle.md`).

`get_boot_id() -> str`

Returns: `str` — The host boot ID string.

Raises:

- `E2EConfigError` — If the boot ID cannot be read (non-Linux host, or the
file is unavailable/unreadable).

## Function `is_authorized_to_signal`

Decide whether ``state``'s target process may safely be signaled.

A pure predicate: never sends a signal, only authorizes or refuses one.
Checked in order of authority, most-definitive first — an adopted
(non-owned) process identity refuses signaling regardless of any other
match (spec §2: "Adopted browser processes are never signaled"), before
the weaker worktree/owner/live-identity checks are even considered.

`is_authorized_to_signal(state: RunState, *, worktree: Path, owner_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `RunState` |  | The recorded run state naming the candidate target process. |
| `worktree` | `Path` |  | The worktree the caller believes it owns this run from. |
| `owner_id` | `Optional[str]` | `None` | If given, the caller's own identity; the run's recorded ``owner_id`` must match. |

Returns: `bool` — ``True`` only if the process identity is owned, the recorded worktree matches, the (optional) owner matches, and the live process still provably matches the recorded identity; ``False`` otherwise.

## Function `is_stale`

Return ``True`` if ``state`` describes an expired or orphaned run.

A run is stale when its absolute deadline has passed, or its recorded
process identity no longer matches a live process (exited, crashed, or
its PID was reused). Never used to authorize a signal by itself — pair
with :func:`is_authorized_to_signal` before ever sending one, since a
stale, non-owned (adopted) record must still never be signaled.

`is_stale(state: RunState, *, now: Optional[datetime] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `RunState` |  | The recorded run state to evaluate. |
| `now` | `Optional[datetime]` | `None` | The current UTC instant to compare against; defaults to ``datetime.now(timezone.utc)``. |

Returns: `bool` — ``True`` if the run's deadline has passed or its process identity no longer matches a live process; ``False`` otherwise.

## Function `list_run_ids`

List every run ID with a persisted state file in this worktree.

Symlinked entries are skipped, never followed.

`list_run_ids(*, worktree: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | The owning worktree root. |

Returns: `list[str]` — Sorted run IDs (state-file stems), excluding symlinks and non-files.

## Function `locked_run`

Serialize competing commands (e.g. concurrent ``down``/stale reconciliation) for one run.

An advisory (``flock``) exclusive lock on a dedicated ``<run_id>.lock``
file, held for the duration of the ``with`` block. Cooperative only (as
all advisory locks are) — every reader/writer of this run's state must
go through this context manager for the guarantee to hold.

`locked_run(run_id: str, *, worktree: Path, timeout_s: float = 10.0) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID. |
| `worktree` | `Path` |  | The owning worktree root. |
| `timeout_s` | `float` | `10.0` | Maximum seconds to wait for the lock before giving up. |

Returns: `Iterator[None]`

Raises:

- `E2EConfigError` — If ``run_id``/``worktree`` is invalid.
- `TimeoutError` — If the lock could not be acquired within ``timeout_s``.

## Function `process_identity_matches`

Revalidate that the live process at ``pid`` is provably ``expected`` (spec §2).

Never trusts a bare PID: PGID, creation time (within a small tolerance)
and boot ID must all agree with the *live* process, guarding against PID
reuse (a different process later reusing the same PID) and against a
stale record surviving a host reboot.

`process_identity_matches(pid: int, expected: ProcessIdentity) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pid` | `int` |  | The OS process ID to check (normally ``expected.pid``). |
| `expected` | `ProcessIdentity` |  | The previously recorded identity to verify against. |

Returns: `bool` — ``True`` only if the live process's PGID, boot ID and creation time (within tolerance) all agree with ``expected``; ``False`` for a dead process, an inspection error, or any disagreement.

## Function `read_state`

Read and validate one run's persisted state.

`read_state(run_id: str, *, worktree: Path) -> RunState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID. |
| `worktree` | `Path` |  | The owning worktree root. |

Returns: `RunState` — The validated :class:`RunState`.

Raises:

- `E2EConfigError` — If ``run_id``/``worktree`` is invalid, the state file
is a symlink, is missing, is unreadable, fails schema validation,
or its own ``run_id`` field disagrees with the requested ``run_id``.

## Function `run_dir`

Return (creating if needed) this run's private, mode-0700 directory.

Used for control sockets and private target profiles (spec §2), never for
the state file itself (`state_path` is a JSON file, a sibling of this
directory, never inside it).

`run_dir(run_id: str, *, worktree: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID. |
| `worktree` | `Path` |  | The owning worktree root. |

Returns: `Path` — The resolved, existing, mode-0700 run directory.

Raises:

- `E2EConfigError` — If ``run_id``/``worktree`` is invalid, the path
already exists as something other than a directory, or any
component is a symlink or escapes ``worktree``.

## Function `state_dir`

Return (creating if needed) this worktree's E2E state directory.

``<worktree>/sdd/state/e2e`` — the shared ``sdd``/``sdd/state`` ancestors
are ordinary checkout directories (not restricted); only paths inside the
``e2e`` subtree are this module's own, symlink-checked territory.

`state_dir(worktree: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | The owning worktree root. |

Returns: `Path` — The resolved, existing state directory.

Raises:

- `E2EConfigError` — If ``worktree`` is invalid, or any component of the
``sdd/state/e2e`` path is a symlink or escapes ``worktree``.

## Function `state_path`

Return this run's state-file path (created parent directory, file itself not created).

`state_path(run_id: str, *, worktree: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run's stable ID. |
| `worktree` | `Path` |  | The owning worktree root. |

Returns: `Path` — ``<worktree>/sdd/state/e2e/<run_id>.json``.

Raises:

- `E2EConfigError` — If ``run_id`` or ``worktree`` is invalid.

## Function `write_state`

Atomically persist one run's state, mode 0600.

Writes to a temporary file in the same directory, ``fsync``s it, then
``os.replace``s it onto the final path — a single atomic filesystem
rename that either fully lands or fully fails, never a partially-written
or interleaved state file, and never one that "follows" a symlinked
destination through to some other file (``os.replace`` unlinks the
destination directory entry itself, it does not write through it).

`write_state(state: RunState, *, worktree: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `RunState` |  | The state to persist. Must already carry ``state.worktree == str(worktree.resolve())`` — this function refuses to persist a run under a worktree its own recorded identity disagrees with. |
| `worktree` | `Path` |  | The owning worktree root. |

Raises:

- `E2EConfigError` — If ``worktree`` is invalid, ``state.worktree``
disagrees with the resolved ``worktree``, or the destination path
is a symlink.
