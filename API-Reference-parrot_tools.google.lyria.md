# parrot_tools.google.lyria

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/google/lyria.py)

LyriaToolkit — Google Lyria music generation toolkit for ai-parrot.

## Alias `BYTES_PER_SECOND`

Re-exported from [`parrot_tools.google.audio_utils.BYTES_PER_SECOND`](API-Reference-parrot_tools.google.audio_utils).

## Alias `DEFAULT_CHANNELS`

Re-exported from [`parrot_tools.google.audio_utils.DEFAULT_CHANNELS`](API-Reference-parrot_tools.google.audio_utils).

## Alias `DEFAULT_SAMPLE_RATE`

Re-exported from [`parrot_tools.google.audio_utils.DEFAULT_SAMPLE_RATE`](API-Reference-parrot_tools.google.audio_utils).

## Alias `LyriaMusicParameters`

Re-exported from [`parrot_tools.google.lyria_models.LyriaMusicParameters`](API-Reference-parrot_tools.google.lyria_models).

## Alias `LyriaMusicResult`

Re-exported from [`parrot_tools.google.lyria_models.LyriaMusicResult`](API-Reference-parrot_tools.google.lyria_models).

## Class `LyriaToolkit`

Toolkit for converting natural language descriptions into Google Lyria music generation.

Exposes tools for:
- generate_music: Generate audio from a prompt and musical parameters (RealTime, Interactions, or Batch).
- generate_song: Generate a full-length song with vocals/lyrics via Lyria 3.5 or Lyria 3 Pro.
- generate_clip: Generate a fast 30-second audio clip via Lyria 3 Clip.
- list_genres_and_moods: Discover supported models, genres, moods, scales, and modes.
- parse_music_prompt: Parse raw natural language into structured parameters.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Optional[Any]` | `None` | Optional pre-constructed `GoogleGenAIClient` (or compatible mock). When omitted, a client is lazily instantiated on first use and owned (and closed) by the toolkit. |
| `output_dir` | `Optional[Union[str, Path]]` | `None` | Directory where generated audio files are written. Defaults to `tmp/music` relative to the current working directory. |
| `default_duration` | `int` | `10` | Default audio duration in seconds when the caller does not supply one (default: 10). |
| `mode` | `Literal['stream', 'interactions', 'batch']` | `'stream'` | Generation mode — `"stream"` (Lyria RealTime, default), `"interactions"` (Lyria 3.5 / 3 Pro / 3 Clip via Gemini Interactions API), or `"batch"` (Vertex AI `lyria-002`). |
| `model` | `str` | `'models/lyria-realtime-exp'` | Model identifier used when lazily constructing the client (default: `"models/lyria-realtime-exp"`). |
| `**kwargs` | `Any` | `{}` | Additional configuration forwarded to `AbstractToolkit.__init__`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tool_prefix` | `str` |  |
| `auto_open` | `bool` |  |

### Method `LyriaToolkit.generate_music`

Generate music using Google Lyria from a prompt and structured musical parameters.

Dispatches to Lyria 3.5 / 3 Pro / 3 Clip (Interactions API) when ``mode="interactions"``
or a Lyria 3 / 3.5 ``model`` is specified, Lyria RealTime when ``mode="stream"``,
or Vertex AI ``lyria-002`` when ``mode="batch"``.

