# parrot.knowledge.wiki.ledger.sdd_meta

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/sdd_meta.py)

SDD flow-type frontmatter parser shared across SDD commands and agents.

This module is the single source of truth for reading and emitting the
YAML frontmatter block that brainstorm/proposal/spec documents carry to
declare their SDD flow type and base branch.

The contract is intentionally tiny: a Pydantic model with a cross-field
validator, a forgiving ``parse`` that returns sensible defaults when no
frontmatter is present (so legacy specs keep working), and a symmetric
``emit`` used by generation commands when scaffolding new documents.

## Attribute `DEFAULT_FEATURE_BASE`

Type: `str`

## Attribute `DEFAULT_HOTFIX_BASE`

Type: `str`

## Class `DocTaxonomy`

Organizational metadata of an SDD doc: the projects it concerns and its tags.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `projects` | `list[str]` |  |  |
| `tags` | `list[str]` |  |  |

## Class `FlowMeta`

SDD flow metadata derived from a doc's YAML frontmatter.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['feature', 'hotfix']` |  |  |
| `base_branch` | `str` |  |  |
| `hotfix_base` | `str` | `DEFAULT_HOTFIX_BASE` |  |

## Attribute `KNOWN_BRANCHES`

Type: `frozenset[str]`

## Attribute `KNOWN_PROJECTS`

Type: `frozenset[str]`

## Attribute `PROJECT_ALIASES`

Type: `dict[str, str]`

## Alias `SddConfig`

Re-exported from [`parrot.sdd.config.SddConfig`](API-Reference-parrot.sdd.config).

## Attribute `WORK_KIND_FLOW`

Type: `dict[str, tuple[str, str]]`

## Class `WorktreePlan`

Where a feature/hotfix worktree goes and what it branches from.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `path` | `str` |  |  |
| `base_ref` | `str` |  |  |

## Function `emit`

Render a ``FlowMeta`` as a Jekyll-style frontmatter block.

The returned string is suitable for prepending to a brainstorm,
proposal, or spec markdown file. It always ends with a newline so
the existing document body can be concatenated directly.

