# parrot.experts.knowledge.sources.bundled

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/experts/knowledge/sources/bundled.py)

Tier-1 knowledge: files shipped with the bundle (FEAT-778 M5).

## Class `BundledSource`

Produce optional shared and bundle-owned Tier-1 inline layers.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `shared_dir` | `Path \| None` | `None` | Directory whose Markdown files form shared Tier-1 knowledge. |

### Method `BundledSource.layers`

Return deterministic Tier-1 layers, excluding tenant-shadowed bundle files.

`layers(spec: KnowledgeSourceSpec, bundle: ExpertBundle, *, workspace: Path | None, counter: TokenCounter) -> list[KnowledgeLayer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `KnowledgeSourceSpec` |  | Declared bundled source specification. |
| `bundle` | `ExpertBundle` |  | Expert bundle supplying the Tier-1 files. |
| `workspace` | `Path \| None` |  | Unused optional workspace root, required by the source protocol. |
| `counter` | `TokenCounter` |  | Token counter for emitted text. |

Returns: `list[KnowledgeLayer]` — Shared layers followed by non-shadowed expert layers.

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

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `sha256_revision`

Re-exported from [`parrot.experts.knowledge.budget.sha256_revision`](API-Reference-parrot.experts.knowledge.budget).
