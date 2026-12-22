# parrot.knowledge.wiki.claude_code.hook

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/claude_code/hook.py)

PreToolUse hook runtime for the Claude Code wiki integration.

Invoked by Claude Code as ``wikitoolkit claude-hook`` before
search-style tool calls (``Grep``/``Glob``/``Read``).  Reads the hook
payload from stdin and — when the repository has a built wiki plane —
emits a non-blocking JSON nudge (``hookSpecificOutput.additionalContext``)
steering the assistant toward ``wikitoolkit query "<question>"``
instead of scanning raw files.

Design constraints:

- **Never blocks**: no ``permissionDecision`` is emitted, so the
  normal permission flow is untouched; the nudge is context only.
- **Never breaks the session**: any error exits 0 silently.
- **Throttled**: at most one nudge per cooldown window (default 300 s,
  configurable via ``claude.nudge_cooldown_seconds`` in
  ``.parrot/wiki.json``) so search-heavy turns are not spammed.
- **Fast**: module imports are stdlib-only; the pydantic config is loaded
  only for payloads a stdlib prefilter cannot reject (FEAT-595).

## Alias `CODE_SUFFIXES`

Re-exported from [`parrot.knowledge.wiki.file_suffixes.CODE_SUFFIXES`](API-Reference-parrot.knowledge.wiki.file_suffixes).

## Alias `DOC_SUFFIXES`

Re-exported from [`parrot.knowledge.wiki.file_suffixes.DOC_SUFFIXES`](API-Reference-parrot.knowledge.wiki.file_suffixes).

## Alias `NUDGE_TEXT`

Re-exported from [`parrot.knowledge.wiki.claude_code.assets.NUDGE_TEXT`](API-Reference-parrot.knowledge.wiki.claude_code.assets).

## Attribute `STATE_FILENAME`

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Function `build_nudge`

Decide whether the hook payload deserves a wiki nudge.

`build_nudge(payload: dict[str, Any], root: Optional[Path] = None, config: Optional[WikiProjectConfig] = None, now: Optional[float] = None) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict[str, Any]` |  | Parsed PreToolUse hook payload (``tool_name``, ``tool_input``, ``cwd``...). |
| `root` | `Optional[Path]` | `None` | Repository root override (resolved from ``cwd`` when omitted). |
| `config` | `Optional[WikiProjectConfig]` | `None` | Project config override (loaded from ``root`` when omitted). |
| `now` | `Optional[float]` | `None` | Clock override for tests. |

Returns: `Optional[dict[str, Any]]` — The hook response JSON object, or ``None`` when no nudge should be emitted.

## Function `run_pre_tool_use_hook`

Entry point for ``wikitoolkit claude-hook`` / ``parrot claude hook``.

Reads the hook payload from stdin, prints the nudge JSON (if any)
to stdout, and always returns 0 so a misconfigured hook can never
block the assistant.

`run_pre_tool_use_hook(stdin: Optional[TextIO] = None, stdout: Optional[TextIO] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stdin` | `Optional[TextIO]` | `None` | Input stream override for tests. |
| `stdout` | `Optional[TextIO]` | `None` | Output stream override for tests. |

Returns: `int` — Process exit code (always 0).
