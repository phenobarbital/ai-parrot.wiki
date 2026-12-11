# parrot.advisors.tools.search

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-advisors/src/parrot/advisors/tools/search.py)

Product Search Tool - Direct product lookup and search.

## Alias `BaseAdvisorTool`

Re-exported from [`parrot.advisors.tools.base.BaseAdvisorTool`](API-Reference-parrot.advisors.tools.base).

## Class `GetProductDetailsTool`

Get detailed information about a specific product.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

### Class `GetProductDetailsTool.Args`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `product_id` | `Optional[str]` |  |
| `product_name` | `Optional[str]` |  |

## Alias `ProductAdvisorToolArgs`

Re-exported from [`parrot.advisors.tools.base.ProductAdvisorToolArgs`](API-Reference-parrot.advisors.tools.base).

## Alias `ProductSpec`

Re-exported from [`parrot.advisors.models.ProductSpec`](API-Reference-parrot.advisors.models).

## Class `SearchProductsArgs`

Arguments for searching products.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `query` | `str` |  |
| `max_results` | `int` |  |
| `include_price` | `bool` |  |

## Class `SearchProductsTool`

Search for products by name, category, or keywords.

Use this tool to:
- Look up specific products by name
- Find products in a category
- Search by features or description
- Answer questions about product prices and details

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `ToolResult`

Re-exported from [`parrot.advisors.tools.base.ToolResult`](API-Reference-parrot.advisors.tools.base).
