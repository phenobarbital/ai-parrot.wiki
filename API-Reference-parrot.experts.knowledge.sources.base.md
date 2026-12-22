# parrot.experts.knowledge.sources.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/experts/knowledge/sources/base.py)

The protocol every knowledge source adapter implements (FEAT-778 M5).

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](API-Reference-parrot.experts.models).

## Alias `KnowledgeLayer`

Re-exported from [`parrot.experts.models.KnowledgeLayer`](API-Reference-parrot.experts.models).

## Class `KnowledgeSource`

Produce the layers of one knowledge-source kind for one bundle.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `KnowledgeSourceKind` |  |

### Method `KnowledgeSource.layers`

Return inline content or retrieval handles for one source specification.

`layers(spec: KnowledgeSourceSpec, bundle: ExpertBundle, *, workspace: Path | None, counter: TokenCounter) -> list[KnowledgeLayer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `KnowledgeSourceSpec` |  |  |
| `bundle` | `ExpertBundle` |  |  |
| `workspace` | `Path \| None` |  |  |
| `counter` | `TokenCounter` |  |  |

Returns: `list[KnowledgeLayer]`

## Alias `KnowledgeSourceKind`

Re-exported from [`parrot.experts.models.KnowledgeSourceKind`](API-Reference-parrot.experts.models).

## Alias `KnowledgeSourceSpec`

Re-exported from [`parrot.experts.models.KnowledgeSourceSpec`](API-Reference-parrot.experts.models).

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).
