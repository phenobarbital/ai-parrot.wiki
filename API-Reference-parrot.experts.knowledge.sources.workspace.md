# parrot.experts.knowledge.sources.workspace

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/experts/knowledge/sources/workspace.py)

Tier-2 knowledge: workspace and tenant files (FEAT-778 M5).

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

## Class `WorkspaceSource`

Produce optional shared and tenant-owned Tier-2 inline layers.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `shared_dir` | `Path \| None` | `None` | Directory whose Markdown files form shared Tier-2 knowledge. |

### Method `WorkspaceSource.layers`

Return deterministic shared and eligible tenant Tier-2 layers.

`layers(spec: KnowledgeSourceSpec, bundle: ExpertBundle, *, workspace: Path | None, counter: TokenCounter) -> list[KnowledgeLayer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `KnowledgeSourceSpec` |  | Declared workspace source specification. |
| `bundle` | `ExpertBundle` |  | Expert bundle supplying the tenant context. |
| `workspace` | `Path \| None` |  | Unused optional workspace root, required by the source protocol. |
| `counter` | `TokenCounter` |  | Token counter for emitted text. |

Returns: `list[KnowledgeLayer]` — Shared layers followed by tenant layers when the bundle allows them.

## Alias `sha256_revision`

Re-exported from [`parrot.experts.knowledge.budget.sha256_revision`](API-Reference-parrot.experts.knowledge.budget).
