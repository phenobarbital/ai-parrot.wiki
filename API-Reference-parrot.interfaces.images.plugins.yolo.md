# parrot.interfaces.images.plugins.yolo

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/interfaces/images/plugins/yolo.py)

## Alias `ImagePlugin`

Re-exported from [`parrot.interfaces.images.plugins.abstract.ImagePlugin`](API-Reference-parrot.interfaces.images.plugins.abstract).

## Class `YOLOPlugin`

YOLOPlugin is a plugin for performing object detection using the YOLO (You Only Look Once) model.
It extends the ImagePlugin class and implements the analyze method to perform object detection.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `column_name` | `str` |  |

### Method `YOLOPlugin.dispose`

Close the YOLO model.

`dispose()`

### Method `YOLOPlugin.analyze`

Perform object detection on the given image using the YOLO model.

:param image: Image Bytes opened with PIL Image.open
:return: Dictionary containing detected objects and their bounding boxes.

`analyze(image: Image.Image, **kwargs) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `dict`
