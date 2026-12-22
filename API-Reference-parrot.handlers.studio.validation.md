# parrot.handlers.studio.validation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/studio/validation.py)

Static validator for Studio draft agents (FEAT-467 TASK-2513).

Pure static analysis — the draft source is NEVER imported or executed
here. That only happens on explicit activation (``POST
.../drafts/{name}/activate``), and only after this validator reports
``passed=True`` (spec §7 "Draft import side effects": the AST allowlist
must run BEFORE any import — the gate IS the security boundary).

## Alias `DraftValidationReport`

Re-exported from [`parrot.handlers.studio.models.DraftValidationReport`](API-Reference-parrot.handlers.studio.models).

## Attribute `KNOWN_BOT_BASE_NAMES`

## Function `detect_base_class`

Return the detected AbstractBot-family base name, or ``None``.

Best-effort — returns ``None`` on a parse error, or when the source
does not contain exactly one recognizable bot subclass. Callers
should only trust this after :func:`validate_draft` has reported
``passed=True`` for the same source.

`detect_base_class(source: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Draft Python source text. |

Returns: `str | None` — The matched base class name, or ``None``.

## Function `validate_draft`

Statically validate a draft agent's Python source.

Checks (spec §3 Module 5, hardened per adversarial review):
  - Syntax is valid Python (``ast.parse``).
  - Every import's top-level module is ``parrot``/``parrot_tools`` or
    a member of the SAFE stdlib allowlist — no arbitrary third-party
    imports, and no process/filesystem/network/dynamic-import stdlib
    modules (``os``, ``subprocess``, ``socket``, ``importlib``, ...).
  - No relative imports.
  - No calls to ``exec``/``eval``/``__import__``/``compile``/
    ``breakpoint`` — in bare-name OR attribute form (plus a set of
    process-spawning attribute names like ``.system()``/``.popen()``).
  - Exactly ONE class derives (by base NAME) from a known
    AbstractBot-family base class.

`validate_draft(source: str) -> DraftValidationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | The draft's raw Python source text. |

Returns: `DraftValidationReport` — class:`~parrot.handlers.studio.models.DraftValidationReport` — ``passed=True`` only when every check above succeeds; otherwise ``errors`` lists every finding with its line number and a stable ``code``.
