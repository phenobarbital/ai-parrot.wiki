# parrot.handlers.agent_speak

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/agent_speak.py)

Text-to-speech narration for agents (FEAT-941): ``POST /api/v1/agents/speak/{agent_id}``.

Text is split into speakable sentences, then synthesized one sentence at a time. The response pairs each sentence
with its audio so narration UIs can display a synchronized subtitle. ``/ws/speak`` reuses these pure components.

## Alias `AgentAccessDenied`

Re-exported from [`parrot.auth.agent_guard.AgentAccessDenied`](API-Reference-parrot.auth.agent_guard).

## Class `AgentSpeak`

POST /api/v1/agents/speak/{agent_id} — narrate text with an agent voice.

### Method `AgentSpeak.post`

Return ``SpeakResponse`` as JSON.

`post() -> web.Response`

Returns: `web.Response`

## Attribute `MAX_PENDING_CHARS`

Type: `int`

## Attribute `MAX_SEGMENT_CHARS`

Type: `int`

## Attribute `MAX_SPEAK_CHARS`

Type: `int`

## Attribute `MIN_STREAM_SEGMENT_CHARS`

Type: `int`

## Class `SpeakRequest`

Body of POST /api/v1/agents/speak/{agent_id} and a /ws/speak ``speak`` frame.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `tts_backend` | `Optional[Literal['google', 'supertonic', 'polly']]` | `None` |  |
| `voice` | `Optional[str]` | `None` |  |
| `language` | `Optional[str]` | `None` |  |
| `audio_format` | `Optional[Literal['audio/wav', 'audio/mpeg', 'audio/ogg']]` | `None` |  |

## Class `SpeakResponse`

The full speakable text, the output format, and ordered segments.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `audio_format` | `str` |  |  |
| `segments` | `List[SpeechSegment]` |  |  |

## Class `SpeechSegment`

One narrated sentence: its subtitle and encoded audio.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `index` | `int` |  |  |
| `text` | `str` |  |  |
| `audio_base64` | `str` |  |  |
| `audio_format` | `str` |  |  |
| `duration_ms` | `Optional[int]` | `None` |  |

## Class `SpeechSegmenter`

Incremental, chunking-independent segmentation for text that arrives in chunks (FEAT-997 §2.2).

``feed`` buffers raw markdown and returns the segments that became final: everything up to a *safe* cut point
(the end of a blank line, or the whitespace after ``[.!?…]``, outside an open code fence, not on a pipe-table line
and with no open inline construct) goes through ``_speech_pieces`` and the greedy short-piece joiner. No count
packing. Past ``MAX_PENDING_CHARS`` with no safe cut point it force-cuts; that is the only case where
chunking-independence may not hold. Without a forced cut, any chunking of ``text`` followed by ``flush`` yields
exactly ``stream_speech_segments(text)``; every segment is at most ``MAX_SEGMENT_CHARS`` long.

Whether a position is a safe cut point depends only on the text before it, so the scanner is a resumable state
machine: each character is examined once and the cut points found do not depend on where chunks ended.

### Method `SpeechSegmenter.feed`

Append ``chunk`` and return the newly final segments (possibly empty).

`feed(chunk: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chunk` | `str` |  |  |

Returns: `List[str]`

### Method `SpeechSegmenter.flush`

Return the segments of the remaining buffer (held piece included) and reset.

`flush() -> List[str]`

Returns: `List[str]`

## Alias `TTSConfig`

Re-exported from [`parrot.voice.tts.models.TTSConfig`](API-Reference-parrot.voice.tts.models).

## Attribute `TTS_BACKENDS`

Type: `frozenset`

## Alias `VoiceBackendUnavailable`

Re-exported from [`parrot.handlers.agent_voice.VoiceBackendUnavailable`](API-Reference-parrot.handlers.agent_voice).

## Alias `VoiceOptionError`

Re-exported from [`parrot.handlers.agent_voice.VoiceOptionError`](API-Reference-parrot.handlers.agent_voice).

## Attribute `logger`

## Alias `markdown_to_plain`

Re-exported from [`parrot.outputs.formats.text.markdown_to_plain`](API-Reference-parrot.outputs.formats.text).

## Function `resolve_tts_config`

Resolve request and agent voice options into a TTS configuration.

Request options take priority over compatible agent defaults, then ``TTSConfig`` defaults. ``gemini`` and unknown
agent backends map to Google TTS. The agent's voice applies only to its own backend (a ``gemini`` voice is a
Google TTS voice). The accompanying flag indicates whether no request option overrode the agent.

`resolve_tts_config(request: SpeakRequest, agent: Any) -> Tuple['TTSConfig', bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `SpeakRequest` |  |  |
| `agent` | `Any` |  |  |

Returns: `Tuple['TTSConfig', bool]`

## Function `split_speech_segments`

Flatten markdown and split text into bounded, non-empty speech segments.

Sentence endings and blank lines start a new segment. Long segments split at their last whitespace before
``MAX_SEGMENT_CHARS``; a word longer than that limit is split at the limit itself. Pieces with no letter or digit
are dropped, and a text yielding more than ``_MAX_SEGMENTS`` pieces has neighbours packed up to the length limit.

`split_speech_segments(text: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `List[str]`

## Function `stream_speech_segments`

Reference segmentation of streamed mode: ``SpeechSegmenter().feed(text) + flush()``.

`stream_speech_segments(text: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `List[str]`

## Function `synthesize_segments`

Yield ordered speech segments sequentially, closing only ephemeral synthesizers.

`synthesize_segments(texts: Sequence[str], config: 'TTSConfig', *, shared: bool, language: Optional[str] = None) -> AsyncIterator[SpeechSegment]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `Sequence[str]` |  |  |
| `config` | `'TTSConfig'` |  |  |
| `shared` | `bool` |  |  |
| `language` | `Optional[str]` | `None` |  |

Returns: `AsyncIterator[SpeechSegment]`
