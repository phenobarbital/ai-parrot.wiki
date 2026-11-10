# parrot.advisors.tools.undo

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-advisors/src/parrot/advisors/tools/undo.py)

UndoSelectionTool - Reverts to the previous selection state (Memento pattern).

## Alias `BaseAdvisorTool`

Re-exported from [`parrot.advisors.tools.base.BaseAdvisorTool`](API-Reference-parrot.advisors.tools.base).

## Alias `ProductAdvisorToolArgs`

Re-exported from [`parrot.advisors.tools.base.ProductAdvisorToolArgs`](API-Reference-parrot.advisors.tools.base).

## Class `RedoSelectionTool`

Re-applies a previously undone action.

Use this when the user changes their mind after undoing.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Class `UndoSelectionArgs`

Arguments for undo operation.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `steps` | `int` |  |

## Class `UndoSelectionTool`

Reverts the product selection to a previous state.

Uses the Memento pattern to restore:
- Previous criteria
- Previous candidate products
- Previous questions asked

Use this when the user wants to:
- Go back and change an answer
- Undo their last choice
- Start over from a previous point

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
