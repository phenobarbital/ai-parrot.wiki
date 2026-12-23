# parrot.handlers.google_generation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/google_generation.py)

HTTP handler for Google multimodal generation workflows.

## Alias `ALL_VOICE_PROFILES`

Re-exported from [`parrot.models.google.ALL_VOICE_PROFILES`](API-Reference-parrot.models.google).

## Alias `ConversationalScriptConfig`

Re-exported from [`parrot.models.google.ConversationalScriptConfig`](API-Reference-parrot.models.google).

## Alias `GoogleGenAIClient`

Re-exported from [`parrot.clients.google.GoogleGenAIClient`](API-Reference-parrot.clients.google).

## Class `GoogleGeneration`

Class-based HTTP view to expose Google generation methods.

### Method `GoogleGeneration.post_init`

`post_init(*args, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `GoogleGeneration.get`

`get() -> web.Response`

Returns: `web.Response`

### Method `GoogleGeneration.post`

`post() -> web.Response`

Returns: `web.Response`

## Class `GoogleGenerationHelper`

Helper for metadata and schema discovery used by :class:`GoogleGeneration`.

### Method `GoogleGenerationHelper.list_models`

`list_models() -> list[str]`

Returns: `list[str]`

### Method `GoogleGenerationHelper.list_music_genres`

`list_music_genres() -> list[str]`

Returns: `list[str]`

### Method `GoogleGenerationHelper.list_music_moods`

`list_music_moods() -> list[str]`

Returns: `list[str]`

### Method `GoogleGenerationHelper.list_voices`

`list_voices() -> list[dict[str, str]]`

Returns: `list[dict[str, str]]`

### Method `GoogleGenerationHelper.list_schemas`

`list_schemas() -> dict[str, dict[str, Any]]`

Returns: `dict[str, dict[str, Any]]`

## Alias `ImageGenerationPrompt`

Re-exported from [`parrot.models.ImageGenerationPrompt`](API-Reference-parrot.models).

## Alias `MusicGenerationRequest`

Re-exported from [`parrot.models.MusicGenerationRequest`](API-Reference-parrot.models).

## Alias `MusicGenre`

Re-exported from [`parrot.models.google.MusicGenre`](API-Reference-parrot.models.google).

## Alias `MusicMood`

Re-exported from [`parrot.models.google.MusicMood`](API-Reference-parrot.models.google).

## Alias `SpeechGenerationPrompt`

Re-exported from [`parrot.models.SpeechGenerationPrompt`](API-Reference-parrot.models).

## Alias `VideoGenerationPrompt`

Re-exported from [`parrot.models.VideoGenerationPrompt`](API-Reference-parrot.models).

## Alias `VideoReelRequest`

Re-exported from [`parrot.models.VideoReelRequest`](API-Reference-parrot.models).
