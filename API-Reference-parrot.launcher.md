# parrot.launcher

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/launcher.py)

Stdlib-only launch-time venv resolution for parrot console scripts (FEAT-633 M1).

HARD RULE: import nothing but the standard library here — this module fronts every
``wikitoolkit claude-hook`` call. Enforced by tests/launcher/test_launcher_stdlib_only.py (TASK-4072).

## Attribute `DANGEROUS_HOOK_ARGV`

## Attribute `EXPERIENCE_HOOK_ARGV`

## Class `InstallRoot`

Install target and shared wiki state location, with explicit-pin provenance.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `shared_root` | `Path` |  |  |
| `linked` | `bool` |  |  |
| `explicit` | `bool` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `shared_root` | `Path` |  |  |
| `linked` | `bool` |  |  |
| `explicit` | `bool` |  |  |

## Class `InstallTargetError`

An implicit installation target must not be written to.

## Attribute `LOOP_GUARD_ENV`

## Class `LinkedWorktreeError`

An implicit installation target is a linked worktree.

## Attribute `MANAGED_PYTHON`

## Attribute `PARROT_HOME_ENV`

## Attribute `PARROT_PROJECT_ENV`

## Attribute `PARROT_VENV_ENV`

## Attribute `SDD_HOOK_ARGV`

## Class `UnsafeInstallTargetError`

An implicit installation target is the home directory or is not a git repository.

## Function `explicit_project_pin`

Return a valid CLI/environment pin, never the repository-discovery fallback.

`explicit_project_pin(argv: Sequence[str], env: Mapping[str, str], cwd: Path) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |
| `env` | `Mapping[str, str]` |  |  |
| `cwd` | `Path` |  |  |

Returns: `Path | None`

## Function `find_project_root`

Leading ``--project <p>``/``--project=<p>`` → PARROT_PROJECT → CLAUDE_PROJECT_DIR → walk-up to ``.git``.

`find_project_root(argv: Sequence[str], env: Mapping[str, str], cwd: Path) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |
| `env` | `Mapping[str, str]` |  |  |
| `cwd` | `Path` |  |  |

Returns: `Path | None`

## Function `install_root`

Resolve target and classify actual commondir metadata without changing wiki discovery.

`install_root(cwd: Path, *, explicit: Path | None = None) -> InstallRoot`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `Path` |  |  |
| `explicit` | `Path \| None` | `None` |  |

Returns: `InstallRoot`

## Function `is_managed`

True iff ``prefix`` (default ``sys.prefix``) is inside ``parrot_home()/'venv'`` (realpaths).

`is_managed(prefix: str | None = None, *, env: Mapping[str, str] | None = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str \| None` | `None` |  |
| `env` | `Mapping[str, str] \| None` | `None` |  |

Returns: `bool`

## Function `main_bookstore`

``bookstore`` console script (``parrot.knowledge.bookstore.cli:main``).

`main_bookstore() -> int`

Returns: `int`

## Function `main_parrot`

``parrot`` console script (real entry ``parrot.cli:cli``; keeps the C16 sdd-hook fast path).

`main_parrot() -> int`

Returns: `int`

## Function `main_wikitoolkit`

``wikitoolkit`` console script (``parrot.knowledge.wiki.entry:main``; keeps the claude-hook fast path).

`main_wikitoolkit() -> int`

Returns: `int`

## Function `managed_launcher_on_path`

Test found/resolved parrot paths against found/resolved parrot_home; never raise.

`managed_launcher_on_path(env: Mapping[str, str] | None = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Mapping[str, str] \| None` | `None` |  |

Returns: `bool`

## Function `parrot_home`

``$PARROT_HOME`` or ``~/.parrot``, ``~``-expanded, NOT resolved; read on every call.

`parrot_home(env: Mapping[str, str] | None = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Mapping[str, str] \| None` | `None` |  |

Returns: `Path`

## Function `reexec`

Run ``target`` with ``argv`` (argv[0] included) under the loop guard.

POSIX: ``os.execv`` (never returns). Windows: child process with inherited stdio;
returns its exit code (spike S2).

`reexec(target: Path, argv: list[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `Path` |  |  |
| `argv` | `list[str]` |  |  |

Returns: `int`

## Function `repository_paths`

(repo_root, common_git_dir_or_None). Port of worktree_environment.py:53-71.

Deviation: a malformed ``.git`` file yields ``(cwd, None)`` instead of raising.
The walk stops at ``_is_temp_root`` (rev 0.5 C24) → ``(cwd, None)``.
The main checkout of a linked worktree is ``common_git_dir.parent``.

`repository_paths(cwd: Path) -> tuple[Path, Path | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `Path` |  |  |

Returns: `tuple[Path, Path | None]`

## Function `require_primary_checkout`

Refuse implicit writes to a linked worktree, the home directory or a non-repository.

An explicit target (``--path`` or a project pin) is a deliberate override and is never refused.

`require_primary_checkout(resolved: InstallRoot) -> InstallRoot`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolved` | `InstallRoot` |  | The target ``install_root`` resolved. |

Returns: `InstallRoot` — ``resolved``, unchanged, when it may be written to.

Raises:

- `LinkedWorktreeError` — The implicit target is a linked worktree.
- `UnsafeInstallTargetError` — The implicit target is the home directory, or has no ``.git``.

## Function `resolve_venv`

Return ``(venv, rule)``; rule ∈ {'PARROT_VENV','project','VIRTUAL_ENV','managed'}.

A candidate is valid iff it has ``pyvenv.cfg`` and ``script_path(venv, script)`` exists and it
is not the managed venv itself. A project ``.venv`` lacking the script warns once (stderr) and
is skipped. Never raises: any OSError while probing a candidate skips that candidate.

`resolve_venv(script: str, *, argv: Sequence[str], env: Mapping[str, str], cwd: Path) -> tuple[Path, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `script` | `str` |  |  |
| `argv` | `Sequence[str]` |  |  |
| `env` | `Mapping[str, str]` |  |  |
| `cwd` | `Path` |  |  |

Returns: `tuple[Path, str]`

## Function `script_path`

``venv/bin/<name>`` on POSIX; ``venv/Scripts/<name>.exe`` on Windows.

`script_path(venv: Path, name: str, *, os_name: str | None = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `venv` | `Path` |  |  |
| `name` | `str` |  |  |
| `os_name` | `str \| None` | `None` |  |

Returns: `Path`

## Function `shared_state_root`

Shorthand for the shared wiki-state directory derived from ``root``.

`shared_state_root(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Path`
