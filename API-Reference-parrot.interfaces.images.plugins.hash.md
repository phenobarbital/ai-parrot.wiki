# parrot.interfaces.images.plugins.hash

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/images/plugins/hash.py)

## Class `ImageHashPlugin`

ImageHashPlugin is a plugin for generating perceptual hashes of images.
It extends the ImagePlugin class and implements the analyze method to generate hashes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `column_name` | `str` |  |

### Method `ImageHashPlugin.analyze`

Generate a perceptual hash of the given image.

:param image: Image Bytes opened with PIL Image.open
:return: Perceptual hash of the image.

`analyze(image: Image.Image, **kwargs) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `str`

## Alias `ImagePlugin`

Re-exported from [`parrot.interfaces.images.plugins.abstract.ImagePlugin`](API-Reference-parrot.interfaces.images.plugins.abstract).
