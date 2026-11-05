# parrot.flows.dev_loop.feature_launcher

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/feature_launcher.py)

Host-side launcher for one prepared SDD feature worktree.

Standard library only: the tmux child runs this file as a script with ``python -S`` so that no
``parrot`` import (and with it navconfig, which loads the project's settings ``.env`` into
``os.environ``) ever happens in the process that execs Claude.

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

## Function `ensure_feature_worktree`

Provision or reuse the feature worktree using the existing host runner.

`ensure_feature_worktree(primary: Path, ref: FeatureRef) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `primary` | `Path` |  |  |
| `ref` | `FeatureRef` |  |  |

Returns: `Path`

## Function `launch`

Prepare and launch or attach to the worker for one feature.

``gh_token=False`` forwards ``--no-gh-token`` so the launcher skips host-side ``GH_TOKEN`` resolution.

``base_env`` is the operator's environment captured BEFORE anything imported ``parrot``:
that import lets navconfig load the project's settings ``.env`` (API keys and other secrets)
into ``os.environ``. The worker and the tmux client get ``base_env``, never the loaded
``os.environ``. ``None`` falls back to ``os.environ`` for callers that never imported parrot.

`launch(key: str, *, tmux: bool, detach: bool, sandbox: str | None, allowed_domains: Sequence[str], no_upstream: bool, claude_args: Sequence[str], base_env: Mapping[str, str] | None = None, gh_token: bool = True) -> int`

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

Returns: `int`

## Function `launch_session`

Open an interactive Claude session in ``cwd`` with ``initial_prompt`` as its first message (C30 item 5).

Used by ``parrot sdd launch brief|fix``: no agent, no sandbox settings, no tmux — identical to typing the
slash command by hand, except that the operator environment (``base_env``, captured before ``parrot`` was
imported) is what Claude starts from. Returns 1 when ``claude`` is not on PATH; otherwise never returns.

`launch_session(initial_prompt: str, *, cwd: Path, claude_args: Sequence[str] = (), base_env: Mapping[str, str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `initial_prompt` | `str` |  |  |
| `cwd` | `Path` |  |  |
| `claude_args` | `Sequence[str]` | `()` |  |
| `base_env` | `Mapping[str, str] \| None` | `None` |  |

Returns: `int`

## Function `legacy_tmux_session_name`

Return the pre-TASK-5119 session name ``sdd-<FEAT-ID>``, still honoured for live sessions.

`legacy_tmux_session_name(feature_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  |  |

Returns: `str`

## Function `main`

Parse the tmux child mode and launch Claude from its prepared worktree.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`

## Function `prepare_upstream`

Synchronize a feature branch with origin without resolving divergence.

`prepare_upstream(worktree: Path) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |

Returns: `str`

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
