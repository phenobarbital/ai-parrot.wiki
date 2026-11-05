# parrot.interfaces.images.plugins.analisys

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/interfaces/images/plugins/analisys.py)

## Class `AnalysisPlugin`

Plugin for analyzing images.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `column_name` | `str` |  |
| `prompt_file` | `Union[str, Path]` |  |
| `filter_by` | `List[str]` |  |
| `filter_column` | `str` |  |

### Method `AnalysisPlugin.start`

Initialize the plugin and load the prompt.

`start(**kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `AnalysisPlugin.analyze`

Analyze the ink wall image and perform structured analysis.

:param image: Image Bytes opened with PIL Image.open
:return: A dictionary containing the updated detections column.

`analyze(image: Union[Path, Image.Image], **kwargs) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Union[Path, Image.Image]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `dict`

## Alias `ImagePlugin`

Re-exported from [`parrot.interfaces.images.plugins.abstract.ImagePlugin`](API-Reference-parrot.interfaces.images.plugins.abstract).
