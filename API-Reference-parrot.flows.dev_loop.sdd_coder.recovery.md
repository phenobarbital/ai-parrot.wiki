# parrot.flows.dev_loop.sdd_coder.recovery

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/recovery.py)

Private, immutable recovery content for execution-owned deliveries (FEAT-1039).

A rejected attempt used to leave nothing reusable when the seat delivered its files without committing them
(``.git`` is read-only to a sandboxed seat). This module captures every Git layer of such an attempt into a
private, content-addressed snapshot kept OUTSIDE Git and outside any worker-controlled path:

* ``committed``  -- fork point to ``HEAD`` (one binary-safe patch, renames and deletions included)
* ``staged``     -- ``HEAD`` to the index (separate patch, so two versions of one file stay distinct)
* ``unstaged``   -- index to the working tree (separate patch)
* ``untracked``  -- every untracked file, byte for byte, with its mode
* ``ignored``    -- ignored files the task DECLARED as deliverables (never other ignored files)

Capture is fail-closed: anything it cannot store (too large, unreadable, a path under a directory that resolves outside
the root, credential-like names, an inventory that changed while reading) is listed explicitly and marks the snapshot
incomplete, and the original work is never touched. A symlink is stored as a link entry (its target text only): it is
never followed, previewed or transferred, so it cannot write outside the candidate. Holds record ownership before work
starts so an interrupted run stays identifiable; a missing hold or snapshot is never permission to delete.

## Alias `ATTEMPT_UID_PATTERN`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.evidence.ATTEMPT_UID_PATTERN`](API-Reference-parrot.flows.dev_loop.sdd_coder.evidence).

## Attribute `EXCERPT_CHARS`

## Alias `ExecutionEvidenceStore`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.evidence.ExecutionEvidenceStore`](API-Reference-parrot.flows.dev_loop.sdd_coder.evidence).

## Attribute `GIT_CAPTURE_TIMEOUT_S`

## Attribute `MAX_BLOB_BYTES`

## Attribute `MAX_TOTAL_BYTES`

## Attribute `PAGE_ITEMS`

## Attribute `RECOVERY_DIRNAME`

## Alias `RecoveryBlob`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RecoveryBlob`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Class `RecoveryCaptureError`

The snapshot could not be stored or verified; the original attempt must be retained.

## Alias `RecoveryExcluded`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RecoveryExcluded`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `RecoveryLayer`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RecoveryLayer`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `RecoveryReceipt`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RecoveryReceipt`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `RecoveryResolution`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RecoveryResolution`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Class `RecoveryReviewError`

A recovery review request was refused; ``code`` is one of the ``recovery_*`` error codes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `message` | `str` |  |  |

## Alias `RecoverySnapshot`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RecoverySnapshot`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Class `RecoveryStore`

