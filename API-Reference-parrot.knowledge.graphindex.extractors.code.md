# parrot.knowledge.graphindex.extractors.code

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/graphindex/extractors/code.py)

Code extractor — tree-sitter Python parsing for GraphIndex.

Parses Python source files and emits ``UniversalNode`` / ``UniversalEdge``
instances representing the structural and semantic content of a codebase.
Rationale nodes are extracted from docstrings and tagged comments.

## Class `CodeExtractor`

Extract code structure from Python source files using tree-sitter.

Emits ``UniversalNode`` instances for modules, classes, and functions
(``kind=NodeKind.SYMBOL``) and ``Rationale`` nodes from docstrings and
tagged comments (``kind=NodeKind.RATIONALE``).

Edges emitted: ``contains``, ``defines``, ``explains``.
Import edges (``references``) are emitted for ``import`` statements.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tag_set` | `Optional[set[str]]` | `None` | Set of comment tags to extract as Rationale nodes. Defaults to ``{"NOTE", "WHY", "HACK", "TODO", "FIXME", "XXX"}``. |
| `ignore_file` | `Optional[str]` | `None` | Path to a ``.graphindexignore`` file.  If provided, files matching the patterns will be filtered out by ``is_ignored()``. |
| `known_prefixes` | `Optional[frozenset[str]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `DEFAULT_TAGS` | `set[str]` |  |
| `tag_set` | `set[str]` |  |

### Method `CodeExtractor.extract`

Parse a Python source file and return nodes and edges.

The module node's ``domain_tags`` always includes a ``sha1`` of the
source content.  When ``mtime`` is supplied, it is also stored so that
persistence backends can perform incremental staleness checks without
re-reading the file.

`extract(file_path: str, source: str, *, mtime: Optional[float] = None) -> tuple[list[UniversalNode], list[UniversalEdge]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_path` | `str` |  | Source-relative file path, used as ``source_uri``. |
| `source` | `str` |  | Raw source code text. |
| `mtime` | `Optional[float]` | `None` | Optional filesystem modification time (``os.stat().st_mtime``). When provided, stamped into the module node's ``domain_tags`` under the key ``"mtime"``.  Keyword-only to preserve backward compatibility. |

Returns: `tuple[list[UniversalNode], list[UniversalEdge]]` — Tuple of ``(nodes, edges)`` extracted from the file.

### Method `CodeExtractor.is_ignored`

Check if a file path matches ``.graphindexignore`` patterns.

`is_ignored(file_path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_path` | `str` |  | Path to test. |

Returns: `bool` — ``True`` if the file should be excluded from indexing.

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Provenance`

Re-exported from [`parrot.knowledge.graphindex.schema.Provenance`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `logger`
