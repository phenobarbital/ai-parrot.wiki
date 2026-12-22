# parrot.experts.knowledge.render

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/experts/knowledge/render.py)

Render a KnowledgeContext into literal prompt layers (FEAT-778 M6).

## Alias `EXPERT_KNOWLEDGE_LAYER`

Re-exported from [`parrot.bots.prompts.layers.EXPERT_KNOWLEDGE_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `EXPERT_RULES_LAYER`

Re-exported from [`parrot.bots.prompts.layers.EXPERT_RULES_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `KnowledgeContext`

Re-exported from [`parrot.experts.models.KnowledgeContext`](API-Reference-parrot.experts.models).

## Alias `KnowledgeMode`

Re-exported from [`parrot.experts.models.KnowledgeMode`](API-Reference-parrot.experts.models).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.prompts.builder.PromptBuilder`](API-Reference-parrot.bots.prompts.builder).

## Function `install_layers`

Return a clone of ``builder`` with expert layers added and 'knowledge' removed (S2).

`install_layers(builder: PromptBuilder, ctx: KnowledgeContext) -> PromptBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `builder` | `PromptBuilder` |  | Source builder; never mutated. |
| `ctx` | `KnowledgeContext` |  | Resolved knowledge context. |

Returns: `PromptBuilder` — A new PromptBuilder.

## Function `render_knowledge`

Render INLINE non-rules layers as ``<expert_knowledge>`` sections, in ctx order.

Attribute values (layer, source, revision) are XML-escaped: ADR and workspace
sources may carry arbitrary names.

`render_knowledge(ctx: KnowledgeContext) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `KnowledgeContext` |  | Resolved knowledge context. |

Returns: `str` — The wrapped knowledge text, or ``''`` when no inline non-rules content exists.

## Function `render_rules`

Render the 'rules' layer as ``<governance_rules>``.

`render_rules(ctx: KnowledgeContext) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `KnowledgeContext` |  | Resolved knowledge context. |

Returns: `str` — The wrapped rule text, or ``''`` when there is no rule text.
