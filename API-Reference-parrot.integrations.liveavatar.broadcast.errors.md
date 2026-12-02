# parrot.integrations.liveavatar.broadcast.errors

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/broadcast/errors.py)

Typed broadcast errors (FEAT-537 — Module 2).

Every error carries an optional **sanitized** :class:`BroadcastReason` — the
only failure string that may cross the API boundary — plus the HTTP status the
spec §2 API table assigns to it, so the transport layer never has to re-derive
the mapping from an exception's message.

Authorization failures (:class:`NotModerator`, :class:`NotSpeaker`) carry no
public reason at all: they map to a bare ``403`` and must not tell the caller
who the moderator or speaker actually is.

## Class `BroadcastError`

Base class for every broadcast-registry failure.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `Optional[BroadcastReason]` | `None` | Sanitized public reason code.  Falls back to the subclass's :attr:`default_reason`; may legitimately be ``None`` for pure authorization failures. |
| `message` | `Optional[str]` | `None` | Optional operator-facing detail.  Never returned to a client verbatim — the client sees :attr:`reason` and :attr:`status`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_reason` | `Optional[BroadcastReason]` |  |
| `status` | `int` | HTTP status this error maps to (spec §2 API table). |
| `reason` | `Optional[BroadcastReason]` | Sanitized public reason code, or ``None``. |

## Class `BroadcastTerminal`

The broadcast has ended or failed and cannot be rejoined (HTTP 410).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `status` | `int` |  |

## Class `FloorNotGranted`

The participant does not hold the speaking floor (HTTP 403).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_reason` | `Optional[BroadcastReason]` |  |
| `status` | `int` |  |

## Class `IdentityTombstoned`

A departed browser's LiveKit identity is still tombstoned (HTTP 409).

Spec §2: an explicit leave keeps an identity tombstone through token
validity and retains the reservation until reuse cannot over-admit the
room.  Re-entry with the same identity is refused; the browser must obtain
a fresh lease and a fresh identity.

Publicly indistinguishable from :class:`ViewerLimitReached` on purpose —
both mean "no seat is available to you right now" and neither reveals who
else is in the room.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_reason` | `Optional[BroadcastReason]` |  |
| `status` | `int` |  |

## Class `NotModerator`

The caller is not the current moderator (HTTP 403, no public reason).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `status` | `int` |  |

## Class `NotOwner`

The caller's producer-ownership lease is expired or was fenced.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_reason` | `Optional[BroadcastReason]` |  |
| `status` | `int` |  |

## Class `NotSpeaker`

The caller is not the current speaker (HTTP 403, no public reason).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `status` | `int` |  |

## Class `SpeakerConnectionExists`

A different microphone socket is already bound to the floor (HTTP 409).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_reason` | `Optional[BroadcastReason]` |  |
| `status` | `int` |  |

## Class `StaleFloorEpoch`

Input or a barrier acknowledgement arrived for a superseded floor epoch.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_reason` | `Optional[BroadcastReason]` |  |
| `status` | `int` |  |

## Class `StaleVersion`

A compare-and-set moderator control lost the race (HTTP 409).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_reason` | `Optional[BroadcastReason]` |  |
| `status` | `int` |  |

## Class `ViewerLimitReached`

All :data:`~.models.MAX_VIEWERS` seats are reserved (HTTP 409).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_reason` | `Optional[BroadcastReason]` |  |
| `status` | `int` |  |
