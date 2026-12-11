# parrot.experts.knowledge.sources.kb

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/experts/knowledge/sources/kb.py)

Legacy knowledge-base list as a retrieval handle — the U5 fold-in (FEAT-778 M5).

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](API-Reference-parrot.experts.models).

## Alias `KnowledgeLayer`

Re-exported from [`parrot.experts.models.KnowledgeLayer`](API-Reference-parrot.experts.models).

## Alias `KnowledgeMode`

Re-exported from [`parrot.experts.models.KnowledgeMode`](API-Reference-parrot.experts.models).

## Alias `KnowledgeSourceKind`

Re-exported from [`parrot.experts.models.KnowledgeSourceKind`](API-Reference-parrot.experts.models).

## Alias `KnowledgeSourceSpec`

Re-exported from [`parrot.experts.models.KnowledgeSourceSpec`](API-Reference-parrot.experts.models).

## Class `LegacyKBSource`

Expose a bot's legacy knowledge bases as a retrieval handle; the search stays in the bot.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  | The bot whose `knowledge_bases` list is described. |

### Method `LegacyKBSource.layers`

Return one handle-only RETRIEVAL layer, or `[]` when the bot has no knowledge bases.

`layers(spec: KnowledgeSourceSpec, bundle: ExpertBundle, *, workspace: Path | None, counter: TokenCounter) -> list[KnowledgeLayer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `KnowledgeSourceSpec` |  |  |
| `bundle` | `ExpertBundle` |  |  |
| `workspace` | `Path \| None` |  |  |
| `counter` | `TokenCounter` |  |  |

Returns: `list[KnowledgeLayer]`

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `sha256_revision`

Re-exported from [`parrot.experts.knowledge.budget.sha256_revision`](API-Reference-parrot.experts.knowledge.budget).
