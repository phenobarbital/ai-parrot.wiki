# parrot.handlers.models.understanding

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/models/understanding.py)

Pydantic request/response models for the image & video understanding handler.

## Attribute `IMAGE_EXTENSIONS`

Type: `frozenset[str]`

## Class `UnderstandingRequest`

Request body for the image/video understanding endpoint.

Supports both multipart file uploads (where *prompt* is sent as a form
field) and JSON mode (where *media_url* points to a remote resource).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Analysis prompt / question to send to the model. |
| `media_url` | `Optional[str]` | `None` | URL of a remote image or video to analyse. Used in JSON mode when no file is uploaded. |
| `media_urls` | `Optional[list[str]]` | `None` | List of URLs to analyse together. Use this to pass multiple images to image_understanding, or a single video plus reference images to video_understanding. Merged with 'media_url' when both are provided. |
| `media_type` | `Optional[str]` | `None` | Explicit media-type hint: 'image' or 'video'. Auto-detected from file extension / content-type when omitted. |
| `model` | `Optional[str]` | `None` | GoogleModel override (e.g. 'gemini-3.1-flash-lite-preview'). |
| `detect_objects` | `bool` | `True` | Enable object detection bounding boxes for image analysis. |
| `as_image` | `bool` | `True` | Extract video frames as images for analysis (video path only). |
| `temperature` | `Optional[float]` | `None` | Sampling temperature passed to the model (0.0 – 2.0). |
| `timeout` | `Optional[int]` | `600` | Request timeout in seconds (1 – 3600). |

## Class `UnderstandingResponse`

Serialised subset of AIMessage returned to callers.

Only the fields relevant to the understanding endpoint are exposed here;
this keeps the response payload compact and stable.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | Text response from the model. |
| `structured_output` | `Optional[Any]` | `None` | Structured detection results for image analysis, or ``None`` for video analysis. |
| `model` | `Optional[str]` | `None` | Name of the model used for generation. |
| `provider` | `str` | `'google_genai'` | LLM provider identifier. |
| `usage` | `Optional[dict]` | `None` | Token usage statistics from the provider. |

### Method `UnderstandingResponse.from_ai_message`

Build an UnderstandingResponse from an AIMessage instance.

`from_ai_message(msg: Any) -> 'UnderstandingResponse'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `Any` |  | An ``AIMessage`` object returned by ``GoogleGenAIClient``. |

Returns: `'UnderstandingResponse'` — A populated ``UnderstandingResponse``.

## Attribute `VIDEO_EXTENSIONS`

Type: `frozenset[str]`

## Function `media_type_from_filename`

Return 'image' or 'video' based on the file extension of *filename*.

`media_type_from_filename(filename: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filename` | `str` |  | A file name or path whose extension is used for detection. |

Returns: `str` — ``"image"`` or ``"video"``.

Raises:

- `ValueError` — If the extension is not recognised as an image or video type.
