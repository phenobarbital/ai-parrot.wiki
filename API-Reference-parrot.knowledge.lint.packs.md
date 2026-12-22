# parrot.knowledge.lint.packs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/lint/packs/__init__.py)

Lint rule packs (FEAT-625).

## Alias `LintOptions`

Re-exported from [`parrot.knowledge.lint.models.LintOptions`](API-Reference-parrot.knowledge.lint.models).

## Alias `LintRule`

Re-exported from [`parrot.knowledge.lint.rule.LintRule`](API-Reference-parrot.knowledge.lint.rule).

## Function `default_rules`

Instantiate every deterministic rule; add the LLM rule only when ``options.llm``.

`default_rules(options: 'LintOptions') -> list['LintRule']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `options` | `'LintOptions'` |  |  |

Returns: `list['LintRule']`
