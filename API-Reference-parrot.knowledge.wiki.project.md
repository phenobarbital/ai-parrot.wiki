# parrot.knowledge.wiki.project

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/project.py)

Per-repository wiki configuration for the ``wikitoolkit`` CLI.

A repository that uses the LLM Wiki as its codebase knowledge plane
carries a small JSON config at ``.parrot/wiki.json`` (relative to the
repo root).  The config records where the retrieval plane lives and
how the repo is scanned, and is what the Claude Code integration
(``parrot claude install``) reads to find the wiki from hooks.

All helpers here are dependency-light (stdlib + pydantic) so the
PreToolUse hook can import them with minimal startup cost.

## Attribute `CONFIG_FILENAME`

## Class `ClaudeIntegrationConfig`

Settings for the Claude Code integration.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `nudge_cooldown_seconds` | `int` | `60` | Minimum seconds between two hook nudges, so search-heavy turns are not spammed. |
| `nudge_tools` | `list[str]` |  | Tool names the PreToolUse nudge applies to. |

## Attribute `DEFAULT_TICKET_STATUS_MAP`

Type: `dict[str, str]`

## Alias `DecisionConfig`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionConfig`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ExperienceConfig`

Re-exported from [`parrot.knowledge.wiki.experience.models.ExperienceConfig`](API-Reference-parrot.knowledge.wiki.experience.models).

## Attribute `GLOBAL_REGISTRY_FILENAME`

## Class `GlobalWikiRegistry`

The per-user namespace registry stored at ``PARROT_HOME/wikis.json``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `int` | `1` | Schema version of the registry file. |
| `namespaces` | `dict[str, WikiNamespaceConfig]` |  | Namespace name -> entry. |

## Class `InboxConfig`

