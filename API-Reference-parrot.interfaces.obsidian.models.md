# parrot.interfaces.obsidian.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/obsidian/models.py)

Pydantic data models for the shared Obsidian vault interface.

These models are the single source of truth for Obsidian structures across
the framework: the ``ObsidianToolkit`` (parrot.tools.obsidian), the vault
loader/graph bridge (parrot.loaders.obsidian, FEAT-392) and the wikitoolkit
vault scanner (parrot.knowledge.wiki.vault_scan) all consume them.

The core note/canvas models follow the approved FEAT-392 spec
(``sdd/specs/llmwiki-obsidian-plugin.spec.md`` §2) verbatim; the
``VaultFileInfo``/``VaultSearchHit`` models belong to the backend access
layer added by the shared-interface work.

## Attribute `CANVAS_SUFFIX`

## Attribute `DEFAULT_SKIP_PATTERNS`

Type: `frozenset[str]`

## Class `ExtractionGranularity`

Granularity for Phase-2 LLM entity extraction (FEAT-392).

## Attribute `NOTE_SUFFIX`

## Class `ObsidianCanvas`

Parsed representation of a ``.canvas`` file.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `title` | `str` |  |  |
| `cards` | `list[ObsidianCanvasCard]` |  |  |
| `connections` | `list[tuple[str, str]]` |  | (from_card_id, to_card_id) pairs |

## Class `ObsidianCanvasCard`

A single card in a ``.canvas`` file.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `card_id` | `str` |  |  |
| `card_type` | `str` |  | 'text' \| 'file' \| 'link' \| 'group' |
| `file_path` | `Optional[str]` | `None` |  |
| `text` | `Optional[str]` | `None` |  |
| `url` | `Optional[str]` | `None` |  |

## Class `ObsidianLink`

A single ``[[wikilink]]`` or ``![[embed]]`` reference.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  | Target note name or path |
| `alias` | `Optional[str]` | `None` | Display text \|alias |
| `is_embed` | `bool` | `False` | True if ![[embed]] |
| `heading` | `Optional[str]` | `None` | #heading fragment |

## Class `ObsidianNote`

Parsed representation of a single Obsidian markdown note.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | Relative path within the vault |
| `title` | `str` |  | Note title (filename stem or frontmatter) |
| `content` | `str` |  | Raw markdown body (frontmatter stripped) |
| `frontmatter` | `dict` |  | YAML frontmatter |
| `links` | `list[ObsidianLink]` |  |  |
| `tags` | `set[str]` |  | Inline and frontmatter #tags |
| `aliases` | `list[str]` |  | From frontmatter |
| `dataview_queries` | `list[str]` |  | Raw DQL |

## Class `VaultFileInfo`

Lightweight file descriptor returned by vault backends.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Vault-relative POSIX path |
| `name` | `str` |  | File name including extension |
| `size` | `Optional[int]` | `None` | Size in bytes when known |
| `mtime` | `Optional[float]` | `None` | POSIX mtime when known (REST backend may omit) |
| `is_note` | `bool` | `False` | True for .md files |
| `is_canvas` | `bool` | `False` | True for .canvas files |

## Class `VaultIngestConfig`

Configuration for an Obsidian vault ingest operation (FEAT-392).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `vault_path` | `Path` |  |  |
| `tree_name` | `str` |  |  |
| `wiki_config` | `Any` | `None` |  |
| `skip_patterns` | `list[str]` |  | Directory names to skip during vault discovery |
| `embed_depth_limit` | `int` | `3` | Max transclusion depth |
| `concurrency` | `int` | `8` | Async batch size |
| `granularity` | `ExtractionGranularity` | `ExtractionGranularity.STANDARD` | Entity extraction granularity (Phase 2 only) |

## Class `VaultIngestReport`

Result of a vault ingest operation (FEAT-392).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `vault_path` | `str` |  |  |
| `tree_name` | `str` |  |  |
| `phase` | `str` |  | 'raw_ingest' \| 'graph_bridge' \| 'entity_extraction' |
| `notes_processed` | `int` | `0` |  |
| `canvas_processed` | `int` | `0` |  |
| `nodes_created` | `int` | `0` |  |
| `edges_created` | `int` | `0` |  |
| `files_added` | `int` | `0` |  |
| `files_updated` | `int` | `0` |  |
| `files_deleted` | `int` | `0` |  |
| `files_skipped` | `int` | `0` |  |
| `errors` | `list[str]` |  |  |
| `duration_ms` | `float` | `0.0` |  |

## Class `VaultSearchHit`

One search result from a vault backend's search primitive.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Vault-relative POSIX path of the note |
| `score` | `float` | `0.0` | Backend-specific relevance score |
| `snippet` | `Optional[str]` | `None` | Matching context excerpt when available |
| `matches` | `list[str]` |  | Which fields matched (title/tag/alias/body) |
