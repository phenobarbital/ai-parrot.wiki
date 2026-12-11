# parrot.integrations.msteams.proactive

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/proactive.py)

Proactive 1:1 bootstrap and Redis-backed conversation-reference cache.

This module is the net-new core of the Teams HITL channel (spec §3 Module 3).
It implements two capabilities that do not exist anywhere else in the repo:

1. **ConversationReferenceStore** — Redis-backed cache for
   ``ConversationReference`` objects keyed by recipient email
   (``hitl:teams:convref:{email}``).  Long TTL (~30 days) refreshed on
   every inbound activity so frequently-contacted users never see a cold
   bootstrap again.

2. **SentActivityStore** — Redis map
   ``hitl:teams:sent:{interaction_id}`` for the latest card and
   ``hitl:teams:sent:{interaction_id}:{delivery_id}`` for each delivery.
   Records contain ``{conversation_reference, activity_id, recipient}``
   plus the question when supplied. Used by card updates and for
   cross-worker stateless delivery.

3. **ProactiveMessenger** — orchestrates the proactive 1:1:
   - *Warm path*: convref cached →
     ``adapter.continue_conversation(ref, callback, bot_app_id)``.
   - *Cold path*: no cache → ``adapter.create_conversation(...)`` to
     bootstrap the 1:1, capture the new ``ConversationReference``, post.
   Returns the posted ``activity_id`` (for the sent map) or raises
   ``ProactiveDeliveryError`` on failure.

OQ-2 resolution (botbuilder v4.17.1):
    ``CloudAdapter.continue_conversation(reference, callback, bot_app_id)``
    ``CloudAdapter.create_conversation(bot_app_id, callback,
        conversation_parameters, service_url=...)``
    ``ConversationParameters(is_group=False, bot=ChannelAccount(id=app_id),
        members=[ChannelAccount(id=aad_object_id)], tenant_id=tenant_id)``
    ``TurnContext.get_conversation_reference(activity)`` — static method.
    ``MicrosoftAppCredentials.trust_service_url(service_url)`` — before send.

Serialisation format: ``ConversationReference.serialize()`` → JSON string.
Deserialisation: ``ConversationReference.deserialize(json.loads(json_str))``.

## Class `ConversationReferenceStore`

Redis-backed store for Bot Framework ``ConversationReference`` objects.

Keys: ``hitl:teams:convref:{email}`` → JSON-serialised
``ConversationReference``.

The TTL is refreshed on every inbound activity (cache-on-contact, OQ-4)
and the ``service_url`` is updated at the same time so proactive sends
always use a fresh, trusted URL.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  | An async Redis client (e.g. ``redis.asyncio.Redis``). |
| `ttl` | `int` | `_DEFAULT_CONVREF_TTL` | Cache TTL in seconds (default: 30 days). |

### Method `ConversationReferenceStore.get`

Return a cached ``ConversationReference``, or ``None`` on miss.