Repository-contained inbox, archive and projection settings (FEAT-626).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dir` | `str` | `'inbox'` | Inbox directory, absolute or relative to the project root. |
| `archive_dir` | `str` | `f'{PARROT_DIR}/archive'` | Archive directory, absolute or relative to the project root. |
| `rejected_subdir` | `str` | `'rejected'` | Single-segment rejected folder under the archive. |
| `markdown_dir` | `str \| None` | `None` | Markdown projection directory; defaults to <storage_dir>/inbox. |
| `date_format` | `str` | `'%Y-%m-%d'` | strftime format for dated archive folders. |
| `stage_git` | `bool` | `True` | Stage archived and projected files in git. |
| `max_candidates` | `int` | `20` | Maximum candidates per run. |
| `lock_timeout` | `float` | `30.0` | Seconds to wait for the inbox lock. |
| `stability_window` | `float` | `3.0` | Seconds a candidate's size and mtime must stay unchanged before ingestion (0 disables the gate). |
| `stability_poll_interval` | `float` | `1.5` | Seconds between the size/mtime samples that prove a candidate is stable. |

## Attribute `LOCK_FILENAME`

## Attribute `NS_SEPARATOR`

## Class `ObsidianSyncConfig`

Settings for ``wikitoolkit sync obsidian`` (wiki plane -> vault mirror).

Declares WHAT is mirrored into the Obsidian vault and WHERE it lands:
which page categories are synchronized and which vault folder each
category maps onto. Lives under ``obsidian_sync`` in
``.parrot/wiki.json`` (and can be overridden per environment via the
:class:`WikiEnvOverlay`).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `vault_dir` | `str \| None` | `None` | Target Obsidian vault root. Falls back to the project's :attr:`WikiProjectConfig.vault_dir` (then to the project root itself when it is a vault) via ``resolve_vault_dir``. |
| `root_folder` | `str` | `'LLM Wiki'` | Vault-relative folder all synced notes live under. Keeps the mirror clearly separated from hand-written notes. |
| `categories` | `list[str]` |  | Page categories to synchronize. Empty means every category found in the plane. |
| `folders` | `dict[str, str]` |  | Category -> vault folder overrides. A category not named here defaults to its pluralized directory name (the same convention as the OKF export: ``entity`` -> ``entities/``). |
| `namespaces` | `list[str]` |  | Which wiki planes to mirror: ``"local"`` (the project's own plane, the default) and/or the names of declared federated namespaces. ``"all"`` expands to the local plane plus every declared namespace. |
| `prune` | `bool` | `False` | Also delete previously synced notes whose page no longer exists (or is no longer selected). Only notes carrying the sync marker frontmatter are ever deleted. |

## Attribute `PARROT_DIR`

## Attribute `REMOTE_URL_ENV`

## Attribute `RESERVED_NAMESPACE_NAMES`

## Alias `SQLitePragmaPolicy`

Re-exported from [`parrot.knowledge.wiki.store.SQLitePragmaPolicy`](API-Reference-parrot.knowledge.wiki.store).

## Alias `SchemaPlaneConfig`

Re-exported from [`parrot.knowledge.wiki.schema.models.SchemaPlaneConfig`](API-Reference-parrot.knowledge.wiki.schema.models).

## Class `StandupConfig`

Daily and period brief settings, safe to import on the hook fast path.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `default_language` | `Literal['en', 'es']` | `'en'` | Brief language (``en`` or ``es``). |
| `horizon_days` | `int` | `7` | Look-ahead/look-back window in days (1-90). |
| `timezone` | `str \| None` | `None` | IANA timezone name; ``None`` means system local. |
| `week_start` | `Literal['monday', 'sunday']` | `'monday'` | First day of the week for period briefs. |
| `out_dir` | `str \| None` | `None` | Output directory for brief files; ``None`` uses the default. |
| `me` | `StandupIdentityConfig` |  | Personal identity used to filter briefs. |
| `ticket_status_map` | `dict[str, str]` |  | Raw Jira status name to canonical ticket status. |
| `project_map` | `dict[str, str]` |  | Jira key / SDD slug to project page id or label. |
| `stale_ticket_days` | `int` | `10` | Days after which an untouched ticket is stale. |
| `stale_decision_days` | `int` | `14` | Days after which a proposed decision is stale. |
| `llm_env` | `str` | `'WIKI_LIGHTWEIGHT_MODEL'` | Environment variable naming the lightweight summarisation model. |

## Class `StandupIdentityConfig`

Explicit non-secret wiki/Jira identity and task-assignment aliases.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `wiki` | `str \| None` | `None` | Wiki identity (``human:<user>``); resolved automatically when omitted. |
| `jira_account_id` | `str \| None` | `None` | Jira account id used for personal ticket filtering. |
| `jira_display_name` | `str \| None` | `None` | Jira display name, used as a fallback match only. |
| `aliases` | `list[str]` |  | Extra ``assigned_to`` values treated as "me" in the task index. |

## Class `WikiConfigError`

Raised when an existing ``.parrot/wiki.json`` cannot be used.

## Class `WikiEffectiveConfig`

The config actually in effect, with provenance.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `WikiProjectConfig` |  | The merged result — base :class:`WikiProjectConfig` with the active environment's overlay applied, if any. |
| `env` | `str` |  | The resolved environment name (see :func:`resolve_wiki_env`). |
| `overlay_path` | `Path \| None` | `None` | The overlay file that was merged in, or ``None`` when no overlay exists for ``env`` and ``config`` is the base config unchanged. |

## Class `WikiEnvOverlay`

A partial :class:`WikiProjectConfig` layered per-environment.

Every field is optional: only the settings the overlay wants to
override are set, and everything else falls back to the committed
base ``.parrot/wiki.json`` (see :func:`load_effective_config`).

Deliberately carries **no** credential/host/port/password fields —
those always resolve via navconfig from ``env/{ENV}/.env``
(:func:`resolve_arango_params`). ``extra="forbid"`` makes an
accidental (or malicious) secret-like key in an overlay file a hard
load-time failure instead of a silent pass-through.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str \| None` | `None` | Retrieval-plane backend for this environment. |
| `storage_dir` | `str \| None` | `None` | Wiki storage directory override. |
| `arango_database` | `str \| None` | `None` | ArangoDB database name override. |
| `arango_credentials_env` | `str \| None` | `None` | Env var prefix override. |
| `arango_text_analyzer` | `str \| None` | `None` | ArangoSearch text analyzer override. |
| `namespaces` | `dict[str, WikiNamespaceConfig] \| None` | `None` | Namespace overrides, merged per-key over the base (see :func:`load_effective_config`) rather than replacing the whole mapping. |
| `vault_dir` | `str \| None` | `None` | Obsidian vault directory override. |
| `obsidian_sync` | `ObsidianSyncConfig \| None` | `None` | Obsidian sync settings override (replaced wholesale, like every non-namespace overlay field). |
| `sync_graph` | `bool \| None` | `None` | GraphIndex mirroring override. |
| `body_max_chars` | `int \| None` | `None` | Page body length cap override. |
| `max_file_kb` | `int \| None` | `None` | Scanned file size cap override. |
| `include_suffixes` | `list[str] \| None` | `None` | Scanned file suffixes override. |
| `exclude_dirs` | `list[str] \| None` | `None` | Extra pruned directory names override. |
| `claude` | `ClaudeIntegrationConfig \| None` | `None` | Claude Code integration settings override. |
| `remote` | `WikiRemoteConfig \| None` | `None` | Remote wikitoolkit MCP server configuration override. |
| `standup` | `StandupConfig \| None` | `None` | Standup settings override (replaced wholesale). |
| `inbox` | `InboxConfig \| None` | `None` |  |

