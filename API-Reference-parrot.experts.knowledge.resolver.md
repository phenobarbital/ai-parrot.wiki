# parrot.experts.knowledge.resolver

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/experts/knowledge/resolver.py)

Deterministic, budgeted knowledge resolution for an expert (FEAT-778 M4).

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](API-Reference-parrot.experts.models).

## Alias `KnowledgeContext`

Re-exported from [`parrot.experts.models.KnowledgeContext`](API-Reference-parrot.experts.models).

## Alias `KnowledgeLayer`

Re-exported from [`parrot.experts.models.KnowledgeLayer`](API-Reference-parrot.experts.models).

## Alias `KnowledgeMode`

Re-exported from [`parrot.experts.models.KnowledgeMode`](API-Reference-parrot.experts.models).

## Class `KnowledgeResolver`

Pure resolver over injected sources with a cached context for the KB hook.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `Sequence[KnowledgeSource]` |  | Source adapters eligible to resolve manifest entries. |
| `counter` | `TokenCounter \| None` | `None` | Token counter for rules and source adapters. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `last_context` | `KnowledgeContext \| None` |  |

### Method `KnowledgeResolver.resolve`

Resolve ordered layers and trim inline content to the budget.

Rules and stage input layers remain available even when they exceed the
budget, because neither layer is eligible for trimming.

`resolve(expert: ExpertBundle, stage: str | None, workspace: Path | None, *, model: str | None, budget_tokens: int | None = None) -> KnowledgeContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expert` | `ExpertBundle` |  | Bundle whose declared sources are resolved. |
| `stage` | `str \| None` |  | Optional stage name associated with the context. |
| `workspace` | `Path \| None` |  | Optional governance workspace root. |
| `model` | `str \| None` |  | Active model name used to derive the default budget. |
| `budget_tokens` | `int \| None` | `None` | Explicit budget overriding the model-derived budget. |

Returns: `KnowledgeContext` — A deterministically ordered, budgeted knowledge context.

### Method `KnowledgeResolver.has_handle`

Return whether a source of the requested kind is registered.

`has_handle(kind: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | Serialized knowledge source kind. |

Returns: `bool` — ``True`` when a matching source adapter is registered.

### Method `KnowledgeResolver.search_kb`

Run the bot's legacy KB search and tag its metadata.

`search_kb(bot: Any, question: str, *, user_id: str | None = None, session_id: str | None = None, ctx: Any = None) -> tuple[str, dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  | Bot providing the future legacy KB hook. |
| `question` | `str` |  | Question to search. |
| `user_id` | `str \| None` | `None` | Optional requesting user identifier. |
| `session_id` | `str \| None` | `None` | Optional requesting session identifier. |
| `ctx` | `Any` | `None` | Optional request context. |

Returns: `tuple[str, dict[str, Any]]` — The KB context and metadata tagged with the resolver source.

### Method `KnowledgeResolver.invalidate`

Drop the cached context after knowledge-base registration.

`invalidate() -> None`

## Alias `KnowledgeSource`

Re-exported from [`parrot.experts.knowledge.sources.base.KnowledgeSource`](API-Reference-parrot.experts.knowledge.sources.base).

## Attribute `LAYER_ORDER`

Type: `Final[tuple[str, ...]]`

## Attribute `TRIM_ORDER`

Type: `Final[tuple[str, ...]]`

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `get_default_counter`

Re-exported from [`parrot.memory.compaction.tokens.get_default_counter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `knowledge_budget`

Re-exported from [`parrot.experts.knowledge.budget.knowledge_budget`](API-Reference-parrot.experts.knowledge.budget).

## Alias `resolve_chain`

Re-exported from [`parrot.experts.rules.resolve_chain`](API-Reference-parrot.experts.rules).

## Alias `rules_to_layer`

Re-exported from [`parrot.experts.rules.rules_to_layer`](API-Reference-parrot.experts.rules).
