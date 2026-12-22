# parrot.clients.google.generation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-client-google/src/parrot/clients/google/generation.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.AIMessageFactory`](API-Reference-parrot.models).

## Alias `ALL_VOICE_PROFILES`

Re-exported from [`parrot.models.google.ALL_VOICE_PROFILES`](API-Reference-parrot.models.google).

## Alias `AspectRatio`

Re-exported from [`parrot.models.google.AspectRatio`](API-Reference-parrot.models.google).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Alias `ConversationalScriptConfig`

Re-exported from [`parrot.models.google.ConversationalScriptConfig`](API-Reference-parrot.models.google).

## Alias `FictionalSpeaker`

Re-exported from [`parrot.models.google.FictionalSpeaker`](API-Reference-parrot.models.google).

## Alias `FileManagerFactory`

Re-exported from [`parrot.tools.filemanager.FileManagerFactory`](API-Reference-parrot.tools.filemanager).

## Alias `FileManagerInterface`

Re-exported from [`parrot.interfaces.file.FileManagerInterface`](API-Reference-parrot.interfaces.file).

## Alias `GeneratedReelClip`

Re-exported from [`parrot.clients.google.reel.clip.GeneratedReelClip`](API-Reference-parrot.clients.google.reel.clip).

## Class `GoogleGeneration`

Mixin class for Google Generative AI generation capabilities (Image, Video, Audio).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `logger` | `logging.Logger` |  |

### Method `GoogleGeneration.generate_images`

Generates images using Google's Imagen models.

Accepts either a plain ``str`` prompt or a fully-specified
:class:`~parrot.models.ImageGenerationPrompt`. Individual kwargs always
take precedence over fields inside ``ImageGenerationPrompt``.

This method is homologated with :meth:`generate_image` (the Gemini
backend): both share the same attribute surface. ``service_tier`` is
accepted here for signature parity but ignored with a debug log, since
the Imagen ``generate_images`` API does not support it.

`generate_images(prompt: Union[str, ImageGenerationPrompt], model: Optional[Union[str, GoogleModel]] = None, reference_image: Optional[Path] = None, output_directory: Optional[Path] = None, aspect_ratio: Optional[str] = None, resolution: Optional[str] = None, number_of_images: Optional[int] = None, negative_prompt: Optional[str] = None, person_generation: Optional[str] = None, safety_filter_level: Optional[str] = None, seed: Optional[int] = None, add_watermark: Optional[bool] = None, output_mime_type: Optional[str] = None, service_tier: Optional[str] = None, user_id: Optional[str] = None, session_id: Optional[str] = None, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Union[str, ImageGenerationPrompt]` |  | Text prompt or ``ImageGenerationPrompt`` describing the image. |
| `model` | `Optional[Union[str, GoogleModel]]` | `None` | Imagen model to use (default: imagen-4). |
| `reference_image` | `Optional[Path]` | `None` | Optional reference image for guidance. |
| `output_directory` | `Optional[Path]` | `None` | Directory to save generated images. |
| `aspect_ratio` | `Optional[str]` | `None` | Aspect ratio (e.g., '1:1', '16:9'). |
| `resolution` | `Optional[str]` | `None` | Desired image size (e.g., '1K', '2K'). |
| `number_of_images` | `Optional[int]` | `None` | Number of images to generate. |
| `negative_prompt` | `Optional[str]` | `None` | Description of what to avoid in the image. |
| `person_generation` | `Optional[str]` | `None` | Person generation policy ('allow_all', 'allow_adult', 'dont_allow'). |
| `safety_filter_level` | `Optional[str]` | `None` | Safety filter threshold. |
| `seed` | `Optional[int]` | `None` | Optional seed for reproducible generation. |
| `add_watermark` | `Optional[bool]` | `None` | Whether to add a SynthID watermark. |
| `output_mime_type` | `Optional[str]` | `None` | Output image MIME type. |
| `service_tier` | `Optional[str]` | `None` | Gemini-only; ignored by the Imagen backend. |
| `user_id` | `Optional[str]` | `None` | Conversation user id (reserved). |
| `session_id` | `Optional[str]` | `None` | Conversation session id (reserved). |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage` — AIMessage containing the generated image(s).

### Method `GoogleGeneration.create_conversation_script`

Creates a conversation script using Google's Generative AI.
Generates a fictional conversational script from a text report using a generative model.
Generates a complete, TTS-ready prompt for a two-person conversation
based on a source text report.

This method is designed to create a script that can be used with Google's TTS system.

`create_conversation_script(report_data: ConversationalScriptConfig, model: Union[str, GoogleModel] = GoogleModel.GEMINI_3_8_FLASH, user_id: Optional[str] = None, session_id: Optional[str] = None, temperature: float = 0.7, use_structured_output: bool = False, max_lines: int = 20) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report_data` | `ConversationalScriptConfig` |  |  |
| `model` | `Union[str, GoogleModel]` | `GoogleModel.GEMINI_3_8_FLASH` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `temperature` | `float` | `0.7` |  |
| `use_structured_output` | `bool` | `False` |  |
| `max_lines` | `int` | `20` |  |

Returns: `AIMessage` — A string formatted for Google's TTS `generate_content` method.  "Make Speaker1 sound tired and bored, and Speaker2 sound excited and happy: So... what's on the agenda today? You're never going to guess!"

### Method `GoogleGeneration.generate_speech`

Generates speech from text using either a single voice or multiple voices.

`generate_speech(prompt_data: SpeechGenerationPrompt, model: Union[str, GoogleModel] = GoogleModel.GEMINI_3_8_FLASH_TTS, output_directory: Optional[Path] = None, system_prompt: Optional[str] = None, temperature: float = 0.7, mime_format: str = 'audio/wav', user_id: Optional[str] = None, session_id: Optional[str] = None, max_retries: int = 3, retry_delay: float = 1.0) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_data` | `SpeechGenerationPrompt` |  |  |
| `model` | `Union[str, GoogleModel]` | `GoogleModel.GEMINI_3_8_FLASH_TTS` |  |
| `output_directory` | `Optional[Path]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `temperature` | `float` | `0.7` |  |
| `mime_format` | `str` | `'audio/wav'` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `max_retries` | `int` | `3` |  |
| `retry_delay` | `float` | `1.0` |  |

