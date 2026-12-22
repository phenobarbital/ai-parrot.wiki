# parrot.knowledge.pageindex.okf

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/okf/__init__.py)

OKF Knowledge Layer subpackage for PageIndex.

This subpackage implements the OKF-compatible knowledge layer over PageIndex
(FEAT-238). It provides:

- ``ontology``: Controlled type/relation vocabulary (ConceptType, RelationType)
  and Pydantic data models (RelatesTo, SourceProvenance).
- ``concept_id``: Deterministic slug generation and dedup (assign_concept_ids).
- ``frontmatter``: ConceptFrontmatter model and byte-deterministic projection.
- ``graph``: In-memory knowledge graph (KnowledgeGraph).
- ``projection``: Sidecar and index.md generation.
- ``lint``: Knowledge base lint engine (FEAT-216).
- ``bundle``: OKF v0.1 bundle export/import (FEAT-216).
- ``migrate``: okf-migrate command for retrofitting existing trees.
- ``tools``: Named read tools for type-scoped retrieval and traversal.

## Alias `ConceptFrontmatter`

Re-exported from [`parrot.knowledge.pageindex.okf.frontmatter.ConceptFrontmatter`](API-Reference-parrot.knowledge.pageindex.okf.frontmatter).

## Alias `ConceptType`

Re-exported from [`parrot.knowledge.pageindex.okf.ontology.ConceptType`](API-Reference-parrot.knowledge.pageindex.okf.ontology).

## Alias `ExportReport`

Re-exported from [`parrot.knowledge.pageindex.okf.bundle.ExportReport`](API-Reference-parrot.knowledge.pageindex.okf.bundle).

## Alias `ImportReport`

Re-exported from [`parrot.knowledge.pageindex.okf.bundle.ImportReport`](API-Reference-parrot.knowledge.pageindex.okf.bundle).

## Alias `KnowledgeGraph`

Re-exported from [`parrot.knowledge.pageindex.okf.graph.KnowledgeGraph`](API-Reference-parrot.knowledge.pageindex.okf.graph).

## Alias `LintFinding`

Re-exported from [`parrot.knowledge.pageindex.okf.lint.LintFinding`](API-Reference-parrot.knowledge.pageindex.okf.lint).

## Alias `LintReport`

Re-exported from [`parrot.knowledge.pageindex.okf.lint.LintReport`](API-Reference-parrot.knowledge.pageindex.okf.lint).

## Alias `MigrationReport`

Re-exported from [`parrot.knowledge.pageindex.okf.migrate.MigrationReport`](API-Reference-parrot.knowledge.pageindex.okf.migrate).

## Alias `OKFToolkit`

Re-exported from [`parrot.knowledge.pageindex.okf.tools.OKFToolkit`](API-Reference-parrot.knowledge.pageindex.okf.tools).

## Alias `ProjectionReport`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.ProjectionReport`](API-Reference-parrot.knowledge.pageindex.okf.projection).

## Alias `RelatesTo`

Re-exported from [`parrot.knowledge.pageindex.okf.ontology.RelatesTo`](API-Reference-parrot.knowledge.pageindex.okf.ontology).

## Alias `RelationType`

Re-exported from [`parrot.knowledge.pageindex.okf.ontology.RelationType`](API-Reference-parrot.knowledge.pageindex.okf.ontology).

## Alias `SourceProvenance`

Re-exported from [`parrot.knowledge.pageindex.okf.ontology.SourceProvenance`](API-Reference-parrot.knowledge.pageindex.okf.ontology).

## Alias `assign_concept_ids`

Re-exported from [`parrot.knowledge.pageindex.okf.concept_id.assign_concept_ids`](API-Reference-parrot.knowledge.pageindex.okf.concept_id).

## Alias `build_graph`

Re-exported from [`parrot.knowledge.pageindex.okf.graph.build_graph`](API-Reference-parrot.knowledge.pageindex.okf.graph).

## Alias `dedup_concept_ids`

Re-exported from [`parrot.knowledge.pageindex.okf.concept_id.dedup_concept_ids`](API-Reference-parrot.knowledge.pageindex.okf.concept_id).

## Alias `derive_concept_id`

Re-exported from [`parrot.knowledge.pageindex.okf.concept_id.derive_concept_id`](API-Reference-parrot.knowledge.pageindex.okf.concept_id).

## Alias `export_okf_bundle`

Re-exported from [`parrot.knowledge.pageindex.okf.bundle.export_okf_bundle`](API-Reference-parrot.knowledge.pageindex.okf.bundle).

## Alias `flatten_concept_id_for_filename`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.flatten_concept_id_for_filename`](API-Reference-parrot.knowledge.pageindex.okf.projection).

## Alias `generate_index_md`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.generate_index_md`](API-Reference-parrot.knowledge.pageindex.okf.projection).

## Alias `import_okf_bundle`

Re-exported from [`parrot.knowledge.pageindex.okf.bundle.import_okf_bundle`](API-Reference-parrot.knowledge.pageindex.okf.bundle).

## Alias `lint_knowledge_base`

Re-exported from [`parrot.knowledge.pageindex.okf.lint.lint_knowledge_base`](API-Reference-parrot.knowledge.pageindex.okf.lint).

## Alias `okf_migrate`

Re-exported from [`parrot.knowledge.pageindex.okf.migrate.okf_migrate`](API-Reference-parrot.knowledge.pageindex.okf.migrate).

## Alias `parse_frontmatter`

Re-exported from [`parrot.knowledge.pageindex.okf.frontmatter.parse_frontmatter`](API-Reference-parrot.knowledge.pageindex.okf.frontmatter).

## Alias `parse_markdown_links`

Re-exported from [`parrot.knowledge.pageindex.okf.graph.parse_markdown_links`](API-Reference-parrot.knowledge.pageindex.okf.graph).

## Alias `project_frontmatter`

Re-exported from [`parrot.knowledge.pageindex.okf.frontmatter.project_frontmatter`](API-Reference-parrot.knowledge.pageindex.okf.frontmatter).

## Alias `project_sidecar`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.project_sidecar`](API-Reference-parrot.knowledge.pageindex.okf.projection).

## Alias `project_sidecars`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.project_sidecars`](API-Reference-parrot.knowledge.pageindex.okf.projection).
