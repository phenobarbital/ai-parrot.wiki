# parrot.advisors.tools.image

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-advisors/src/parrot/advisors/tools/image.py)

ShowProductImageTool - Show product image on explicit request.

Triggered when user says:
- "Can you show me the image?"
- "What does it look like?"
- "Can you show me a photo?"

## Alias `BaseAdvisorTool`

Re-exported from [`parrot.advisors.tools.base.BaseAdvisorTool`](API-Reference-parrot.advisors.tools.base).

## Alias `ProductAdvisorToolArgs`

Re-exported from [`parrot.advisors.tools.base.ProductAdvisorToolArgs`](API-Reference-parrot.advisors.tools.base).

## Class `ShowProductImageArgs`

Arguments for showing product image.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `product_id` | `Optional[str]` |  |

## Class `ShowProductImageTool`

Show product image without speaking the URL.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).
