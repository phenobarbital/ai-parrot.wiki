# parrot.flows.dev_loop.feature_launcher

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/feature_launcher.py)

Host-side launcher for one prepared SDD feature worktree.

Standard library only: the tmux child runs this file as a script with ``python -S`` so that no
``parrot`` import (and with it navconfig, which loads the project's settings ``.env`` into
``os.environ``) ever happens in the process that execs Claude.

## Attribute `AGY_UNATTENDED_ENV`

## Attribute `AGY_WORKER_ARGS`

Type: `tuple[str, ...]`

## Attribute `ENV_HANDOFF_NAME`

## Class `FeatureRef`

Feature metadata required to prepare a worktree.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  |  |
| `slug` | `str` |  |  |
| `spec` | `str` |  |  |
| `index` | `str` |  |  |
| `worktree` | `str \| None` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  |  |
| `slug` | `str` |  |  |
| `spec` | `str` |  |  |
| `index` | `str` |  |  |
| `worktree` | `str \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_brief` | `bool` | Whether this ref is a brief held in an existing worktree rather than a feature index. |
| `prompt_id` | `str` | The id the worker is started with: ``<slug>`` for a brief, the feature id otherwise. |

## Class `LaunchError`

An operator-facing launch failure with its CLI exit code.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exit_code` | `int` |  |  |
| `message` | `str` |  |  |

## Attribute `OFFICIAL_AGY_INSTALL`

## Attribute `RESERVED_ENV_NAMES`

Type: `frozenset[str]`

## Attribute `RESERVED_ENV_PREFIXES`

Type: `tuple[str, ...]`

## Function `agy_environment`

Build an AGY environment without Claude-native sandbox markers.

`agy_environment(base_env: Mapping[str, str] | None, *, unattended: bool) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_env` | `Mapping[str, str] \| None` |  | Operator environment, or ``None`` to copy ``os.environ``. |
| `unattended` | `bool` |  | Whether to enable the guarded Bubblewrap worker mode. |

Returns: `dict[str, str]` — A fresh environment mapping for the AGY process.

## Function `agy_is_snap`

Tell whether ``agy`` is the community snap.

True when ``agy`` (as given or after symlink resolution) lives under ``/snap/``, when it resolves to the
``snap`` binary itself (the ``snap run`` wrapper, ``/usr/bin/snap``), or when it is a small text wrapper
script that invokes ``snap run``.

`agy_is_snap(agy: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agy` | `Path` |  | The ``agy`` path found on ``PATH``. |

Returns: `bool` — Whether the launch would exec the community snap.

## Function `ensure_feature_worktree`

Provision or reuse the feature worktree using the existing host runner.

`ensure_feature_worktree(primary: Path, ref: FeatureRef) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `primary` | `Path` |  |  |
| `ref` | `FeatureRef` |  |  |

Returns: `Path`

## Function `google_worker_sandbox`

Select the Google worker's sandbox backend, failing closed before ``agy`` starts.

`google_worker_sandbox(sandbox: str | None, allowed_domains: Sequence[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sandbox` | `str \| None` |  | The requested sandbox mode; ``None`` means ``required``. |
| `allowed_domains` | `Sequence[str]` |  | Configured network-domain restrictions (unsupported for Google). |

Returns: `str` — data:`native_claude_sandbox.BACKEND_BUBBLEWRAP`.

Raises:

- `LaunchError` — Exit code 2 for ``off``, an invalid mode or domain restrictions; exit code 1 for a
non-Linux platform, a missing ``bwrap`` or a failed Bubblewrap capability probe.

## Function `is_reserved_env_name`

Return whether the launcher, sandbox, tmux or import path owns this name.

`is_reserved_env_name(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `bool`

## Function `launch`

Launch a worker; ``extra_env`` overrides reach only that worker, isolated from tmux and ``os.environ``.

`launch(key: str, *, tmux: bool, detach: bool, sandbox: str | None, allowed_domains: Sequence[str], no_upstream: bool, claude_args: Sequence[str], base_env: Mapping[str, str] | None = None, gh_token: bool = True, host: Literal['claude', 'google'] = 'claude', extra_env: Mapping[str, str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `tmux` | `bool` |  |  |
| `detach` | `bool` |  |  |
| `sandbox` | `str \| None` |  |  |
| `allowed_domains` | `Sequence[str]` |  |  |
| `no_upstream` | `bool` |  |  |
| `claude_args` | `Sequence[str]` |  |  |
| `base_env` | `Mapping[str, str] \| None` | `None` |  |
| `gh_token` | `bool` | `True` |  |
| `host` | `Literal['claude', 'google']` | `'claude'` |  |
| `extra_env` | `Mapping[str, str] \| None` | `None` |  |

Returns: `int`

## Function `launch_agy_worker`

Exec the guarded unattended ``sdd-worker`` AGY process.

`launch_agy_worker(agy_args: Sequence[str], *, cwd: Path, initial_prompt: str, base_env: Mapping[str, str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agy_args` | `Sequence[str]` |  | Additional arguments forwarded verbatim to AGY. |
| `cwd` | `Path` |  | Feature worktree in which AGY runs. |
| `initial_prompt` | `str` |  | Prompt passed to AGY's print mode. |
| `base_env` | `Mapping[str, str] \| None` | `None` | Operator environment, or ``None`` to copy ``os.environ``. |

Returns: `int` — A launch error code, or 1 if ``execvpe`` unexpectedly returns.

## Function `launch_session`

Open an interactive Claude or AGY session in ``cwd`` with an initial prompt.

Used by ``parrot sdd launch brief|fix``: no agent, no sandbox settings, no tmux — identical to typing the
slash command by hand, except that the operator environment (``base_env``, captured before ``parrot`` was
imported) is what the host starts from. AGY never receives ``--dangerously-skip-permissions``. Returns a
host prerequisite error code, or 1 if ``execvpe`` unexpectedly returns.

`launch_session(initial_prompt: str, *, cwd: Path, claude_args: Sequence[str] = (), base_env: Mapping[str, str] | None = None, host: Literal['claude', 'google'] = 'claude') -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `initial_prompt` | `str` |  |  |
| `cwd` | `Path` |  |  |
| `claude_args` | `Sequence[str]` | `()` |  |
| `base_env` | `Mapping[str, str] \| None` | `None` |  |
| `host` | `Literal['claude', 'google']` | `'claude'` |  |

Returns: `int`

## Function `legacy_tmux_session_name`

Return the pre-TASK-5119 session name ``sdd-<FEAT-ID>``, still honoured for live sessions.

`legacy_tmux_session_name(feature_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  |  |

Returns: `str`

## Function `live_worker_sessions`

Names (sorted) of this repository's live worker tmux sessions (FEAT-965).

A session counts when its name starts with ``sdd-``, its start directory is inside ``primary`` or one
of the repository's registered worktrees (``git worktree list``), and its pane is not dead
(``_dead_worker_status``). No tmux, or no server ⇒ ``[]``. Read-only.

`live_worker_sessions(primary: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `primary` | `Path` |  | The repository's primary checkout. |

Returns: `list[str]` — Sorted session names.

## Attribute `logger`

## Function `main`

Parse the tmux child mode and launch Claude from its prepared worktree.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`

## Function `parse_env_assignments`

Parse ``NAME=VALUE`` assignments or bare ``NAME`` snapshot names.

`parse_env_assignments(values: Sequence[str], base_env: Mapping[str, str]) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `values` | `Sequence[str]` |  | Raw ``--env`` values, in order; the last assignment of a name wins. |
| `base_env` | `Mapping[str, str]` |  | Environment snapshot used to resolve bare names. |

Returns: `dict[str, str]` — The validated name to value mapping.

Raises:

- `LaunchError` — Exit code 2 for an invalid or reserved name, an unset bare name or a NUL in a value.
Messages carry the variable name only, never its value.

## Function `prepare_upstream`

Synchronize a feature branch with origin without resolving divergence.

`prepare_upstream(worktree: Path) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |

Returns: `str`

## Function `read_env_handoff`

Validate ownership, mode and payload; delete file and directory before returning.

`read_env_handoff(path: Path) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

Returns: `dict[str, str]`

Raises:

- `LaunchError` — Exit code 2 for a missing, symlinked, non-regular, foreign-owned, group/other
accessible or malformed handoff, or an unsafe parent directory (symlink, not a directory,
foreign-owned, group/other accessible or not parrot-sdd-env-); nothing inside such a parent
is deleted. The message never contains payload content.

## Function `require_official_agy`

Refuse the community snap, naming the official install command.

`require_official_agy(agy: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agy` | `Path` |  | The ``agy`` path found on ``PATH``. |

Raises:

- `LaunchError` — Exit code 2 when ``agy`` is the community snap.

## Function `resolve_agy`

Locate the ``agy`` the launch would exec.

`resolve_agy() -> Path`

Returns: `Path` — The path ``shutil.which`` found for ``agy``.

Raises:

- `LaunchError` — Exit code 1 when ``agy`` is not on ``PATH``.

## Function `resolve_feature`

Resolve a feature id or slug from the primary checkout task indexes.

`resolve_feature(primary: Path, key: str) -> FeatureRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `primary` | `Path` |  |  |
| `key` | `str` |  |  |

Returns: `FeatureRef`

## Function `resolve_primary_checkout`

Resolve the primary checkout that owns ``cwd``'s Git directory.

`resolve_primary_checkout(cwd: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `Path` |  |  |

Returns: `Path`

## Function `tmux_session_exists`

Return whether a tmux session exists, treating absent tmux as absent session.

`tmux_session_exists(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `bool`

## Function `tmux_session_name`

Return the deterministic tmux session name for a feature.

The tmux server is shared by every repository of the user and FEAT ids restart at ``FEAT-1`` in each
one, so the spec slug is part of the name. It stays deterministic so reattach and the duplicate-worker
guard keep working.

`tmux_session_name(feature_id: str, slug: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  | Feature id, e.g. ``FEAT-2``. |
| `slug` | `str` |  | Feature (spec) slug, e.g. ``simple-agent``. |

Returns: `str` — ``sdd-<feature id>-<slug>`` lower-cased, with characters tmux rejects (``.``, ``:``) replaced by ``-`` and the slug truncated to keep the name within 64 characters.

## Function `write_env_handoff`

Write a flat JSON mapping to an exclusive 0600 file in a new 0700 directory.

base_env: operator snapshot for _handoff_parent; None means os.environ.

`write_env_handoff(extra_env: Mapping[str, str], base_env: Mapping[str, str] | None = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `extra_env` | `Mapping[str, str]` |  |  |
| `base_env` | `Mapping[str, str] \| None` | `None` |  |

Returns: `Path` — The path of the written file; the child consumes and deletes it with :func:`read_env_handoff`.
