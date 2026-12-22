# parrot.voice.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/voice/models.py)

Voice Module Data Models

Defines the data structures for voice interactions, including
audio chunks, voice messages, and response formats.

FEAT-416: ``VoiceConfig`` here has been replaced by a deprecation-warning
re-export of the unified ``parrot.models.voice.VoiceConfig`` (core) — see
``__getattr__`` at the bottom of this module. ``VoiceProvider`` has moved
to ``parrot.models.voice`` too and is re-exported below (a move, not a
rename, so no deprecation warning is raised for it).

## Class `AudioFormat`

Supported audio formats for voice streaming.

## Class `SessionState`

Voice session states.

## Class `VoiceChunk`

Represents a chunk of audio data in a voice stream.

Can be used for both input (user speech) and output (agent speech).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  |  |
| `format` | `AudioFormat` | `AudioFormat.PCM_16K` |  |
| `timestamp` | `datetime` | `datetime.now()` |  |
| `is_final` | `bool` | `False` |  |
| `sequence` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  |  |
| `format` | `AudioFormat` | `AudioFormat.PCM_16K` |  |
| `timestamp` | `datetime` | `field(default_factory=datetime.now)` |  |
| `is_final` | `bool` | `False` |  |
| `sequence` | `int` | `0` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `duration_ms` | `float` | Estimate duration in milliseconds based on format and data size. |

### Method `VoiceChunk.to_base64`

Encode audio data to base64 for WebSocket transmission.

`to_base64() -> str`

Returns: `str`

### Method `VoiceChunk.from_base64`

Create VoiceChunk from base64 encoded data.

`from_base64(b64_data: str, format: AudioFormat = AudioFormat.PCM_16K) -> VoiceChunk`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `b64_data` | `str` |  |  |
| `format` | `AudioFormat` | `AudioFormat.PCM_16K` |  |

Returns: `VoiceChunk`

## Class `VoiceMessage`

Represents a complete voice message in a conversation.

Contains both the audio data and optional transcription.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `role` | `str` |  |  |
| `audio_data` | `Optional[bytes]` | `None` |  |
| `audio_format` | `AudioFormat` | `AudioFormat.PCM_16K` |  |
| `transcription` | `Optional[str]` | `None` |  |
| `timestamp` | `datetime` | `datetime.now()` |  |
| `duration_ms` | `float` | `0.0` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `role` | `str` |  |  |
| `audio_data` | `Optional[bytes]` | `None` |  |
| `audio_format` | `AudioFormat` | `AudioFormat.PCM_16K` |  |
| `transcription` | `Optional[str]` | `None` |  |
| `timestamp` | `datetime` | `field(default_factory=datetime.now)` |  |
| `duration_ms` | `float` | `0.0` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

### Method `VoiceMessage.to_dict`

Convert to dictionary for JSON serialization.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Alias `VoiceProvider`

Re-exported from [`parrot.models.voice.VoiceProvider`](API-Reference-parrot.models.voice).

## Class `VoiceResponse`

Response from a voice interaction.

Contains both text and audio components for multimodal output.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `audio_data` | `Optional[bytes]` | `None` |  |
| `audio_format` | `AudioFormat` | `AudioFormat.PCM_24K` |  |
| `is_complete` | `bool` | `False` |  |
| `is_interrupted` | `bool` | `False` |  |
| `tool_calls` | `List[Dict[str, Any]]` | `list()` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `audio_data` | `Optional[bytes]` | `None` |  |
| `audio_format` | `AudioFormat` | `AudioFormat.PCM_24K` |  |
| `is_complete` | `bool` | `False` |  |
| `is_interrupted` | `bool` | `False` |  |
| `tool_calls` | `List[Dict[str, Any]]` | `field(default_factory=list)` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

### Method `VoiceResponse.to_websocket_message`

Format response for WebSocket transmission.

Returns a dictionary that can be JSON-serialized and sent to the client.

`to_websocket_message() -> Dict[str, Any]`

Returns: `Dict[str, Any]`
