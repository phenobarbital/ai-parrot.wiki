# parrot.advisors.tools.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-advisors/src/parrot/advisors/tools/base.py)

Base classes and utilities for Product Advisor Tools.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot.tools.abstract.AbstractToolArgsSchema`](API-Reference-parrot.tools.abstract).

## Class `BaseAdvisorTool`

Base class for Product Advisor tools.

Provides common functionality:
- State manager access
- Catalog access
- Question set access
- Standardized error handling

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state_manager` | `'SelectionStateManager'` | `None` | Selection state manager instance |
| `catalog` | `'ProductCatalog'` | `None` | Product catalog instance |
| `question_set` | `'QuestionSet'` | `None` | Question set for the catalog |
| `**kwargs` |  | `{}` |  |

## Class `ProductAdvisorToolArgs`

Base args schema with common fields for advisor tools.

``user_id`` and ``session_id`` are injected by the framework at
execution time — the LLM never sees them in the tool schema.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `user_id` | `str` |  |
| `session_id` | `str` |  |

## Alias `ProductCatalog`

Re-exported from [`parrot.advisors.catalog.ProductCatalog`](API-Reference-parrot.advisors.catalog).

## Alias `QuestionSet`

Re-exported from [`parrot.advisors.questions.QuestionSet`](API-Reference-parrot.advisors.questions).

## Alias `SelectionStateManager`

Re-exported from [`parrot.advisors.manager.SelectionStateManager`](API-Reference-parrot.advisors.manager).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).
