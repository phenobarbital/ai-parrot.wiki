# parrot.outputs.cards.elements

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/outputs/cards/elements.py)

Pydantic models for AC 1.5 display elements.

## Class `ACElement`

Base for all Adaptive Card elements.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `element_type` | `str` |  |  |

## Class `Column`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Column']` |  |
| `width` | `str` |  |
| `items` | `list[ACElement]` |  |

## Class `ColumnSet`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['ColumnSet']` |  |
| `columns` | `list[Column]` |  |
| `spacing` | `Literal['None', 'Small', 'Default', 'Medium', 'Large', 'ExtraLarge', 'Padding'] \| None` |  |
| `separator` | `bool` |  |

## Class `Container`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Container']` |  |
| `items` | `list[ACElement]` |  |
| `style` | `Literal['Default', 'Emphasis', 'Good', 'Attention', 'Warning', 'Accent'] \| None` |  |
| `spacing` | `Literal['None', 'Small', 'Default', 'Medium', 'Large', 'ExtraLarge', 'Padding'] \| None` |  |
| `id` | `str \| None` |  |
| `is_visible` | `bool` |  |

## Class `Fact`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  |  |
| `value` | `str` |  |  |

## Class `FactSet`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['FactSet']` |  |
| `facts` | `list[Fact]` |  |

## Class `Image`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Image']` |  |
| `url` | `str` |  |
| `alt_text` | `str` |  |
| `size` | `Literal['Auto', 'Stretch', 'Small', 'Medium', 'Large'] \| None` |  |
| `horizontal_alignment` | `Literal['Left', 'Center', 'Right'] \| None` |  |
| `spacing` | `Literal['None', 'Small', 'Default', 'Medium', 'Large', 'ExtraLarge', 'Padding'] \| None` |  |
| `id` | `str \| None` |  |
| `is_visible` | `bool` |  |

## Class `Table`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['Table']` |  |
| `columns` | `list[TableColumnDefinition]` |  |
| `rows` | `list[TableRow]` |  |
| `first_row_as_header` | `bool` |  |
| `show_grid_lines` | `bool` |  |
| `grid_style` | `Literal['Default', 'Accent', 'Good', 'Warning', 'Attention'] \| None` |  |
| `horizontal_cell_content_alignment` | `Literal['Left', 'Center', 'Right'] \| None` |  |
| `vertical_cell_content_alignment` | `Literal['Top', 'Center', 'Bottom'] \| None` |  |

## Class `TableCell`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['TableCell']` | `'TableCell'` |  |
| `items` | `list[ACElement]` | `[]` |  |

## Class `TableColumnDefinition`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `str \| int` | `'1'` |  |

## Class `TableRow`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['TableRow']` | `'TableRow'` |  |
| `cells` | `list[TableCell]` |  |  |
| `style` | `Literal['Default', 'Accent', 'Good', 'Warning', 'Attention'] \| None` | `None` |  |

## Class `TextBlock`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `element_type` | `Literal['TextBlock']` |  |
| `text` | `str` |  |
| `wrap` | `bool` |  |
| `weight` | `Literal['Default', 'Bolder', 'Lighter'] \| None` |  |
| `size` | `Literal['Default', 'Small', 'Medium', 'Large', 'ExtraLarge'] \| None` |  |
| `color` | `Literal['Default', 'Dark', 'Light', 'Accent', 'Good', 'Warning', 'Attention'] \| None` |  |
| `font_type` | `Literal['Default', 'Monospace'] \| None` |  |
| `is_subtle` | `bool` |  |
| `horizontal_alignment` | `Literal['Left', 'Center', 'Right'] \| None` |  |
| `spacing` | `Literal['None', 'Small', 'Default', 'Medium', 'Large', 'ExtraLarge', 'Padding'] \| None` |  |
| `separator` | `bool` |  |
| `max_lines` | `int \| None` |  |
| `id` | `str \| None` |  |
| `is_visible` | `bool` |  |
