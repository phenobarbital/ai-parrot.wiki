# parrot.handlers.lyria_music

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/lyria_music.py)

HTTP handler for Lyria music generation.

## Alias `GoogleGenAIClient`

Re-exported from [`parrot.clients.google.GoogleGenAIClient`](API-Reference-parrot.clients.google).

## Alias `LyriaAudioMimeType`

Re-exported from [`parrot.models.google.LyriaAudioMimeType`](API-Reference-parrot.models.google).

## Alias `LyriaModel`

Re-exported from [`parrot.models.google.LyriaModel`](API-Reference-parrot.models.google).

## Class `LyriaMusicHandler`

REST handler for Google Lyria music generation.

Supports both:
- **Lyria 3.5 / Lyria 3 Pro / Lyria 3 Clip** via the Gemini Interactions API
  (full songs with vocals/lyrics, 30-second clips, multimodal reference images,
  multi-turn refinement, configurable MP3/WAV/Opus output).
- **Lyria RealTime** (``lyria-realtime-exp``) via the Gemini Live Music WebSocket API
  (low-latency streaming WAV or buffered WAV download).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `LyriaMusicHandler.post`

Generate music from a :class:`MusicGenerationRequest` payload.

Control keys:
- ``model``: Target Lyria model (default ``"lyria-3.5"``; also ``"lyria-3-pro-preview"``,
  ``"lyria-3-clip-preview"``, or ``"lyria-realtime-exp"``).
- ``stream``: Stream audio chunks (default ``False`` for Interactions models, ``True``
  for RealTime models when omitted, or explicit boolean).
- ``response_type``: ``"audio"`` (default) or ``"json"`` (returns metadata, lyrics,
  ``interaction_id``, and optional ``as_base64`` audio for Lyria 3 / 3.5).
- ``as_base64``: Include base64 audio in JSON responses (default ``False``).

`post() -> web.StreamResponse`

Returns: `web.StreamResponse`

### Method `LyriaMusicHandler.get`

Return catalog of models, genres, moods, scales, parameter ranges, and JSON schema.

`get() -> web.Response`

Returns: `web.Response`

## Alias `LyriaMusicMode`

Re-exported from [`parrot.models.google.LyriaMusicMode`](API-Reference-parrot.models.google).

## Alias `LyriaScale`

Re-exported from [`parrot.models.google.LyriaScale`](API-Reference-parrot.models.google).

## Alias `MusicGenerationRequest`

Re-exported from [`parrot.models.google.MusicGenerationRequest`](API-Reference-parrot.models.google).

## Alias `MusicGenre`

Re-exported from [`parrot.models.google.MusicGenre`](API-Reference-parrot.models.google).

## Alias `MusicMood`

Re-exported from [`parrot.models.google.MusicMood`](API-Reference-parrot.models.google).
