# parrot.outputs.a2ui.catalog.basic.media

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/basic/media.py)

A2UI v1.0 Basic Catalog — media/text primitives (TASK-2536).

``Text``, ``Image``, ``Icon``, ``Video``, ``AudioPlayer``. Every field, enum,
and default is transcribed from the vendored
``catalog/basic/spec/catalog.json`` (pinned SHA
``90157ec10f36cf8e192daa71c95d2684af20c756``) — see
``test_basic_primitives.py`` for the anti-drift comparison.

One-way import rule (G8): this module MUST NEVER import from
``parrot.bots``, ``parrot.clients``, agents, or DatasetManager.

## Class `AudioPlayer`

An audio player.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['AudioPlayer']` |  |
| `url` | `DynamicString` |  |
| `description` | `DynamicString \| None` |  |

## Class `Icon`

A named icon, a custom SVG path, or a data-model-bound icon name.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Icon']` |  |
| `name` | `IconName \| IconSvgPath \| DataBinding` |  |

## Class `IconSvgPath`

A custom icon given as an inline SVG path.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `svg_path` | `DynamicString` |  |  |

## Class `Image`

A displayed image.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Image']` |  |
| `url` | `DynamicString` |  |
| `description` | `DynamicString \| None` |  |
| `fit` | `Literal['contain', 'cover', 'fill', 'none', 'scaleDown']` |  |
| `variant` | `Literal['icon', 'avatar', 'smallFeature', 'mediumFeature', 'largeFeature', 'header']` |  |

## Class `Text`

Markdown-lite text content.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Text']` |  |
| `text` | `DynamicString` |  |
| `variant` | `Literal['caption', 'body']` |  |

## Class `Video`

A video player.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `INSTRUCTIONS` | `str` |  |
| `component` | `Literal['Video']` |  |
| `url` | `DynamicString` |  |
| `poster_url` | `DynamicString \| None` |  |
