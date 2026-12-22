# parrot.experts.stages.inline

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/experts/stages/inline.py)

Inline multi-expert composition into a conductor (FEAT-890 M4).

## Class `InlineCompositionError`

Two inlined experts declare the same rule id.

## Alias `KnowledgeContext`

Re-exported from [`parrot.experts.models.KnowledgeContext`](API-Reference-parrot.experts.models).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.prompts.builder.PromptBuilder`](API-Reference-parrot.bots.prompts.builder).

## Function `build_inline_conductor`

Return a clone of ``builder`` with every expert's layers under per-expert names.

The conductor keeps its identity: expert identity layers are never copied. Each
expert's rules and knowledge land as ``expert_rules:<slug>`` and
``expert_knowledge:<slug>``. ``builder`` is never mutated.

`build_inline_conductor(builder: PromptBuilder, contexts: Mapping[str, KnowledgeContext]) -> PromptBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `builder` | `PromptBuilder` |  | The conductor's prompt builder. |
| `contexts` | `Mapping[str, KnowledgeContext]` |  | Mapping of expert slug to its resolved knowledge context. |

Returns: `PromptBuilder` — A new PromptBuilder carrying the conductor plus all expert layers.

Raises:

- `InlineCompositionError` — If two experts declare the same rule id.

## Alias `install_layers`

Re-exported from [`parrot.experts.knowledge.render.install_layers`](API-Reference-parrot.experts.knowledge.render).
