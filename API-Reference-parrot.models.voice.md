# parrot.models.voice

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/models/voice.py)

Voice configuration models for VoiceBot (unified, FEAT-416).

Contains the single source-of-truth ``VoiceConfig`` dataclass and
``VoiceProvider`` enum used by ``VoiceBot`` (``parrot/bots/voice.py``),
``VoiceSession`` (``parrot/voice/session.py``), and the
ai-parrot-integrations ``VoiceChatHandler``.

Prior to FEAT-416, two incompatible ``VoiceConfig`` classes existed: this
core (11-field) version and a 17-field version in the ai-parrot-integrations
satellite package's ``parrot.voice.models``, with ``provider`` typed as a
plain ``str`` here and a ``VoiceProvider`` enum there. FEAT-416 merges both
into this single class and promotes ``VoiceProvider`` to core. The
integrations ``parrot.voice.models.VoiceConfig`` is now a deprecation-warning
re-export of this class (see that module for the shim); ``VoiceProvider`` is
re-exported there too, without a deprecation warning (a move, not a rename).

## Class `AudioFormat`

Audio formats for voice sessions.

## Class `LiveCompletionUsage`

Usage tracking for Gemini Live API responses.

Compatible with CompletionUsage from parrot.models.basic

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_tokens` | `int` | `0` |  |
| `completion_tokens` | `int` | `0` |  |
| `total_tokens` | `int` | `0` |  |
| `input_tokens` | `int` | `0` |  |
| `output_tokens` | `int` | `0` |  |
| `input_audio_duration_ms` | `float` | `0.0` |  |
| `output_audio_duration_ms` | `float` | `0.0` |  |
| `response_time_ms` | `float` | `0.0` |  |
| `first_token_time_ms` | `float` | `0.0` |  |
| `tool_calls_executed` | `int` | `0` |  |
| `tool_execution_time_ms` | `float` | `0.0` |  |
| `extra` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_tokens` | `int` | `0` |  |
| `completion_tokens` | `int` | `0` |  |
| `total_tokens` | `int` | `0` |  |
| `input_tokens` | `int` | `0` |  |
| `output_tokens` | `int` | `0` |  |
| `input_audio_duration_ms` | `float` | `0.0` |  |
| `output_audio_duration_ms` | `float` | `0.0` |  |
| `response_time_ms` | `float` | `0.0` |  |
| `first_token_time_ms` | `float` | `0.0` |  |
| `tool_calls_executed` | `int` | `0` |  |
| `tool_execution_time_ms` | `float` | `0.0` |  |
| `extra` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

### Method `LiveCompletionUsage.from_gemini_usage`

Create from Gemini usage metadata when available.

The Live API (``types.UsageMetadata``) reports the output side as
``response_token_count``; the GenerateContent API uses
``candidates_token_count``. Both are accepted so a Live turn no
longer reports ``output_tokens=0``.

`from_gemini_usage(usage_metadata: Any) -> LiveCompletionUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `usage_metadata` | `Any` |  |  |

Returns: `LiveCompletionUsage`

### Method `LiveCompletionUsage.merge_tokens`

Copy token counters from ``other`` while keeping this turn's own
timing/audio/tool counters.

Used by streaming clients that receive token usage as a separate
server message: replacing the whole object would discard
``response_time_ms``, ``output_audio_duration_ms`` and the tool
counters accumulated during the turn.

`merge_tokens(other: LiveCompletionUsage) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `other` | `LiveCompletionUsage` |  |  |

## Class `LiveToolCall`

Represents a tool call from Gemini Live API.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str` |  |  |
| `arguments` | `Dict[str, Any]` |  |  |
| `result` | `Optional[Any]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `execution_time_ms` | `float` | `0.0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str` |  |  |
| `arguments` | `Dict[str, Any]` |  |  |
| `result` | `Optional[Any]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `execution_time_ms` | `float` | `0.0` |  |

### Method `LiveToolCall.to_dict`

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `LiveVoiceResponse`

Response from GeminiLiveClient voice interaction.

Enhanced version of VoiceResponse with CompletionUsage metadata
for consistency with other AbstractClient implementations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` | `''` |  |
| `audio_data` | `Optional[bytes]` | `None` |  |
| `audio_format` | `str` | `'audio/pcm;rate=24000'` |  |
| `is_complete` | `bool` | `False` |  |
| `is_interrupted` | `bool` | `False` |  |
| `tool_calls` | `List[LiveToolCall]` | `list()` |  |
| `usage` | `Optional[LiveCompletionUsage]` | `None` |  |
| `turn_metadata` | `Optional[VoiceTurnMetadata]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `turn_id` | `Optional[str]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `role` | `Optional[str]` | `None` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` | `''` |  |
| `audio_data` | `Optional[bytes]` | `None` |  |
| `audio_format` | `str` | `'audio/pcm;rate=24000'` |  |
| `is_complete` | `bool` | `False` |  |
| `is_interrupted` | `bool` | `False` |  |
| `tool_calls` | `List[LiveToolCall]` | `field(default_factory=list)` |  |
| `usage` | `Optional[LiveCompletionUsage]` | `None` |  |
| `turn_metadata` | `Optional[VoiceTurnMetadata]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `turn_id` | `Optional[str]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `role` | `Optional[str]` | `None` | Speaker this frame is attributed to: "user" or "assistant" (canonical lowercase form, FEAT-418). GeminiLiveClient sets this on every model-originated and user-transcription frame as of FEAT-418 (previously always None here; user transcription instead traveled via the now-removed metadata["user_transcription"]). |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

### Method `LiveVoiceResponse.to_websocket_message`

Format for WebSocket transmission.

`to_websocket_message() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `VoiceCapabilities`

