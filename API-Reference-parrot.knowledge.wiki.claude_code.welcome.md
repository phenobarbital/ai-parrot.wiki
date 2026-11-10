# parrot.knowledge.wiki.claude_code.welcome

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/claude_code/welcome.py)

Post-install welcome renderer for ``parrot claude install`` (FEAT-799).

## Attribute `APPARMOR_FIX`

## Alias `DoctorCheck`

Re-exported from [`parrot.self_.doctor.DoctorCheck`](API-Reference-parrot.self_.doctor).

## Attribute `SYSCTL_FIX`

## Attribute `VERIFY_CMD`

## Function `build_welcome_markdown`

Compose the welcome Markdown document without performing I/O.

`build_welcome_markdown(actions: list[str], bwrap_checks: list[DoctorCheck], sandbox_mode: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `actions` | `list[str]` |  | Completed integration-install actions. |
| `bwrap_checks` | `list[DoctorCheck]` |  | Linux Bubblewrap diagnostic results, if applicable. |
| `sandbox_mode` | `str \| None` |  | Chosen Claude Code sandbox mode, if one was selected. |

Returns: `str` — Render-ready Markdown for the post-install welcome.

## Alias `check_bwrap_sandbox`

Re-exported from [`parrot.self_.doctor.check_bwrap_sandbox`](API-Reference-parrot.self_.doctor).

## Function `current_sandbox_mode`

Return "native"/"legacy" as persisted for ``root``, or None if unset/unreadable.

`current_sandbox_mode(root: Path) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `str | None`

## Function `render_welcome`

Print a rich-text post-install welcome with OS guidance.

`render_welcome(actions: list[str], bwrap_checks: list[DoctorCheck], sandbox_mode: str | None, *, non_interactive: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `actions` | `list[str]` |  | Completed integration-install actions. |
| `bwrap_checks` | `list[DoctorCheck]` |  | Linux Bubblewrap diagnostic results, if applicable. |
| `sandbox_mode` | `str \| None` |  | Chosen Claude Code sandbox mode, if one was selected. |
| `non_interactive` | `bool` | `False` | Accepted for caller API stability; rendering is unchanged. |

## Function `run_bwrap_diagnostic`

Run the bwrap nested-userns diagnostic (Linux-only; empty list elsewhere).

`run_bwrap_diagnostic() -> list[DoctorCheck]`

Returns: `list[DoctorCheck]`

## Function `sandbox_mode_wizard`

Interactive sandbox-mode selection; returns the chosen mode ("native"/"legacy") or None (skipped).

`sandbox_mode_wizard(root: Path, *, non_interactive: bool = False, preset: str | None = None) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `non_interactive` | `bool` | `False` |  |
| `preset` | `str \| None` | `None` |  |

Returns: `str | None`

## Function `write_sandbox_mode`

Persist ``choice`` ("native"|"legacy"); return the resolved mode string written.

`write_sandbox_mode(root: Path, choice: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `choice` | `str` |  |  |

Returns: `str`
