# parrot.knowledge.graphindex.extractors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/graphindex/extractors/__init__.py)

GraphIndex extractors sub-package.

Six extractors feed UniversalNode/UniversalEdge instances into the
pipeline:

- ``code.CodeExtractor``         — tree-sitter Python parsing
- ``email_message.EmailExtractor`` — stdlib MIME email mapping (imported lazily below)
- ``odoo_code.OdooCodeExtractor`` — Odoo-aware extension of CodeExtractor (FEAT-240)
- ``loader.LoaderExtractor``     — ai-parrot-loaders + PageIndex integration
- ``skill.SkillExtractor``       — SKILL.md frontmatter parsing
- ``llm.LLMGraphExtractor``      — schema-constrained LLM extraction of
  typed entities/relations from free text (imported lazily below — it
  is the only extractor with no heavyweight parser dependency, but its
  publish path pulls the persistence stack).

## Alias `CodeExtractor`

Re-exported from [`parrot.knowledge.graphindex.extractors.code.CodeExtractor`](API-Reference-parrot.knowledge.graphindex.extractors.code).

## Alias `LoaderExtractor`

Re-exported from [`parrot.knowledge.graphindex.extractors.loader.LoaderExtractor`](API-Reference-parrot.knowledge.graphindex.extractors.loader).

## Alias `OdooCodeExtractor`

Re-exported from [`parrot.knowledge.graphindex.extractors.odoo_code.OdooCodeExtractor`](API-Reference-parrot.knowledge.graphindex.extractors.odoo_code).

## Alias `PlainTextLoader`

Re-exported from [`parrot.knowledge.graphindex.extractors.loader.PlainTextLoader`](API-Reference-parrot.knowledge.graphindex.extractors.loader).

## Alias `SkillExtractor`

Re-exported from [`parrot.knowledge.graphindex.extractors.skill.SkillExtractor`](API-Reference-parrot.knowledge.graphindex.extractors.skill).
