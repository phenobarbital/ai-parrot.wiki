# parrot.handlers.agent_voice

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/agent_voice.py)

HTTP handler for voice agent interaction (FEAT-231).

``AgentVoiceTalk`` is a thin REST subclass of :class:`AgentTalk` that adds a
voice I/O adapter around the **unchanged** text dispatch:

    audio note  ──STT──▶  query: str  ──bot.ask()──▶  AIMessage
                                                          │
    audio + content  ◀──TTS──  AIMessage.response  ◀──────┘

It inherits agent resolution, PBAC, HITL, auth envelopes, session handling and
output negotiation from :class:`AgentTalk`, mirroring the existing
``InfographicTalk(AgentTalk)`` precedent, and overrides only the two voice
seams:

1. **Inbound (STT).** ``handle_upload`` is overridden: after the inherited
   multipart parse, an audio attachment (if present) is transcribed via a
   lazily-imported :class:`VoiceTranscriber` and the transcript is injected as
   ``data['query']`` so the inherited ``post()`` text path runs unchanged.
2. **Outbound (TTS).** ``post`` is overridden to wrap ``super().post()``: when
   the request carried voice input, ``AIMessage.response`` (str only) is
   synthesized via a lazily-imported :class:`VoiceSynthesizer` and
   ``audio_base64`` + ``audio_format`` are attached to the inherited JSON
   envelope. ``output`` / ``data`` / ``media`` stay in ``content`` and never
   pass through the synthesizer.

The voice stack (``parrot.voice.*``, shipped by ``ai-parrot-integrations``) is
imported **lazily inside the voice code path** so server boot never hard-requires
the satellite distribution. TTS failures degrade gracefully to text-only.

Added by FEAT-231 (AgentTalk Voice Support).

## Alias `AgentTalk`

Re-exported from [`parrot.handlers.agent.AgentTalk`](API-Reference-parrot.handlers.agent).

## Class `AgentTranscribeOnly`

Transcribe-only endpoint for Mode B internal STT (FEAT-249 TASK-1608).

Exposes ``POST /api/v1/agents/transcribe/{agent_id}`` — accepts a multipart
audio upload, runs STT via :class:`VoiceTranscriber`, and returns
``{"text": "<transcript>"}`` without invoking the agent.

This allows a frontend to obtain a transcript from ai-parrot's internal STT
instead of relying on the LiveAvatar data-channel ``user.transcription``
events.  LiveAvatar STT remains the *documented default*; internal STT is
opt-in via this endpoint.

### Method `AgentTranscribeOnly.post`

Handle POST: parse multipart, transcribe audio, return transcript.

`post() -> web.Response`

Returns: `web.Response`

## Class `AgentVoiceTalk`

Voice-capable REST handler: audio → STT → text agent → TTS → audio.

Endpoint: ``POST /api/v1/agents/voice/{agent_id}``

Inherits everything from :class:`AgentTalk` (agent resolution, PBAC, HITL,
auth envelopes, session and output negotiation) and overrides only the two
voice seams (``handle_upload`` inbound, ``post`` outbound). The text path
(``AgentTalk.post``) is reused unchanged.

### Method `AgentVoiceTalk.post_init`

Initialise the logger and per-request voice state.

`post_init(*args, **kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `AgentVoiceTalk.handle_upload`

Override the inherited multipart parse to transcribe voice input.

Calls the inherited ``handle_upload`` to parse the multipart body, then
— if an audio attachment is present and no explicit ``query`` was sent
— transcribes it and injects the transcript as ``data['query']`` so the
inherited ``post()`` text dispatch runs unchanged. The consumed audio
attachment is removed from the attachment map and its tempfile is always
unlinked.

`handle_upload(*args, **kwargs) -> Tuple[Dict[str, Any], dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[Dict[str, Any], dict]` — ``(attachments, data)`` with ``data['query']`` populated from the transcript when an audio note was supplied.

### Method `AgentVoiceTalk.post`

Run the inherited text dispatch, then attach synthesized audio.

Delegates the entire request to ``AgentTalk.post`` (which calls our
overridden ``handle_upload`` for STT injection), then — only when the
request carried voice input — synthesizes ``AIMessage.response`` and
attaches ``audio_base64`` + ``audio_format`` to the JSON envelope.

When ``_avatar_mode`` is True the opt-in hook from TASK-008 is
consulted; if avatar mode is enabled for the tenant, the avatar
session is expected to have been pre-started via the
``/api/v1/agents/avatar/{agent_id}/start`` endpoint.  The reply is
spoken through that session by the inherited ``AgentTalk.post`` path
(``_speak_text_to_avatar`` for the non-stream reply, or
``_handle_stream_response`` per-sentence when streaming).

`post() -> web.Response`

Returns: `web.Response` — The inherited response, augmented with audio when applicable.

## Attribute `DEFAULT_GEMINI_STT_MODEL`

Type: `str`

## Attribute `GEMINI_STT_MODELS`

Type: `frozenset`

## Class `STTOptions`

Validated speech-to-text options shared by the HTTP and WebSocket transcribers.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `Optional[str]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `language` | `Optional[str]` | `None` |  |

## Class `VoiceBackendUnavailable`

The selected backend is not installed or not configured (HTTP 503 / WS ``STT_UNAVAILABLE``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `message` |  | Client-safe description, authored by this module. |

## Class `VoiceOptionError`

A client-supplied voice option is invalid (HTTP 400 / WS error ``BAD_REQUEST``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `str` |  |  |
| `message` | `str` |  |  |
| `valid` | `Sequence[str]` | `()` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `message` |  | Client-safe description, authored by this module. |
| `field` |  | The offending option (``stt_backend``, ``stt_model``, ``language``, ``tts_backend``, ``voice``…). |
| `valid` |  | Sorted accepted values when the option is an enumeration, else an empty tuple. |

## Alias `VoiceTranscriberConfig`

Re-exported from [`parrot.voice.transcriber.models.VoiceTranscriberConfig`](API-Reference-parrot.voice.transcriber.models).

## Function `build_transcriber_config`

Build the ``VoiceTranscriberConfig`` (backend, model, OpenAI key for ``openai_whisper``).

`build_transcriber_config(options: STTOptions) -> 'VoiceTranscriberConfig'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `options` | `STTOptions` |  |  |

Returns: `'VoiceTranscriberConfig'`

Raises:

- `VoiceBackendUnavailable` — ``openai_whisper`` without ``OPENAI_API_KEY``.
- `ImportError` — the voice stack is not installed.

## Function `resolve_stt_options`

Validate STT options at the trust boundary (see spec §3 Module 1 for the full contract).

`resolve_stt_options(stt_backend: Optional[str], stt_model: Optional[str], language: Optional[str]) -> STTOptions`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stt_backend` | `Optional[str]` |  |  |
| `stt_model` | `Optional[str]` |  |  |
| `language` | `Optional[str]` |  |  |

Returns: `STTOptions`

Raises:

- `VoiceOptionError` — unknown backend (``valid`` = backend values + aliases), unknown model (``valid`` =
models), ``stt_model`` with a non-gemini or absent backend, invalid language, non-string value.
- `ImportError` — the voice stack is not installed.

## Alias `with_request_caller`

Re-exported from [`parrot.handlers.caller_context.with_request_caller`](API-Reference-parrot.handlers.caller_context).
