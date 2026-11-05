# parrot.interfaces.images.plugins.detect

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/interfaces/images/plugins/detect.py)

## Alias `ClassifyBase`

Re-exported from [`parrot.interfaces.images.plugins.classifybase.ClassifyBase`](API-Reference-parrot.interfaces.images.plugins.classifybase).

## Attribute `DEFAULT_PROMPT`

## Class `DetectionPlugin`

DetectionPlugin is a plugin for performing image detection.
Uses Gemini 2.5 multimodal model for image detection tasks.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `column_name` | `str` |  |
| `section_name` | `str` |  |

### Method `DetectionPlugin.analyze`

Analyze the image and classify it into a retail category.

:param image: Image Bytes opened with PIL Image.open
:return: A dictionary containing the classification result.

`analyze(image: Union[Path, Image.Image], **kwargs) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Union[Path, Image.Image]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `dict`

## Function `is_model_class`

`is_model_class(cls) -> bool`

Returns: `bool`
