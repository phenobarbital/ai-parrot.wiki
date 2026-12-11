# parrot.clients.google.lyria

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-client-google/src/parrot/clients/google/lyria.py)

Google Lyria music generation helpers and interactive Live Music session.

Supports the full Google Lyria family on Gemini API / Google AI Studio:
- **Lyria 3.5** (``lyria-3.5``): GA full-length songs (~3 min), vocals, timed lyrics, multimodal images.
- **Lyria 3 Pro** (``lyria-3-pro-preview``): Full-length structured compositions via Interactions API.
- **Lyria 3 Clip** (``lyria-3-clip-preview``): Fast fixed 30-second audio clips via Interactions API.
- **Lyria RealTime** (``models/lyria-realtime-exp``): Interactive bidirectional streaming via Gemini Live Music WebSocket API.

## Attribute `AUDIO_EXTENSION_BY_MIME`

Type: `Dict[str, str]`

## Attribute `IMAGE_MIME_BY_SUFFIX`

Type: `Dict[str, str]`

## Attribute `INTERACTION_IN_PROGRESS_STATUSES`

## Attribute `INTERACTION_TERMINAL_FAILURE_STATUSES`

## Attribute `LYRIA_CLIP_DURATION_SECONDS`

Type: `float`

## Attribute `LYRIA_CLIP_MODEL`

Type: `str`

## Attribute `LYRIA_DEFAULT_MODEL`

Type: `str`

## Attribute `LYRIA_MAX_REFERENCE_IMAGES`

Type: `int`

## Attribute `LYRIA_PRO_MODEL`

Type: `str`

## Attribute `LYRIA_REALTIME_MODEL`

Type: `str`

## Class `LyriaLiveSession`

Interactive async context manager for the Gemini Lyria RealTime Live Music API.

Wraps ``client.aio.live.music.connect(...)`` with full real-time controls matching
Google's Live API reference: dynamic weighted prompt steering, live config updates
(BPM, density, brightness, guidance, scale, stem muting, generation mode), playback
controls (``play``, ``pause``, ``stop``, ``reset_context``), filtered prompt capture,
and deterministic client cleanup.

