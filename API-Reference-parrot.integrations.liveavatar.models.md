# parrot.integrations.liveavatar.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/models.py)

Pydantic data models for the LiveAvatar integration (FEAT-242, Phase A).

All secrets (``api_key``, ``avatar_id``) are required fields that the caller
injects from env vars — they are never defaulted in code.

## Class `AvatarSessionHandle`

Runtime handle for a LiveAvatar LITE session.

Carries all the state needed to manage an active avatar session (keep-alive,
stop, WS connection) without re-calling the API.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | ai-parrot session ID, shared with AgentChat. |
| `liveavatar_session_id` | `str` |  | LiveAvatar session ID returned by the API. |
| `session_token` | `str` |  | Bearer token for ``start_session``. |
| `ws_url` | `str` |  | Avatar media-server WebSocket URL (server-side only). |
| `tenant_id` | `Optional[str]` | `None` | Optional tenant identifier for per-tenant opt-in gating. |
| `agent_name` | `str` |  | Logical agent name (used for LiveKit room identity). |

## Class `FullModeConfig`

FULL mode configuration (extends LITE config with voice/language fields).

LiveAvatar FULL mode lets the avatar manage its own STT, TTS, and lip-sync.
The ai-parrot backend only mints the session (restricted mode — no
``llm_configuration_id``, no ``context_id``) and calls ``avatar.speak_text``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `voice_id` | `Optional[str]` | Optional voice ID for the avatar persona.  When ``None`` the avatar uses its default voice. |
| `language` | `str` | BCP-47 language tag for the avatar (default ``"en"``). |
| `interactivity_type` | `Literal['CONVERSATIONAL', 'PUSH_TO_TALK']` | Session interactivity mode — either ``"CONVERSATIONAL"`` (default) or ``"PUSH_TO_TALK"``. |

## Class `FullModeSessionHandle`

Runtime handle for a LiveAvatar FULL mode session.

Extends :class:`AvatarSessionHandle` with the LiveKit room credentials
returned by the FULL mode ``/start`` response.

NOTE: ``ws_url`` is inherited from :class:`AvatarSessionHandle` but is
unused in FULL mode (LITE-only).  It is always empty in FULL mode sessions —
this is harmless but callers should not rely on it.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `livekit_url` | `str` | LiveKit WebSocket URL for the browser to connect to the avatar-managed room.  Safe to return to the client. |
| `livekit_client_token` | `str` | Subscribe-only browser JWT for the LiveKit room. Safe to return to the client. |

## Class `LiveAvatarConfig`

Configuration for the LiveAvatar LITE API.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `str` |  | LiveAvatar API key (env: LIVEAVATAR_API_KEY). |
| `avatar_id` | `str` |  | Avatar identifier (env: LIVEAVATAR_AVATAR_ID). |
| `base_url` | `str` | `'https://api.liveavatar.com'` | Base URL for the LiveAvatar REST API. |
| `is_sandbox` | `bool` | `True` | Use the sandbox environment (default True). |
| `max_session_duration` | `Optional[int]` | `None` | Optional maximum session duration in seconds, sent to ``create_session_token`` as a safety net. |
| `quality` | `Optional[str]` | `None` | LITE video_settings.quality enum value.  # TODO Q-video-settings |
| `encoding` | `Optional[str]` | `None` | LITE video_settings.encoding enum value.  # TODO Q-video-settings |

## Class `LiveKitRoomTokens`

Viewer and agent JWT tokens for a LiveKit Cloud room.

IMPORTANT: ``agent_token`` is server-side only. It must never be returned
in any client-facing HTTP response — the frontend receives only
``client_token``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `livekit_url` | `str` |  | LiveKit Cloud WebSocket URL (wss://<project>.livekit.cloud). |
| `room` | `str` |  | Room name. |
| `client_token` | `str` |  | Browser-viewer JWT (subscribe-only grants). |
| `agent_token` | `str` |  | Avatar-participant JWT (publish grants, server-side only). |

## Class `StructuredOutputMessage`

Output-bridge contract for structured ai-parrot outputs (FEAT-249, relocated).

Structured outputs (charts, data, canvas updates, tool calls) produced
during a voice or chat turn are published to the AgentChat UI WebSocket
channel keyed by :attr:`session_id` — the same conversation the avatar is
speaking.

Originally lived in ``livekit_agent/models.py``; relocated here (§3.4) so
Mode A/B/C structured-output delivery survives the Phase C deletion.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  | Output kind, e.g. ``"chart"`` \| ``"data"`` \| ``"canvas"`` \| ``"tool_call"``. |
| `session_id` | `str` |  | Conversation id used as the WebSocket channel key. |
| `payload` | `Dict[str, Any]` |  | Arbitrary structured payload the AgentChat UI renders. |
| `turn_id` | `Optional[str]` | `None` | Optional identifier of the turn that produced the output. |
