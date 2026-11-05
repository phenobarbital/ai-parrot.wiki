# parrot.handlers.mediagen

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/mediagen.py)

HTTP handler for Google Media Generation (Image and Video) via Google GenAI.

## Alias `ImageGenerationPrompt`

Re-exported from [`parrot.models.ImageGenerationPrompt`](API-Reference-parrot.models).

## Class `MediaGen`

REST handler for image and video generation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `MediaGen.setup`

Register the handler view on *app* at *route*.

`setup(app: Any, route: str = '/api/v1/google/media') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  | An aiohttp ``Application`` or a Navigator ``WebApp`` wrapper. |
| `route` | `str` | `'/api/v1/google/media'` | URL path to register the view at. |

### Method `MediaGen.post`

Expose image and video generation endpoints in single or batch modes.

Accepts JSON payload:
{
    "action": "image" | "video",
    "batch": true | false,
    "use_flex": true | false,  # default is false, but true triggers flex mode for images
    "prompt": "Text prompt for single generation",
    "prompts": ["Prompt 1", "Prompt 2"],  # for list-based batches
    "requests": [{"prompt": "...", "aspect_ratio": "..."}, ...],  # for custom-parameter batches
    "download_mode": "StreamResponse" | "FileResponse" | "Multipart",  # default is "StreamResponse"
    "model": "optional_model_name",
    ... rest of standard parameters like aspect_ratio, resolution, etc.
}

`post() -> web.Response`

Returns: `web.Response` — StreamResponse (default) or FileResponse containing generated image/video files, or JSON list of metadata/paths if multiple files are generated and no zip download is resolved. When ``download_mode`` is ``"Multipart"`` and at least one file is produced, a ``multipart/mixed`` response is returned instead: the first part is an ``application/json`` document with per-item ``metadata`` (including ``{"error": ...}`` entries for failed batch items), followed by one part per generated file. This is the only delivery mode that preserves batch metadata alongside the binaries.

## Alias `VideoGenerationPrompt`

Re-exported from [`parrot.models.VideoGenerationPrompt`](API-Reference-parrot.models).
