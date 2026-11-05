# parrot_formdesigner.api.audio_ws

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/parrot-formdesigner/src/parrot_formdesigner/api/audio_ws.py)

AudioFormWSHandler — WebSocket adapter for interactive audio form sessions.

Thin I/O adapter over the pure :class:`~parrot_formdesigner.audio.engine.AudioFormSession`
state machine: it authenticates the connection, decodes JSON/binary frames into
engine events, performs every I/O request the engine returns (TTS, STT, blob
storage, re-planning, plausibility, snapshots, submission), feeds the results
back as events and encodes the wire messages (v1 shapes preserved, v2 adds
``audio_segment`` headers followed by a binary frame).

WebSocket protocol (see spec §2 for full message definitions):
- Client sends JSON messages with a "type" field.
- Binary frames are treated as audio data for STT transcription.
- Server responds with JSON messages.

Authentication: JWT token extracted from Sec-WebSocket-Protocol header or
from the first "auth" type message. Unauthenticated connections receive an
error and are closed.

Added by FEAT-224 (FormDesigner Audio Renderer); rewritten by FEAT-649.

## Alias `AbstractBlobStorage`

Re-exported from [`parrot_formdesigner.services.blob_storage.AbstractBlobStorage`](ref:parrot_formdesigner.services.blob_storage).

## Alias `AnswerAccepted`

Re-exported from [`parrot_formdesigner.audio.events.AnswerAccepted`](ref:parrot_formdesigner.audio.events).

## Alias `AnswerCleared`

Re-exported from [`parrot_formdesigner.audio.events.AnswerCleared`](ref:parrot_formdesigner.audio.events).

## Alias `AnswerPlausibilityChecker`

Re-exported from [`parrot_formdesigner.services.plausibility.AnswerPlausibilityChecker`](ref:parrot_formdesigner.services.plausibility).

## Alias `AnswersReady`

Re-exported from [`parrot_formdesigner.audio.events.AnswersReady`](ref:parrot_formdesigner.audio.events).

## Alias `AudioFormManifest`

Re-exported from [`parrot_formdesigner.audio.models.AudioFormManifest`](ref:parrot_formdesigner.audio.models).

## Alias `AudioFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.audio.AudioFormRenderer`](ref:parrot_formdesigner.renderers.audio).

## Alias `AudioFormSession`

Re-exported from [`parrot_formdesigner.audio.engine.AudioFormSession`](ref:parrot_formdesigner.audio.engine).

## Class `AudioFormWSHandler`

WebSocket adapter for interactive audio form sessions.

One engine (:class:`AudioFormSession`) per connection; this class performs
all I/O the engine requests:
- JWT authentication via Sec-WebSocket-Protocol header or first message.
- start_session: loads the FormSchema (URL tenant), builds the manifest and engine.
- text/binary frames are decoded into engine events; STT, TTS, blob storage,
  re-planning, plausibility, autosave snapshots and submission are performed here.
- Submission always goes through :class:`SubmissionPipeline` (sinks, events, forwarder).

