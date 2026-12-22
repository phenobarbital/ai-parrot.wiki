# parrot.sdd.deny_rules

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/sdd/deny_rules.py)

Over-broad ``Read(...)`` deny rules in Claude Code settings.

Claude Code's native sandbox applies every ``permissions.deny`` ``Read(<pattern>)`` rule as a read block. A
pattern written to protect secrets (``Read(**/credentials*)``) also hides ordinary source files of the same
name: ``redis/credentials.py`` inside the venv (``import redis`` then fails) and the repository's own
``credentials.py`` modules (which ``git status`` then reports as modified).

This module finds such rules and, when a strictly narrower equivalent exists, rewrites them. It never widens
a rule and never changes one without being asked: ``narrow_deny_rules`` is called only behind an explicit
confirmation (``parrot sdd install --fix-deny-rules``).

## Attribute `CODE_SUFFIXES`

Type: `frozenset[str]`

## Attribute `DATA_SUFFIXES`

Type: `tuple[str, ...]`

## Class `DenyRuleFinding`

One ``Read(...)`` deny rule that hides files it was not written to protect.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `Path` |  |  |
| `rule` | `str` |  |  |
| `pattern` | `str` |  |  |
| `tracked` | `list[str]` |  |  |
| `modules` | `list[str]` |  |  |
| `replacement` | `list[str] \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `hides_code` | `bool` | True when an installed module or a tracked source file is hidden. |

### Method `DenyRuleFinding.describe`

One-line summary: the rule, where it lives and what it hides.

`describe() -> str`

Returns: `str`

### Method `DenyRuleFinding.remedy`

The narrower rules to use instead, or the manual instruction when none can be derived.

`remedy() -> str`

Returns: `str`

## Attribute `REPO_SETTINGS`

Type: `tuple[str, ...]`

## Function `default_venvs`

The venvs a session in ``root`` imports from: the project ``.venv`` and the running interpreter's.

`default_venvs(root: Path) -> list[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `list[Path]`

## Attribute `logger`

## Function `narrow_deny_rules`

Replace each fixable finding's rule with its narrower equivalents, inside the repository only.

A user-global settings file is never written: its findings are returned as warnings. The file is
rewritten atomically by the installer's JSON writer, keeping every other key and rule in place.

`narrow_deny_rules(root: Path, findings: list[DenyRuleFinding]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root; only settings files below it are modified. |
| `findings` | `list[DenyRuleFinding]` |  | Findings from ``scan_deny_rules``. |

Returns: `list[str]` — Action log; lines that changed nothing start with ``warning:``.

## Function `read_patterns`

Patterns of the ``Read(...)`` deny rules in one settings file, in file order.

`read_patterns(path: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

Returns: `list[str]`

## Function `scan_deny_rules`

Find ``Read(...)`` deny rules that hide tracked files or installed modules.

`scan_deny_rules(root: Path, *, venvs: list[Path] | None = None, include_user: bool = True) -> list[DenyRuleFinding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root (the primary checkout). |
| `venvs` | `list[Path] \| None` | `None` | Venvs whose installed modules must stay readable; default ``default_venvs(root)``. |
| `include_user` | `bool` | `True` | Also read the user-global ``~/.claude/settings.json``. |

Returns: `list[DenyRuleFinding]` — One finding per offending rule, in settings-file order. Never raises for a missing or malformed settings file: such a file contributes no finding.
