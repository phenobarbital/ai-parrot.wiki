# parrot.tools.repl_worker.fs_isolation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/tools/repl_worker/fs_isolation.py)

Linux Landlock filesystem isolation for agent-scope REPL workers (FEAT-1060 M3, issue:4195069b6453).

A shared (agent-scope) worker restricts ITSELF right before it reports ready. It keeps read and write access to its
own output directory and read/execute access to the Python install and system libraries. Every other path, a sibling
worker's directory included, is denied by the kernel. Linux only, through ``ctypes``: no new dependency.

This module imports only the standard library, so a test can load it by file path in a throwaway interpreter.

## Class `FilesystemIsolationError`

Landlock is unavailable or refused the ruleset; the worker must not serve.

## Attribute `NATIVE_THREAD_CAPS`

Type: `dict[str, str]`

## Function `exposing_root`

Return the first root that is, or contains, ``app_root`` or one of its private directories, else ``None``.

Landlock has no deny rules, so an application root beneath a readable root is readable whatever else is granted.

`exposing_root(app_root: Path, roots: Sequence[Path]) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app_root` | `Path` |  | The application root (navconfig ``BASE_DIR``). |
| `roots` | `Sequence[Path]` |  | Read-only roots, normally :func:`worker_read_paths`. |

Returns: `Path | None` — The covering root as given, or ``None``.

## Function `landlock_abi`

Return the kernel's Landlock ABI version, or 0 when Landlock is unavailable (non-Linux, ENOSYS, EOPNOTSUPP).

`landlock_abi() -> int`

Returns: `int`

## Attribute `logger`

## Function `native_thread_caps`

Environment caps an isolated worker needs at spawn on a kernel without TSYNC.

`native_thread_caps(abi: int) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `abi` | `int` |  | The kernel's Landlock ABI (:func:`landlock_abi`). |

Returns: `dict[str, str]` — ``{}`` when ``abi >= 8`` (TSYNC confines every thread); otherwise a copy of :data:`NATIVE_THREAD_CAPS`.

## Function `restrict_filesystem`

Restrict the CURRENT process: read and write own_dir, read and execute readable, nothing else.

On Landlock ABI 8+, TSYNC applies the domain to every thread in the process. Below ABI 8, the call is refused while
any other thread exists, including native threads; the Python-thread refusal still runs first. Call it on the
thread that runs untrusted code, after everything that needs wider access has run.

`restrict_filesystem(own_dir: Path, readable: Sequence[Path], *, app_root: Path | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `own_dir` | `Path` |  | The worker's private directory; it gets every handled right. |
| `readable` | `Sequence[Path]` |  | Read-only roots, normally :func:`worker_read_paths`. A path that no longer exists is skipped. |
| `app_root` | `Path \| None` | `None` | The application root (navconfig BASE_DIR); the call is refused when it lies beneath a readable root. |

Raises:

- `FilesystemIsolationError` — Another Python thread is alive, another native thread exists below Landlock ABI 8,
Landlock is unavailable, a syscall fails, or the application root lies beneath a readable root.

## Function `worker_read_paths`

Read-only roots a worker needs, chosen by provenance (FEAT-1065, issue:c21bdf08449d).

Candidates, in order: ``sys.prefix``, ``sys.base_prefix``, ``sys.exec_prefix``; ``sys.path`` directories equal to or
beneath one of them; ``sys.path`` directories declared by a site-directory ``.pth`` file or named in ``PYTHONPATH``;
/usr, /lib, /lib64, /etc, /dev/null, /dev/urandom. No other ``sys.path`` entry (the working directory, the
application root, settings/, agents/, plugins/) is granted. A path equal to or an ancestor of own_dir is dropped,
so no rule grants a sibling worker's directory. With ``app_root``, a declared directory equal to or an ancestor of
it, or equal to or beneath its env/, settings/, agents/ or plugins/ directory, is dropped too.

`worker_read_paths(own_dir: Path, *, app_root: Path | None = None) -> list[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `own_dir` | `Path` |  | The worker's private directory. |
| `app_root` | `Path \| None` | `None` | The application root (navconfig ``BASE_DIR``), or ``None``. |

Returns: `list[Path]` — Resolved, existing, de-duplicated paths, in candidate order.