## Class `WikiNamespaceConfig`

One federated namespace: a named pointer to another wiki plane.

Exactly one of :attr:`path`, :attr:`store`, :attr:`database` or
:attr:`vault` must be set — that choice is the entry's :attr:`kind`
and decides how :func:`parrot.knowledge.wiki.federation.resolve_namespaces`
opens it.

Relative ``path`` / ``store`` / ``vault`` values are resolved against
the directory of the registry that declares them: the repo root for
entries in ``.parrot/wiki.json``, and ``PARROT_HOME`` (``~/.parrot``)
for entries in the global ``wikis.json`` — see
:func:`resolve_entry_base`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str \| None` | `None` | Root of another wiki project (its ``.parrot/wiki.json`` is loaded to find the plane). |
| `store` | `str \| None` | `None` | Pre-built store directory (holds ``wiki.db`` for sqlite). |
| `backend` | `str` | `'sqlite'` | Backend used for a ``store`` entry; forced to ``arangodb`` when :attr:`database` is set and ``backend`` was left at its ``sqlite``/``memory`` default. An explicit non-built-in value (a satellite-registered backend, FEAT-449 M7 — see ``wiki/store.py``'s ``register_wiki_backend``) survives unchanged on a ``database`` entry. |
| `database` | `str \| None` | `None` | ArangoDB database name holding the plane. |
| `credentials_env` | `str` | `'ARANGODB'` | Env var prefix for ArangoDB credentials. |
| `vault` | `str \| None` | `None` | Obsidian vault root; resolved exactly like :attr:`path`. |
| `description` | `str` | `''` | Human-readable purpose, shown by ``ns list`` and reserved for v2 intent routing. |
| `weight` | `float` | `1.0` | Multiplier applied to this namespace's normalised scores when merging broadcast results. |
| `overlay_prefixes` | `list[str]` |  | Id kinds owned by this namespace (FEAT-566 M13). Non-empty makes this an overlay namespace where bare ids with these kinds route here. Bare-id routing only works when no two overlays claim the same prefix. Examples: ['issue', 'task'] |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['path', 'store', 'database', 'vault']` | Which source field this entry uses. |
| `target` | `str` | The value of the active source field (path / store / db / vault). |

## Class `WikiProjectConfig`