Returns: `AIMessage`

### Method `GoogleGeneration.create_speech`

Generates speech from text, optionally creating a script first.

`create_speech(prompt: str, voice: Union[str, SpeakerConfig] = 'Puck', output_path: Optional[Union[str, Path]] = None, generate_script: bool = True, speaker_count: int = 1, language: str = 'en-US', prompt_instruction: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Text to speak or topic for script generation. |
| `voice` | `Union[str, SpeakerConfig]` | `'Puck'` | Voice name or SpeakerConfig for single-speaker TTS. |
| `output_path` | `Optional[Union[str, Path]]` | `None` | Directory or file path to save audio. |
| `generate_script` | `bool` | `True` | If True, uses LLM to generate a conversational script from the prompt before synthesizing. |
| `speaker_count` | `int` | `1` | Number of speakers (1 or 2) for script generation. |
| `language` | `str` | `'en-US'` | BCP-47 language code (e.g. 'en-US'). |
| `prompt_instruction` | `Optional[str]` | `None` | Optional system prompt passed to the script generator to guide tone/style. |

Returns: `AIMessage` — AIMessage with audio data and optional saved file path.

### Method `GoogleGeneration.video_generation`

Generate videos through the FEAT-564 profile registry.

``model`` None resolves to the registry default for this client's API
surface. Unsupported options fail validation before a provider call.

`video_generation(prompt: Union[str, VideoGenInput], output_directory: Optional[Union[str, Path]] = None, model: Optional[str] = None, aspect_ratio: Union[str, AspectRatio] = AspectRatio.RATIO_16_9, negative_prompt: Optional[str] = None, number_of_videos: int = 1, reference_image: Optional[Union[str, Path, Image.Image]] = None, generate_image_first: bool = False, image_prompt: Optional[str] = None, duration: Optional[int] = None, resolution: Optional[str] = None, person_generation: str = 'allow_adult', include_audio: bool = True, last_frame: Optional[Union[str, Path, Image.Image]] = None, reference_images: Optional[List[Union[str, Path, Image.Image]]] = None, reference_type: str = 'asset', extend_video: Optional[Any] = None, seed: Optional[int] = None, user_id: Optional[str] = None, session_id: Optional[str] = None, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Union[str, VideoGenInput]` |  |  |
| `output_directory` | `Optional[Union[str, Path]]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `aspect_ratio` | `Union[str, AspectRatio]` | `AspectRatio.RATIO_16_9` |  |
| `negative_prompt` | `Optional[str]` | `None` |  |
| `number_of_videos` | `int` | `1` |  |
| `reference_image` | `Optional[Union[str, Path, Image.Image]]` | `None` |  |
| `generate_image_first` | `bool` | `False` |  |
| `image_prompt` | `Optional[str]` | `None` |  |
| `duration` | `Optional[int]` | `None` |  |
| `resolution` | `Optional[str]` | `None` |  |
| `person_generation` | `str` | `'allow_adult'` |  |
| `include_audio` | `bool` | `True` |  |
| `last_frame` | `Optional[Union[str, Path, Image.Image]]` | `None` |  |
| `reference_images` | `Optional[List[Union[str, Path, Image.Image]]]` | `None` |  |
| `reference_type` | `str` | `'asset'` |  |
| `extend_video` | `Optional[Any]` | `None` |  |
| `seed` | `Optional[int]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `GoogleGeneration.live_music_session`

Create an interactive Lyria RealTime Live Music WebSocket session.

Returns an async context manager (:class:`LyriaLiveSession`) exposing the
full Gemini Live Music API: dynamic ``set_weighted_prompts()``,
``set_config()`` (BPM, density, brightness, guidance, scale, stem muting,
generation mode), ``play()``, ``pause()``, ``stop()``, ``reset_context()``,
and ``receive_audio_chunks()``.

`live_music_session(*, model: Union[str, LyriaModel, GoogleModel] = LYRIA_REALTIME_MODEL, client: Optional[Any] = None, api_version: Optional[str] = None) -> LyriaLiveSession`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Union[str, LyriaModel, GoogleModel]` | `LYRIA_REALTIME_MODEL` | RealTime Lyria model ID (default ``"models/lyria-realtime-exp"``). |
| `client` | `Optional[Any]` | `None` | Optional caller-owned ``genai.Client`` (never closed by the session). |
| `api_version` | `Optional[str]` | `None` | API version for internally created client (default ``"v1alpha"``). |

Returns: `LyriaLiveSession` — An unconnected :class:`LyriaLiveSession` async context manager.

### Method `GoogleGeneration.generate_music_stream`

Stream music using the Lyria RealTime Live Music API.

Yields raw 48 kHz stereo 16-bit PCM audio chunks. Use :meth:`generate_music`
for Lyria 3.5 / Lyria 3 Pro / Lyria 3 Clip tracks with vocals and lyrics, or
:meth:`live_music_session` for interactive real-time steering.

`generate_music_stream(prompt: str, genre: Optional[Union[str, MusicGenre]] = None, mood: Optional[Union[str, MusicMood]] = None, bpm: int = 90, temperature: float = 1.0, density: float = 0.5, brightness: float = 0.5, timeout: int = 300, *, weighted_prompts: Optional[Sequence[Union[str, tuple[str, float], LyriaWeightedPrompt, Dict[str, Any], Any]]] = None, guidance: Optional[float] = None, top_k: Optional[int] = None, seed: Optional[int] = None, scale: Optional[Union[str, LyriaScale, Any]] = None, mute_bass: Optional[bool] = None, mute_drums: Optional[bool] = None, only_bass_and_drums: Optional[bool] = None, music_generation_mode: Optional[Union[str, LyriaMusicMode, Any]] = None, model: Union[str, LyriaModel, GoogleModel] = LYRIA_REALTIME_MODEL, client: Optional[Any] = None, api_version: Optional[str] = None) -> AsyncIterator[bytes]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Text description of the music. |
| `genre` | `Optional[Union[str, MusicGenre]]` | `None` | Music genre (see :class:`MusicGenre`). |
| `mood` | `Optional[Union[str, MusicMood]]` | `None` | Mood description (see :class:`MusicMood`). |
| `bpm` | `int` | `90` | Beats per minute (60-200). |
| `temperature` | `float` | `1.0` | Creativity (0.0-3.0). |
| `density` | `float` | `0.5` | Note density (0.0-1.0). |
| `brightness` | `float` | `0.5` | Tonal brightness (0.0-1.0). |
| `timeout` | `int` | `300` | Max duration in seconds to keep the stream open. |
| `weighted_prompts` | `Optional[Sequence[Union[str, tuple[str, float], LyriaWeightedPrompt, Dict[str, Any], Any]]]` | `None` | Additional weighted prompts blended with ``prompt``. |
| `guidance` | `Optional[float]` | `None` | Prompt adherence guidance (0.0-6.0). |
| `top_k` | `Optional[int]` | `None` | Top-K sampling limit (1-1000). |
| `seed` | `Optional[int]` | `None` | Random seed for reproducible RealTime generation. |
| `scale` | `Optional[Union[str, LyriaScale, Any]]` | `None` | Musical key/scale (:class:`LyriaScale` or ``types.Scale``). |
| `mute_bass` | `Optional[bool]` | `None` | Mute bass stem in the real-time mix. |
| `mute_drums` | `Optional[bool]` | `None` | Mute drums stem in the real-time mix. |
| `only_bass_and_drums` | `Optional[bool]` | `None` | Output only bass and drums stems. |
| `music_generation_mode` | `Optional[Union[str, LyriaMusicMode, Any]]` | `None` | Generation mode (``QUALITY``, ``DIVERSITY``, ``VOCALIZATION``). |
| `model` | `Union[str, LyriaModel, GoogleModel]` | `LYRIA_REALTIME_MODEL` | RealTime model ID (default ``"models/lyria-realtime-exp"``). |
| `client` | `Optional[Any]` | `None` | Optional caller-owned ``genai.Client`` (never closed by this method). |
| `api_version` | `Optional[str]` | `None` | Overrides API version when this method builds its own client (defaults to ``"v1alpha"``). |

Returns: `AsyncIterator[bytes]`

### Method `GoogleGeneration.generate_music`

Generate music using Google Lyria 3.5, Lyria 3 Pro, or Lyria 3 Clip via Interactions API.

Supports full-length songs with expressive vocals and time-aligned lyrics
(``lyria-3.5`` / ``lyria-3-pro-preview``), fixed 30-second clips
(``lyria-3-clip-preview``), multimodal image inspiration (up to 10 stills),
custom audio output formats (``AudioResponseFormat``), multi-turn refinement
via ``previous_interaction_id``, and optional background polling.

For low-latency interactive WebSocket streaming, use :meth:`generate_music_stream`
or :meth:`live_music_session`. For legacy Vertex AI ``lyria-002``, use
:meth:`generate_music_batch`.

`generate_music(prompt: Union[str, LyriaGenerationRequest], *, model: Optional[Union[str, LyriaModel, GoogleModel]] = None, genre: Optional[Union[str, MusicGenre]] = None, mood: Optional[Union[str, MusicMood]] = None, bpm: Optional[int] = None, lyrics: Optional[str] = None, instrumental: Optional[bool] = None, duration_hint: Optional[str] = None, timeline: Optional[Sequence[str]] = None, language: Optional[str] = None, negative_prompt: Optional[str] = None, reference_images: Optional[Sequence[Any]] = None, response_modalities: Optional[List[Literal['audio', 'text']]] = None, audio_format: Optional[Union[LyriaAudioFormat, Dict[str, Any], LyriaAudioMimeType, str]] = None, temperature: Optional[float] = None, top_p: Optional[float] = None, seed: Optional[int] = None, system_instruction: Optional[str] = None, previous_interaction_id: Optional[str] = None, store: Optional[bool] = None, background: Optional[bool] = None, service_tier: Optional[Literal['flex', 'standard', 'priority', 'deferred']] = None, output_directory: Optional[Union[str, Path]] = None, save_to_disk: bool = True, as_base64: bool = False, timeout: Optional[int] = None, poll_interval: float = 2.0, client: Optional[Any] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Union[str, LyriaGenerationRequest]` |  | Natural-language prompt string or :class:`LyriaGenerationRequest`. |
| `model` | `Optional[Union[str, LyriaModel, GoogleModel]]` | `None` | Lyria model ID (default ``"lyria-3.5"``; also ``"lyria-3-pro-preview"`` and ``"lyria-3-clip-preview"``). |
| `genre` | `Optional[Union[str, MusicGenre]]` | `None` | Optional music genre hint. |
| `mood` | `Optional[Union[str, MusicMood]]` | `None` | Optional mood hint. |
| `bpm` | `Optional[int]` | `None` | Optional tempo conditioning in BPM. |
| `lyrics` | `Optional[str]` | `None` | Optional custom lyrics or section markers (``[Verse]``, ``[Chorus]``, etc.). |
| `instrumental` | `Optional[bool]` | `None` | When True, instructs Lyria to omit vocals. |
| `duration_hint` | `Optional[str]` | `None` | Optional song length / timeline hint (ignored on 30s Clip model). |
| `timeline` | `Optional[Sequence[str]]` | `None` |  |
| `language` | `Optional[str]` | `None` | Optional vocal/lyric language. |
| `negative_prompt` | `Optional[str]` | `None` | Musical elements or instruments to avoid. |
| `reference_images` | `Optional[Sequence[Any]]` | `None` | Up to 10 reference images (paths, URIs, data URLs, bytes, or PIL Images). |
| `response_modalities` | `Optional[List[Literal['audio', 'text']]]` | `None` | Output modalities (e.g. ``["audio", "text"]`` or ``["audio"]``). |
| `audio_format` | `Optional[Union[LyriaAudioFormat, Dict[str, Any], LyriaAudioMimeType, str]]` | `None` | Output container/codec preferences (:class:`LyriaAudioFormat`, dict, or MIME string). |
| `temperature` | `Optional[float]` | `None` | Sampling temperature (0.0-3.0). |
| `top_p` | `Optional[float]` | `None` | Nucleus sampling probability (0.0-1.0). |
| `seed` | `Optional[int]` | `None` | Optional random seed. |
| `system_instruction` | `Optional[str]` | `None` | Optional system instruction. |
| `previous_interaction_id` | `Optional[str]` | `None` | Previous interaction ID for multi-turn refinement. |
| `store` | `Optional[bool]` | `None` | Whether Gemini persists the interaction server-side. |
| `background` | `Optional[bool]` | `None` | Run asynchronously and poll ``interactions.get`` until completion. |
| `service_tier` | `Optional[Literal['flex', 'standard', 'priority', 'deferred']]` | `None` | Optional Gemini service tier. |
| `output_directory` | `Optional[Union[str, Path]]` | `None` | Directory to save the generated audio file. |
| `save_to_disk` | `bool` | `True` | When True (default), writes the audio file to disk. |
| `as_base64` | `bool` | `False` | When True, includes base64-encoded audio in ``AIMessage.data``. |
| `timeout` | `Optional[int]` | `None` | Max request / polling timeout in seconds. |
| `poll_interval` | `float` | `2.0` | Polling interval in seconds when ``background=True``. |
| `client` | `Optional[Any]` | `None` | Optional caller-owned ``genai.Client`` (never closed by this method). |

Returns: `AIMessage` — class:`AIMessage` whose ``output`` is :class:`LyriaGenerationResult`, ``response`` contains generated lyrics/structure text (when returned), ``files`` / ``media`` list the saved audio path, and ``metadata["lyria"]`` holds the serialized result dict.

### Method `GoogleGeneration.generate_music_clip`

Generate a fast fixed 30-second music clip using Lyria 3 Clip (``lyria-3-clip-preview``).

Convenience wrapper around :meth:`generate_music` that pins
``model="lyria-3-clip-preview"``. All keyword arguments accepted by
:meth:`generate_music` are forwarded.

`generate_music_clip(prompt: Union[str, LyriaGenerationRequest], **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Union[str, LyriaGenerationRequest]` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `GoogleGeneration.generate_music_interactions_stream`

Stream music and lyrics events from Lyria 3.5 / 3 Pro / 3 Clip via Interactions SSE.

Yields :class:`LyriaStreamEvent` items for audio chunks (``event_type="audio"``),
lyric/structure text deltas (``event_type="text"``), lifecycle updates, and completion.

`generate_music_interactions_stream(prompt: Union[str, LyriaGenerationRequest], *, model: Optional[Union[str, LyriaModel, GoogleModel]] = None, genre: Optional[Union[str, MusicGenre]] = None, mood: Optional[Union[str, MusicMood]] = None, bpm: Optional[int] = None, lyrics: Optional[str] = None, instrumental: Optional[bool] = None, duration_hint: Optional[str] = None, timeline: Optional[Sequence[str]] = None, language: Optional[str] = None, negative_prompt: Optional[str] = None, reference_images: Optional[Sequence[Any]] = None, response_modalities: Optional[List[Literal['audio', 'text']]] = None, audio_format: Optional[Union[LyriaAudioFormat, Dict[str, Any], LyriaAudioMimeType, str]] = None, temperature: Optional[float] = None, top_p: Optional[float] = None, seed: Optional[int] = None, system_instruction: Optional[str] = None, previous_interaction_id: Optional[str] = None, store: Optional[bool] = None, service_tier: Optional[Literal['flex', 'standard', 'priority', 'deferred']] = None, timeout: Optional[int] = None, client: Optional[Any] = None) -> AsyncIterator[LyriaStreamEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Union[str, LyriaGenerationRequest]` |  |  |
| `model` | `Optional[Union[str, LyriaModel, GoogleModel]]` | `None` |  |
| `genre` | `Optional[Union[str, MusicGenre]]` | `None` |  |
| `mood` | `Optional[Union[str, MusicMood]]` | `None` |  |
| `bpm` | `Optional[int]` | `None` |  |
| `lyrics` | `Optional[str]` | `None` |  |
| `instrumental` | `Optional[bool]` | `None` |  |
| `duration_hint` | `Optional[str]` | `None` |  |
| `timeline` | `Optional[Sequence[str]]` | `None` |  |
| `language` | `Optional[str]` | `None` |  |
| `negative_prompt` | `Optional[str]` | `None` |  |
| `reference_images` | `Optional[Sequence[Any]]` | `None` |  |
| `response_modalities` | `Optional[List[Literal['audio', 'text']]]` | `None` |  |
| `audio_format` | `Optional[Union[LyriaAudioFormat, Dict[str, Any], LyriaAudioMimeType, str]]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `top_p` | `Optional[float]` | `None` |  |
| `seed` | `Optional[int]` | `None` |  |
| `system_instruction` | `Optional[str]` | `None` |  |
| `previous_interaction_id` | `Optional[str]` | `None` |  |
| `store` | `Optional[bool]` | `None` |  |
| `service_tier` | `Optional[Literal['flex', 'standard', 'priority', 'deferred']]` | `None` |  |
| `timeout` | `Optional[int]` | `None` |  |
| `client` | `Optional[Any]` | `None` |  |

Returns: `AsyncIterator[LyriaStreamEvent]`

### Method `GoogleGeneration.generate_music_batch`

Generate music using Vertex AI Lyria batch API.

Returns complete 30-second WAV files (48kHz stereo). This method uses
the Vertex AI REST API for batch generation, as opposed to
generate_music() (Lyria 3.5 / 3 Pro / 3 Clip via Interactions API) and
generate_music_stream() (Lyria RealTime via Live Music WebSocket API).

`generate_music_batch(prompt: str, negative_prompt: Optional[str] = None, seed: Optional[int] = None, sample_count: int = 1, output_directory: Optional[Path] = None, genre: Optional[Union[str, MusicGenre]] = None, mood: Optional[Union[str, MusicMood]] = None, timeout: int = 120, model: Union[str, LyriaModel] = LyriaModel.LYRIA_002) -> List[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Text description of desired music in US English. |
| `negative_prompt` | `Optional[str]` | `None` | Elements to exclude from generation (e.g., 'drums, vocals'). |
| `seed` | `Optional[int]` | `None` | Deterministic seed for reproducible output. Cannot combine with sample_count > 1. |
| `sample_count` | `int` | `1` | Number of audio samples to generate (1-4). |
| `output_directory` | `Optional[Path]` | `None` | Where to save files (default: temp dir). |
| `genre` | `Optional[Union[str, MusicGenre]]` | `None` | Music genre hint (appended to prompt). |
| `mood` | `Optional[Union[str, MusicMood]]` | `None` | Music mood hint (appended to prompt). |
| `timeout` | `int` | `120` | Request timeout in seconds. |
| `model` | `Union[str, LyriaModel]` | `LyriaModel.LYRIA_002` | Vertex AI Lyria model ID (default ``LyriaModel.LYRIA_002``). |

Returns: `List[Path]` — List of Paths to generated WAV files.

Raises:

- `ValueError` — If prompt is empty or seed used with sample_count > 1.
- `RuntimeError` — If Vertex AI is not configured.

### Method `GoogleGeneration.generate_image`

Generate images using Google's Gemini image models (a.k.a. Nano-Banana).

Accepts either a plain ``str`` prompt or a fully-specified
:class:`~parrot.models.ImageGenerationPrompt`. Individual kwargs always
take precedence over fields inside ``ImageGenerationPrompt``.

This method is homologated with :meth:`generate_images` (the Imagen
backend): both share the same attribute surface. Attributes that only
apply to the Imagen backend (``negative_prompt``, ``seed``,
``add_watermark``) are accepted here for signature parity but ignored
with a debug log, since the Gemini ``generate_content`` API does not
support them.

`generate_image(prompt: Union[str, ImageGenerationPrompt], model: Optional[Union[str, GoogleModel]] = None, reference_images: Optional[List[Union[str, Path, Image.Image]]] = None, google_search: bool = False, aspect_ratio: Optional[Union[str, AspectRatio]] = None, resolution: Optional[Union[str, ImageResolution]] = None, number_of_images: Optional[int] = None, negative_prompt: Optional[str] = None, person_generation: Optional[str] = None, safety_filter_level: Optional[str] = None, seed: Optional[int] = None, add_watermark: Optional[bool] = None, output_mime_type: Optional[str] = None, service_tier: Optional[str] = None, temperature: Optional[float] = None, prompt_instruction: Optional[str] = None, output_directory: Optional[str] = None, as_base64: bool = False, user_id: Optional[str] = None, session_id: Optional[str] = None, stateless: bool = True, history: Optional[Sequence[HistoryMessage]] = None, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Union[str, ImageGenerationPrompt]` |  | Text prompt or ``ImageGenerationPrompt`` describing the image. |
| `model` | `Optional[Union[str, GoogleModel]]` | `None` | Model to use (default: gemini-nano-banana-2.1). |
| `reference_images` | `Optional[List[Union[str, Path, Image.Image]]]` | `None` | List of reference images (path or PIL.Image). |
| `google_search` | `bool` | `False` | Whether to use Google Search grounding (if supported). |
| `aspect_ratio` | `Optional[Union[str, AspectRatio]]` | `None` | Aspect ratio for the generated image. |
| `resolution` | `Optional[Union[str, ImageResolution]]` | `None` | Desired image size (e.g., '1K', '2K', '4K'). |
| `number_of_images` | `Optional[int]` | `None` | Number of candidate images to request. |
| `negative_prompt` | `Optional[str]` | `None` | Imagen-only; ignored by the Gemini backend. |
| `person_generation` | `Optional[str]` | `None` | Person generation policy (ImageConfig). |
| `safety_filter_level` | `Optional[str]` | `None` | Safety threshold mapped to safety_settings. |
| `seed` | `Optional[int]` | `None` | Imagen-only; ignored by the Gemini backend. |
| `add_watermark` | `Optional[bool]` | `None` | Imagen-only; ignored by the Gemini backend. |
| `output_mime_type` | `Optional[str]` | `None` | Output image MIME type. |
| `service_tier` | `Optional[str]` | `None` | Optional service tier (e.g., 'flex'). |
| `temperature` | `Optional[float]` | `None` | Optional sampling temperature. |
| `prompt_instruction` | `Optional[str]` | `None` | Optional system instruction. |
| `output_directory` | `Optional[str]` | `None` | Directory to save generated images. |
| `as_base64` | `bool` | `False` | Whether to include base64 encoded strings in the response. |
| `user_id` | `Optional[str]` | `None` | Conversation user id (only used when ``stateless=False``). |
| `session_id` | `Optional[str]` | `None` | Conversation session id (only used when ``stateless=False``). |
| `stateless` | `bool` | `True` | When False, runs a stateful chat with conversation memory. |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage` — AIMessage containing the generated image(s).

### Method `GoogleGeneration.generate_videos`

Generate a video using the specified model and prompt (handler-facing method).

Delegates to :meth:`video_generation` for the actual generation logic.
Accepts a :class:`~parrot.models.VideoGenerationPrompt` for structured input.

`generate_videos(prompt: Union[str, VideoGenerationPrompt], reference_image: Optional[Path] = None, output_directory: Optional[Path] = None, mime_format: str = 'video/mp4', model: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Union[str, VideoGenerationPrompt]` |  |  |
| `reference_image` | `Optional[Path]` | `None` |  |
| `output_directory` | `Optional[Path]` | `None` |  |
| `mime_format` | `str` | `'video/mp4'` |  |
| `model` | `Optional[str]` | `None` |  |

Returns: `AIMessage`

### Method `GoogleGeneration.generate_video_clip`

Resolves ``model`` against the capability registry, then dispatches to the
matching backend adapter (Veo or Omni) for exactly one clip.

FEAT-564 TASK-3330. Registry resolve -> VeoClipAdapter | OmniClipAdapter.

`generate_video_clip(*, prompt: str, model: str, output_directory: Path, aspect_ratio: str, resolution: str, target_duration_seconds: float, starting_frame: Optional[Path] = None, audio_mode: str = 'separate', timeout_seconds: float = 600.0) -> 'GeneratedReelClip'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The scene's video prompt. |
| `model` | `str` |  | The exact, already-resolved video model id (never a bare alias or unverified string — callers resolve stage precedence before calling this). |
| `output_directory` | `Path` |  | Directory the generated clip is written into. |
| `aspect_ratio` | `str` |  | Requested aspect ratio. |
| `resolution` | `str` |  | Requested resolution. |
| `target_duration_seconds` | `float` |  | The scene's edit target duration. |
| `starting_frame` | `Optional[Path]` | `None` | Optional starting-frame image path. |
| `audio_mode` | `str` | `'separate'` | ``"separate"``, ``"native"`` or ``"muted"``. |
| `timeout_seconds` | `float` | `600.0` | Per-scene generation deadline. |

Returns: `'GeneratedReelClip'` — The generated, measured, locally-saved clip.

Raises:

- `ReelError` — Unknown/wrong-surface/disabled model, unsupported
option for this profile, or any adapter-level failure.

### Method `GoogleGeneration.generate_video_reel`

Generates a complete video reel from a high-level request.
Orchestrates:
1. Scene breakdown (if not provided)
2. Apply user-provided speech texts to scenes (if provided; otherwise no narration)
3. Parallel generation of Music and Scenes (Image -> Video, Audio)
4. Assembly via the managed process (reel.assembly.assemble_reel)

`generate_video_reel(request: VideoReelRequest, output_directory: Optional[Path] = None, file_manager: Optional[FileManagerInterface] = None, user_id: Optional[str] = None, session_id: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `VideoReelRequest` |  | The video reel request configuration. |
| `output_directory` | `Optional[Path]` | `None` | Legacy local output path (used when file_manager is None and storage_backend is "fs"). |
| `file_manager` | `Optional[FileManagerInterface]` | `None` | Optional FileManagerInterface instance. When provided, all artifact storage goes through this manager. When None, a manager is created from request.storage_backend. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for the response. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for the response. |

Returns: `AIMessage` — AIMessage with ``metadata["video_reel"]`` set to a JSON-mode ``ReelResult`` and ``artifacts`` set to the single final ``ReelArtifact`` (both FEAT-564 TASK-3321 models). ``files`` holds only real local paths (empty for cloud-only storage).

### Method `GoogleGeneration.generate_image_batch`

Generate multiple images in batch using Google's image models.

`generate_image_batch(requests: List[Dict[str, Any]], use_flex: bool = False, persist_results: bool = True, batch_id: Optional[str] = None, save_dir: Optional[Union[str, Path]] = None, **kwargs) -> List[Union[AIMessage, Exception]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `List[Dict[str, Any]]` |  | List of request dicts matching `generate_image` parameters. |
| `use_flex` | `bool` | `False` | If True, set service_tier='flex' for Nano Banana models. |
| `persist_results` | `bool` | `True` | If True, persist results to a local folder. |
| `batch_id` | `Optional[str]` | `None` | Optional unique batch name/ID. |
| `save_dir` | `Optional[Union[str, Path]]` | `None` | Optional custom save directory path. |
| `**kwargs` |  | `{}` | Extra defaults to apply to each request. |

Returns: `List[Union[AIMessage, Exception]]`

### Method `GoogleGeneration.generate_video_batch`

Generate multiple videos in batch using Google's Veo models.

`generate_video_batch(requests: List[Dict[str, Any]], persist_results: bool = True, batch_id: Optional[str] = None, save_dir: Optional[Union[str, Path]] = None, **kwargs) -> List[Union[AIMessage, Exception]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `List[Dict[str, Any]]` |  | List of request dicts matching `video_generation` parameters. |
| `persist_results` | `bool` | `True` | If True, persist results to a local folder. |
| `batch_id` | `Optional[str]` | `None` | Optional unique batch name/ID. |
| `save_dir` | `Optional[Union[str, Path]]` | `None` | Optional custom save directory path. |
| `**kwargs` |  | `{}` | Extra defaults to apply to each request. |

Returns: `List[Union[AIMessage, Exception]]`

## Alias `GoogleModel`

Re-exported from [`parrot.clients.google.models.GoogleModel`](API-Reference-parrot.clients.google.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `INTERACTION_IN_PROGRESS_STATUSES`

Re-exported from [`parrot.clients.google.lyria.INTERACTION_IN_PROGRESS_STATUSES`](API-Reference-parrot.clients.google.lyria).

## Alias `ImageGenerationPrompt`

Re-exported from [`parrot.models.ImageGenerationPrompt`](API-Reference-parrot.models).

## Alias `ImageResolution`

Re-exported from [`parrot.models.google.ImageResolution`](API-Reference-parrot.models.google).

## Alias `LYRIA_CLIP_DURATION_SECONDS`

Re-exported from [`parrot.clients.google.lyria.LYRIA_CLIP_DURATION_SECONDS`](API-Reference-parrot.clients.google.lyria).

## Alias `LYRIA_CLIP_MODEL`

Re-exported from [`parrot.clients.google.lyria.LYRIA_CLIP_MODEL`](API-Reference-parrot.clients.google.lyria).

## Alias `LYRIA_REALTIME_MODEL`

Re-exported from [`parrot.clients.google.lyria.LYRIA_REALTIME_MODEL`](API-Reference-parrot.clients.google.lyria).

## Alias `LyriaAudioFormat`

Re-exported from [`parrot.models.google.LyriaAudioFormat`](API-Reference-parrot.models.google).

## Alias `LyriaAudioMimeType`

Re-exported from [`parrot.models.google.LyriaAudioMimeType`](API-Reference-parrot.models.google).

## Alias `LyriaGenerationRequest`

Re-exported from [`parrot.models.google.LyriaGenerationRequest`](API-Reference-parrot.models.google).

## Alias `LyriaGenerationResult`

Re-exported from [`parrot.models.google.LyriaGenerationResult`](API-Reference-parrot.models.google).

## Alias `LyriaLiveSession`

Re-exported from [`parrot.clients.google.lyria.LyriaLiveSession`](API-Reference-parrot.clients.google.lyria).

## Alias `LyriaModel`

Re-exported from [`parrot.models.google.LyriaModel`](API-Reference-parrot.models.google).

## Alias `LyriaMusicMode`

Re-exported from [`parrot.models.google.LyriaMusicMode`](API-Reference-parrot.models.google).

## Alias `LyriaScale`

Re-exported from [`parrot.models.google.LyriaScale`](API-Reference-parrot.models.google).

## Alias `LyriaStreamEvent`

Re-exported from [`parrot.clients.google.lyria.LyriaStreamEvent`](API-Reference-parrot.clients.google.lyria).

## Alias `LyriaWeightedPrompt`

Re-exported from [`parrot.models.google.LyriaWeightedPrompt`](API-Reference-parrot.models.google).

## Attribute `MOVIEPY_AVAILABLE`

## Alias `MusicGenre`

Re-exported from [`parrot.models.google.MusicGenre`](API-Reference-parrot.models.google).

## Alias `MusicMood`

Re-exported from [`parrot.models.google.MusicMood`](API-Reference-parrot.models.google).

## Alias `ReelArtifact`

Re-exported from [`parrot.models.google.ReelArtifact`](API-Reference-parrot.models.google).

## Alias `ReelError`

Re-exported from [`parrot.clients.google.reel.errors.ReelError`](API-Reference-parrot.clients.google.reel.errors).

## Alias `ReelResult`

Re-exported from [`parrot.models.google.ReelResult`](API-Reference-parrot.models.google).

## Alias `ReelSceneResult`

Re-exported from [`parrot.models.google.ReelSceneResult`](API-Reference-parrot.models.google).

## Alias `SpeakerConfig`

Re-exported from [`parrot.models.SpeakerConfig`](API-Reference-parrot.models).

## Alias `SpeechGenerationError`

Re-exported from [`parrot.exceptions.SpeechGenerationError`](API-Reference-parrot.exceptions).

## Alias `SpeechGenerationPrompt`

Re-exported from [`parrot.models.SpeechGenerationPrompt`](API-Reference-parrot.models).

## Alias `TTSVoice`

Re-exported from [`parrot.models.google.TTSVoice`](API-Reference-parrot.models.google).

## Alias `VideoGenInput`

Re-exported from [`parrot.models.VideoGenInput`](API-Reference-parrot.models).

## Alias `VideoGenerationPrompt`

Re-exported from [`parrot.models.VideoGenerationPrompt`](API-Reference-parrot.models).

## Alias `VideoReelRequest`

Re-exported from [`parrot.models.google.VideoReelRequest`](API-Reference-parrot.models.google).

## Alias `VideoReelScene`

Re-exported from [`parrot.models.google.VideoReelScene`](API-Reference-parrot.models.google).

## Alias `VideoResolution`

Re-exported from [`parrot.models.VideoResolution`](API-Reference-parrot.models).

## Alias `build_interactions_input`

Re-exported from [`parrot.clients.google.lyria.build_interactions_input`](API-Reference-parrot.clients.google.lyria).

## Alias `build_live_music_config`

Re-exported from [`parrot.clients.google.lyria.build_live_music_config`](API-Reference-parrot.clients.google.lyria).

## Alias `compose_lyria_prompt`

Re-exported from [`parrot.clients.google.lyria.compose_lyria_prompt`](API-Reference-parrot.clients.google.lyria).

## Alias `extract_interaction_audio_and_text`

Re-exported from [`parrot.clients.google.lyria.extract_interaction_audio_and_text`](API-Reference-parrot.clients.google.lyria).

## Alias `materialize_interaction_audio`

Re-exported from [`parrot.clients.google.lyria.materialize_interaction_audio`](API-Reference-parrot.clients.google.lyria).

## Alias `normalize_lyria_model`

Re-exported from [`parrot.clients.google.lyria.normalize_lyria_model`](API-Reference-parrot.clients.google.lyria).

## Alias `normalize_weighted_prompts`

Re-exported from [`parrot.clients.google.lyria.normalize_weighted_prompts`](API-Reference-parrot.clients.google.lyria).

## Alias `parse_interactions_sse_event`

Re-exported from [`parrot.clients.google.lyria.parse_interactions_sse_event`](API-Reference-parrot.clients.google.lyria).

## Alias `resolve_lyria_generation_request`

Re-exported from [`parrot.clients.google.lyria.resolve_lyria_generation_request`](API-Reference-parrot.clients.google.lyria).
