# parrot.outputs.cards.toggle

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/outputs/cards/toggle.py)

Toggle group and auto-collapse policy models.

## Alias `ACElement`

Re-exported from [`parrot.outputs.cards.elements.ACElement`](API-Reference-parrot.outputs.cards.elements).

## Class `AutoCollapsePolicy`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` |  |
| `table_row_threshold` | `int` | `15` |  |
| `text_char_threshold` | `int` | `500` |  |
| `code_line_threshold` | `int` | `10` |  |
| `image_count_threshold` | `int` | `2` |  |

## Class `ToggleGroup`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label_expanded` | `str` | `'Hide details'` |  |
| `label_collapsed` | `str` | `'Show details'` |  |
| `content` | `list[ACElement]` |  |  |
| `initially_visible` | `bool` | `False` |  |
| `group_id` | `str \| None` | `None` |  |
