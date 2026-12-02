# parrot.advisors.tools.compare

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-advisors/src/parrot/advisors/tools/compare.py)

CompareProductsTool - Generates side-by-side product comparisons.

## Alias `BaseAdvisorTool`

Re-exported from [`parrot.advisors.tools.base.BaseAdvisorTool`](API-Reference-parrot.advisors.tools.base).

## Class `CompareProductsArgs`

Arguments for comparing products.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `product_ids` | `Optional[List[str]]` |  |
| `aspects` | `Optional[List[str]]` |  |
| `max_products` | `int` |  |

## Class `CompareProductsTool`

Generates a detailed side-by-side comparison of products.

Use this when:
- User asks to compare specific products
- Selection is narrowed to 2-5 products
- User wants to see differences between options

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `ProductAdvisorToolArgs`

Re-exported from [`parrot.advisors.tools.base.ProductAdvisorToolArgs`](API-Reference-parrot.advisors.tools.base).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).
