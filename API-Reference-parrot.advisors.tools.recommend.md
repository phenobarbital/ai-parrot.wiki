# parrot.advisors.tools.recommend

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-advisors/src/parrot/advisors/tools/recommend.py)

RecommendProductTool - Generates a final product recommendation.

## Alias `BaseAdvisorTool`

Re-exported from [`parrot.advisors.tools.base.BaseAdvisorTool`](API-Reference-parrot.advisors.tools.base).

## Alias `ProductAdvisorToolArgs`

Re-exported from [`parrot.advisors.tools.base.ProductAdvisorToolArgs`](API-Reference-parrot.advisors.tools.base).

## Class `RecommendProductArgs`

Arguments for generating a recommendation.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `explain_reasoning` | `bool` |  |
| `include_alternatives` | `bool` |  |
| `max_alternatives` | `int` |  |

## Class `RecommendProductTool`

Generates a final product recommendation based on collected criteria.

This tool:
1. Analyzes remaining products against user criteria
2. Selects the best match
3. Explains why it's recommended
4. Optionally suggests alternatives

Use when the selection is narrowed to 1-3 products.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).
