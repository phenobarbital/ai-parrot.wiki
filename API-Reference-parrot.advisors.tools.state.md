# parrot.advisors.tools.state

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-advisors/src/parrot/advisors/tools/state.py)

GetCurrentStateTool - Returns current selection state for transparency/debugging.

## Alias `BaseAdvisorTool`

Re-exported from [`parrot.advisors.tools.base.BaseAdvisorTool`](API-Reference-parrot.advisors.tools.base).

## Class `GetCurrentStateArgs`

Arguments for getting current state.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `include_history` | `bool` |  |
| `include_products` | `bool` |  |

## Class `GetCurrentStateTool`

Returns the current state of the product selection process.

Useful for:
- Debugging selection issues
- Showing progress to the user
- Resuming interrupted sessions
- Understanding why certain products were eliminated

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `ProductAdvisorToolArgs`

Re-exported from [`parrot.advisors.tools.base.ProductAdvisorToolArgs`](API-Reference-parrot.advisors.tools.base).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).
