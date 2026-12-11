# parrot.experts.rules

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/experts/rules.py)

Governance rules: strict ALWAYS/NEVER grammar and the additive org→team→project→expert chain (FEAT-778 M8).

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](API-Reference-parrot.experts.models).

## Attribute `GOVERNANCE_DIRNAME`

Type: `Final[str]`

## Alias `KnowledgeLayer`

Re-exported from [`parrot.experts.models.KnowledgeLayer`](API-Reference-parrot.experts.models).

## Alias `KnowledgeMode`

Re-exported from [`parrot.experts.models.KnowledgeMode`](API-Reference-parrot.experts.models).

## Attribute `RULE_LAYERS`

Type: `Final[tuple[str, ...]]`

## Alias `RuleSet`

Re-exported from [`parrot.experts.models.RuleSet`](API-Reference-parrot.experts.models).

## Alias `RuleSyntaxError`

Re-exported from [`parrot.experts.models.RuleSyntaxError`](API-Reference-parrot.experts.models).

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `get_default_counter`

Re-exported from [`parrot.memory.compaction.tokens.get_default_counter`](API-Reference-parrot.memory.compaction.tokens).

## Function `parse_rules`

Parse one rules file.

`parse_rules(path: Path, *, layer: str) -> RuleSet`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | Rules file to parse. |
| `layer` | `str` |  | Scope that owns the rules. |

Returns: `RuleSet` — The parsed and revision-stamped rules.

Raises:

- `RuleSyntaxError` — If a non-empty, non-comment line violates the rules grammar.

## Function `resolve_chain`

Build the additive governance chain in widest-to-narrowest order.

`resolve_chain(workspace: Path | None, bundle: ExpertBundle, *, stage_rules: RuleSet | None = None) -> list[RuleSet]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `workspace` | `Path \| None` |  | The AGENTS_DIR root, if one is available. |
| `bundle` | `ExpertBundle` |  | Expert bundle whose optional rules form the expert layer. |
| `stage_rules` | `RuleSet \| None` | `None` | Optional future stage-specific rules. |

Returns: `list[RuleSet]` — Rule sets in :data:`RULE_LAYERS` order, with wider duplicate rules retained.

## Function `rules_to_layer`

Return the single inline rules layer for a resolved governance chain.

`rules_to_layer(chain: Sequence[RuleSet], counter: TokenCounter | None = None) -> KnowledgeLayer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chain` | `Sequence[RuleSet]` |  | Deduplicated governance rule sets in scope order. |
| `counter` | `TokenCounter \| None` | `None` | Token counter to use; the default counter is used when omitted. |

Returns: `KnowledgeLayer` — An inline ``rules`` layer, including when the chain is empty.
