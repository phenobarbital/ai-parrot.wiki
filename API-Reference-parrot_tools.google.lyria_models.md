# parrot_tools.google.lyria_models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/google/lyria_models.py)

Data models and NLP parameter parsing for Google Lyria music generation.

## Class `LyriaMusicParameters`

Parameters for a Lyria music generation request.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Descriptive text prompt for the music style, instruments, and composition. |
| `duration_seconds` | `int` | `10` | Duration of music in seconds (1 to 120, default 10). |
| `genre` | `Optional[str]` | `None` | Music genre (e.g., 'Ambient', 'Chillout', 'Lo-Fi Hip Hop', 'Classical'). |
| `mood` | `Optional[str]` | `None` | Mood description (e.g., 'Ambient', 'Chill', 'Dreamy', 'Ethereal Ambience'). |
| `bpm` | `int` | `90` | Tempo in beats per minute (60-200, default 90). Slow=60-80, Medium=90-110, Fast=120-160. |
| `temperature` | `float` | `1.0` | Creativity/randomness parameter (0.0 to 3.0, default 1.0). |
| `density` | `float` | `0.5` | Note density (0.0 to 1.0). Sparse/soft=0.2-0.4, Dense/complex=0.7-0.9. |
| `brightness` | `float` | `0.5` | Tonal brightness (0.0 to 1.0). Warm/dark=0.2-0.4, Bright/sharp=0.7-0.9. |
| `negative_prompt` | `Optional[str]` | `None` | Musical elements or instruments to exclude (e.g. 'drums, vocals'). |
| `seed` | `Optional[int]` | `None` | Deterministic integer seed for reproducible generation. |
| `model` | `Optional[str]` | `None` | Optional Lyria model override (e.g. 'lyria-3.5', 'lyria-3-pro-preview', 'lyria-3-clip-preview'). |
| `lyrics` | `Optional[str]` | `None` | Optional custom lyrics or section markers for Lyria 3 / 3.5. |
| `instrumental` | `bool` | `False` | When True, instructs Lyria 3 / 3.5 to produce instrumental-only audio. |
| `language` | `Optional[str]` | `None` | Optional vocal/lyric language for Lyria 3 / 3.5. |
| `guidance` | `Optional[float]` | `None` | Prompt adherence guidance (0.0-6.0, Lyria RealTime). |
| `scale` | `Optional[str]` | `None` | Musical key/scale for Lyria RealTime (e.g. 'C_MAJOR_A_MINOR'). |
| `mute_bass` | `Optional[bool]` | `None` | Mute bass stem (Lyria RealTime). |
| `mute_drums` | `Optional[bool]` | `None` | Mute drums stem (Lyria RealTime). |
| `only_bass_and_drums` | `Optional[bool]` | `None` | Isolate bass and drums stems only (Lyria RealTime). |
| `music_generation_mode` | `Optional[str]` | `None` | Lyria RealTime generation mode ('QUALITY', 'DIVERSITY', 'VOCALIZATION'). |
| `reference_images` | `Optional[List[str]]` | `None` | Up to 10 reference image paths or URIs for Lyria 3 / 3.5. |
| `previous_interaction_id` | `Optional[str]` | `None` | Previous interaction ID for multi-turn Lyria 3 / 3.5 refinement. |

### Method `LyriaMusicParameters.validate_prompt`

Ensure the prompt is non-empty after stripping whitespace.

`validate_prompt(v: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `str` |  | Raw prompt value. |

Returns: `str` — The stripped, validated prompt string.

Raises:

- `ValueError` — If the prompt is empty or whitespace-only.

## Class `LyriaMusicResult`

Result object returned after music generation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `Literal['success', 'error']` | `'success'` |  |
| `file_path` | `str` |  | Absolute path to the output audio file on disk. |
| `duration_seconds` | `Optional[float]` |  | Length of audio file in seconds, if known. |
| `sample_rate` | `Optional[int]` | `48000` | Audio sample rate in Hz. |
| `channels` | `Optional[int]` | `2` | Number of audio channels (2 = stereo). |
| `format` | `str` | `'wav'` | Audio container format (e.g. 'wav', 'mp3'). |
| `mime_type` | `Optional[str]` | `None` | Audio MIME type (e.g. 'audio/mp3', 'audio/wav'). |
| `size_bytes` | `int` |  | File size in bytes. |
| `model` | `Optional[str]` | `None` | Lyria model ID used for generation. |
| `interaction_id` | `Optional[str]` | `None` | Interaction ID for follow-up refinement. |
| `lyrics` | `Optional[str]` | `None` | Generated lyrics / song structure text, if available. |
| `audio_uri` | `Optional[str]` | `None` | Remote audio URI, if returned. |
| `parameters` | `LyriaMusicParameters` |  | Resolved parameters. |
| `error_message` | `Optional[str]` | `None` | Error details if failed. |

## Function `parse_natural_music_request`

Parse a natural language description into structured LyriaMusicParameters.

Extracts duration, tempo (BPM), note density, tonal brightness, genre,
and mood hints from free-form text using keyword and regex heuristics.

`parse_natural_music_request(text: str, default_duration: int = 10) -> LyriaMusicParameters`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Free-form natural language music request (e.g. "a soft ambient music with slow tempo"). |
| `default_duration` | `int` | `10` | Duration in seconds to use when the text does not mention an explicit duration. |

Returns: `LyriaMusicParameters` — A validated :class:`LyriaMusicParameters` instance.
