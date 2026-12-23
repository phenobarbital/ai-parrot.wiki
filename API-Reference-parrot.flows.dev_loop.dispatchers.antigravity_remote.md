# parrot.flows.dev_loop.dispatchers.antigravity_remote

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/antigravity_remote.py)

Remote-sandbox manifest and fail-closed diff validation for the Antigravity seat (FEAT-966 M5).

Pure and SDK-free. Nothing returned by the remote sandbox is applied locally unless
``validate_remote_diff`` accepted the complete diff first (AC-12).

Manifest key convention: project entries are keyed relative to ``PROJECT_ROOT``; a scratch entry keeps a
``scratch/`` prefix in its key (and carries its ``kind``). ``diff_manifests`` skips keys starting with
``SCRATCH_ROOT + "/"``; ``validate_remote_diff`` still rejects a scratch entry whose ``kind`` is ``"link"``.
Because of that prefix, ``build_baseline`` refuses a declared project path under ``scratch/``: its changes
would otherwise be silently ignored.

Protected paths (``.git/``, ``sdd/``, ``.sdd-coder/``) may appear unchanged in a manifest (the read-only task
file and spec live under ``sdd/``); any addition, modification or deletion of one blocks the application.

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchExecutionError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Attribute `PROJECT_ROOT`

Type: `str`

## Class `RemoteDiff`

Project-root changes between a baseline and a remote manifest.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `added` | `List[str]` |  |  |
| `modified` | `List[str]` |  |  |
| `deleted` | `List[str]` |  |  |

## Class `RemoteEntry`

One file of a manifest.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `sha256` | `str` |  |  |
| `size` | `int` |  |  |
| `writable` | `bool` |  |  |
| `kind` | `Literal['file', 'link', 'other']` | `'file'` |  |

## Class `RemoteFidelityError`

A remote change the bridge must not apply.

``code`` is one of: undeclared_change, readonly_modified, readonly_deleted, protected_path, unsafe_path,
unsupported_deletion, incomplete_listing, limit_exceeded, unverifiable_hash.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `message` | `str` |  |  |

## Class `RemoteManifest`

Files keyed by normalized path.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `Dict[str, RemoteEntry]` |  |  |

## Attribute `SCRATCH_ROOT`

Type: `str`

## Function `build_baseline`

Hash existing files under cwd. writable = the task's declared files; read_only = contract files.

A declared writable path that does not exist yet is simply absent from the baseline (it will be an addition).
Rejects a path that escapes cwd or resolves through a link. A path listed both as writable and read-only is
treated as read-only.

`build_baseline(cwd: str, *, writable: Sequence[str], read_only: Sequence[str]) -> RemoteManifest`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `str` |  | Local checkout the paths are relative to. |
| `writable` | `Sequence[str]` |  | Files the task declares as CREATE or MODIFY. |
| `read_only` | `Sequence[str]` |  | Contract files the remote agent may read but never change. |

Returns: `RemoteManifest` — The manifest of the declared files that exist.

Raises:

- `RemoteFidelityError` — ``unsafe_path`` for a path that is not normalized, lies under the scratch root,
escapes ``cwd``, goes through a symlink, or names something other than a regular file.

## Function `diff_manifests`

Additions, modifications (by sha256) and deletions under PROJECT_ROOT. Scratch entries are ignored.

`diff_manifests(baseline: RemoteManifest, remote: RemoteManifest) -> RemoteDiff`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `baseline` | `RemoteManifest` |  | Manifest of the local files that were uploaded. |
| `remote` | `RemoteManifest` |  | Manifest of the remote tree after the agent ran. |

Returns: `RemoteDiff` — The sorted project-root changes.

## Alias `has_path_placeholder`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.has_path_placeholder`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).

## Alias `match_declared_paths`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.match_declared_paths`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).

## Alias `validate_path_placeholder`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.validate_path_placeholder`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).

## Function `validate_remote_diff`

Return the paths safe to apply, or raise RemoteFidelityError.

Checked in this order, before any download is selected: limits -> unsafe paths/links -> protected paths
(sdd/, .git/, .sdd-coder/) -> read-only modified/deleted -> undeclared additions/modifications ->
deletions (always unsupported_deletion).

`validate_remote_diff(diff: RemoteDiff, baseline: RemoteManifest, remote: RemoteManifest, *, writable: Sequence[str], max_files: int, max_bytes: int) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `diff` | `RemoteDiff` |  | Changes returned by ``diff_manifests``. |
| `baseline` | `RemoteManifest` |  | Manifest of the local files that were uploaded. |
| `remote` | `RemoteManifest` |  | Manifest of the remote tree, scratch entries included. |
| `writable` | `Sequence[str]` |  | Files the task declares as CREATE or MODIFY. |
| `max_files` | `int` |  | Maximum number of remote entries, scratch included. |
| `max_bytes` | `int` |  | Maximum total size of the remote entries, scratch included. |

Returns: `List[str]` — The sorted added and modified paths, all of them declared writable.

Raises:

- `RemoteFidelityError` — For the first failing check; ``code`` names it.
