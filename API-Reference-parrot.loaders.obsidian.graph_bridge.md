# parrot.loaders.obsidian.graph_bridge

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/loaders/obsidian/graph_bridge.py)

ObsidianGraphBridge — vault link graph → GraphIndex nodes/edges.

FEAT-392 Module 5. Pure transformation: takes parsed notes/canvases plus
the shared :class:`VaultIndex` (so link resolution is identical to the
toolkit and the wiki scanner) and emits ``UniversalNode``/``UniversalEdge``
lists ready for GraphIndex import.

Mapping (spec §5 — existing enum members only, Obsidian semantics carried
in ``domain_tags``):

* note → ``NodeKind.DOCUMENT``
* ``[[wikilink]]`` → ``EdgeKind.REFERENCES``
* ``![[embed]]`` → ``EdgeKind.REFERENCES`` + ``domain_tags={"embed": true}``
* ``#tag`` → ``NodeKind.CONCEPT`` + ``domain_tags={"obsidian_type": "tag"}``
* folder → ``NodeKind.DOCUMENT`` + ``{"obsidian_type": "folder"}`` and
  ``EdgeKind.CONTAINS`` edges for the hierarchy
* canvas → ``NodeKind.DOCUMENT`` + ``{"obsidian_type": "canvas"}``
* broken wikilink → placeholder node ``{"status": "unresolved"}``

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `ObsidianCanvas`

Re-exported from [`parrot.interfaces.obsidian.ObsidianCanvas`](API-Reference-parrot.interfaces.obsidian).

## Class `ObsidianGraphBridge`

Convert an Obsidian vault's structure into GraphIndex form.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `notes` | `list[ObsidianNote]` |  | All parsed markdown notes. |
| `canvases` | `list[ObsidianCanvas]` |  | All parsed ``.canvas`` files. |
| `index` | `VaultIndex` |  | Shared vault index (single source of link resolution). |
| `vault_name` | `str` | `'vault'` | Vault name used in the deterministic node IDs. |

### Method `ObsidianGraphBridge.note_id`

``obsidian::<vault>::<path-without-.md>``.

`note_id(path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `str`

### Method `ObsidianGraphBridge.tag_id`

`tag_id(tag: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `str` |  |  |

Returns: `str`

### Method `ObsidianGraphBridge.folder_id`

`folder_id(folder: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `str` |  |  |

Returns: `str`

### Method `ObsidianGraphBridge.canvas_id`

`canvas_id(path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `str`

### Method `ObsidianGraphBridge.build_graph`

Convert vault structure into GraphIndex-compatible nodes/edges.

`build_graph() -> tuple[list[UniversalNode], list[UniversalEdge]]`

Returns: `tuple[list[UniversalNode], list[UniversalEdge]]` — ``(nodes, edges)`` — deduplicated, deterministic IDs, ready for GraphIndex import.

## Alias `ObsidianNote`

Re-exported from [`parrot.interfaces.obsidian.ObsidianNote`](API-Reference-parrot.interfaces.obsidian).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `VaultIndex`

Re-exported from [`parrot.interfaces.obsidian.VaultIndex`](API-Reference-parrot.interfaces.obsidian).

## Attribute `logger`
