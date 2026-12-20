# parrot.self_.doctor

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/self_/doctor.py)

`parrot self doctor` checks (FEAT-633, spec §3 M3; rev 0.2 C14/C15; rev 0.5 C20/C23/C24). Read-only diagnostics.

Scopes: "runtime-only" (bootstrap: uv, Python, entry points, PATH, parrot_tools.wiki — offline, repo-free),
"full" (runtime + host configs + toolkits + SDD readiness iff <root>/sdd exists),
"sdd" (full with SDD readiness forced). Every parrot.sdd.* import is lazy and absence-tolerant.

Repo-only installs: when no managed runtime exists under ``parrot_home()`` and the doctor itself runs from
another venv (ai-parrot installed in a project ``.venv``), the runtime block checks THAT venv instead of
reporting the absent ``~/.parrot`` layout as broken (see ``project_runtime``).

## Class `DoctorCheck`

One diagnostic result. ``informational`` checks never fail doctor (C15 host-CLI checks, warnings).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `ok` | `bool` |  |  |
| `detail` | `str` | `''` |  |
| `fix` | `str` | `''` |  |
| `informational` | `bool` | `False` |  |

## Attribute `DoctorScope`

## Attribute `GIT_TIMEOUT_S`

Type: `float`

## Attribute `HOST_CLIS`

Type: `dict[str, str]`

## Alias `InstallRoot`

Re-exported from [`parrot.launcher.InstallRoot`](API-Reference-parrot.launcher).

## Alias `MANAGED_PYTHON`

Re-exported from [`parrot.launcher.MANAGED_PYTHON`](API-Reference-parrot.launcher).

## Attribute `PARROT_MCP_KEYS`

Type: `frozenset[str]`

## Attribute `RUNTIME_ENTRYPOINTS`

Type: `tuple[str, ...]`

## Attribute `SDD_LEDGER`

## Attribute `SDD_TOOL_FIXES`

Type: `tuple[tuple[str, str], ...]`

## Alias `UV_MAX_VERSION`

Re-exported from [`parrot.self_.uv.UV_MAX_VERSION`](API-Reference-parrot.self_.uv).

## Alias `UV_MIN_VERSION`

Re-exported from [`parrot.self_.uv.UV_MIN_VERSION`](API-Reference-parrot.self_.uv).

## Function `check_bwrap_sandbox`

Linux-only: verify that Bubblewrap can create nested user namespaces.

Both Claude Code's native sandbox and the SDD worktree sandbox use bwrap;
the combination requires nested userns.  On non-Linux platforms bwrap is not
used, so the check is skipped silently.

`check_bwrap_sandbox() -> list[DoctorCheck]`

Returns: `list[DoctorCheck]`

## Function `failed`

Non-informational failures — the only thing that makes ``parrot self doctor`` exit 1.

`failed(checks: list[DoctorCheck]) -> list[DoctorCheck]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `checks` | `list[DoctorCheck]` |  |  |

Returns: `list[DoctorCheck]`

## Function `installed_version`

ai-parrot version installed in ``venv`` (None when absent or not queryable).

`installed_version(venv: Path) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `venv` | `Path` |  |  |

Returns: `str | None`

## Alias `is_managed`

Re-exported from [`parrot.launcher.is_managed`](API-Reference-parrot.launcher).

## Alias `legacy_uv_files`

Re-exported from [`parrot.self_.uv.legacy_uv_files`](API-Reference-parrot.self_.uv).

## Attribute `logger`

## Alias `managed_venv`

Re-exported from [`parrot.self_.components.managed_venv`](API-Reference-parrot.self_.components).

## Alias `parrot_home`

Re-exported from [`parrot.launcher.parrot_home`](API-Reference-parrot.launcher).

## Function `project_runtime`

Return the venv the doctor runs from when the install is repo-only, else None.

Repo-only means both: nothing of the managed runtime exists (neither ``parrot_home()/venv`` nor the
``parrot`` shim under ``parrot_home()/bin``), and this interpreter is a venv other than the managed one.
A partially installed managed runtime is NOT repo-only: it stays under the managed checks so the
breakage is reported.

`project_runtime() -> Path | None`

Returns: `Path | None`

## Alias `resolve_uv`

Re-exported from [`parrot.self_.uv.resolve_uv`](API-Reference-parrot.self_.uv).

## Function `run_doctor`

Run the checks of ``scope`` in spec order; never raises for a broken environment.

"runtime-only" (C14 bootstrap) touches neither ``root`` nor the network and includes parrot_tools.wiki
and the ai-parrot / ai-parrot-tools version lockstep (rev 0.5 C20, TASK-5117); "full" adds host configs, toolkits and — iff ``root/sdd`` exists — the C15 SDD readiness checks;
"sdd" forces the latter.

In a repo-only install (``project_runtime()``) the runtime block checks the project venv the doctor runs
from, in every scope, instead of the managed runtime that was never installed.

`run_doctor(root: Path, *, scope: DoctorScope = 'full', install_root: InstallRoot | None = None) -> list[DoctorCheck]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `scope` | `DoctorScope` | `'full'` |  |
| `install_root` | `InstallRoot \| None` | `None` |  |

Returns: `list[DoctorCheck]`

## Alias `script_path`

Re-exported from [`parrot.launcher.script_path`](API-Reference-parrot.launcher).
