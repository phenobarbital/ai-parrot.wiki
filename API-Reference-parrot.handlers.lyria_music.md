# parrot.handlers.lyria_music

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/lyria_music.py)

HTTP handler for Lyria music generation.

## Alias `GoogleGenAIClient`

Re-exported from [`parrot.clients.google.GoogleGenAIClient`](API-Reference-parrot.clients.google).

## Class `LyriaMusicHandler`

REST handler for Lyria music generation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `LyriaMusicHandler.post`

Generate music from a MusicGenerationRequest payload.

Supports two modes:
- Streaming (default): chunked WAV audio via StreamResponse.
- Download: buffered WAV with Content-Length when ``stream: false``.

`post() -> web.StreamResponse`

Returns: `web.StreamResponse`

### Method `LyriaMusicHandler.get`

Return catalog of genres, moods, parameter ranges, and JSON schema.

`get() -> web.Response`

Returns: `web.Response`

## Alias `MusicGenerationRequest`

Re-exported from [`parrot.models.google.MusicGenerationRequest`](API-Reference-parrot.models.google).

## Alias `MusicGenre`

Re-exported from [`parrot.models.google.MusicGenre`](API-Reference-parrot.models.google).

## Alias `MusicMood`

Re-exported from [`parrot.models.google.MusicMood`](API-Reference-parrot.models.google).
