# parrot.experts.knowledge.sources.adr

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/experts/knowledge/sources/adr.py)

Accepted ADRs as inline knowledge (FEAT-778 M5, consumer side).

## Class `ADRSource`

Produce inline accepted, non-rejected ADR layers from ``DecisionService.why``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `DecisionService` |  | Service that retrieves ADR dossiers. |

### Method `ADRSource.layers`

Return filtered ADR hits as one inline layer per decision.

`layers(spec: KnowledgeSourceSpec, bundle: ExpertBundle, *, workspace: Path | None, counter: TokenCounter) -> list[KnowledgeLayer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `KnowledgeSourceSpec` |  | ADR filtering declaration. |
| `bundle` | `ExpertBundle` |  | Expert bundle whose description is the ADR query. |
| `workspace` | `Path \| None` |  | Unused optional workspace root, required by the source protocol. |
| `counter` | `TokenCounter` |  | Token counter for emitted text. |

Returns: `list[KnowledgeLayer]` — Accepted ADR layers matching the optional link filter.

## Attribute `ADR_BUDGET_TOKENS`

## Attribute `ADR_LIMIT`

## Alias `DecisionService`

Re-exported from [`parrot.knowledge.wiki.decisions.service.DecisionService`](API-Reference-parrot.knowledge.wiki.decisions.service).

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
