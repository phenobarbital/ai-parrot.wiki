# parrot.outputs.cards.inputs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/outputs/cards/inputs.py)

Pydantic models for AC 1.5 input elements.

## Alias `ACElement`

Re-exported from [`parrot.outputs.cards.elements.ACElement`](API-Reference-parrot.outputs.cards.elements).

## Class `InputChoice`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  |  |
| `value` | `str` |  |  |

## Class `InputChoiceSet`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Input.ChoiceSet']` |  |
| `id` | `str` |  |
| `choices` | `list[InputChoice]` |  |
| `value` | `str \| None` |  |
| `is_multi_select` | `bool` |  |
| `style` | `Literal['compact', 'expanded', 'filtered'] \| None` |  |
| `is_required` | `bool` |  |
| `label` | `str \| None` |  |

## Class `InputDate`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Input.Date']` |  |
| `id` | `str` |  |
| `value` | `str \| None` |  |
| `min` | `str \| None` |  |
| `max` | `str \| None` |  |
| `is_required` | `bool` |  |
| `label` | `str \| None` |  |

## Class `InputNumber`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Input.Number']` |  |
| `id` | `str` |  |
| `placeholder` | `str` |  |
| `value` | `float \| int \| None` |  |
| `min` | `float \| int \| None` |  |
| `max` | `float \| int \| None` |  |
| `is_required` | `bool` |  |
| `label` | `str \| None` |  |
| `error_message` | `str \| None` |  |

## Class `InputText`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Input.Text']` |  |
| `id` | `str` |  |
| `placeholder` | `str` |  |
| `value` | `str` |  |
| `is_multiline` | `bool` |  |
| `max_length` | `int \| None` |  |
| `regex` | `str \| None` |  |
| `style` | `Literal['Text', 'Email', 'Url', 'Tel', 'Password'] \| None` |  |
| `is_required` | `bool` |  |
| `label` | `str \| None` |  |
| `error_message` | `str \| None` |  |

## Class `InputTime`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Input.Time']` |  |
| `id` | `str` |  |
| `value` | `str \| None` |  |
| `min` | `str \| None` |  |
| `max` | `str \| None` |  |
| `is_required` | `bool` |  |
| `label` | `str \| None` |  |

## Class `InputToggle`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Input.Toggle']` |  |
| `id` | `str` |  |
| `title` | `str` |  |
| `value` | `str` |  |
| `value_on` | `str` |  |
| `value_off` | `str` |  |
| `is_required` | `bool` |  |
| `label` | `str \| None` |  |
