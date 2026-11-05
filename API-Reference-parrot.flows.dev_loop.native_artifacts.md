# parrot.flows.dev_loop.native_artifacts

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/native_artifacts.py)

Native build artifacts a worktree cannot carry, because they are gitignored (FEAT-722).

Every compiled artifact in this repository is ignored by git, so a fresh
``git worktree add`` produces a tree in which ``import parrot.utils`` fails
(``parrot/utils/__init__.py`` imports the Cython ``.types`` module). The
artifacts are therefore DECLARED in the root ``pyproject.toml`` under
``[tool.parrot.worktree]`` and copied from the main checkout into each new
worktree.

This module imports only the standard library and pydantic: ``ensure_worktree``,
``worktree_manager`` and ``test_scope.baseline`` all import it, so it must not
pull in the rest of ``parrot``.

## Attribute `AUTOBUILD_ENV_VAR`

Type: `str`

## Attribute `LOCK_DIRNAME`

Type: `str`

## Class `MissingArtifact`

A declared artifact that is absent from the main checkout.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `group` | `str` |  |  |
| `reason` | `Literal['no_match', 'unpaired_source', 'abi_mismatch']` |  |  |
| `detail` | `str` |  |  |

## Class `NativeGroup`

One family of native build artifacts declared in ``[tool.parrot.worktree]``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `copy_globs` | `list[str]` |  |  |
| `pair_sources` | `list[str]` |  |  |
| `required` | `bool` | `True` |  |
| `abi_scoped` | `bool` | `False` |  |
| `autobuild` | `bool` | `False` |  |
| `build` | `list[str]` |  |  |
| `build_cwd` | `str` | `'.'` |  |
| `build_timeout_s` | `int` | `900` |  |
| `manual_hint` | `str \| None` | `None` |  |

## Class `NativeManifest`

The parsed ``[tool.parrot.worktree]`` table.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` |  |
| `groups` | `list[NativeGroup]` |  |  |

## Class `NativeSyncReport`

Outcome of one sync. Never an exception carrier — callers decide severity.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` |  |  |
| `copied` | `list[str]` |  |  |
| `skipped` | `list[str]` |  |  |
| `built` | `list[str]` |  |  |
| `missing` | `list[MissingArtifact]` |  |  |
| `warnings` | `list[str]` |  |  |

## Attribute `PYTHON_PLACEHOLDER`

Type: `str`

## Attribute `SYNC_ENV_VAR`

Type: `str`

## Function `build_missing`

Build missing artifact groups and return their names with warnings.

Each group is checked again after its exclusive lock is acquired, allowing
a concurrent sync to reuse another process's successful build.

`build_missing(main_root: Path, manifest: NativeManifest, missing: Sequence[MissingArtifact]) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `main_root` | `Path` |  |  |
| `manifest` | `NativeManifest` |  |  |
| `missing` | `Sequence[MissingArtifact]` |  |  |

Returns: `tuple[list[str], list[str]]`

## Function `env_flag_disabled`

True when environment variable ``name`` is explicitly set to "0".

`env_flag_disabled(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `bool`

## Function `load_manifest`

Parse ``[tool.parrot.worktree]`` from ``repo_root/pyproject.toml``.

Returns an EMPTY manifest (``groups=[]``, so a sync is a no-op) when the
file or the table is absent — the declaration is the single source of truth
and is never duplicated here.

`load_manifest(repo_root: Path) -> NativeManifest`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path` |  |  |

Returns: `NativeManifest`

Raises:

- `ValueError` — The table exists but is malformed (unknown key, wrong type).

## Attribute `logger`

## Function `main_checkout_root`

Root of the primary checkout that owns ``worktree``'s git common dir.

`main_checkout_root(worktree: Path) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |

Returns: `Path | None`

## Function `missing_artifacts`

Return declared artifacts that are absent from ``main_root``.

`missing_artifacts(main_root: Path, manifest: NativeManifest) -> list[MissingArtifact]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `main_root` | `Path` |  |  |
| `manifest` | `NativeManifest` |  |  |

Returns: `list[MissingArtifact]`

## Function `sync_native_artifacts`

Copy declared native artifacts into ``target`` and report missing entries.

Existing destinations with matching size and mtime are left untouched, so
calls are safe when a worktree is reused.

`sync_native_artifacts(*, main_root: Path, target: Path, manifest: NativeManifest | None = None, autobuild: bool = True) -> NativeSyncReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `main_root` | `Path` |  |  |
| `target` | `Path` |  |  |
| `manifest` | `NativeManifest \| None` | `None` |  |
| `autobuild` | `bool` | `True` | Build declared artifacts missing from the main checkout before copying, subject to each group's build policy. |

Returns: `NativeSyncReport`
