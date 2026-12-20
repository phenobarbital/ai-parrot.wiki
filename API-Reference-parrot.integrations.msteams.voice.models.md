# parrot.integrations.msteams.voice.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/voice/models.py)

MS Teams Voice Data Models.

MS Teams-specific audio attachment model. Shared transcription models
(VoiceTranscriberConfig, TranscriptionResult, TranscriberBackend) have been
moved to `parrot.voice.transcriber.models` and are re-exported here
for backward compatibility.

Part of FEAT-008: MS Teams Voice Note Support.

## Class `AudioAttachment`

Parsed audio attachment from MS Teams.

Represents an audio file attachment that can be downloaded
and transcribed.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `content_url` | `str` |  | URL to download audio from MS Teams CDN |
| `content_type` | `str` |  | MIME type (e.g., 'audio/ogg', 'audio/mp4') |
| `name` | `Optional[str]` | `None` | Original filename |
| `size_bytes` | `Optional[int]` | `None` | File size in bytes |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_voice_note` | `bool` | Check if this is a supported audio format for voice notes. |
| `file_extension` | `str` | Get file extension from content type. |

## Alias `TranscriberBackend`

Re-exported from [`parrot.voice.transcriber.models.TranscriberBackend`](API-Reference-parrot.voice.transcriber.models).

## Alias `TranscriptionResult`

Re-exported from [`parrot.voice.transcriber.models.TranscriptionResult`](API-Reference-parrot.voice.transcriber.models).

## Alias `VoiceTranscriberConfig`

Re-exported from [`parrot.voice.transcriber.models.VoiceTranscriberConfig`](API-Reference-parrot.voice.transcriber.models).