Example::

    async with client.live_music_session() as session:
        await session.set_weighted_prompts([("minimal techno", 1.0), ("warm analog bass", 0.6)])
        await session.set_config(bpm=124, density=0.6, scale=LyriaScale.C_MAJOR_A_MINOR)
        await session.play()
        async for pcm_bytes, mime_type in session.receive_audio_chunks(max_seconds=15):
            ...

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner` | `'GoogleGenAIClient'` |  |  |
| `model` | `str` | `LYRIA_REALTIME_MODEL` |  |
| `client` | `Optional[Any]` | `None` |  |
| `api_version` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `filtered_prompts` | `List[Dict[str, Any]]` |  |

### Method `LyriaLiveSession.set_weighted_prompts`

Dynamically steer the live music stream with one or more weighted prompts.

`set_weighted_prompts(prompts: Sequence[Union[str, Tuple[str, float], LyriaWeightedPrompt, Dict[str, Any], Any]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompts` | `Sequence[Union[str, Tuple[str, float], LyriaWeightedPrompt, Dict[str, Any], Any]]` |  |  |

### Method `LyriaLiveSession.set_config`

Replace the full live music generation configuration.

Note: Per Google's Live Music API specification, omitted fields reset to
server defaults. Use :meth:`update_config` to merge a partial update onto
the current configuration. When ``auto_reset_context=True`` and ``bpm``
or ``scale`` changed while playing, ``reset_context()`` is invoked
automatically so the change takes effect immediately.

`set_config(*, bpm: Optional[int] = None, temperature: Optional[float] = None, density: Optional[float] = None, brightness: Optional[float] = None, guidance: Optional[float] = None, top_k: Optional[int] = None, seed: Optional[int] = None, scale: Optional[Union[str, LyriaScale, Any]] = None, mute_bass: Optional[bool] = None, mute_drums: Optional[bool] = None, only_bass_and_drums: Optional[bool] = None, music_generation_mode: Optional[Union[str, LyriaMusicMode, Any]] = None, auto_reset_context: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bpm` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `density` | `Optional[float]` | `None` |  |
| `brightness` | `Optional[float]` | `None` |  |
| `guidance` | `Optional[float]` | `None` |  |
| `top_k` | `Optional[int]` | `None` |  |
| `seed` | `Optional[int]` | `None` |  |
| `scale` | `Optional[Union[str, LyriaScale, Any]]` | `None` |  |
| `mute_bass` | `Optional[bool]` | `None` |  |
| `mute_drums` | `Optional[bool]` | `None` |  |
| `only_bass_and_drums` | `Optional[bool]` | `None` |  |
| `music_generation_mode` | `Optional[Union[str, LyriaMusicMode, Any]]` | `None` |  |
| `auto_reset_context` | `bool` | `False` |  |

### Method `LyriaLiveSession.update_config`

Merge partial config updates onto the current config and resend the full config.

Prevents unintended resets of previously configured Live Music parameters,
and automatically calls ``reset_context()`` when ``bpm`` or ``scale`` changes
while playing (unless ``auto_reset_context=False``).

`update_config(*, auto_reset_context: bool = True, **changes: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `auto_reset_context` | `bool` | `True` |  |
| `**changes` | `Any` | `{}` |  |

### Method `LyriaLiveSession.play`

Start or resume real-time music generation.

`play() -> None`

### Method `LyriaLiveSession.pause`

Pause real-time music generation while keeping context.

`pause() -> None`

### Method `LyriaLiveSession.stop`

Stop real-time music generation and reset context while retaining config.

`stop() -> None`

### Method `LyriaLiveSession.reset_context`

Reset musical context (e.g. after major BPM or scale changes) without stopping.

`reset_context() -> None`

### Method `LyriaLiveSession.receive`

Yield raw ``LiveMusicServerMessage`` objects from the WebSocket session.

`receive() -> AsyncIterator[Any]`

Returns: `AsyncIterator[Any]`

### Method `LyriaLiveSession.receive_audio_chunks`

Yield ``(pcm_bytes, mime_type)`` tuples from the live music stream.

`receive_audio_chunks(*, max_seconds: Optional[float] = None) -> AsyncIterator[Tuple[bytes, Optional[str]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_seconds` | `Optional[float]` | `None` | Optional wall-clock duration bound in seconds. |

Returns: `AsyncIterator[Tuple[bytes, Optional[str]]]`

## Class `LyriaStreamEvent`

Normalized SSE event yielded while streaming Lyria Interactions responses.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_type` | `Literal['audio', 'text', 'status', 'completed', 'error']` |  |  |
| `audio_bytes` | `Optional[bytes]` |  | Decoded audio chunk bytes for 'audio' events. |
| `text` | `Optional[str]` |  | Lyrics or structure text delta for 'text' events. |
| `mime_type` | `Optional[str]` |  | Audio MIME type reported on audio deltas. |
| `sample_rate` | `Optional[int]` |  | Audio sample rate in Hz, if reported. |
| `channels` | `Optional[int]` |  | Audio channel count, if reported. |
| `interaction_id` | `Optional[str]` |  | Interaction identifier when available. |
| `status` | `Optional[str]` |  | Interaction status string for status/completed events. |
| `error` | `Optional[str]` |  | Error message for 'error' events. |

## Function `build_interactions_input`

Build the ``input`` payload for ``client.aio.interactions.create``.

Returns a plain string when no reference images are provided, or a multimodal
list of ``TextContent`` + ``ImageContent`` blocks (up to 10 stills) when images
are supplied.

`build_interactions_input(prompt_text: str, reference_images: Optional[Sequence[Union[str, Path, Image.Image, bytes, Dict[str, Any]]]] = None) -> Union[str, List[Dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_text` | `str` |  | Composed prompt text. |
| `reference_images` | `Optional[Sequence[Union[str, Path, Image.Image, bytes, Dict[str, Any]]]]` | `None` | Optional sequence of up to 10 reference images (paths, URIs, data URLs, bytes, PIL Images, or pre-built Interactions content dicts). |

Returns: `Union[str, List[Dict[str, Any]]]` — String or list of Interactions content dicts.

Raises:

- `ValueError` — If more than 10 reference images are supplied.

## Function `build_live_music_config`

Build a ``google.genai.types.LiveMusicGenerationConfig`` from Lyria Live parameters.

Only non-``None`` fields are forwarded so unset fields defer cleanly to server defaults.

`build_live_music_config(*, bpm: Optional[int] = None, temperature: Optional[float] = None, density: Optional[float] = None, brightness: Optional[float] = None, guidance: Optional[float] = None, top_k: Optional[int] = None, seed: Optional[int] = None, scale: Optional[Union[str, LyriaScale, Any]] = None, mute_bass: Optional[bool] = None, mute_drums: Optional[bool] = None, only_bass_and_drums: Optional[bool] = None, music_generation_mode: Optional[Union[str, LyriaMusicMode, Any]] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bpm` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `density` | `Optional[float]` | `None` |  |
| `brightness` | `Optional[float]` | `None` |  |
| `guidance` | `Optional[float]` | `None` |  |
| `top_k` | `Optional[int]` | `None` |  |
| `seed` | `Optional[int]` | `None` |  |
| `scale` | `Optional[Union[str, LyriaScale, Any]]` | `None` |  |
| `mute_bass` | `Optional[bool]` | `None` |  |
| `mute_drums` | `Optional[bool]` | `None` |  |
| `only_bass_and_drums` | `Optional[bool]` | `None` |  |
| `music_generation_mode` | `Optional[Union[str, LyriaMusicMode, Any]]` | `None` |  |

Returns: `Any` — Configured ``types.LiveMusicGenerationConfig`` instance.

Raises:

- `RuntimeError` — If ``google-genai`` is not installed.
- `ValueError` — If ``scale`` or ``music_generation_mode`` is unrecognized.

## Function `build_wav_header`

Build a standard 44-byte RIFF/WAV header for PCM audio streaming or framing.

`build_wav_header(sample_rate: int = 48000, channels: int = 2, sample_width: int = 2, data_size: int = 4294967295) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sample_rate` | `int` | `48000` | PCM sample rate in Hz (default 48000 for Lyria RealTime). |
| `channels` | `int` | `2` | Number of channels (default 2 = stereo). |
| `sample_width` | `int` | `2` | Bytes per sample (default 2 = 16-bit signed PCM). |
| `data_size` | `int` | `4294967295` | Byte length of PCM payload, or ``0xFFFFFFFF`` for open-ended streaming. |

Returns: `bytes` — 44-byte RIFF/WAV header.

## Function `compose_lyria_prompt`

Compose a rich text brief for Lyria 3.5 / 3 Pro / 3 Clip from structured controls.

`compose_lyria_prompt(prompt: str, *, genre: Optional[Union[str, MusicGenre]] = None, mood: Optional[Union[str, MusicMood]] = None, bpm: Optional[int] = None, lyrics: Optional[str] = None, instrumental: bool = False, duration_hint: Optional[str] = None, timeline: Optional[Sequence[str]] = None, language: Optional[str] = None, negative_prompt: Optional[str] = None, model: str = LYRIA_DEFAULT_MODEL) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Core natural-language description of the track. |
| `genre` | `Optional[Union[str, MusicGenre]]` | `None` | Optional genre hint. |
| `mood` | `Optional[Union[str, MusicMood]]` | `None` | Optional mood hint. |
| `bpm` | `Optional[int]` | `None` | Optional tempo conditioning in BPM. |
| `lyrics` | `Optional[str]` | `None` | Optional custom lyrics or section markers (``[Verse]``, ``[Chorus]``, etc.). |
| `instrumental` | `bool` | `False` | If True, instructs the model to produce instrumental-only audio. |
| `duration_hint` | `Optional[str]` | `None` | Optional song length or timeline cues (ignored on ``lyria-3-clip-preview``). |
| `timeline` | `Optional[Sequence[str]]` | `None` | Optional list of timestamped structure cues (e.g. ``"[0:00 - 0:10] Intro: ..."``). |
| `language` | `Optional[str]` | `None` | Optional vocal/lyric language. |
| `negative_prompt` | `Optional[str]` | `None` | Optional elements or instruments to avoid. |
| `model` | `str` | `LYRIA_DEFAULT_MODEL` | Target Lyria model ID. |

Returns: `str` — Enriched prompt string preserving the caller's original wording.

## Function `extract_interaction_audio_and_text`

Validate an Interaction object and extract its audio block, lyrics/text, and usage.

`extract_interaction_audio_and_text(interaction: Any) -> Tuple[Any, Optional[str], CompletionUsage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `Any` |  | Completed ``google.genai.interactions.Interaction`` (or duck-typed mock). |

Returns: `Tuple[Any, Optional[str], CompletionUsage]` — Tuple of ``(audio_content, lyrics_text, completion_usage)``.

Raises:

- `RuntimeError` — If the interaction ended in a terminal failure status or produced no audio.

## Function `materialize_interaction_audio`

Decode inline base64 audio or fetch URI-delivered audio and optionally persist to disk.

`materialize_interaction_audio(audio_content: Any, *, output_directory: Optional[Union[str, Path]] = None, save_to_disk: bool = True, api_key: Optional[str] = None, timeout: float = 60.0) -> Tuple[bytes, Optional[Path], str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `audio_content` | `Any` |  | ``AudioContent`` object with ``data`` (base64 str/bytes) and/or ``uri``. |
| `output_directory` | `Optional[Union[str, Path]]` | `None` | Target directory for saved audio file (defaults to ``BASE_DIR/tmp/lyria``). |
| `save_to_disk` | `bool` | `True` | When True, writes the decoded audio to disk. |
| `api_key` | `Optional[str]` | `None` | Optional Gemini API key sent as ``x-goog-api-key`` when fetching authenticated URIs. |
| `timeout` | `float` | `60.0` | HTTP download timeout in seconds for URI delivery. |

Returns: `Tuple[bytes, Optional[Path], str]` — Tuple of ``(raw_audio_bytes, saved_file_path_or_none, resolved_mime_type)``.

Raises:

- `RuntimeError` — If neither inline data nor URI is available, or decoding/downloading fails.

## Function `normalize_lyria_model`

Resolve a Lyria model enum or string into its canonical wire identifier.

`normalize_lyria_model(model: Optional[Union[str, LyriaModel, GoogleModel]], default: str = LYRIA_DEFAULT_MODEL) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Optional[Union[str, LyriaModel, GoogleModel]]` |  | Model enum member, string ID, or ``None``. |
| `default` | `str` | `LYRIA_DEFAULT_MODEL` | Fallback model ID when ``model`` is ``None``. |

Returns: `str` — Canonical model identifier string.

## Function `normalize_weighted_prompts`

Convert flexible prompt arguments into a list of ``google.genai.types.WeightedPrompt``.

`normalize_weighted_prompts(prompt: Optional[str] = None, *, genre: Optional[Union[str, MusicGenre]] = None, mood: Optional[Union[str, MusicMood]] = None, weighted_prompts: Optional[Sequence[Union[str, Tuple[str, float], LyriaWeightedPrompt, Dict[str, Any], Any]]] = None) -> List[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Optional[str]` | `None` | Optional primary prompt string (weight 1.0). |
| `genre` | `Optional[Union[str, MusicGenre]]` | `None` | Optional genre hint (weight 0.8). |
| `mood` | `Optional[Union[str, MusicMood]]` | `None` | Optional mood hint (weight 0.8). |
| `weighted_prompts` | `Optional[Sequence[Union[str, Tuple[str, float], LyriaWeightedPrompt, Dict[str, Any], Any]]]` | `None` | Optional sequence of weighted prompt specs. |

Returns: `List[Any]` — List of ``types.WeightedPrompt`` instances.

Raises:

- `RuntimeError` — If ``google-genai`` is not installed.
- `ValueError` — If no prompts are provided or a prompt has invalid weight/text.

## Function `parse_interactions_sse_event`

Normalize a raw ``google.genai.interactions`` SSE event into a :class:`LyriaStreamEvent`.

`parse_interactions_sse_event(event: Any) -> Optional[LyriaStreamEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Any` |  |  |

Returns: `Optional[LyriaStreamEvent]`

## Function `pcm_to_wav_bytes`

Wrap raw PCM bytes in a complete in-memory WAV container.

`pcm_to_wav_bytes(pcm_bytes: bytes, sample_rate: int = 48000, channels: int = 2, sample_width: int = 2) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pcm_bytes` | `bytes` |  | Raw interleaved PCM audio bytes. |
| `sample_rate` | `int` | `48000` | PCM sample rate in Hz. |
| `channels` | `int` | `2` | Number of channels (2 = stereo). |
| `sample_width` | `int` | `2` | Bytes per sample (2 = 16-bit). |

Returns: `bytes` — Complete WAV-formatted audio bytes.

## Function `resolve_lyria_generation_request`

Merge a plain prompt or :class:`LyriaGenerationRequest` with explicit kwargs.

Individual keyword arguments always take precedence over fields in ``prompt`` when
``prompt`` is a :class:`LyriaGenerationRequest`.

`resolve_lyria_generation_request(prompt: Union[str, LyriaGenerationRequest], *, model: Optional[Union[str, LyriaModel, GoogleModel]] = None, genre: Optional[Union[str, MusicGenre]] = None, mood: Optional[Union[str, MusicMood]] = None, bpm: Optional[int] = None, lyrics: Optional[str] = None, instrumental: Optional[bool] = None, duration_hint: Optional[str] = None, timeline: Optional[Sequence[str]] = None, language: Optional[str] = None, negative_prompt: Optional[str] = None, reference_images: Optional[Sequence[Any]] = None, response_modalities: Optional[List[Literal['audio', 'text']]] = None, audio_format: Optional[Union[LyriaAudioFormat, Dict[str, Any], LyriaAudioMimeType, str]] = None, temperature: Optional[float] = None, top_p: Optional[float] = None, seed: Optional[int] = None, system_instruction: Optional[str] = None, previous_interaction_id: Optional[str] = None, store: Optional[bool] = None, background: Optional[bool] = None, service_tier: Optional[Literal['flex', 'standard', 'priority', 'deferred']] = None, timeout: Optional[int] = None, client_model: Optional[Union[str, LyriaModel, GoogleModel]] = None) -> Tuple[LyriaGenerationRequest, Optional[List[Any]]]`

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
| `background` | `Optional[bool]` | `None` |  |
| `service_tier` | `Optional[Literal['flex', 'standard', 'priority', 'deferred']]` | `None` |  |
| `timeout` | `Optional[int]` | `None` |  |
| `client_model` | `Optional[Union[str, LyriaModel, GoogleModel]]` | `None` |  |

Returns: `Tuple[LyriaGenerationRequest, Optional[List[Any]]]` — Tuple of ``(resolved_request, raw_reference_images)`` where ``raw_reference_images`` may contain non-string items such as ``PIL.Image.Image``, ``Path``, or ``bytes``.