Holds and immutable snapshots for rejected attempts, rooted under a private durable directory.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Optional[Path]` |  | Durable directory outside every worktree (``None`` keeps holds in memory and makes any non-empty capture fail closed, since nothing could be stored). |
| `evidence` | `Optional[ExecutionEvidenceStore]` | `None` | Optional ``ExecutionEvidenceStore``; when given with an execution UUID, snapshot METADATA (never raw bytes) is also persisted there. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `root` | `Optional[Path]` |  |

### Method `RecoveryStore.lock_for`

Per-attempt lock serializing hold, capture and release of one attempt.

`lock_for(attempt_uid: str) -> asyncio.Lock`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |

Returns: `asyncio.Lock`

### Method `RecoveryStore.hold`

Persist the ownership hold BEFORE the attempt does any work.

``meta`` (feature worktree/branch, task file) is stored so a restarted engine can resume the review under
the same authenticated ownership.

`hold(attempt_uid: str, *, task_id: str, branch: str, path: str, execution_id: str = '', meta: Optional[Dict[str, str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |
| `task_id` | `str` |  |  |
| `branch` | `str` |  |  |
| `path` | `str` |  |  |
| `execution_id` | `str` | `''` |  |
| `meta` | `Optional[Dict[str, str]]` | `None` |  |

Raises:

- `RecoveryCaptureError` — the hold could not be made durable.

### Method `RecoveryStore.release`

Mark an attempt settled (merged or verified empty). A persistence error keeps the hold.

`release(attempt_uid: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |

### Method `RecoveryStore.held_branches`

Branches of every unreleased hold (in memory and persisted by earlier runs).

`held_branches() -> Set[str]`

Returns: `Set[str]`

### Method `RecoveryStore.is_held`

True while *attempt_uid* has an unreleased hold in this process.

`is_held(attempt_uid: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |

Returns: `bool`

### Method `RecoveryStore.hold_record`

The in-memory hold record of *attempt_uid*, else its durable hold.json; None when unknown (sync, disk I/O).

`hold_record(attempt_uid: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `RecoveryStore.capture`

Capture every layer of the attempt in *path*; never modifies the attempt.

`capture(*, attempt_uid: str, task_id: str, branch: str, path: str, base_ref: str, declared: Sequence[str], execution_id: str = '') -> RecoverySnapshot`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  | Attempt being captured. |
| `task_id` | `str` |  | Owning task id. |
| `branch` | `str` |  | Attempt branch. |
| `path` | `str` |  | Attempt sub-worktree (the idle, owned tree). |
| `base_ref` | `str` |  | Fork point the committed layer is measured from. |
| `declared` | `Sequence[str]` |  | Repo-relative files the task declares; ignored ones among them are captured. |
| `execution_id` | `str` | `''` | Execution UUID used to persist snapshot metadata, when available. |

Returns: `RecoverySnapshot` — The published, digest-verified snapshot (``empty`` when there was nothing to lose).

Raises:

- `RecoveryCaptureError` — any step could not be completed or verified; the work stays untouched.

### Method `RecoveryStore.snapshot_dir`

Directory of a published snapshot (``manifest.json`` plus its blobs).

`snapshot_dir(attempt_uid: str, digest: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |
| `digest` | `str` |  |  |

Returns: `Path`

### Method `RecoveryStore.pending_attempts`

``attempt_uid -> task_id`` of every held attempt with a snapshot awaiting review or transfer.

`pending_attempts() -> Dict[str, str]`

Returns: `Dict[str, str]`

### Method `RecoveryStore.report`

One redacted page of the authorized snapshot; the last page binds the completed-report receipt.

`report(attempt_uid: str, execution_id: str, cursor: Optional[str], *, classify: Callable[[str], str], context: Optional[Dict[str, Any]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `cursor` | `Optional[str]` |  |  |
| `classify` | `Callable[[str], str]` |  |  |
| `context` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `Dict[str, Any]`

Raises:

- `RecoveryReviewError` — ``recovery_scope_mismatch`` (foreign attempt/owner/cursor),
``recovery_stale`` (cursor or snapshot revision no longer current, or an unissued page).

### Method `RecoveryStore.is_recorded`

Whether exactly this decision is already on disk, so its route and budget were accepted before.

`is_recorded(attempt_uid: str, res: RecoveryResolution) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |
| `res` | `RecoveryResolution` |  |  |

Returns: `bool`

### Method `RecoveryStore.completed_resolution`

Replay a released decision without needing the purged snapshot or re-running a handoff.

`completed_resolution(attempt_uid: str, execution_id: str, worktree: str, task_id: str, res: RecoveryResolution) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `worktree` | `str` |  |  |
| `task_id` | `str` |  |  |
| `res` | `RecoveryResolution` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `RecoveryStore.resolve`

Validate complete review evidence and record one decision atomically (compare-and-swap).

`resolve(attempt_uid: str, execution_id: str, resolution: RecoveryResolution, *, classify: Callable[[str], str]) -> Tuple[RecoveryReceipt, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `resolution` | `RecoveryResolution` |  |  |
| `classify` | `Callable[[str], str]` |  |  |

Returns: `Tuple[RecoveryReceipt, bool]` — ``(receipt, is_new)``. An exact replay returns the stored receipt with ``is_new`` False.

Raises:

- `RecoveryReviewError` — ``recovery_conflict`` / ``recovery_stale`` / ``recovery_scope_mismatch`` /
``recovery_review_required``. Nothing is merged, released or erased on error.

### Method `RecoveryStore.transfer`

Materialize exactly the reused versions into a fresh private candidate and verify every byte.

The source attempt and the private snapshot are never modified. The hold is released only after the
candidate bytes and its durable manifest are verified. Any failure keeps the hold, records the cause,
invalidates the stale decision/report receipts (so review restarts) and raises.

`transfer(attempt_uid: str, execution_id: str, resolution: RecoveryResolution, *, base_cwd: str, current_ref: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  | Attempt whose ``pending_transfer`` decision is being applied. |
| `execution_id` | `str` |  | Owning execution (must match the hold). |
| `resolution` | `RecoveryResolution` |  | The recorded decision; its digest must equal the stored receipt's. |
| `base_cwd` | `str` |  | A checkout sharing the object database of the snapshot's ``base_ref`` (base content for patch layers is read with ``git show``; nothing is ever checked out or applied there). |
| `current_ref` | `str` |  | The current integration tip; the recorded base must be its ancestor and no selected path may have changed between them (base drift is refused before any write). |

Returns: `Dict[str, Any]` — The transfer record (``state == "verified"``, ``candidate_dir``, ``files``, ``excluded``).

Raises:

- `RecoveryReviewError` — ``recovery_scope_mismatch`` / ``recovery_review_required`` /
``recovery_stale``. Nothing is erased on error.

### Method `RecoveryStore.reject_transfer`

Return an attempt to review after a refused transfer: keep the hold, invalidate stale receipts.

`reject_transfer(attempt_uid: str, code: str, cause: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |
| `code` | `str` |  |  |
| `cause` | `str` |  |  |

### Method `RecoveryStore.return_to_review`

Re-hold a released, unspent handoff and void its receipt so it is reviewed again (FEAT-1055/1074).

Repair/redispatch may return when their route becomes unavailable. Adopt/salvage may return only after the
engine has verified task-contract drift and reports ``recovery_scope_mismatch``.

`return_to_review(attempt_uid: str, execution_id: str, *, code: str, cause: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  | The reviewed attempt whose handoff can no longer dispatch. |
| `execution_id` | `str` |  | Owning execution (must own the hold). |
| `code` | `str` |  | Why it returns (e.g. ``recovery_route_unavailable``); stored with the voided receipt. |
| `cause` | `str` |  | Human-readable cause (truncated to 1000 characters). |

Returns: `Dict[str, Any]` — The re-held hold record (``state == "held"``, ``revision`` + 1, ``returned_digest``).

Raises:

- `RecoveryReviewError` — ``recovery_scope_mismatch`` (unknown or foreign attempt), ``recovery_conflict`` (not an
eligible unspent handoff), ``recovery_stale`` (its snapshot is gone). Nothing changes on a refusal.

### Method `RecoveryStore.unspent_handoff_branches`

Branches of released holds in *inventory* whose non-discard handoff is not seeded yet (sync, disk reads).

FEAT-1055: cleanup keeps these sources (and so their snapshots) until the handoff is seeded, because a handoff
that can no longer dispatch returns to review and needs its snapshot.

`unspent_handoff_branches(inventory: Dict[str, Dict[str, Any]]) -> Set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inventory` | `Dict[str, Dict[str, Any]]` |  |  |

Returns: `Set[str]`

### Method `RecoveryStore.pending_seed`

Find the verified handoff for the next authorized attempt, including after restart.

`pending_seed(execution_id: str, task_id: str, worktree: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execution_id` | `str` |  |  |
| `task_id` | `str` |  |  |
| `worktree` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `RecoveryStore.seed_attempt`

Install reviewed files once into a newly admitted worktree, preserving the private candidate.

`seed_attempt(seed: Dict[str, Any], path: str, attempt_uid: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seed` | `Dict[str, Any]` |  |  |
| `path` | `str` |  |  |
| `attempt_uid` | `str` |  |  |

Returns: `str`

### Method `RecoveryStore.inventory`

``attempt_uid -> record`` for every attempt directory, merged with in-memory holds.

`inventory() -> Dict[str, Dict[str, Any]]`

Returns: `Dict[str, Dict[str, Any]]`

### Method `RecoveryStore.owned_by`

True when *record* belongs to *execution_id* (the legacy no-execution scope owns empty-owner holds).

`owned_by(record: Dict[str, Any], execution_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `Dict[str, Any]` |  |  |
| `execution_id` | `str` |  |  |

Returns: `bool`

### Method `RecoveryStore.reconstruct`

Rebuild the in-memory holds of *execution_id* from durable evidence after a restart.

Only a readable, held record owned by this exact execution, whose task is verifiably inactive and whose
recorded feature worktree is *worktree*, is adopted. Unknown, foreign, active or unverifiable records are
left untouched on disk (and keep blocking removal); a timeout never changes that.

`reconstruct(execution_id: str, *, active_tasks: Set[str], worktree: str) -> Dict[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execution_id` | `str` |  |  |
| `active_tasks` | `Set[str]` |  |  |
| `worktree` | `str` |  |  |

Returns: `Dict[str, Dict[str, Any]]` — The adopted ``attempt_uid -> record`` map.

### Method `RecoveryStore.retention_gate`

Serialize with capture/resolution/transfer of every unreleased attempt and recheck their hashes.

Yields the inventory observed UNDER the attempt locks, so a decision racing the caller is either complete
before the caller looks or waits until the caller is done.

`retention_gate(execution_id: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execution_id` | `str` |  |  |

Raises:

- `RecoveryReviewError` — ``recovery_stale`` when the durable state keeps changing under the locks.

### Method `RecoveryStore.release_branch`

Release every unreleased hold recorded for *branch* (it was merged, so nothing is left to review).

`release_branch(branch: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `branch` | `str` |  |  |

### Method `RecoveryStore.annotate`

Merge attribution (``cause``/``backend``/``model``) into an existing hold; never creates one.

`annotate(attempt_uid: str, **fields: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |
| `**fields` | `str` | `{}` |  |

### Method `RecoveryStore.purge`

Delete the private snapshot bytes of released attempts whose removal already succeeded.

`purge(attempt_uids: Sequence[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uids` | `Sequence[str]` |  |  |

Returns: `int`

### Method `RecoveryStore.hold_cause`

Recovery cause recorded on *attempt_uid*'s hold; ``None`` without a hold or a cause (FEAT-1050 M3).

Sync (``hold_record`` may read ``hold.json``): call it through ``asyncio.to_thread`` from async code.

`hold_cause(attempt_uid: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempt_uid` | `str` |  |  |

Returns: `Optional[str]`

### Method `RecoveryStore.metrics`

Unique-receipt counts by cause, decision, backend and model; pending and unknown reported apart.

``feedback_eligible`` counts only verified implementation defects: an invalid contract or an
infrastructure cause alone never justifies model feedback or suspension.

`metrics() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Alias `git_env`

Re-exported from [`parrot.flows.dev_loop.procs.git_env`](API-Reference-parrot.flows.dev_loop.procs).

## Alias `is_declared_path`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.is_declared_path`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).

## Alias `partition_declared_paths`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.partition_declared_paths`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).
