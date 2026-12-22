# parrot.advisors.tools.criteria

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-advisors/src/parrot/advisors/tools/criteria.py)

ApplyCriteriaTool - Applies user's answer to filter products.

## Class `ApplyCriteriaArgs`

Arguments for applying criteria from user's answer.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `question_id` | `Optional[str]` |  |
| `user_response` | `str` |  |
| `criteria_key` | `Optional[str]` |  |
| `criteria_value` | `Optional[Any]` |  |

## Class `ApplyCriteriaTool`

Applies the user's answer to filter products and update selection state.

This tool:
1. Parses the user's response to extract criteria
2. Filters products based on the criteria
3. Updates the selection state with new criteria
4. Creates a Memento snapshot for undo capability

Use this after the user answers a question to narrow down products.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `BaseAdvisorTool`

Re-exported from [`parrot.advisors.tools.base.BaseAdvisorTool`](API-Reference-parrot.advisors.tools.base).

## Alias `ProductAdvisorToolArgs`

Re-exported from [`parrot.advisors.tools.base.ProductAdvisorToolArgs`](API-Reference-parrot.advisors.tools.base).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Alias `infer_criteria_from_response`

Re-exported from [`parrot.advisors.tools.utils.infer_criteria_from_response`](API-Reference-parrot.advisors.tools.utils).
