# parrot.experts.knowledge.sources.graphindex

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/experts/knowledge/sources/graphindex.py)

GraphIndex (L2) retrieval handle for an expert (FEAT-778 M5).

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](ref:parrot.experts.models).

## Class `GraphIndexSource`

Emit a GraphIndex retrieval handle recording the intended RetrievalRequest fields.

### Method `GraphIndexSource.layers`

Return one handle-only RETRIEVAL layer (no content, zero tokens).

`layers(spec: KnowledgeSourceSpec, bundle: ExpertBundle, *, workspace: Path | None, counter: TokenCounter) -> list[KnowledgeLayer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `KnowledgeSourceSpec` |  |  |
| `bundle` | `ExpertBundle` |  |  |
| `workspace` | `Path \| None` |  |  |
| `counter` | `TokenCounter` |  |  |

Returns: `list[KnowledgeLayer]`

## Alias `KnowledgeLayer`

Re-exported from [`parrot.experts.models.KnowledgeLayer`](ref:parrot.experts.models).

## Alias `KnowledgeMode`

Re-exported from [`parrot.experts.models.KnowledgeMode`](ref:parrot.experts.models).

## Alias `KnowledgeSourceKind`

Re-exported from [`parrot.experts.models.KnowledgeSourceKind`](ref:parrot.experts.models).

## Alias `KnowledgeSourceSpec`

Re-exported from [`parrot.experts.models.KnowledgeSourceSpec`](ref:parrot.experts.models).

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](ref:parrot.memory.compaction.tokens).

## Alias `sha256_revision`

Re-exported from [`parrot.experts.knowledge.budget.sha256_revision`](ref:parrot.experts.knowledge.budget).
