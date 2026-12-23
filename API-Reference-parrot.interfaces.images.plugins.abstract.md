# parrot.interfaces.images.plugins.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/interfaces/images/plugins/abstract.py)

## Class `ImagePlugin`

ImagePlugin is a base class for image processing plugins.
It provides a common interface for image processing tasks.
Subclasses should implement the `analyze` method to define
the specific image processing logic.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `column_name` | `str` |  |

### Method `ImagePlugin.analyze`

Analyze the image and perform the desired processing.

:param image: Image Bytes opened with PIL Image.open

`analyze(image: Image.Image, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Any`

### Method `ImagePlugin.start`

Start the plugin. This method can be overridden by subclasses
to perform any initialization or setup tasks.

`start()`

### Method `ImagePlugin.dispose`

Dispose of the plugin resources.

`dispose()`
