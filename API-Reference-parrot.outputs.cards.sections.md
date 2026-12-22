# parrot.outputs.cards.sections

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/outputs/cards/sections.py)

Composable semantic sections for CardSpec.

## Alias `ACElement`

Re-exported from [`parrot.outputs.cards.elements.ACElement`](API-Reference-parrot.outputs.cards.elements).

## Class `CardSection`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `section_type` | `str` |  |  |
| `spacing` | `Literal['None', 'Small', 'Default', 'Medium', 'Large', 'ExtraLarge', 'Padding'] \| None` | `None` |  |
| `separator` | `bool` | `False` |  |

## Class `CodeSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['code']` |  |
| `code` | `str` |  |
| `language` | `str \| None` |  |
| `label` | `str \| None` |  |

## Class `DetailField`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `value` | `str` |  |  |

## Class `DetailSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['detail']` |  |
| `fields` | `list[DetailField]` |  |

## Class `FormFieldSpec`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `field_id` | `str` |  |  |
| `field_type` | `str` |  |  |
| `label` | `str` |  |  |
| `description` | `str \| None` | `None` |  |
| `placeholder` | `str \| None` | `None` |  |
| `required` | `bool` | `False` |  |
| `default` | `Any` | `None` |  |
| `options` | `list[InputChoice] \| None` | `None` |  |
| `constraints` | `dict[str, Any] \| None` | `None` |  |
| `is_multiline` | `bool` | `False` |  |

## Class `FormSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['form']` |  |
| `fields` | `list[FormFieldSpec]` |  |

## Class `ImageEntry`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `alt_text` | `str` | `''` |  |
| `size` | `Literal['Auto', 'Stretch', 'Small', 'Medium', 'Large']` | `'Large'` |  |

## Class `ImageSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['image']` |  |
| `images` | `list[ImageEntry]` |  |

## Alias `InputChoice`

Re-exported from [`parrot.outputs.cards.inputs.InputChoice`](API-Reference-parrot.outputs.cards.inputs).

## Class `MetricEntry`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `value` | `str` |  |  |
| `delta` | `str \| None` | `None` |  |

## Class `MetricsSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['metrics']` |  |
| `metrics` | `list[MetricEntry]` |  |

## Class `RawElementsSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['raw']` |  |
| `elements` | `list[ACElement]` |  |

## Class `StatusSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['status']` |  |
| `level` | `Literal['success', 'warning', 'error', 'info']` |  |
| `message` | `str` |  |
| `details` | `str \| None` |  |

## Class `TableSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['table']` |  |
| `columns` | `list[str]` |  |
| `rows` | `list[list[str]]` |  |
| `total_rows` | `int \| None` |  |
| `max_display_rows` | `int` |  |
| `show_grid_lines` | `bool` |  |
| `first_row_as_header` | `bool` |  |

## Class `TextSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['text']` |  |
| `text` | `str` |  |
| `role` | `Literal['body', 'title', 'heading', 'subtitle', 'label', 'code', 'monospace']` |  |
| `color` | `str \| None` |  |
| `is_subtle` | `bool` |  |

## Alias `ToggleGroup`

Re-exported from [`parrot.outputs.cards.toggle.ToggleGroup`](API-Reference-parrot.outputs.cards.toggle).

## Class `ToggleSection`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `section_type` | `Literal['toggle']` |  |
| `toggle` | `ToggleGroup` |  |
