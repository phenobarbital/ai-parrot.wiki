# parrot.interfaces.images.plugins.classifybase

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/interfaces/images/plugins/classifybase.py)

## Class `ClassifyBase`

ClassifyBase is an Abstract base class for performing image classification.
Uses Gemini 2.5 multimodal model for image classification tasks.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `column_name` | `str` |  |
| `reference_image` | `Optional[Path]` |  |
| `prompt` | `List[str]` |  |
| `filter_by` | `List[str]` |  |
| `filter_column` | `Optional[str]` |  |

### Method `ClassifyBase.start`

`start(**kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `ClassifyBase.process_dataset`

Process the dataset with optional filtering.
This method should be implemented by subclasses to handle the actual classification.

`process_dataset(dataset: pd.DataFrame) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset` | `pd.DataFrame` |  | Input DataFrame |

Returns: `pd.DataFrame` — Processed DataFrame with classification results

### Method `ClassifyBase.configure_filtering`

Dynamically configure filtering parameters.

`configure_filtering(filter_column: Optional[str] = None, filter_by: Optional[List[str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filter_column` | `Optional[str]` | `None` | Column to filter by. Set to None to disable filtering. |
| `filter_by` | `Optional[List[str]]` | `None` | Values to filter by. Only used if filter_column is not None. |

## Attribute `DEFAULT_PROMPT`

## Alias `ImagePlugin`

Re-exported from [`parrot.interfaces.images.plugins.abstract.ImagePlugin`](API-Reference-parrot.interfaces.images.plugins.abstract).

## Alias `ObjectDetectionResult`

Re-exported from [`parrot.models.ObjectDetectionResult`](API-Reference-parrot.models).

## Function `is_model_class`

`is_model_class(cls) -> bool`

Returns: `bool`
