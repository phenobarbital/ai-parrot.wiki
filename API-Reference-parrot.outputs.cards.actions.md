# parrot.outputs.cards.actions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/outputs/cards/actions.py)

Pydantic models for AC 1.5 actions.

## Class `ACAction`

Base for all Adaptive Card actions.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action_type` | `str` |  |  |
| `title` | `str` |  |  |
| `style` | `Literal['default', 'positive', 'destructive'] \| None` | `None` |  |

## Class `ActionOpenUrl`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `action_type` | `Literal['Action.OpenUrl']` |  |
| `url` | `str` |  |

## Class `ActionShowCard`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `action_type` | `Literal['Action.ShowCard']` |  |
| `card` | `Any` |  |

## Class `ActionSubmit`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `action_type` | `Literal['Action.Submit']` |  |
| `data` | `dict[str, Any]` |  |
| `associated_inputs` | `Literal['Auto', 'None'] \| None` |  |

## Class `ActionToggleVisibility`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `action_type` | `Literal['Action.ToggleVisibility']` |  |
| `target_elements` | `list[TargetElement]` |  |

## Class `TargetElement`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `element_id` | `str` |  |  |
| `is_visible` | `bool \| None` | `None` |  |
