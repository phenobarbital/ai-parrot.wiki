# parrot.advisors.tools.question

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-advisors/src/parrot/advisors/tools/question.py)

GetNextQuestionTool - Returns the next optimal question to ask.

## Alias `BaseAdvisorTool`

Re-exported from [`parrot.advisors.tools.base.BaseAdvisorTool`](API-Reference-parrot.advisors.tools.base).

## Class `GetNextQuestionArgs`

Arguments for getting the next question.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `force_category` | `Optional[str]` |  |

## Class `GetNextQuestionTool`

Returns the next optimal question to ask the user.

This tool considers:
- Questions already asked
- Criteria already collected
- Number of remaining products
- Question dependencies and conditions

Use this when you need to continue the selection process
after processing the user's previous answer.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `ProductAdvisorToolArgs`

Re-exported from [`parrot.advisors.tools.base.ProductAdvisorToolArgs`](API-Reference-parrot.advisors.tools.base).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).
