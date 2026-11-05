# parrot.knowledge.wiki.vault_scan

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/vault_scan.py)

Obsidian vault scanning for the wikitoolkit build pipeline (Phase E).

Turns an Obsidian vault directory into a ready-to-use LLM Wiki knowledge
base with **zero LLM calls and zero embeddings**: pages land in the
existing SQLite retrieval plane (FTS5 keyword search), the hand-curated
``[[wikilink]]`` graph lands in the ``edges`` table (backlinks come free
from directional edge queries), and ``#tags`` become first-class tag
pages.

The scanner mirrors :mod:`parrot.knowledge.wiki.repo_scan`'s conventions
exactly — same :class:`RepoScan` result shape, same ``file:<relpath>``
concept ids, same ``contains`` directory pages — so the whole build
pipeline (incremental staleness, pruning, OKF export, graph.html) works
unchanged; ``wikitoolkit build`` auto-detects vaults and routes here.

Edge relations produced (open-string ``rel`` column):

* resolved ``[[wikilink]]`` → ``references``
* resolved ``![[embed]]`` → ``embeds``
* note → tag page → ``tagged``
* folder containment → ``contains`` (via ``build_dir_pages``)

Unresolved wikilinks are dropped from the edge list (same discipline as
``build_import_edges``) but counted in the scan's ``skipped`` telemetry
via the returned :class:`VaultScanStats`.

## Attribute `VAULT_EXCLUDE_DIRS`

Type: `frozenset[str]`

## Class `VaultScanStats`

Vault-specific telemetry for the build summary line.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `notes` | `int` | `0` |  |
| `tags` | `int` | `0` |  |
| `wikilink_edges` | `int` | `0` |  |
| `embed_edges` | `int` | `0` |  |
| `unresolved_links` | `list[tuple[str, str]]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `notes` | `int` | `0` |  |
| `tags` | `int` | `0` |  |
| `wikilink_edges` | `int` | `0` |  |
| `embed_edges` | `int` | `0` |  |
| `unresolved_links` | `list[tuple[str, str]]` | `field(default_factory=list)` |  |

## Function `is_obsidian_vault`

Whether a directory is an Obsidian vault (has an ``.obsidian/`` dir).

`is_obsidian_vault(root: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Directory to test. |

Returns: `bool` — True when ``root/.obsidian`` exists as a directory.

## Function `scan_vault`

Scan an Obsidian vault into wiki page records and edges.

`scan_vault(root: Path, body_max_chars: int = DEFAULT_BODY_MAX_CHARS, max_file_bytes: int = DEFAULT_MAX_FILE_BYTES) -> tuple[RepoScan, VaultScanStats]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Vault root directory. |
| `body_max_chars` | `int` | `DEFAULT_BODY_MAX_CHARS` | Cap on stored page body length. |
| `max_file_bytes` | `int` | `DEFAULT_MAX_FILE_BYTES` | Skip notes larger than this. |

Returns: `tuple[RepoScan, VaultScanStats]` — ``(scan, stats)`` — a :class:`RepoScan` shaped exactly like ``scan_repository``'s result (so the build pipeline consumes it unchanged) plus vault-specific :class:`VaultScanStats`.

## Function `tag_concept_id`

Stable concept id for a tag page.

`tag_concept_id(tag: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `str` |  |  |

Returns: `str`