Example::

    handler = AudioFormWSHandler(
        registry=registry,
        synthesizer=synthesizer,
        transcriber=transcriber,
        validator=FormValidator(),
        token_validator=TokenValidator(secret_key=SECRET),
    )
    # Register route: app.router.add_get(
    #   "/api/v1/{tenant}/forms/{form_uid}/audio/ws",
    #   handler.handle_websocket
    # )

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `'FormRegistry'` |  | FormRegistry to look up forms by ID. |
| `synthesizer` | `Optional['VoiceSynthesizer']` |  | VoiceSynthesizer for TTS question audio. |
| `transcriber` | `Optional['AbstractTranscriberBackend']` |  | STT backend for audio answers. |
| `validator` | `'FormValidator'` |  | FormValidator used by the lazily built submission pipeline. |
| `token_validator` | `Optional['TokenValidator']` | `None` | TokenValidator for JWT authentication. |
| `submission_storage` | `Optional['FormSubmissionStorage']` | `None` | Storage backend for the lazily built submission pipeline. |
| `pipeline` | `Optional[SubmissionPipeline]` | `None` | Shared SubmissionPipeline (``app["submission_pipeline"]``); built lazily when omitted. |
| `blob_storage` | `Optional['AbstractBlobStorage']` | `None` | Optional blob storage for spoken-answer recordings. |
| `session_store` | `Optional['AudioSessionStore']` | `None` | Optional AudioSessionStore for autosave/resume snapshots. |
| `llm_client_getter` | `Optional[Callable[[], Optional['AbstractClient']]]` | `None` | Callable returning the LLM client used for per-form plausibility checks. |
| `max_msg_size` | `int` | `10 * 1024 * 1024` |  |
| `auto_synthesize` | `bool` | `False` | When True and no explicit ``synthesizer`` is injected, the handler synthesizes TTS via the SuperTonic-first fallback helper (SuperTonic → Google → text-only). Defaults to False so callers that pass no synthesizer get a silent (text-only) session unless they opt in. Wired on by ``setup_form_api`` when audio is intended (FEAT-236 TASK-1542). |

### Method `AudioFormWSHandler.handle_websocket`

Handle an incoming WebSocket connection for an audio form session.

