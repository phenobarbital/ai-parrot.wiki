# parrot.interfaces.images.plugins.zerodetect

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/interfaces/images/plugins/zerodetect.py)

## Alias `ImagePlugin`

Re-exported from [`parrot.interfaces.images.plugins.abstract.ImagePlugin`](API-Reference-parrot.interfaces.images.plugins.abstract).

## Attribute `SUPPORTED_MODELS`

## Class `ZeroShotDetectionPlugin`

ZeroShotDetectionPlugin is a plugin for performing zero-shot object detection using the Grounding DINO model.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `device` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `column_name` | `str` |  |
| `prompt` | `List[str]` |  |

### Method `ZeroShotDetectionPlugin.start`

Initialize the model and processor.

`start()`

### Method `ZeroShotDetectionPlugin.dispose`

Close the model and processor.

`dispose()`

### Method `ZeroShotDetectionPlugin.analyze`

Generate a vector representation of the given image.

:param image: Image Bytes opened with PIL Image.open
:return: Vector representation of the image.

`analyze(image: Image.Image, **kwargs) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `dict`
