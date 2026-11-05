# parrot.voice.transcriber

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/voice/transcriber/__init__.py)

Shared Voice Transcription Module.

Provides voice transcription capabilities for all integrations
(MS Teams, Telegram, etc.) using pluggable backends.

Supported backends:
- FasterWhisper: Local GPU-accelerated transcription
- OpenAI Whisper: Cloud-based transcription via OpenAI API

Originally part of FEAT-008 (MS Teams Voice Note Support),
refactored to shared location for FEAT-039 (Telegram Voice Note Support).

## Alias `AbstractTranscriberBackend`

Re-exported from [`parrot.voice.transcriber.backend.AbstractTranscriberBackend`](ref:parrot.voice.transcriber.backend).

## Alias `FasterWhisperBackend`

Re-exported from [`parrot.voice.transcriber.faster_whisper_backend.FasterWhisperBackend`](ref:parrot.voice.transcriber.faster_whisper_backend).

## Alias `OpenAIWhisperBackend`

Re-exported from [`parrot.voice.transcriber.openai_backend.OpenAIWhisperBackend`](ref:parrot.voice.transcriber.openai_backend).

## Alias `TranscriberBackend`

Re-exported from [`parrot.voice.transcriber.models.TranscriberBackend`](ref:parrot.voice.transcriber.models).

## Alias `TranscriptionResult`

Re-exported from [`parrot.voice.transcriber.models.TranscriptionResult`](ref:parrot.voice.transcriber.models).

## Alias `VoiceTranscriber`

Re-exported from [`parrot.voice.transcriber.transcriber.VoiceTranscriber`](ref:parrot.voice.transcriber.transcriber).

## Alias `VoiceTranscriberConfig`

Re-exported from [`parrot.voice.transcriber.models.VoiceTranscriberConfig`](ref:parrot.voice.transcriber.models).
