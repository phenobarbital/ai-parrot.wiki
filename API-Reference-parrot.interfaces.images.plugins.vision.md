# parrot.interfaces.images.plugins.vision

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/interfaces/images/plugins/vision.py)

## Alias `ImagePlugin`

Re-exported from [`parrot.interfaces.images.plugins.abstract.ImagePlugin`](API-Reference-parrot.interfaces.images.plugins.abstract).

## Attribute `SUPPORTED_MODELS`

## Class `VisionTransformerPlugin`

VisionTransformerPlugin is a plugin for generating vector representations of images.
It extends the ImagePlugin class and implements the analyze method to generate vectors.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `device` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `column_name` | `str` |  |

### Method `VisionTransformerPlugin.start`

`start()`

### Method `VisionTransformerPlugin.dispose`

Close the model and processor.

`dispose()`

### Method `VisionTransformerPlugin.analyze`

Generate a vector representation of the given image.

:param image: Image Bytes opened with PIL Image.open
:return: Vector representation of the image.

`analyze(image: Image.Image, **kwargs) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `np.ndarray`