`handle_websocket(request: web.Request) -> web.WebSocketResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | Incoming aiohttp request. Expected path params: ``{form_uid}``. |

Returns: `web.WebSocketResponse` — Completed WebSocketResponse.

### Method `AudioFormWSHandler.close_tts_backends`

Close every shared auto-mode backend (app cleanup).

`close_tts_backends() -> None`

## Alias `AudioQuestion`

Re-exported from [`parrot_formdesigner.audio.models.AudioQuestion`](ref:parrot_formdesigner.audio.models).

## Alias `AudioReceived`

Re-exported from [`parrot_formdesigner.audio.events.AudioReceived`](ref:parrot_formdesigner.audio.events).

## Alias `AudioSegment`

Re-exported from [`parrot_formdesigner.audio.events.AudioSegment`](ref:parrot_formdesigner.audio.events).

## Alias `AudioSegmentCache`

Re-exported from [`parrot_formdesigner.audio.segments.AudioSegmentCache`](ref:parrot_formdesigner.audio.segments).

## Alias `AudioSessionConfig`

Re-exported from [`parrot_formdesigner.audio.models.AudioSessionConfig`](ref:parrot_formdesigner.audio.models).

## Alias `AudioSessionState`

Re-exported from [`parrot_formdesigner.audio.models.AudioSessionState`](ref:parrot_formdesigner.audio.models).

## Alias `AudioSessionStore`

Re-exported from [`parrot_formdesigner.audio.session_store.AudioSessionStore`](ref:parrot_formdesigner.audio.session_store).

## Alias `AudioSnapshot`

Re-exported from [`parrot_formdesigner.audio.session_store.AudioSnapshot`](ref:parrot_formdesigner.audio.session_store).

## Alias `AuthContext`

Re-exported from [`parrot_formdesigner.services.auth_context.AuthContext`](ref:parrot_formdesigner.services.auth_context).

## Alias `BlobStored`

Re-exported from [`parrot_formdesigner.audio.events.BlobStored`](ref:parrot_formdesigner.audio.events).

## Alias `DeleteBlob`

Re-exported from [`parrot_formdesigner.audio.events.DeleteBlob`](ref:parrot_formdesigner.audio.events).

## Alias `Error`

Re-exported from [`parrot_formdesigner.audio.events.Error`](ref:parrot_formdesigner.audio.events).

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](ref:parrot_formdesigner.core.types).

## Alias `FormComplete`

Re-exported from [`parrot_formdesigner.audio.events.FormComplete`](ref:parrot_formdesigner.audio.events).

## Alias `FormRegistry`

Re-exported from [`parrot_formdesigner.services.registry.FormRegistry`](ref:parrot_formdesigner.services.registry).

## Alias `FormSchema`

Re-exported from [`parrot_formdesigner.core.schema.FormSchema`](ref:parrot_formdesigner.core.schema).

## Alias `FormSubmissionStorage`

Re-exported from [`parrot_formdesigner.services.submissions.FormSubmissionStorage`](ref:parrot_formdesigner.services.submissions).

## Alias `FormValidator`

Re-exported from [`parrot_formdesigner.services.validators.FormValidator`](ref:parrot_formdesigner.services.validators).

## Alias `IOFailed`

Re-exported from [`parrot_formdesigner.audio.events.IOFailed`](ref:parrot_formdesigner.audio.events).

## Alias `ImplausibleSubmission`

Re-exported from [`parrot_formdesigner.services.submission_pipeline.ImplausibleSubmission`](ref:parrot_formdesigner.services.submission_pipeline).

## Alias `InboundEvent`

Re-exported from [`parrot_formdesigner.audio.events.InboundEvent`](ref:parrot_formdesigner.audio.events).

## Alias `LLMValidationConfig`

Re-exported from [`parrot_formdesigner.core.llm_validation.LLMValidationConfig`](ref:parrot_formdesigner.core.llm_validation).

## Alias `LLMValueRefiner`

Re-exported from [`parrot_formdesigner.audio.value_refiner.LLMValueRefiner`](ref:parrot_formdesigner.audio.value_refiner).

## Alias `Narrator`

Re-exported from [`parrot_formdesigner.audio.narration.engine.Narrator`](ref:parrot_formdesigner.audio.narration.engine).

## Alias `Outbound`

Re-exported from [`parrot_formdesigner.audio.events.Outbound`](ref:parrot_formdesigner.audio.events).

## Alias `Phase`

Re-exported from [`parrot_formdesigner.audio.models.Phase`](ref:parrot_formdesigner.audio.models).

## Alias `PlanReady`

Re-exported from [`parrot_formdesigner.audio.events.PlanReady`](ref:parrot_formdesigner.audio.events).

## Alias `PlausibilityBlocked`

Re-exported from [`parrot_formdesigner.services.plausibility.PlausibilityBlocked`](ref:parrot_formdesigner.services.plausibility).

## Alias `PlausibilityDone`

Re-exported from [`parrot_formdesigner.audio.events.PlausibilityDone`](ref:parrot_formdesigner.audio.events).

## Alias `PlausibilityReport`

Re-exported from [`parrot_formdesigner.core.llm_validation.PlausibilityReport`](ref:parrot_formdesigner.core.llm_validation).

## Alias `Question`

Re-exported from [`parrot_formdesigner.audio.events.Question`](ref:parrot_formdesigner.audio.events).

## Alias `RefineValue`

Re-exported from [`parrot_formdesigner.audio.events.RefineValue`](ref:parrot_formdesigner.audio.events).

## Alias `Replan`

Re-exported from [`parrot_formdesigner.audio.events.Replan`](ref:parrot_formdesigner.audio.events).

## Alias `ResumeUnavailable`

Re-exported from [`parrot_formdesigner.audio.session_store.ResumeUnavailable`](ref:parrot_formdesigner.audio.session_store).

## Alias `RunPlausibility`

Re-exported from [`parrot_formdesigner.audio.events.RunPlausibility`](ref:parrot_formdesigner.audio.events).

## Alias `SaveSnapshot`

Re-exported from [`parrot_formdesigner.audio.events.SaveSnapshot`](ref:parrot_formdesigner.audio.events).

## Alias `SessionEnded`

Re-exported from [`parrot_formdesigner.audio.events.SessionEnded`](ref:parrot_formdesigner.audio.events).

## Alias `SnapshotConflict`

Re-exported from [`parrot_formdesigner.audio.session_store.SnapshotConflict`](ref:parrot_formdesigner.audio.session_store).

## Alias `StartSession`

Re-exported from [`parrot_formdesigner.audio.events.StartSession`](ref:parrot_formdesigner.audio.events).

## Alias `StoreBlob`

Re-exported from [`parrot_formdesigner.audio.events.StoreBlob`](ref:parrot_formdesigner.audio.events).

## Alias `SubmissionPipeline`

Re-exported from [`parrot_formdesigner.services.submission_pipeline.SubmissionPipeline`](ref:parrot_formdesigner.services.submission_pipeline).

## Alias `SubmissionRejected`

Re-exported from [`parrot_formdesigner.services.submission_pipeline.SubmissionRejected`](ref:parrot_formdesigner.services.submission_pipeline).

## Alias `Submit`

Re-exported from [`parrot_formdesigner.audio.events.Submit`](ref:parrot_formdesigner.audio.events).

## Alias `SubmitDone`

Re-exported from [`parrot_formdesigner.audio.events.SubmitDone`](ref:parrot_formdesigner.audio.events).

## Alias `Synthesize`

Re-exported from [`parrot_formdesigner.audio.events.Synthesize`](ref:parrot_formdesigner.audio.events).

## Attribute `TTS_UNAVAILABLE_COOLDOWN_S`

## Alias `Transcribe`

Re-exported from [`parrot_formdesigner.audio.events.Transcribe`](ref:parrot_formdesigner.audio.events).

## Alias `TranscriptReady`

Re-exported from [`parrot_formdesigner.audio.events.TranscriptReady`](ref:parrot_formdesigner.audio.events).

## Alias `UnknownMessageType`

Re-exported from [`parrot_formdesigner.audio.events.UnknownMessageType`](ref:parrot_formdesigner.audio.events).

## Alias `ValidationFailed`

Re-exported from [`parrot_formdesigner.services.submission_pipeline.ValidationFailed`](ref:parrot_formdesigner.services.submission_pipeline).

## Alias `ValueRefined`

Re-exported from [`parrot_formdesigner.audio.events.ValueRefined`](ref:parrot_formdesigner.audio.events).

## Alias `ValueRefiner`

Re-exported from [`parrot_formdesigner.audio.value_refiner.ValueRefiner`](ref:parrot_formdesigner.audio.value_refiner).

## Alias `VoiceMode`

Re-exported from [`parrot_formdesigner.audio.models.VoiceMode`](ref:parrot_formdesigner.audio.models).

## Alias `delete_recording`

Re-exported from [`parrot_formdesigner.audio.recordings.delete_recording`](ref:parrot_formdesigner.audio.recordings).

## Alias `is_io_request`

Re-exported from [`parrot_formdesigner.audio.events.is_io_request`](ref:parrot_formdesigner.audio.events).

## Alias `load_lexicon`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.load_lexicon`](ref:parrot_formdesigner.audio.narration.lexicon).

## Attribute `logger`

## Alias `parse_inbound`

Re-exported from [`parrot_formdesigner.audio.events.parse_inbound`](ref:parrot_formdesigner.audio.events).

## Alias `resolve_voice_config`

Re-exported from [`parrot_formdesigner.core.voice.resolve_voice_config`](ref:parrot_formdesigner.core.voice).

## Alias `store_recording`

Re-exported from [`parrot_formdesigner.audio.recordings.store_recording`](ref:parrot_formdesigner.audio.recordings).

## Alias `synthesize_with_fallback`

Re-exported from [`parrot_formdesigner.renderers.audio.synthesize_with_fallback`](ref:parrot_formdesigner.renderers.audio).

## Alias `unwrap_voice`

Re-exported from [`parrot_formdesigner.core.voice_answer.unwrap_voice`](ref:parrot_formdesigner.core.voice_answer).

## Alias `wire_report`

Re-exported from [`parrot_formdesigner.core.llm_validation.wire_report`](ref:parrot_formdesigner.core.llm_validation).