`generate_music(prompt: str, duration_seconds: int = 10, genre: Optional[str] = None, mood: Optional[str] = None, bpm: int = 90, temperature: float = 1.0, density: float = 0.5, brightness: float = 0.5, negative_prompt: Optional[str] = None, seed: Optional[int] = None, model: Optional[str] = None, lyrics: Optional[str] = None, instrumental: bool = False, language: Optional[str] = None, guidance: Optional[float] = None, scale: Optional[str] = None, mute_bass: Optional[bool] = None, mute_drums: Optional[bool] = None, only_bass_and_drums: Optional[bool] = None, music_generation_mode: Optional[str] = None, reference_images: Optional[List[str]] = None, previous_interaction_id: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Text description of the desired music (instruments, style, feel). |
| `duration_seconds` | `int` | `10` | Duration of the generated audio in seconds (1 to 120, default 10). |
| `genre` | `Optional[str]` | `None` | Music genre hint (e.g. 'Ambient', 'Chillout', 'Lo-Fi Hip Hop', 'Classical'). |
| `mood` | `Optional[str]` | `None` | Music mood hint (e.g. 'Ambient', 'Chill', 'Dreamy', 'Ethereal Ambience'). |
| `bpm` | `int` | `90` | Tempo in beats per minute (60-200, default 90). Slow=60-80, Medium=90-110, Fast=120-160. |
| `temperature` | `float` | `1.0` | Creativity/randomness parameter (0.0 to 3.0, default 1.0). |
| `density` | `float` | `0.5` | Note density (0.0 to 1.0). Use 0.2-0.4 for soft/sparse, 0.7-0.9 for dense. |
| `brightness` | `float` | `0.5` | Tonal brightness (0.0 to 1.0). Use 0.2-0.4 for warm/mellow, 0.7-0.9 for bright. |
| `negative_prompt` | `Optional[str]` | `None` | Musical elements or sounds to exclude (e.g. 'drums, vocals'). |
| `seed` | `Optional[int]` | `None` | Deterministic integer seed for reproducible generation. |
| `model` | `Optional[str]` | `None` | Optional Lyria model ID (e.g. 'lyria-3.5', 'lyria-3-pro-preview', 'lyria-3-clip-preview'). |
| `lyrics` | `Optional[str]` | `None` | Optional custom lyrics or section markers (Lyria 3 / 3.5). |
| `instrumental` | `bool` | `False` | When True, generates instrumental-only audio without vocals (Lyria 3 / 3.5). |
| `language` | `Optional[str]` | `None` | Optional vocal/lyric language (Lyria 3 / 3.5). |
| `guidance` | `Optional[float]` | `None` | Prompt adherence guidance 0.0-6.0 (Lyria RealTime). |
| `scale` | `Optional[str]` | `None` | Musical key/scale e.g. 'C_MAJOR_A_MINOR' (Lyria RealTime). |
| `mute_bass` | `Optional[bool]` | `None` | Mute bass stem (Lyria RealTime). |
| `mute_drums` | `Optional[bool]` | `None` | Mute drums stem (Lyria RealTime). |
| `only_bass_and_drums` | `Optional[bool]` | `None` | Isolate bass and drums stems only (Lyria RealTime). |
| `music_generation_mode` | `Optional[str]` | `None` | RealTime mode ('QUALITY', 'DIVERSITY', 'VOCALIZATION'). |
| `reference_images` | `Optional[List[str]]` | `None` | Up to 10 reference image paths/URIs (Lyria 3 / 3.5). |
| `previous_interaction_id` | `Optional[str]` | `None` | Previous interaction ID for multi-turn refinement (Lyria 3 / 3.5). |

Returns: `Dict[str, Any]` — Dict containing status, file_path, duration_seconds, sample_rate, channels, and parameters.

### Method `LyriaToolkit.generate_song`

Generate a full-length song using Lyria 3.5 or Lyria 3 Pro via the Gemini Interactions API.

`generate_song(prompt: str, model: str = LyriaModel.LYRIA_3_5.value, genre: Optional[str] = None, mood: Optional[str] = None, bpm: Optional[int] = None, lyrics: Optional[str] = None, instrumental: bool = False, duration_hint: Optional[str] = None, language: Optional[str] = None, negative_prompt: Optional[str] = None, reference_images: Optional[List[str]] = None, audio_mime_type: Optional[str] = None, previous_interaction_id: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Natural language description of the song, instrumentation, and vocal style. |
| `model` | `str` | `LyriaModel.LYRIA_3_5.value` | Target model ID ('lyria-3.5' default, or 'lyria-3-pro-preview'). |
| `genre` | `Optional[str]` | `None` | Optional music genre hint. |
| `mood` | `Optional[str]` | `None` | Optional mood hint. |
| `bpm` | `Optional[int]` | `None` | Optional tempo in beats per minute (60-200). |
| `lyrics` | `Optional[str]` | `None` | Optional custom lyrics or section markers ('[Verse]', '[Chorus]', '[Bridge]'). |
| `instrumental` | `bool` | `False` | When True, produces an instrumental track with no vocals. |
| `duration_hint` | `Optional[str]` | `None` | Optional duration or timeline cues (e.g. '2 minutes', '[0:00-0:30] Intro'). |
| `language` | `Optional[str]` | `None` | Optional vocal/lyric language (e.g. 'English', 'Spanish', 'Japanese'). |
| `negative_prompt` | `Optional[str]` | `None` | Elements or instruments to avoid. |
| `reference_images` | `Optional[List[str]]` | `None` | Up to 10 reference image paths or URIs for visual mood conditioning. |
| `audio_mime_type` | `Optional[str]` | `None` | Optional output MIME type ('audio/mp3', 'audio/wav', 'audio/ogg_opus'). |
| `previous_interaction_id` | `Optional[str]` | `None` | Previous interaction ID to refine an existing track. |

Returns: `Dict[str, Any]` — Dict with status, file_path, mime_type, lyrics, interaction_id, model, and size_bytes.

### Method `LyriaToolkit.generate_clip`

Generate a fast fixed 30-second music clip using Lyria 3 Clip (``lyria-3-clip-preview``).

`generate_clip(prompt: str, genre: Optional[str] = None, mood: Optional[str] = None, bpm: Optional[int] = None, lyrics: Optional[str] = None, instrumental: bool = False, language: Optional[str] = None, negative_prompt: Optional[str] = None, reference_images: Optional[List[str]] = None, audio_mime_type: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Text description of the 30-second audio clip or loop. |
| `genre` | `Optional[str]` | `None` | Optional music genre hint. |
| `mood` | `Optional[str]` | `None` | Optional mood hint. |
| `bpm` | `Optional[int]` | `None` | Optional tempo in beats per minute (60-200). |
| `lyrics` | `Optional[str]` | `None` | Optional custom lyrics for the clip. |
| `instrumental` | `bool` | `False` | When True, produces an instrumental-only 30s clip. |
| `language` | `Optional[str]` | `None` | Optional vocal/lyric language. |
| `negative_prompt` | `Optional[str]` | `None` | Elements or instruments to avoid. |
| `reference_images` | `Optional[List[str]]` | `None` | Up to 10 reference image paths or URIs for visual mood inspiration. |
| `audio_mime_type` | `Optional[str]` | `None` | Optional output MIME type ('audio/mp3', 'audio/wav', 'audio/ogg_opus'). |

Returns: `Dict[str, Any]` — Dict with status, file_path, duration_seconds (30.0), mime_type, lyrics, and interaction_id.

### Method `LyriaToolkit.list_genres_and_moods`

Return the catalog of models, genres, moods, scales, and modes supported by Google Lyria.

`list_genres_and_moods() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dict with `models`, `genres`, `moods`, `scales`, `music_generation_modes`, and `defaults`.

### Method `LyriaToolkit.parse_music_prompt`

Parse a natural language request into structured Lyria parameters.

`parse_music_prompt(request: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `str` |  | Free-form natural language music description. |

Returns: `Dict[str, Any]` — Dict matching `LyriaMusicParameters` fields.

## Alias `async_save_pcm_to_wav`

Re-exported from [`parrot_tools.google.audio_utils.async_save_pcm_to_wav`](API-Reference-parrot_tools.google.audio_utils).

## Alias `async_slice_wav_file`

Re-exported from [`parrot_tools.google.audio_utils.async_slice_wav_file`](API-Reference-parrot_tools.google.audio_utils).

## Attribute `logger`

## Alias `parse_natural_music_request`

Re-exported from [`parrot_tools.google.lyria_models.parse_natural_music_request`](API-Reference-parrot_tools.google.lyria_models).

## Alias `seconds_to_pcm_bytes`

Re-exported from [`parrot_tools.google.audio_utils.seconds_to_pcm_bytes`](API-Reference-parrot_tools.google.audio_utils).
