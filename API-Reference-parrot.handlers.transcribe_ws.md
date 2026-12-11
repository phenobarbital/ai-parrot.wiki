# parrot.handlers.transcribe_ws

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/transcribe_ws.py)

``/ws/transcribe/{agent_id}`` — speech-to-text over a WebSocket (FEAT-941).

PCM16LE mono 16 kHz binary frames; the client's VAD closes each utterance with ``stop_recording``; one
``transcription`` frame per utterance, in arrival order. Transcription only — the agent is never called.

## Alias `AuthenticatedVoiceWS`

Re-exported from [`parrot.handlers.voice_ws.AuthenticatedVoiceWS`](API-Reference-parrot.handlers.voice_ws).

## Attribute `INPUT_SAMPLE_RATE`

Type: `int`

## Attribute `MIN_UTTERANCE_MS`

Type: `int`

## Alias `STTOptions`

Re-exported from [`parrot.handlers.agent_voice.STTOptions`](API-Reference-parrot.handlers.agent_voice).

## Class `TranscribeWSHandler`

GET /ws/transcribe/{agent_id} — transcription only; never calls the agent (protocol: spec §2).

### Method `TranscribeWSHandler.serve`

Message loop for the frames in spec §2.

`serve(ctx: VoiceWSContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `VoiceWSContext` |  | Authenticated connection context supplied by the shared voice WebSocket base. |

### Method `TranscribeWSHandler.pcm_to_wav`

Wrap PCM16LE mono in a WAV container (stdlib ``wave``).

`pcm_to_wav(pcm: bytes, sample_rate: int = INPUT_SAMPLE_RATE) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pcm` | `bytes` |  | Raw PCM16LE mono audio samples. |
| `sample_rate` | `int` | `INPUT_SAMPLE_RATE` | Samples per second in the supplied PCM stream. |

Returns: `bytes` — A complete WAV file encoded as bytes.

## Alias `VoiceBackendUnavailable`

Re-exported from [`parrot.handlers.agent_voice.VoiceBackendUnavailable`](API-Reference-parrot.handlers.agent_voice).

## Alias `VoiceOptionError`

Re-exported from [`parrot.handlers.agent_voice.VoiceOptionError`](API-Reference-parrot.handlers.agent_voice).

## Alias `VoiceWSContext`

Re-exported from [`parrot.handlers.voice_ws.VoiceWSContext`](API-Reference-parrot.handlers.voice_ws).

## Alias `build_transcriber_config`

Re-exported from [`parrot.handlers.agent_voice.build_transcriber_config`](API-Reference-parrot.handlers.agent_voice).

## Alias `resolve_stt_options`

Re-exported from [`parrot.handlers.agent_voice.resolve_stt_options`](API-Reference-parrot.handlers.agent_voice).
