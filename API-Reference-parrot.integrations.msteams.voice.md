# parrot.integrations.msteams.voice

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/voice/__init__.py)

MS Teams Voice Module.

Provides voice transcription capabilities for MS Teams integration,
enabling agents to process voice note attachments from users.

Part of FEAT-008: MS Teams Voice Note Support.

Note: The core transcription infrastructure has been refactored to
`parrot.voice.transcriber` (FEAT-039) for sharing across integrations.
This module re-exports those symbols for backward compatibility and
keeps only MS Teams-specific components (AudioAttachment).

## Alias `AbstractTranscriberBackend`

Re-exported from [`parrot.voice.transcriber.AbstractTranscriberBackend`](API-Reference-parrot.voice.transcriber).

## Alias `AudioAttachment`

Re-exported from [`parrot.integrations.msteams.voice.models.AudioAttachment`](API-Reference-parrot.integrations.msteams.voice.models).

## Alias `FasterWhisperBackend`

Re-exported from [`parrot.voice.transcriber.FasterWhisperBackend`](API-Reference-parrot.voice.transcriber).

## Alias `OpenAIWhisperBackend`

Re-exported from [`parrot.voice.transcriber.OpenAIWhisperBackend`](API-Reference-parrot.voice.transcriber).

## Alias `TranscriberBackend`

Re-exported from [`parrot.voice.transcriber.TranscriberBackend`](API-Reference-parrot.voice.transcriber).

## Alias `TranscriptionResult`

Re-exported from [`parrot.voice.transcriber.TranscriptionResult`](API-Reference-parrot.voice.transcriber).

## Alias `VoiceTranscriber`

Re-exported from [`parrot.voice.transcriber.VoiceTranscriber`](API-Reference-parrot.voice.transcriber).

## Alias `VoiceTranscriberConfig`

Re-exported from [`parrot.voice.transcriber.VoiceTranscriberConfig`](API-Reference-parrot.voice.transcriber).
