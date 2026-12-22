# parrot.cli.modes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/cli/modes.py)

UI mode resolution and per-user CLI state paths for ``parrot agent`` (FEAT-573 M2).

## Class `SessionPointer`

Last conversation session used with an agent (for ``--session last``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `last_session_id` | `str` |  |  |
| `updated_at` | `datetime` |  |  |

## Class `UIMode`

Presentation mode requested on the command line.

## Class `UIModeError`

Raised when an explicitly requested mode cannot run on this terminal.

## Function `agent_slug`

Filesystem-safe slug: lowercase, ``[^a-z0-9._-]`` → ``_``, no leading dots.

`agent_slug(agent_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

Returns: `str`

## Function `cli_state_dir`

``parrot.launcher.parrot_home()`` (``$PARROT_HOME`` or ``~/.parrot``) + ``cli``; created ``0o700``.

`cli_state_dir() -> Path`

Returns: `Path`

## Function `history_path`

``cli_state_dir()/history/<slug>.txt`` (prompt_toolkit FileHistory format); file mode ``0o600`` when present.

`history_path(agent_name: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

Returns: `Path`

## Function `is_interactive`

True when both streams are TTYs; False selects batch/line mode.

`is_interactive(*, stdin_isatty: bool, stdout_isatty: bool) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stdin_isatty` | `bool` |  |  |
| `stdout_isatty` | `bool` |  |  |

Returns: `bool`

## Function `load_session_pointer`

Read ``cli_state_dir()/sessions/<slug>.json``; ``None`` when absent or invalid.

`load_session_pointer(agent_name: str) -> Optional[SessionPointer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

Returns: `Optional[SessionPointer]`

## Attribute `logger`

## Alias `parrot_home`

Re-exported from [`parrot.launcher.parrot_home`](API-Reference-parrot.launcher).

## Function `resolve_ui_mode`

Resolve ``AUTO`` to ``INLINE`` or ``TUI``; pass ``INLINE``/``TUI`` through.

`resolve_ui_mode(requested: UIMode, *, stdin_isatty: bool, stdout_isatty: bool, term: Optional[str]) -> UIMode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requested` | `UIMode` |  |  |
| `stdin_isatty` | `bool` |  |  |
| `stdout_isatty` | `bool` |  |  |
| `term` | `Optional[str]` |  |  |

Returns: `UIMode`

Raises:

- `UIModeError` — when ``TUI`` is requested explicitly but the streams are not both TTYs
(or ``TERM`` is ``dumb``).

## Function `save_session_pointer`

Atomic write (tmp + ``os.replace``) of the pointer file, mode ``0o600``.

`save_session_pointer(agent_name: str, session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `session_id` | `str` |  |  |
