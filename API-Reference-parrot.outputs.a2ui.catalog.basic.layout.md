# parrot.outputs.a2ui.catalog.basic.layout

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/basic/layout.py)

A2UI v1.0 Basic Catalog — layout primitives (TASK-2536).

``Row``, ``Column``, ``List``, ``Card``, ``Tabs``, ``Divider``, ``Modal``.
Every field, enum, and default is transcribed from the vendored
``catalog/basic/spec/catalog.json`` (pinned SHA
``90157ec10f36cf8e192daa71c95d2684af20c756``) — see
``test_basic_primitives.py`` for the anti-drift comparison.

One-way import rule (G8): this module MUST NEVER import from
``parrot.bots``, ``parrot.clients``, agents, or DatasetManager.

## Class `Card`

A single-child container with card-like presentation.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Card']` |  |
| `child` | `str` |  |

## Class `Column`

A layout component that arranges its children vertically.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Column']` |  |
| `children` | `ChildList` |  |
| `justify` | `Literal['start', 'center', 'end', 'spaceBetween', 'spaceAround', 'spaceEvenly', 'stretch']` |  |
| `align` | `Literal['center', 'end', 'start', 'stretch']` |  |

## Class `Divider`

A horizontal or vertical rule.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Divider']` |  |
| `axis` | `Literal['horizontal', 'vertical']` |  |

## Class `List`

A vertical or horizontal list of items.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['List']` |  |
| `children` | `ChildList` |  |
| `direction` | `Literal['vertical', 'horizontal']` |  |
| `align` | `Literal['start', 'center', 'end', 'stretch']` |  |

## Class `Modal`

A dialog surfaced by a trigger component.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Modal']` |  |
| `trigger` | `str` |  |
| `content` | `str` |  |

## Class `Row`

A layout component that arranges its children horizontally.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Row']` |  |
| `children` | `ChildList` |  |
| `justify` | `Literal['center', 'end', 'spaceAround', 'spaceBetween', 'spaceEvenly', 'start', 'stretch']` |  |
| `align` | `Literal['start', 'center', 'end', 'stretch']` |  |

## Class `TabItem`

A single tab: a title and its content component id.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `DynamicString` |  |  |
| `child` | `str` |  |  |

## Class `Tabs`

A tabbed container, each tab pointing at a child component id.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Tabs']` |  |
| `tabs` | `list[TabItem]` |  |
