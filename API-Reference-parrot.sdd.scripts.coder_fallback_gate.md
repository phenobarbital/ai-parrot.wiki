# parrot.sdd.scripts.coder_fallback_gate

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/sdd/scripts/coder_fallback_gate.py)

Coder fallback gate: PreToolUse gate and PostToolUse engine mark for ``sdd-worker`` sessions.

While the launcher verified ``parrot-sdd-coder`` reachable (``PARROT_SDD_CODER_PREFLIGHT=reachable``), the sequential
fallback (editing code, closing tasks) is refused until the engine has answered in this session. The PostToolUse
``mark`` mode records the engine outcome; the PreToolUse ``gate`` mode consults it.

Both modes use the worktree root the launcher froze in ``PARROT_SDD_SANDBOX_ROOTS`` (FEAT-1064), so changing directory
or nesting a repository under ``sdd/`` cannot move it. The gate lifts only for a mark that names this session and an
engine tool, read without following symlinks.

While the gate is active, a Monitor command is judged by the same Bash allowlist and the Agent tool is refused: both
would otherwise start work that the gate never sees (issue:0ec48d1391e6).

## Attribute `ALLOWED_SUMMARY`

## Attribute `EDIT_TOOLS`

## Attribute `ENGINE_TOOLS`

## Attribute `FALLBACK_ERROR_CODES`

## Attribute `MARK_DIR`

## Alias `PREFLIGHT_ENV`

Re-exported from [`parrot.sdd.scripts.coder_preflight.PREFLIGHT_ENV`](API-Reference-parrot.sdd.scripts.coder_preflight).

## Attribute `PRE_ENGINE_GIT`

Type: `tuple[str, ...]`

## Attribute `PRE_ENGINE_PARROT`

Type: `tuple[tuple[str, str, str], ...]`

## Attribute `PRE_ENGINE_PARROT_FLAGS`

Type: `dict[tuple[str, str, str], frozenset[str]]`

## Attribute `PRE_ENGINE_PROGRAMS`

Type: `frozenset[str]`

## Attribute `RAW_DENY_PATTERNS`

Type: `tuple[str, ...]`

## Attribute `REASON`

## Attribute `ROOTS_ENV`

## Attribute `SHELL_TOOLS`

## Attribute `SUBAGENT_TOOLS`

## Attribute `UUID_ONE_LINERS`

Type: `tuple[str, ...]`

## Function `bash_violation`

Return why the command may not run before the engine answered, or None when it may (FEAT-1064).

Rules, the first hit denies: the raw-text backstop (``RAW_DENY_PATTERNS``), opaque constructs (substitutions,
heredocs, newlines), comments, unquoted globs and shell operators, then per simple command the program allowlist
(git, parrot and python only from the root, never after ``cd``) and the redirection targets.

`bash_violation(command: str, *, root: Path, cwd: Path) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  | The Bash or Monitor command string. |
| `root` | `Path` |  | The canonical worktree root (``project_root``). |
| `cwd` | `Path` |  | The directory the command runs in (the payload ``cwd``). |

Returns: `str | None` — A short reason naming the offending construct, or ``None``.

Raises:

- `ValueError` — The command cannot be tokenised (unbalanced quotes); the caller fails closed.

## Function `engine_outcome`

Classify an engine tool result as ``("engine" | "engine_fallback", reason)`` or ``None``.

`engine_outcome(tool_name: str, tool_response: Any) -> tuple[str, str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `tool_response` | `Any` |  |  |

Returns: `tuple[str, str] | None`

## Function `gate_decision`

PreToolUse: deny fallback-only actions while the engine was verified reachable and has not answered.

`gate_decision(payload: dict[str, Any], *, environ: Mapping[str, str]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict[str, Any]` |  |  |
| `environ` | `Mapping[str, str]` |  |  |

Returns: `dict[str, Any]`

## Attribute `logger`

## Function `main`

Serve the gate (PreToolUse) or mark (PostToolUse) hook: stdin payload, one JSON line out, always exit 0.

`main(argv: Sequence[str] | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

## Function `mark_path`

Return the mark file of ``session_id`` under ``root``; ``ValueError`` for an unsafe session id.

`mark_path(root: Path, session_id: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `session_id` | `str` |  |  |

Returns: `Path`

## Function `project_root`

Return the canonical worktree root the gate and the mark use.

Order (FEAT-1064): the first part of the launcher's frozen ``PARROT_SDD_SANDBOX_ROOTS`` (exactly three non-empty
``os.pathsep`` parts, used whatever the payload ``cwd``), then ``CLAUDE_PROJECT_DIR`` when it names a directory,
then the git top-level of the payload ``cwd``. The session can write ``sdd/`` and change directory, so a root
derived from ``cwd`` alone can be steered.

`project_root(payload: Mapping[str, Any], environ: Mapping[str, str]) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Mapping[str, Any]` |  | The hook payload; ``cwd`` is read only by the last fallback. |
| `environ` | `Mapping[str, str]` |  | The hook process environment. |

Returns: `Path` — The root as an absolute, symlink-free path.

## Function `record_mark`

PostToolUse: persist the engine outcome for this session atomically; ``None`` when nothing to record.

`record_mark(payload: dict[str, Any], *, environ: Mapping[str, str] | None = None) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict[str, Any]` |  | The PostToolUse hook payload. |
| `environ` | `Mapping[str, str] \| None` | `None` | The hook environment (root resolution and the recorded preflight); ``None`` means ``os.environ``. |

Returns: `Path | None` — The mark path, or ``None`` when the tool result is not an engine outcome.

Raises:

- `ValueError` — The session id is unsafe, or a directory on the mark path is a symlink.

## Function `worktree_root`

Return the git top-level of ``cwd`` (5 s timeout), or ``cwd`` itself when git cannot answer.

`worktree_root(cwd: str | Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `str \| Path` |  |  |

Returns: `Path`
