# parrot.handlers.speak_ws

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/speak_ws.py)

``/ws/speak/{agent_id}`` — streamed narration over a WebSocket (FEAT-941).

Streams one ``speech_segment`` frame (subtitle text + audio) per sentence as soon as it is synthesized. One
narration in flight per connection: a new ``speak`` supersedes the running one; ``cancel`` stops it.

## Alias `AuthenticatedVoiceWS`

Re-exported from [`parrot.handlers.voice_ws.AuthenticatedVoiceWS`](API-Reference-parrot.handlers.voice_ws).

## Attribute `MAX_APPEND_CHARS`

Type: `int`

## Alias `MAX_SPEAK_CHARS`

Re-exported from [`parrot.handlers.agent_speak.MAX_SPEAK_CHARS`](API-Reference-parrot.handlers.agent_speak).

## Attribute `MAX_STREAM_CHARS`

Type: `int`

## Attribute `MAX_STREAM_SEGMENTS`

Type: `int`

## Attribute `STREAM_IDLE_TIMEOUT_S`

Type: `float`

## Attribute `STREAM_SYNTH_LOOKAHEAD`

Type: `int`

## Class `SpeakAppend`

``speak_append`` body (minus type/request_id): ``text`` 1..MAX_APPEND_CHARS.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

## Alias `SpeakRequest`

Re-exported from [`parrot.handlers.agent_speak.SpeakRequest`](API-Reference-parrot.handlers.agent_speak).

## Class `SpeakStreamOpen`

``speak`` frame with ``stream: true``; ``text`` is an optional first chunk.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `text` | `str` |  |

## Class `SpeakWSHandler`

GET /ws/speak/{agent_id} — streams ``speech_segment`` frames as ``synthesize_segments`` yields them.

### Method `SpeakWSHandler.serve`

Message loop for the frames in spec §2.

`serve(ctx: VoiceWSContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `VoiceWSContext` |  | Authenticated connection context supplied by the shared voice WebSocket base. |

## Alias `SpeechSegment`

Re-exported from [`parrot.handlers.agent_speak.SpeechSegment`](API-Reference-parrot.handlers.agent_speak).

## Alias `SpeechSegmenter`

Re-exported from [`parrot.handlers.agent_speak.SpeechSegmenter`](API-Reference-parrot.handlers.agent_speak).

## Alias `VoiceBackendUnavailable`

Re-exported from [`parrot.handlers.agent_voice.VoiceBackendUnavailable`](API-Reference-parrot.handlers.agent_voice).

## Alias `VoiceOptionError`

Re-exported from [`parrot.handlers.agent_voice.VoiceOptionError`](API-Reference-parrot.handlers.agent_voice).

## Alias `VoiceWSContext`

Re-exported from [`parrot.handlers.voice_ws.VoiceWSContext`](API-Reference-parrot.handlers.voice_ws).

## Alias `resolve_tts_config`

Re-exported from [`parrot.handlers.agent_speak.resolve_tts_config`](API-Reference-parrot.handlers.agent_speak).

## Alias `split_speech_segments`

Re-exported from [`parrot.handlers.agent_speak.split_speech_segments`](API-Reference-parrot.handlers.agent_speak).

## Alias `synthesize_segments`

Re-exported from [`parrot.handlers.agent_speak.synthesize_segments`](API-Reference-parrot.handlers.agent_speak).
