# parrot.interfaces.images.plugins.classify

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/interfaces/images/plugins/classify.py)

## Class `ClassificationPlugin`

ClassificationPlugin is a plugin for performing image classification.
Uses Gemini 2.5 multimodal model for image classification tasks.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `column_name` | `str` |  |
| `prompt` | `List[str]` |  |
| `confidence` | `float` |  |

### Method `ClassificationPlugin.analyze`

Analyze the image and classify it into a retail category.

:param image: Image Bytes opened with PIL Image.open
:return: A dictionary containing the classification result.

`analyze(image: Union[Path, Image.Image], **kwargs) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Union[Path, Image.Image]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `dict`

## Attribute `DEFAULT_PROMPT`

## Class `ImageCategory`

Enumeration for retail image categories.

## Class `ImageClassification`

Schema for classifying a retail image.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `ImageCategory` |  | The best-fitting category for the image based on the provided definitions. |
| `confidence_score` | `float` |  | The model's confidence in its classification, from 0.0 to 1.0. |
| `reasoning` | `str` |  | A brief explanation for why the image was assigned to this category. |

## Alias `ImagePlugin`

Re-exported from [`parrot.interfaces.images.plugins.abstract.ImagePlugin`](API-Reference-parrot.interfaces.images.plugins.abstract).

## Function `is_enum_class`

`is_enum_class(cls) -> bool`

Returns: `bool`

## Function `is_model_class`

`is_model_class(cls) -> bool`

Returns: `bool`
