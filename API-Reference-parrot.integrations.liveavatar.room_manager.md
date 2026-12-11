# parrot.integrations.liveavatar.room_manager

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/room_manager.py)

LiveKit room manager — BYO Cloud tokens (FEAT-242 Phase A — Module 3).

Mints a LiveKit Cloud room plus client/agent JWT tokens using the
``livekit-api`` library.

``livekit-api`` is an optional dependency; a clear error is raised on import
if the package is not installed (install with the ``liveavatar`` extra).

## Attribute `DEFAULT_PUBLISHER_TOKEN_TTL_S`

Type: `int`

## Attribute `DEFAULT_VIEWER_TOKEN_TTL_S`

Type: `int`

## Class `LiveKitRoomManager`

Mint LiveKit Cloud room tokens for the BYO transport.

Creates two JWTs per room:
- ``client_token``: subscribe-only, safe to send to the browser viewer.
- ``agent_token``: publish + subscribe, kept server-side only (never
  serialised into client responses).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `Optional[str]` | `None` | LiveKit WebSocket URL (defaults to ``LIVEKIT_URL`` env). |
| `api_key` | `Optional[str]` | `None` | LiveKit API key (defaults to ``LIVEKIT_API_KEY`` env). |
| `api_secret` | `Optional[str]` | `None` | LiveKit API secret (defaults to ``LIVEKIT_API_SECRET`` env). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `url` | `str` |  |
| `http_url` | `str` | The HTTP(S) form of :attr:`url`, required by ``LiveKitAPI``.  The realtime SDK connects over ``ws(s)://`` but the server API is a plain HTTP service on the same host, so the scheme is rewritten rather than configured twice.  A non-``ws`` URL is passed through unchanged. |

### Method `LiveKitRoomManager.mint_room_tokens`

Mint viewer and agent JWT tokens for a LiveKit room.

The caller is responsible for keeping ``agent_token`` server-side.

`mint_room_tokens(room: str, identity: str) -> LiveKitRoomTokens`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room` | `str` |  | Room name (e.g. the ai-parrot ``session_id``). |
| `identity` | `str` |  | Viewer participant identity (used for the client token). |

Returns: `LiveKitRoomTokens` — class:`LiveKitRoomTokens` with ``client_token`` and ``agent_token`` populated.

Raises:

- `ImportError` — If ``livekit-api`` is not installed.

### Method `LiveKitRoomManager.mint_viewer_token`

Mint one browser's subscribe-only admission credential.

Every browser connection gets its **own** identity: reusing an identity
disconnects the previous participant in LiveKit, so a shared viewer
token would let one late joiner evict an existing viewer.  The grants
deliberately disable publishing *and* data publishing, and carry no
administrative rights, so possession of this token can never be
mistaken for permission to speak.

`mint_viewer_token(room: str, identity: str, *, ttl_s: int = DEFAULT_VIEWER_TOKEN_TTL_S) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room` | `str` |  | Allocated LiveKit room name. |
| `identity` | `str` |  | Unique per-browser participant identity. |
| `ttl_s` | `int` | `DEFAULT_VIEWER_TOKEN_TTL_S` | Admission-credential validity in seconds. |

Returns: `str` — A signed subscribe-only JWT.

Raises:

- `ImportError` — If ``livekit-api`` is not installed.

### Method `LiveKitRoomManager.mint_publisher_token`

Mint a server-side publisher token for a caller-chosen identity.

A broadcast needs **two distinct** publishers in one room — the avatar
participant and the direct audio publisher used after fallback — so
the identity is a required argument rather than the class's fixed
legacy :attr:`_AGENT_IDENTITY`.  Reusing ``avatar-agent`` for the direct
publisher would make the two evict each other (spec §6).

Never returned to a browser.

`mint_publisher_token(room: str, identity: str, *, ttl_s: int = DEFAULT_PUBLISHER_TOKEN_TTL_S, name: Optional[str] = None, can_publish_data: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room` | `str` |  | Allocated LiveKit room name. |
| `identity` | `str` |  | Publisher participant identity, e.g. ``avatar-<bid8>`` or ``direct-<bid8>``. |
| `ttl_s` | `int` | `DEFAULT_PUBLISHER_TOKEN_TTL_S` | Token validity in seconds. |
| `name` | `Optional[str]` | `None` | Optional display name for the participant. |
| `can_publish_data` | `bool` | `False` |  |

Returns: `str` — A signed publish-capable JWT.  Server-side only.

Raises:

- `ImportError` — If ``livekit-api`` is not installed.
- `ValueError` — If ``identity`` is the legacy fixed agent identity.

### Method `LiveKitRoomManager.create_room`

Create the room that will carry one broadcast.

``max_participants`` defaults to **12**, not 10: the ten-seat rule is a
*viewer* limit enforced by application reservations, and the room must
additionally hold the avatar publisher and the direct publisher
(spec §7).  Setting it to 10 here would lock out two real viewers.

`create_room(room: str, *, max_participants: int = 12, empty_timeout_s: int = 60) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room` | `str` |  | Room name to create. |
| `max_participants` | `int` | `12` | Hard room capacity — viewers plus both producers. |
| `empty_timeout_s` | `int` | `60` | Seconds LiveKit keeps an empty room alive. |

Raises:

- `ImportError` — If ``livekit-api`` is not installed.

### Method `LiveKitRoomManager.remove_participant`

Remove one participant from a room.

Used to evict an expired control participant **before** its application
seat is released, so an over-admitted joiner can never take a seat that
is still occupied in the room itself (spec §2).

`remove_participant(room: str, identity: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room` | `str` |  | Room name. |
| `identity` | `str` |  | Participant identity to remove. |

Raises:

- `ImportError` — If ``livekit-api`` is not installed.

### Method `LiveKitRoomManager.list_participant_identities`

Return the identities LiveKit currently reports for a room.

This is the authority used to reconcile application reservations
against real presence; on any uncertainty the caller must retain the
seat rather than over-admit.

`list_participant_identities(room: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room` | `str` |  | Room name. |

Returns: `List[str]` — Participant identities, publishers included.

Raises:

- `ImportError` — If ``livekit-api`` is not installed.

### Method `LiveKitRoomManager.delete_room`

Delete a room and disconnect everyone still in it.

`delete_room(room: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room` | `str` |  | Room name. |

Raises:

- `ImportError` — If ``livekit-api`` is not installed.

## Alias `LiveKitRoomTokens`

Re-exported from [`parrot.integrations.liveavatar.models.LiveKitRoomTokens`](API-Reference-parrot.integrations.liveavatar.models).
