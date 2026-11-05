# parrot.voice.tts

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-integrations/src/parrot/voice/tts/__init__.py)

TTS (Text-to-Speech) Module.

Provides text-to-speech synthesis capabilities for voice reply in
Telegram and other integrations.

Supported backends:
- Google TTS: Cloud-based synthesis via GoogleGenAIClient.generate_speech

Future backends (architecture ready, not yet implemented):
- ElevenLabs: reserved (raises ValueError)
- OpenAI TTS: reserved (raises ValueError)

Added by FEAT-213 (Telegram Voice Reply TTS Output).
Mirrors the structure of ``parrot.voice.transcriber`` for symmetry.

## Alias `AbstractTTSBackend`

Re-exported from [`parrot.voice.tts.backend.AbstractTTSBackend`](API-Reference-parrot.voice.tts.backend).

## Alias `AmazonPollyTTSBackend`

Re-exported from [`parrot.voice.tts.polly_backend.AmazonPollyTTSBackend`](API-Reference-parrot.voice.tts.polly_backend).

## Alias `GoogleTTSBackend`

Re-exported from [`parrot.voice.tts.google_backend.GoogleTTSBackend`](API-Reference-parrot.voice.tts.google_backend).

## Alias `SynthesisResult`

Re-exported from [`parrot.voice.tts.models.SynthesisResult`](API-Reference-parrot.voice.tts.models).

## Alias `TTSConfig`

Re-exported from [`parrot.voice.tts.models.TTSConfig`](API-Reference-parrot.voice.tts.models).

## Alias `VoiceSynthesizer`

Re-exported from [`parrot.voice.tts.synthesizer.VoiceSynthesizer`](API-Reference-parrot.voice.tts.synthesizer).

## Alias `close_shared_synthesizers`

Re-exported from [`parrot.voice.tts.synthesizer.close_shared_synthesizers`](API-Reference-parrot.voice.tts.synthesizer).

## Alias `get_shared_synthesizer`

Re-exported from [`parrot.voice.tts.synthesizer.get_shared_synthesizer`](API-Reference-parrot.voice.tts.synthesizer).
