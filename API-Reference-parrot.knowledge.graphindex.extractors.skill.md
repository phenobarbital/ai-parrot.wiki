# parrot.knowledge.graphindex.extractors.skill

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/graphindex/extractors/skill.py)

SKILL.md extractor for GraphIndex.

Parses SKILL.md files (YAML frontmatter + markdown body) and emits
``UniversalNode`` instances with ``kind=NodeKind.SKILL``.  The ``title``
is derived from the frontmatter ``name`` field and ``summary`` from
``description``.  All other frontmatter fields are stored in
``domain_tags``.

## Attribute `FRONTMATTER_RE`

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Provenance`

Re-exported from [`parrot.knowledge.graphindex.schema.Provenance`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `SkillExtractor`

Extract Skill nodes from SKILL.md files.

Parses YAML frontmatter to populate node metadata and ``domain_tags``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri_prefix` | `str` | `''` | Optional prefix prepended to file paths when constructing ``source_uri``.  Defaults to empty string. |

### Method `SkillExtractor.extract`

Parse a SKILL.md file and return Skill nodes.

`extract(file_path: str, content: str) -> tuple[list[UniversalNode], list[UniversalEdge]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_path` | `str` |  | Path to the SKILL.md file — used as ``source_uri``. |
| `content` | `str` |  | Raw file content (frontmatter + body). |

Returns: `tuple[list[UniversalNode], list[UniversalEdge]]` — Tuple of ``(nodes, edges)``.  Edges are empty for standalone skills (no explicit containment hierarchy).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `logger`