`emit(meta: FlowMeta) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `meta` | `FlowMeta` |  | The flow metadata to serialize. |

Returns: `str` — A string of the form ``"---\n<yaml>\n---\n"``.

## Alias `find_repo_root`

Re-exported from [`parrot.sdd.config.find_repo_root`](API-Reference-parrot.sdd.config).

## Alias `load_sdd_config`

Re-exported from [`parrot.sdd.config.load_sdd_config`](API-Reference-parrot.sdd.config).

## Attribute `logger`

## Function `normalize_project`

Normalize like a tag, then map through ``PROJECT_ALIASES``.

Logs a warning (never raises) when the canonical value is not in ``known``
(``None`` means ``KNOWN_PROJECTS``).

`normalize_project(raw: str, *, known: frozenset[str] | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `str` |  |  |
| `known` | `frozenset[str] \| None` | `None` |  |

Returns: `str`

Raises:

- `ValueError` — only when the value is malformed (see :func:`normalize_tag`).

## Function `normalize_tag`

Normalize a tag: lowercase, trim, whitespace/underscore runs -> '-', collapse '--', strip '-'.

`normalize_tag(raw: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `str` |  |  |

Returns: `str`

Raises:

- `ValueError` — when the result does not match ``^[a-z0-9][a-z0-9-]{0,39}$``.

## Function `parse`

Parse YAML frontmatter from a brainstorm/proposal/spec markdown file.

The frontmatter block, when present, must be the first thing in the
file: a line containing only ``---``, the YAML body, and a closing
``---`` line. Anything before the opening ``---`` (including a UTF-8
BOM or leading whitespace) means the file is treated as having no
frontmatter and the defaults are returned.

`parse(doc_path: Path, *, config: SddConfig | None = None) -> FlowMeta`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_path` | `Path` |  | Path to the markdown file to inspect. |
| `config` | `SddConfig \| None` | `None` | SDD configuration; ``None`` loads ``sdd/config.json`` of the document's repository. |

Returns: `FlowMeta` — ``FlowMeta(type="feature", base_branch=<configured base>)`` when no frontmatter is present (backwards-compat for in-flight specs); otherwise a fully-validated ``FlowMeta``. A ``/sdd-brief`` block (``kind: brief``) without ``type`` gets ``type="hotfix"`` when its ``base_branch`` is the configured hotfix base, else ``"feature"``.

Raises:

- `pydantic.ValidationError` — When frontmatter is present but
invalid (e.g. ``type: hotfix`` without ``base_branch: main``).

## Function `parse_taxonomy`

Parse ``projects``/``tags`` from a brainstorm/proposal/spec frontmatter (FEAT-576).

`parse_taxonomy(doc_path: Path, *, config: SddConfig | None = None) -> DocTaxonomy`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_path` | `Path` |  | Markdown document to inspect. |
| `config` | `SddConfig \| None` | `None` | SDD configuration; ``None`` loads the document's repository config. A configured ``projects`` list replaces ``KNOWN_PROJECTS`` as the (warn-only) vocabulary. |

Returns: `DocTaxonomy` — A ``DocTaxonomy``; empty lists when the doc has no frontmatter or no keys.

Raises:

- `pydantic.ValidationError` — when a tag/project is malformed.

## Function `plan_worktree`

Resolve the canonical worktree name, path and base ref for a run.

Naming (confirmed canonical 2026-09-11 — it is what /sdd-done greps on):
  * ``type == "feature"`` -> ``feat-<feature_id>-<slug>``, e.g.
    ``feat-FEAT-552-worktree-creation-ownership``. The doubled
    ``feat-FEAT-`` prefix is intentional, not a bug.
  * ``type == "hotfix"``  -> ``hotfix-<jira_key>-<slug>`` (FEAT-466: a
    hotfix reserves no FEAT-<NNN>; its identity is the Jira key).

``base_ref`` is always ``origin/<meta.base_branch>`` so a worktree can
never inherit an unpushed local HEAD. For a hotfix that is ``origin/main``
by construction — ``FlowMeta`` already refuses any other base branch for
a hotfix (see ``_hotfix_implies_main``).

`plan_worktree(meta: FlowMeta, *, slug: str, feature_id: str | None = None, jira_key: str | None = None) -> WorktreePlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `meta` | `FlowMeta` |  | Resolved flow metadata. |
| `slug` | `str` |  | Feature slug, kebab-case. |
| `feature_id` | `str \| None` | `None` | ``FEAT-<NNN>``; required when ``meta.type == "feature"``. |
| `jira_key` | `str \| None` | `None` | Jira issue key; required when ``meta.type == "hotfix"``. |

Returns: `WorktreePlan` — A ``WorktreePlan`` whose ``path`` is built from func:`worktree_root_setting`.

Raises:

- `ValueError` — When ``slug`` is empty or blank; when a feature run has no
``feature_id`` or one not matching ``^FEAT-\d+$``; when a hotfix
run has no ``jira_key``.

## Function `read_declared_base_branch`

Return the ``base_branch`` a document's YAML frontmatter declares, or ``None``.

``None`` means "nothing declared": the file is missing or unreadable, has no leading
frontmatter block, the YAML is malformed, the block is not a mapping, or
``base_branch`` is absent, not a string, or blank. Callers decide the default —
this function never does and never raises.

`read_declared_base_branch(doc_path: Path) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_path` | `Path` |  |  |

Returns: `str | None`

## Function `resolve_flow`

Resolve the SDD flow type and base branch for a run.

Precedence, highest first:
  1. ``type_override`` / ``base_branch_override`` (explicit caller intent)
  2. ``doc_path`` frontmatter, when the path is given AND exists
  3. ``WORK_KIND_FLOW[kind]``
  4. ``("feature", <configured base_branch>)``

Levels 1 and 2/3 compose: an explicit ``base_branch_override`` with no
``type_override`` keeps the type resolved from the lower level, and vice
versa. This is what lets the console override only the base branch.

`resolve_flow(*, kind: str | None = None, doc_path: Path | None = None, type_override: str | None = None, base_branch_override: str | None = None, config: SddConfig | None = None) -> FlowMeta`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str \| None` | `None` | A ``WorkKind`` value (``"bug"``/``"enhancement"``/ ``"new_feature"``). Unknown or ``None`` falls through to the default. |
| `doc_path` | `Path \| None` | `None` | Optional brainstorm/proposal/spec whose frontmatter should be consulted. A path that does not exist is treated as "no document", NOT as an error. |
| `type_override` | `str \| None` | `None` | Explicit ``"feature"``/``"hotfix"``. |
| `base_branch_override` | `str \| None` | `None` | Explicit branch name. |
| `config` | `SddConfig \| None` | `None` | SDD configuration; ``None`` loads ``sdd/config.json`` of the repository holding ``doc_path`` (or the cwd). Absent file means today's ``dev``/``main`` defaults. |

Returns: `FlowMeta` — A validated ``FlowMeta``.

Raises:

- `ValueError` — When the resolved combination is invalid — e.g.
``type="hotfix"`` with a base branch other than the configured hotfix base. Raised
by ``FlowMeta``'s own validator, not re-implemented here.

## Alias `worktree_root_setting`

Re-exported from [`parrot.sdd.config.worktree_root_setting`](API-Reference-parrot.sdd.config).