Repository-level wiki configuration (``.parrot/wiki.json``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `wiki_name` | `str` | `'codebase'` | Wiki identifier; defaults to the repo directory name. |
| `storage_dir` | `str` | `f'{PARROT_DIR}/wiki'` | Wiki storage directory, relative to the repo root. |
| `glossary_source` | `str` | `'wiki/glossary'` | Tracked Markdown term directory, relative to the project root. |
| `backend` | `str` | `'sqlite'` | Retrieval-plane backend (``sqlite``, ``memory``, or ``arangodb``). |
| `include_suffixes` | `list[str]` |  | File suffixes scanned into the wiki; empty means the scanner defaults. |
| `exclude_dirs` | `list[str]` |  | Extra directory names pruned during scans. |
| `body_max_chars` | `int` | `16000` | Cap on stored page body length. |
| `max_file_kb` | `int` | `512` | Files larger than this many KiB are skipped. |
| `claude` | `ClaudeIntegrationConfig` |  | Claude Code integration settings. |
| `sync_graph` | `bool` | `False` | When ``True``, authoring commands (``remember`` / ``link``) also mirror their writes into the project's GraphIndex plane (``.parrot/graph/``) as audited commits. |
| `remote` | `WikiRemoteConfig \| None` | `None` | Remote wikitoolkit MCP server configuration. |
| `arango_database` | `str \| None` | `None` | ArangoDB database name for the ``arangodb`` backend; defaults to ``wiki_{wiki_name}`` when omitted. |
| `arango_credentials_env` | `str` | `'ARANGODB'` | Env var prefix used to resolve ArangoDB credentials (e.g. ``ARANGODB`` -> ``ARANGODB_HOST``, ``ARANGODB_PASSWORD``, ...). |
| `arango_text_analyzer` | `str` | `'text_en'` | ArangoSearch text analyzer used for the pages view's full-text search (e.g. ``"text_en"``). |
| `vault_dir` | `str \| None` | `None` | Obsidian vault directory served by the wiki MCP server; absolute, or relative to the project root. When omitted, the project root itself is used if it is a vault (.obsidian/). |
| `namespaces` | `dict[str, WikiNamespaceConfig]` |  | Federated namespaces declared by this repository, keyed by namespace name. Merged with the global registry (repo entries win) by :func:`merge_namespaces`. Written only by ``wikitoolkit ns add``. |
| `obsidian_sync` | `ObsidianSyncConfig \| None` | `None` | Settings for ``wikitoolkit sync obsidian`` — which categories are mirrored into the Obsidian vault and which folder each category maps onto. |
| `symbol_depth` | `int` | `2` | Maximum symbol nesting depth persisted as sym: pages (FEAT-498) — 1 = top-level declarations only, 2 = top-level plus direct members. |
| `structural_backend` | `bool` | `True` | Kill switch for the optional ast-grep structural extraction seam (FEAT-498). When False, scanners always use their tree-sitter/heuristic tiers even if ast-grep-py is installed. |
| `decisions` | `DecisionConfig` |  | ADR decision-plane settings (FEAT-578): discovery globs, inventory bound, and the opt-in candidate-generation budget. Generation is disabled by default. |
| `schema_plane` | `SchemaPlaneConfig` |  | SQL schema plane settings (FEAT-600); read from and written to the ``"schema"`` key of ``wiki.json``. |
| `standup` | `StandupConfig` |  | Daily/period brief settings (FEAT-627). |
| `experience` | `ExperienceConfig` |  | Experience-memory thresholds and hook runtime bounds (FEAT-887). |
| `sqlite_busy_timeout` | `float` | `15.0` | Seconds a SQLite connection waits for the writer lock before giving up (FEAT-557). Bounds the wait for every wiki reader and writer on this plane; an exhausted wait surfaces as a typed WikiStoreBusy rather than 'database is locked'. |
| `sqlite_performance_pragmas` | `bool` | `False` | Opt-in memory-oriented SQLite pragmas (mmap_size, cache_size, temp_store) (FEAT-557). Off by default so that N concurrent agents do not each map excessive memory. The safe pragmas (busy_timeout, synchronous=NORMAL, 64 MiB journal_size_limit) are always applied and are not gated by this flag. |
| `inbox` | `InboxConfig` |  | Inbox autonomous-ingestion settings (FEAT-626). |

### Method `WikiProjectConfig.graph_path`

Directory of the project's GraphIndex plane (``.parrot/graph``).

`graph_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Path`

### Method `WikiProjectConfig.ledger_path`

Directory of the shared SDD work ledger (``.parrot/ledger``, FEAT-566).

`ledger_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Shared root (main checkout), not necessarily a linked worktree's own root — see ``find_shared_root``. |

Returns: `Path` — ``<root>/.parrot/ledger``.

### Method `WikiProjectConfig.glossary_path`

Directory of the repository glossary plane (``.parrot/glossary``, FEAT-917).

`glossary_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Shared root (main checkout). |

Returns: `Path` — ``<root>/.parrot/glossary``.

### Method `WikiProjectConfig.schema_path`

Directory of the shared SQL schema plane (``.parrot/schema``, FEAT-600).

`schema_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Shared root (main checkout) — see ``find_shared_root``. |

Returns: `Path` — ``<root>/.parrot/schema``.

### Method `WikiProjectConfig.storage_path`

Resolve the wiki storage directory against the repo root.

`storage_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Path`

### Method `WikiProjectConfig.db_path`

Path of the SQLite retrieval plane (sqlite backend).

`db_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Path`

### Method `WikiProjectConfig.inbox_path`

Resolve inbox.dir against the repository root.

`inbox_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Path`

### Method `WikiProjectConfig.archive_path`

Resolve inbox.archive_dir against the repository root.

`archive_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Path`

### Method `WikiProjectConfig.inbox_markdown_path`

Resolve the explicit projection path, or ``storage_path(root)/inbox`` when unset.

`inbox_markdown_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Path`

### Method `WikiProjectConfig.is_built`

Whether the retrieval plane exists for this repo.

Driven by the registered backend's ``kind``: an optional
``is_built`` hook (lazy ``"module:attr"`` path, called as
``hook(config, root)``) wins; ``server`` backends are hosted
remotely so there is no local artifact to probe (their store's
idempotent ``initialize()`` creates the plane on first use);
``local`` backends probe the sqlite file or the markdown bundle.

`is_built(root: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `bool`

## Class `WikiRemoteConfig`

Remote wikitoolkit MCP server this repository proxies to (FEAT-569).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | Absolute ``http(s)`` URL of ONE wiki mount, e.g. ``https://wiki.example.com/mcp/parrot`` (trailing slash stripped). |
| `token_env` | `str` | `'WIKITOOLKIT_TOKEN'` | Environment variable holding the bearer token. |
| `timeout` | `float` | `30.0` | Per-call timeout in seconds. |
| `actor` | `str \| None` | `None` | Explicit ``X-Wiki-Actor`` value; ``None`` derives it from the local identity at call time. |
| `verify_tls` | `bool` | `True` | Whether the client verifies the server certificate. |

## Function `config_path`

Return the config file path for a repo root.

`config_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Path`

## Function `derive_env_overlay`

Derive the overlay template auto-generated by ``wikitoolkit build``.

``"local"`` gets a sqlite plane — the no-VPN default. Every other
environment mirrors the base's ArangoDB settings verbatim, including
the *same* database name: separation between environments comes from
per-``ENV`` server/credentials (:func:`resolve_arango_params`), never
from a suffixed database name.

`derive_env_overlay(base: WikiProjectConfig, env: str) -> WikiEnvOverlay`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base` | `WikiProjectConfig` |  | The committed base config to derive from. |
| `env` | `str` |  | Target environment name. |

Returns: `WikiEnvOverlay` — The overlay to write (via :func:`save_env_overlay`).

## Function `find_project_root`

Walk upwards from ``start`` to the nearest configured repo root.

A directory is a wiki project root when it contains
``.parrot/wiki.json``; as a fallback, the nearest ``.git`` root is
returned so ``wikitoolkit build`` can bootstrap a fresh repo. The walk
never inspects the system temp directory or its ancestors
(:func:`_is_temp_root`).

`find_project_root(start: Path | None = None) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `start` | `Path \| None` | `None` | Directory to start from (defaults to CWD). |

Returns: `Path | None` — The project root, or ``None`` when neither marker is found.

## Function `find_shared_root`

Find the shared root directory for parrot state, tolerating failures.

Walks upward from start to find the Git root, then resolves to the
main checkout's .git directory even in linked worktrees. The walk never
inspects the system temp directory or its ancestors (:func:`_is_temp_root`),
so a stray ``/tmp/.git`` cannot become everyone's shared ledger root.

`find_shared_root(start: Path | None = None) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `start` | `Path \| None` | `None` | Directory to start from (defaults to CWD). |

Returns: `Path | None` — The shared root directory, or None if no Git repository is found.

## Function `global_registry_path`

Path of the global namespace registry (``PARROT_HOME/wikis.json``).

`global_registry_path() -> Path`

Returns: `Path`

## Function `is_linked_worktree`

Check if a .git path belongs to a linked worktree.

`is_linked_worktree(git_dir: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `git_dir` | `Path` |  | Path to the .git directory or file. |

Returns: `bool` — True if this is a linked worktree, False otherwise.

## Function `load_effective_config`

Load the base config, merged with the active environment's overlay.

The base ``.parrot/wiki.json`` is loaded via :func:`load_project_config`
unchanged. If ``root/.parrot/wiki.{env}.json`` exists, it is parsed as
a :class:`WikiEnvOverlay` and shallow-merged on top: every set overlay
field overrides the base field of the same name, except ``namespaces``
which is merged per-key (overlay entries win; base entries the overlay
does not name survive).

A missing overlay is not an error — it means "use the base
unchanged" and is reported via ``overlay_path=None``.

`load_effective_config(root: Path, env: str | None = None) -> WikiEffectiveConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `env` | `str \| None` | `None` | Explicit environment override; defaults to :func:`resolve_wiki_env`'s resolution. |

Returns: `WikiEffectiveConfig` — The merged effective config with provenance.

Raises:

- `WikiConfigError` — When the overlay file exists but is invalid
JSON or fails the :class:`WikiEnvOverlay` schema — naming
the overlay file. A typo must never silently retarget an
environment at the wrong plane.

## Function `load_global_registry`

Load the per-user namespace registry.

`load_global_registry(path: Path | None = None) -> GlobalWikiRegistry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path \| None` | `None` | Registry file; defaults to :func:`global_registry_path`. |

Returns: `GlobalWikiRegistry` — The parsed registry, or an empty one when the file does not exist (the common case — the file is created only by ``wikitoolkit ns add --global``).

Raises:

- `WikiConfigError` — When the file exists but is not valid JSON or
does not match the schema. Substituting an empty registry
would silently drop the user's namespaces on the next save.

## Function `load_project_config`

Load the repo's wiki config.

`load_project_config(root: Path) -> WikiProjectConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |

Returns: `WikiProjectConfig` — Parsed config; defaults (with ``wiki_name`` set to the repo directory name) when no config file exists.

Raises:

- `WikiConfigError` — When a config file exists but is invalid —
silently substituting defaults would let the next
``save_project_config`` clobber the user's settings.

## Attribute `logger`

## Function `merge_namespaces`

Merge repo and global namespace declarations.

A repository is the more specific context, so a name declared in
both registries resolves to the repo entry (spec G2).

`merge_namespaces(repo: dict[str, WikiNamespaceConfig], global_: dict[str, WikiNamespaceConfig]) -> dict[str, tuple[WikiNamespaceConfig, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo` | `dict[str, WikiNamespaceConfig]` |  | Namespaces from ``.parrot/wiki.json``. |
| `global_` | `dict[str, WikiNamespaceConfig]` |  | Namespaces from ``PARROT_HOME/wikis.json``. |

Returns: `dict[str, tuple[WikiNamespaceConfig, str]]` — Mapping ``name -> (config, origin)`` where ``origin`` is ``"repo"`` or ``"global"``.

## Function `overlay_path`

Return the per-environment overlay config path for a repo root.

`overlay_path(root: Path, env: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `env` | `str` |  |  |

Returns: `Path`

## Function `parrot_home`

Directory holding per-user parrot state (``~/.parrot``).

Honours the ``PARROT_HOME`` environment variable so tests (and users
with an unusual home layout) can relocate the global registry. The
value is read on every call — never cached at import time — so a
``monkeypatch.setenv`` in a test is always seen.

Delegates to :func:`parrot.launcher.parrot_home` (FEAT-633).

`parrot_home() -> Path`

Returns: `Path` — The expanded, absolute parrot home directory.

## Function `resolve_arango_params`

Resolve ArangoDB connection params from the environment.

Credentials are never hardcoded in ``wiki.json`` — only the env var
prefix (:attr:`WikiProjectConfig.arango_credentials_env`, default
``"ARANGODB"``) and the database name are configurable there. This
mirrors the established ``ARANGODB_*`` convention used elsewhere in
the codebase (e.g. ``graphindex/loader.py``).

Each variable resolves through :func:`_env_credential`:
``os.environ`` first, then navconfig (which is what loads
``env/.env``), then the built-in default. The host is required so a
missing setting never silently selects loopback.

`resolve_arango_params(config: WikiProjectConfig) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `WikiProjectConfig` |  | Project config carrying the ArangoDB backend settings. |

Returns: `dict[str, Any]` — Connection params dict for ``AsyncDB("arangodb", params=...)``: ``host``, ``port``, ``protocol``, ``username``, ``password``, ``database``. Types are normalised regardless of source — every field a ``str`` except the ``int`` port.

## Function `resolve_entry_base`

Directory a namespace entry's relative paths resolve against.

A repo entry normally resolves against ``root``. Parrot's local state (``.parrot/``) lives only in
the primary checkout, so when ``root`` is a linked worktree and a relative ``target`` is missing
under it but present under the primary checkout, the primary checkout is the base. That lets a
committed ``.parrot/wiki.json`` carry a machine-independent entry such as
``{"store": ".parrot/experience"}``.

`resolve_entry_base(origin: str, root: Path, target: str | None = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `origin` | `str` |  | ``"repo"`` or ``"global"`` (as returned by :func:`merge_namespaces`). |
| `root` | `Path` |  | The repository root, used for ``"repo"`` entries. |
| `target` | `str \| None` | `None` | The entry's path/store/vault value, when the caller has one. |

Returns: `Path` — The repo root (or the primary checkout, see above) for repo entries, :func:`parrot_home` for global ones.

## Function `resolve_git_common_dir`

Resolve the common directory for a Git repository or worktree.

For a main checkout, returns the .git directory itself.
For a linked worktree, follows the commondir file to the shared .git directory.

`resolve_git_common_dir(git_dir: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `git_dir` | `Path` |  | Path to the .git directory (may be a file in worktrees). |

Returns: `Path` — Path to the common Git directory containing the objects and refs.

## Function `resolve_remote`

Return the effective remote for this repository, or ``None`` for local mode.

Precedence: ``WIKITOOLKIT_REMOTE_URL`` (overrides only the URL; the other
fields come from ``config.remote`` when set, else defaults) > ``config.remote`` > ``None``.

`resolve_remote(config: WikiProjectConfig) -> WikiRemoteConfig | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `WikiProjectConfig` |  | The already-merged effective project config. |

Returns: `WikiRemoteConfig | None` — The remote to proxy to, or ``None`` when the CLI/MCP must stay local.

## Function `resolve_setting`

Resolve a setting from explicit, environment, navconfig, project, and default values.

``None`` means that a source does not provide the setting. Falsey values
such as ``False``, ``0``, and ``""`` are preserved. navconfig remains an
optional, lazy dependency; failures there are handled by :func:`_navconfig`.

`resolve_setting(key: str, *, default: Any = None, explicit: Any = None, project_defaults: Mapping[str, Any] | None = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | Setting name to resolve. |
| `default` | `Any` | `None` | Value returned when no source provides ``key``. |
| `explicit` | `Any` | `None` | Explicit caller-supplied value. |
| `project_defaults` | `Mapping[str, Any] \| None` | `None` | Optional defaults already read by the caller. |

Returns: `Any` — The first non-``None`` value in precedence order.

## Function `resolve_vault_dir`

Resolve the Obsidian vault directory for a wiki project.

Precedence: explicit ``override`` > ``config.vault_dir`` (resolved
against ``root`` when relative) > ``root`` itself when it is a vault
(contains an ``.obsidian/`` directory).

`resolve_vault_dir(root: Path, config: WikiProjectConfig, override: str | Path | None = None) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Project root directory. |
| `config` | `WikiProjectConfig` |  | Project configuration. |
| `override` | `str \| Path \| None` | `None` | Optional per-call vault path (e.g. a tool argument). |

Returns: `Path | None` — The resolved, existing vault directory, or ``None`` when no vault is configured/detected (a configured-but-missing directory is logged and treated as absent).

## Function `resolve_wiki_env`

Resolve the active wiki environment name.

Precedence: explicit ``env`` argument > ``WIKI_ENV`` > ``ENV`` >
``"local"``. Environment variables are read on *every* call (never
cached at import time — the same discipline as :func:`parrot_home`)
so tests can ``monkeypatch.setenv``/``delenv`` freely.

``WIKI_ENV`` is the escape hatch for when the wiki plane and the
navconfig credential environment must differ; unset, plane
selection defaults to ``"local"`` even though navconfig's own
convention treats no ``ENV`` as ``dev`` — deliberate divergence
(plane selection is not credential selection).

`resolve_wiki_env(env: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `str \| None` | `None` | Explicit override, taking precedence over both env vars. |

Returns: `str` — The resolved environment name.

Raises:

- `WikiConfigError` — When the resolved name does not match the
namespace charset rule (``^[A-Za-z0-9][A-Za-z0-9_.:-]*$``)
used elsewhere for safe, filename-embeddable identifiers.

## Function `save_env_overlay`

Persist a per-environment overlay atomically.

Same tmp-file + ``os.replace`` pattern as :func:`save_global_registry`
so a crash mid-write can never leave a truncated overlay behind.

`save_env_overlay(root: Path, env: str, overlay: WikiEnvOverlay) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `env` | `str` |  | Environment name the overlay applies to. |
| `overlay` | `WikiEnvOverlay` |  | Overlay to write. |

Returns: `Path` — The path written.

## Function `save_global_registry`

Persist the per-user namespace registry atomically.

The file may name private ArangoDB databases and paths outside the
repo, so it is written ``0o600``. The write goes to a temp file in
the same directory and is then ``os.replace``-d into place, so a
crash mid-write can never leave a truncated registry behind.

`save_global_registry(registry: GlobalWikiRegistry, path: Path | None = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `GlobalWikiRegistry` |  | Registry to write. |
| `path` | `Path \| None` | `None` | Destination; defaults to :func:`global_registry_path`. |

Returns: `Path` — The path written.

## Function `save_project_config`

Persist the wiki config to ``.parrot/wiki.json``.

`save_project_config(root: Path, config: WikiProjectConfig) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `config` | `WikiProjectConfig` |  | Config to write. |

Returns: `Path` — The path written.

## Function `sqlite_policy_from_config`

Build the SQLite connection policy a config asks for.

The single mapping from persisted settings to the connection policy;
every construction site that holds a config uses this rather than
building a policy inline.

`sqlite_policy_from_config(config: 'WikiProjectConfig') -> 'SQLitePragmaPolicy'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `'WikiProjectConfig'` |  | The project's wiki config. |

Returns: `'SQLitePragmaPolicy'` — A validated policy carrying the configured timeout and pragma opt-in.

## Function `validate_inbox_paths`

Validate that inbox, archive and markdown paths are safe and disjoint.

Pure path arithmetic (symlinks are resolved, nothing is created).

`validate_inbox_paths(root: Path, inbox: Path, archive: Path, markdown: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `inbox` | `Path` |  | Resolved inbox directory. |
| `archive` | `Path` |  | Resolved archive directory. |
| `markdown` | `Path` |  | Resolved markdown projection directory. |

Raises:

- `WikiConfigError` — When a path escapes ``root`` or two paths are equal or nested.

## Function `validate_namespace_name`

Validate a federated namespace name.

Names address a whole wiki plane on the CLI (``--ns <name>``) and
prefix foreign page ids (``<name>::<id>``), so they must be free of
the ``::`` separator and must not collide with the routing keywords
``all`` / ``local``.

`validate_namespace_name(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Candidate namespace name. |

Returns: `str` — The validated name, unchanged.

Raises:

- `ValueError` — When the name is empty, reserved, contains ``::``,
or does not match ``^[A-Za-z0-9][A-Za-z0-9_.:-]*$``.

## Function `wiki_write_lock`

Hold the exclusive writer lock for a wiki store.

A full ``build`` rewrites the entire store and can run for many
minutes, while the git post-commit hook fires ``upsert --changed``
on its own schedule. Without mutual exclusion the two write the
same SQLite file concurrently.

The lock lives **beside the store**, not at the repository root:
``storage_dir`` may be absolute, so two repositories can share one
store and must contend on the same lock for it to mean anything.
Pass :meth:`WikiProjectConfig.storage_path`, never the repo root.

It is advisory: the context manager yields whether the lock was
acquired and lets the caller decide what that means. ``build``
refuses; ``upsert`` waits briefly (so back-to-back commits are not
silently dropped) and then skips, because a commit hook must never
stall behind a multi-minute build. The lock is held via ``flock``
on an open descriptor, so the kernel releases it if the holder
crashes — no stale lock file can wedge the wiki.

On platforms without :mod:`fcntl` it degrades to a no-op and always
yields ``True``: no protection, but no false blocking either.

`wiki_write_lock(store_dir: Path, timeout: float = 0.0) -> Iterator[bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store_dir` | `Path` |  | Directory holding the wiki store, created if absent. |
| `timeout` | `float` | `0.0` | Seconds to keep retrying before giving up. ``0.0`` (the default) tries exactly once. |

Returns: `Iterator[bool]`