`get(email: str) -> Optional[ConversationReference]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `email` | `str` |  | Recipient email address. |

Returns: `Optional[ConversationReference]` — Deserialized ``ConversationReference`` or ``None``.

### Method `ConversationReferenceStore.set`

Store (or refresh) a ``ConversationReference``.

Also refreshes the TTL and optionally updates the ``service_url``
from the latest inbound activity (OQ-4).

`set(email: str, ref: ConversationReference, service_url: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `email` | `str` |  | Recipient email address. |
| `ref` | `ConversationReference` |  | The conversation reference to cache. |
| `service_url` | `Optional[str]` | `None` | Fresh service URL from the latest activity. |

### Method `ConversationReferenceStore.refresh`

Refresh TTL (and optionally service_url) for an existing entry.

Called on every inbound activity from the user (cache-on-contact).
Does nothing if no entry exists yet.

`refresh(email: str, service_url: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `email` | `str` |  | Recipient email address. |
| `service_url` | `Optional[str]` | `None` | Updated service URL from the incoming activity. |

## Class `ProactiveDeliveryError`

Raised when a proactive send fails fatally (cold-create + org-install).

The caller (``TeamsHumanChannel``) catches this and returns ``False``
per spec §5 (OQ-COLD fail-fast policy).

## Class `ProactiveMessenger`

Orchestrates proactive 1:1 messaging via the Bot Framework.

Two paths:
- **Warm**: a ``ConversationReference`` exists in the cache →
  ``adapter.continue_conversation(ref, callback, app_id)``
- **Cold**: no cache entry → ``adapter.create_conversation(...)`` to
  bootstrap the 1:1 (requires org-wide bot install, OQ-COLD), then
  captures and caches the new reference.

On any failure the messenger raises :class:`ProactiveDeliveryError`;
the caller (``TeamsHumanChannel``) catches it and returns ``False``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `Any` |  | A :class:`~.hitl_adapter.HitlCloudAdapter` instance. |
| `convref_store` | `ConversationReferenceStore` |  | The :class:`ConversationReferenceStore`. |
| `app_id` | `str` |  | The HITL bot's Microsoft App ID. |
| `tenant_id` | `str` |  | AAD tenant ID (for single-tenant create_conversation). |

### Method `ProactiveMessenger.send`

Send a proactive message in the recipient's 1:1 thread.

Attempts the warm path first.  Falls back to the cold path if no
``ConversationReference`` is cached.

The ``build_activity`` callback receives a live ``TurnContext`` and
must send the desired activity (e.g. an Adaptive Card), then return
the resulting ``activity.id`` string (or ``None`` if unavailable).

`send(recipient: ResolvedTeamsUser, build_activity: Callable[[TurnContext], Awaitable[Optional[str]]]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `recipient` | `ResolvedTeamsUser` |  | Resolved AAD user (aad_object_id + email + service_url). |
| `build_activity` | `Callable[[TurnContext], Awaitable[Optional[str]]]` |  | Async callable ``(TurnContext) -> Optional[str]`` that sends the activity and returns the ``activity_id``. |

Returns: `str` — The ``activity_id`` string of the sent message.

Raises:

- `` — class:`ProactiveDeliveryError`: On any delivery failure.

### Method `ProactiveMessenger.capture_reference`

Capture and cache a ``ConversationReference`` from an inbound activity.

Called on every inbound activity to refresh the cache (cache-on-contact,
OQ-4).  Also refreshes ``service_url``.

`capture_reference(activity: Activity, email: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `activity` | `Activity` |  | The inbound Bot Framework activity. |
| `email` | `str` |  | The sender's email (used as the cache key). |

## Alias `ResolvedTeamsUser`

Re-exported from [`parrot.integrations.msteams.graph.ResolvedTeamsUser`](API-Reference-parrot.integrations.msteams.graph).

## Class `SentActivityStore`

Redis-backed map of sent HITL activities.

Keys: ``hitl:teams:sent:{interaction_id}`` for the latest send and
``hitl:teams:sent:{interaction_id}:{delivery_id}`` for one delivery.
Values are JSON dicts containing ``conversation_reference``,
``activity_id``, ``recipient`` and, when supplied, ``question``.

Used by ``cancel_interaction`` to call ``update_activity`` on the
exact card that was sent, and by cross-worker deployments to look up
sent cards without local state.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  | An async Redis client. |
| `ttl` | `int` | `_DEFAULT_SENT_TTL` | Entry TTL in seconds (default: 7 days). |

### Method `SentActivityStore.set`

Store latest-send metadata and, when supplied, one delivery.

`set(interaction_id: str, conversation_reference: ConversationReference, activity_id: str, recipient: str, delivery_id: Optional[str] = None, question: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | The HITL interaction UUID. |
| `conversation_reference` | `ConversationReference` |  | The conversation reference used to send. |
| `activity_id` | `str` |  | The ``activity.id`` returned by the send call. |
| `recipient` | `str` |  | The recipient email address. |
| `delivery_id` | `Optional[str]` | `None` | Delivery attempt identifier for a recipient card. |
| `question` | `Optional[str]` | `None` | Original interaction question, when available. |

### Method `SentActivityStore.get`

Retrieve metadata for a delivery or the latest send.

`get(interaction_id: str, delivery_id: Optional[str] = None) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | The HITL interaction UUID. |
| `delivery_id` | `Optional[str]` | `None` | Delivery to retrieve. A missing delivery falls back to the latest-send record only when that record names no delivery (written before per-delivery storage). |

Returns: `Optional[Dict[str, Any]]` — Dict with keys ``conversation_reference`` (deserialized), ``activity_id``, ``recipient`` and optional ``question``; or ``None`` on miss.

### Method `SentActivityStore.delete`

Delete one delivery or the legacy latest-send entry.

`delete(interaction_id: str, delivery_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | The HITL interaction UUID. |
| `delivery_id` | `Optional[str]` | `None` | Delivery to delete. When omitted, delete only the legacy latest-send record. |