What a provider natively supports (FEAT-418).

Inspectable at runtime and asserted against observed behavior by the
provider conformance suite (``tests/voice/test_provider_conformance.py``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `VoiceProvider` |  |  |
| `native_stt_only` | `bool` |  |  |
| `supports_top_p` | `bool` |  |  |
| `supports_per_call_voice` | `bool` |  |  |
| `supports_per_call_inference` | `bool` |  |  |
| `parallel_tool_execution` | `bool` |  |  |
| `emits_reconnect_signal` | `bool` |  |  |
| `supports_session_resumption` | `bool` |  |  |
| `max_session_seconds` | `float \| None` |  |  |
| `max_output_tokens` | `int` |  |  |
| `input_formats` | `frozenset[AudioFormat]` |  |  |
| `output_formats` | `frozenset[AudioFormat]` |  |  |
| `input_sample_rates` | `frozenset[int]` |  |  |
| `output_sample_rates` | `frozenset[int]` |  |  |
| `voice_catalog` | `frozenset[str]` |  |  |
| `default_voice` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `VoiceProvider` |  | The provider this descriptor describes. |
| `native_stt_only` | `bool` |  | Whether the provider can natively suppress its spoken response when ``stt_only=True`` is requested. |
| `supports_top_p` | `bool` |  | Whether ``top_p`` reaches the provider. |
| `supports_per_call_voice` | `bool` |  | Whether the voice can be overridden per-call (vs. constructor-only). |
| `supports_per_call_inference` | `bool` |  | Whether inference params (``temperature``/``max_tokens``) can be overridden per-call. |
| `parallel_tool_execution` | `bool` |  | Whether the provider supports executing tool calls in parallel. |
| `emits_reconnect_signal` | `bool` |  | Whether the provider emits ``metadata["reconnect_required"]`` at its session limit. |
| `supports_session_resumption` | `bool` |  | Whether the provider can resume a session using a stored handle rather than reconnecting cold. |
| `max_session_seconds` | `float \| None` |  | The provider's documented session limit, or ``None`` if no such limit is documented. |
| `max_output_tokens` | `int` |  | The provider's maximum output tokens.  NOTE: Nova 2 Sonic's real ceiling is not yet confirmed against the Bedrock docs (spec §8 Open Questions) — ``4096`` is used here as a documented placeholder until that value is verified. |
| `input_formats` | `frozenset[AudioFormat]` |  | Audio formats the provider accepts as input. |
| `output_formats` | `frozenset[AudioFormat]` |  | Audio formats the provider emits as output. |
| `input_sample_rates` | `frozenset[int]` |  | Sample rates the provider accepts as input. |
| `output_sample_rates` | `frozenset[int]` |  | Sample rates the provider emits as output. |
| `voice_catalog` | `frozenset[str]` |  | The set of provider-native voice names. |
| `default_voice` | `str` |  | The provider's default voice name. |

## Class `VoiceConfig`

Unified configuration for voice sessions (FEAT-416).

Merges the former core (11-field) and ai-parrot-integrations
(17-field) ``VoiceConfig`` classes into one source of truth, and adds
the inference (``top_p``), reconnection (``reconnect_on_limit``,
``max_reconnects``), and parallel-tool-execution fields introduced by
the Voice Agent Framework (spec §2).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `VoiceProvider` | `VoiceProvider.GOOGLE_LIVE` |  |
| `input_format` | `AudioFormat` | `AudioFormat.PCM_16K` |  |
| `output_format` | `AudioFormat` | `AudioFormat.PCM_24K` |  |
| `input_sample_rate` | `int` | `16000` |  |
| `output_sample_rate` | `int` | `24000` |  |
| `model` | `Optional[str]` | `None` |  |
| `voice_name` | `str` | `'Puck'` |  |
| `language` | `str` | `'en-US'` |  |
| `temperature` | `float` | `0.7` |  |
| `max_tokens` | `int` | `4096` |  |
| `top_p` | `float` | `0.9` |  |
| `enable_vad` | `bool` | `True` |  |
| `vad_mode` | `str` | `'server_vad'` |  |
| `enable_interruption` | `bool` | `True` |  |
| `enable_input_transcription` | `bool` | `True` |  |
| `enable_output_transcription` | `bool` | `True` |  |
| `session_timeout_seconds` | `int` | `1800` |  |
| `silence_timeout_seconds` | `int` | `30` |  |
| `reconnect_on_limit` | `bool` | `True` |  |
| `max_reconnects` | `int` | `3` |  |
| `parallel_tool_execution` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `VoiceProvider` | `VoiceProvider.GOOGLE_LIVE` |  |
| `input_format` | `AudioFormat` | `AudioFormat.PCM_16K` |  |
| `output_format` | `AudioFormat` | `AudioFormat.PCM_24K` |  |
| `input_sample_rate` | `int` | `16000` |  |
| `output_sample_rate` | `int` | `24000` |  |
| `model` | `Optional[str]` | `None` |  |
| `voice_name` | `str` | `'Puck'` |  |
| `language` | `str` | `'en-US'` |  |
| `temperature` | `float` | `0.7` |  |
| `max_tokens` | `int` | `4096` |  |
| `top_p` | `float` | `0.9` |  |
| `enable_vad` | `bool` | `True` |  |
| `vad_mode` | `str` | `'server_vad'` |  |
| `enable_interruption` | `bool` | `True` |  |
| `enable_input_transcription` | `bool` | `True` |  |
| `enable_output_transcription` | `bool` | `True` |  |
| `session_timeout_seconds` | `int` | `1800` |  |
| `silence_timeout_seconds` | `int` | `30` |  |
| `reconnect_on_limit` | `bool` | `True` |  |
| `max_reconnects` | `int` | `3` |  |
| `parallel_tool_execution` | `bool` | `False` |  |

### Method `VoiceConfig.get_model`

Get configured model.

`get_model() -> str`

Returns: `str`

### Method `VoiceConfig.to_stream_options`

Project this config into the per-call option object (FEAT-418).

This is the single place a ``VoiceConfig`` becomes per-call
``VoiceStreamOptions`` — ``VoiceBot``, ``VoiceSession`` and
``VoiceChatHandler`` all go through this method instead of
building their own ad-hoc kwargs dict.

`to_stream_options(**overrides: object) -> VoiceStreamOptions`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**overrides` | `object` | `{}` | Explicit per-call values that win over the values derived from this config, preserving the precedence ``VoiceBot.ask_stream()`` implements today (``bots/voice.py:539-545``). |

Returns: `VoiceStreamOptions` — A frozen ``VoiceStreamOptions`` instance.

## Class `VoiceProvider`

Supported voice providers (promoted from
``parrot.voice.models`` in ai-parrot-integrations, FEAT-416).

Inherits from ``str`` (matching the ``GoogleVoiceModel`` pattern in
``parrot.models.google``) so plain-string comparisons already used
throughout the codebase (e.g. ``voice_config.provider == "nova"``)
keep working once ``VoiceConfig.__post_init__`` coerces the
``provider`` field to this enum.

## Class `VoiceStreamOptions`

Per-call voice options, projected from ``VoiceConfig`` (FEAT-418).

Provider-specific extras continue to travel via ``**kwargs``; anything
in THIS object must be honored identically by every ``VoiceCapable``
client.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `temperature` | `float` | `0.7` |  |
| `max_tokens` | `int` | `4096` |  |
| `top_p` | `float` | `0.9` |  |
| `voice` | `str \| None` | `None` |  |
| `language` | `str` | `'en-US'` |  |
| `stt_only` | `bool` | `False` |  |
| `parallel_tool_execution` | `bool` | `False` |  |
| `enable_input_transcription` | `bool` | `True` |  |
| `enable_output_transcription` | `bool` | `True` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `temperature` | `float` | `0.7` | Sampling temperature. |
| `max_tokens` | `int` | `4096` | Maximum output tokens. |
| `top_p` | `float` | `0.9` | Nucleus-sampling probability mass. |
| `voice` | `str \| None` | `None` | Provider-native voice name. ``None`` means "provider default" — do NOT default this to a Gemini-specific voice name like ``"Puck"``; leaking it into Nova was the bug this feature fixes (``bots/voice.py:198``). |
| `language` | `str` | `'en-US'` | BCP-47 language tag. |
| `stt_only` | `bool` | `False` | Request speech-to-text-only behavior. Not every provider can honor this natively (see ``VoiceCapabilities.native_stt_only``). |
| `parallel_tool_execution` | `bool` | `False` | Whether to execute tool calls in parallel. |
| `enable_input_transcription` | `bool` | `True` | Whether to transcribe user audio. |
| `enable_output_transcription` | `bool` | `True` | Whether to transcribe model audio. |

## Class `VoiceTurnMetadata`

Metadata for a single voice turn/response.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |
| `started_at` | `datetime` | `datetime.now()` |  |
| `ended_at` | `Optional[datetime]` | `None` |  |
| `input_transcription` | `Optional[str]` | `None` |  |
| `output_transcription` | `Optional[str]` | `None` |  |
| `tool_calls_count` | `int` | `0` |  |
| `was_interrupted` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |
| `started_at` | `datetime` | `field(default_factory=datetime.now)` |  |
| `ended_at` | `Optional[datetime]` | `None` |  |
| `input_transcription` | `Optional[str]` | `None` |  |
| `output_transcription` | `Optional[str]` | `None` |  |
| `tool_calls_count` | `int` | `0` |  |
| `was_interrupted` | `bool` | `False` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `duration_ms` | `float` |  |
