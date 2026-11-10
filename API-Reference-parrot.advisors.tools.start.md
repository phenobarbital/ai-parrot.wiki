# parrot.advisors.tools.start

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-advisors/src/parrot/advisors/tools/start.py)

StartSelectionTool - Initiates a product selection wizard session.

## Alias `BaseAdvisorTool`

Re-exported from [`parrot.advisors.tools.base.BaseAdvisorTool`](API-Reference-parrot.advisors.tools.base).

## Alias `ProductAdvisorToolArgs`

Re-exported from [`parrot.advisors.tools.base.ProductAdvisorToolArgs`](API-Reference-parrot.advisors.tools.base).

## Class `StartSelectionArgs`

Arguments for starting a product selection session.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `category` | `Optional[str]` |  |
| `context` | `Optional[str]` |  |
| `force_restart` | `bool` |  |

## Class `StartSelectionTool`

Initiates a new product selection wizard session.

This tool:
1. Loads all products from the catalog (optionally filtered by category)
2. Creates a new selection state in Redis
3. Returns the first question to ask the user

Use this when the user says things like:
- "Help me choose a product"
- "I need help finding the right shed"
- "What product would you recommend?"
- "I'm looking for..."
- "Start over"
- "Restart"
- "Clear session"

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Alias `infer_criteria_from_response`

Re-exported from [`parrot.advisors.tools.utils.infer_criteria_from_response`](API-Reference-parrot.advisors.tools.utils).
