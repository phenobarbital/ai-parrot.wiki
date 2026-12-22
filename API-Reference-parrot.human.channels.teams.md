# parrot.human.channels.teams

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/human/channels/teams.py)

Teams HITL Human Channel for AI-Parrot.

Implements the full :class:`~parrot.human.channels.base.HumanChannel` contract
for Microsoft Teams, enabling the Human-in-the-Loop engine to deliver
interactions (approvals, free-text questions, forms, polls, etc.) to
managers/humans via Teams private 1:1 chats.

The channel uses a dedicated HITL bot identity (separate from the
conversational MSTeamsAgentWrapper identity) and relies on:

- :class:`~parrot.integrations.msteams.graph.GraphClient` — email→AAD resolution.
- :class:`~parrot.integrations.msteams.proactive.ProactiveMessenger` — warm/cold
  proactive 1:1 bootstrap.
- :class:`~parrot.integrations.msteams.hitl_cards.TeamsCardRenderer` — per-
  InteractionType Adaptive Card rendering.
- Redis — ConversationReference + sent-activity maps.

See ``parrot/human/channels/telegram.py`` for the reference implementation
and ``sdd/specs/hitl-teams-channel.spec.md`` for the full spec.

## Alias `CancelCallback`

Re-exported from [`parrot.human.channels.base.CancelCallback`](API-Reference-parrot.human.channels.base).

## Alias `ChannelRegistry`

Re-exported from [`parrot.human.channels.ChannelRegistry`](API-Reference-parrot.human.channels).

## Alias `ConversationReferenceStore`

Re-exported from [`parrot.integrations.msteams.proactive.ConversationReferenceStore`](API-Reference-parrot.integrations.msteams.proactive).

## Alias `ESCALATE_OPTION_KEY`

Re-exported from [`parrot.human.channels.base.ESCALATE_OPTION_KEY`](API-Reference-parrot.human.channels.base).

## Alias `GraphClient`

Re-exported from [`parrot.integrations.msteams.graph.GraphClient`](API-Reference-parrot.integrations.msteams.graph).

## Alias `HitlAuditUnavailable`

Re-exported from [`parrot.human.journal.HitlAuditUnavailable`](API-Reference-parrot.human.journal).

## Alias `HitlCommentRequired`

Re-exported from [`parrot.human.models.HitlCommentRequired`](API-Reference-parrot.human.models).

## Alias `HumanChannel`

Re-exported from [`parrot.human.channels.base.HumanChannel`](API-Reference-parrot.human.channels.base).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanResponse`

Re-exported from [`parrot.human.models.HumanResponse`](API-Reference-parrot.human.models).

## Alias `InteractionResult`

Re-exported from [`parrot.human.models.InteractionResult`](API-Reference-parrot.human.models).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Alias `ProactiveDeliveryError`

Re-exported from [`parrot.integrations.msteams.proactive.ProactiveDeliveryError`](API-Reference-parrot.integrations.msteams.proactive).

## Alias `ProactiveMessenger`

Re-exported from [`parrot.integrations.msteams.proactive.ProactiveMessenger`](API-Reference-parrot.integrations.msteams.proactive).

## Alias `PromptState`

Re-exported from [`parrot.human.models.PromptState`](API-Reference-parrot.human.models).

## Alias `ResponseCallback`

Re-exported from [`parrot.human.channels.base.ResponseCallback`](API-Reference-parrot.human.channels.base).

## Alias `SentActivityStore`

Re-exported from [`parrot.integrations.msteams.proactive.SentActivityStore`](API-Reference-parrot.integrations.msteams.proactive).

## Alias `TeamsCardRenderer`

Re-exported from [`parrot.integrations.msteams.hitl_cards.TeamsCardRenderer`](API-Reference-parrot.integrations.msteams.hitl_cards).

## Class `TeamsHitlConfig`

Boot configuration for the shared HITL bot identity.

All credential fields must be supplied from navconfig / environment
variables.  Use ``${VAR_NAME}`` style substitution in your config
files — never hardcode secrets here.

When no Graph client id and secret are configured at all, the bot's own app registration is used
for Graph, so one registration holding ``User.Read.All`` is enough.

Per-agent override (OQ-9 / OQ-9-impl):
    A per-agent HITL identity is exposed via keyed channels on the
    ``HumanInteractionManager``.  Register it as a named entry instead
    of the default ``"teams"``::

        channel = TeamsHumanChannel(adapter, gc, redis, per_agent_config)
        manager.register_channel("teams:my-agent", channel)

    The agent's tier or HITL tool can then reference ``channel="teams:my-agent"``
    to select the dedicated identity.  The default shared identity remains
    at ``"teams"`` for all tiers that do not need a distinct bot appearance.
    Selection mechanism: keyed-channel pattern (simpler than BotConfig at
    construction, avoids deep construction-time coupling).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `app_id` | `str` |  | Microsoft App ID for the HITL bot (``MSTEAMS_HITL_APP_ID``). |
| `app_password` | `str` |  | Microsoft App Password (``MSTEAMS_HITL_APP_PASSWORD``). |
| `tenant_id` | `str` |  | AAD tenant ID (``MSTEAMS_HITL_TENANT_ID``, then the shared ``MSTEAMS_TENANT_ID``). |
| `graph_client_id` | `str` |  | Graph app registration client ID (``MSTEAMS_HITL_GRAPH_CLIENT_ID``, then ``MSTEAMS_GRAPH_CLIENT_ID``). |
| `graph_client_secret` | `str` |  | Graph app registration client secret (``MSTEAMS_HITL_GRAPH_CLIENT_SECRET``, then ``MSTEAMS_GRAPH_CLIENT_SECRET``). |
| `graph_tenant_id` | `str` |  | Tenant ID for the Graph app (``MSTEAMS_HITL_GRAPH_TENANT_ID``, then ``MSTEAMS_GRAPH_TENANT_ID``, then ``tenant_id``). |
| `redis_url` | `str` | `'redis://localhost:6379/0'` | Async Redis connection URL (``MSTEAMS_HITL_REDIS_URL``, then ``REDIS_URL``). |
| `route` | `str` | `'/api/teams-hitl/messages'` | Webhook route for the HITL bot (default: ``/api/teams-hitl/messages``). |
| `texts` | `Dict[str, str]` |  | Overrides for the HITL card and reply texts. |
| `convref_ttl` | `int` | `2592000` | ConversationReference cache TTL in seconds (default: 30 days). |
| `app_type` | `str` | `'MultiTenant'` | Bot app type, ``"MultiTenant"`` (default) or ``"SingleTenant"`` (``MSTEAMS_HITL_APP_TYPE``, case-insensitive). A single-tenant bot requires ``tenant_id``. |

## Class `TeamsHumanChannel`

Teams Human Channel for HITL interactions.

Delivers :class:`~parrot.human.models.HumanInteraction` objects to
Microsoft Teams users via proactive 1:1 Adaptive Card messages, and
captures card-submit responses back to the HITL engine.

Lifecycle::

    channel = TeamsHumanChannel(adapter, graph_client, redis, config)
    await channel.register_response_handler(manager.receive_response)
    await channel.start()          # registers webhook route on the app
    # … manager handles interactions …
    await channel.stop()

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `Any` |  | :class:`~.hitl_adapter.HitlCloudAdapter` for this HITL bot. |
| `graph_client` | `GraphClient` |  | :class:`~.graph.GraphClient` for email→AAD resolution. |
| `redis` | `Any` |  | Async Redis client for convref + sent-activity stores. |
| `config` | `Any` |  | :class:`~.teams_setup.TeamsHitlConfig` boot configuration. |
| `app` | `Optional[web.Application]` | `None` | Optional aiohttp ``web.Application``; required when :meth:`start` should register the webhook route. |

### Method `TeamsHumanChannel.start`

Register the inbound webhook route on the aiohttp app.

If no ``app`` was supplied at construction, this is a no-op;
the caller is responsible for registering the route manually via
:meth:`messages_handler`.

`start() -> None`

### Method `TeamsHumanChannel.stop`

Shut down the channel and release underlying resources.

Closes the :class:`~.graph.GraphClient` aiohttp session and the
Redis client (if the Redis client exposes a ``close`` or ``aclose``
method).

`stop() -> None`

### Method `TeamsHumanChannel.messages_handler`

aiohttp handler for ``POST /api/teams-hitl/messages``.

Processes incoming Bot Framework activities via the CloudAdapter,
authenticating the JWT and dispatching to :meth:`on_turn`.

`messages_handler(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | Incoming aiohttp request. |

Returns: `web.Response` — An aiohttp ``web.Response``: 400 for a body that is not JSON, 401 (one warning line, no traceback) when the adapter rejects the request before the turn starts, and 500 with the traceback when the turn itself fails.

### Method `TeamsHumanChannel.on_turn`

Bot Framework on_turn handler — inbound demux.

Inspects every incoming activity:
- Refreshes the ConversationReference cache (cache-on-contact, OQ-4).
- When ``activity.value`` contains ``hitl: True``, builds a
  :class:`~parrot.human.models.HumanResponse` and calls the stored
  response callback.
- ``respondent`` is always taken from the BF-validated
  ``activity.from_property.aad_object_id`` (never from the payload).

`on_turn(turn_context: TurnContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  | The current Bot Framework turn context. |

### Method `TeamsHumanChannel.send_interaction`

Send an HITL interaction card to a Teams user.

Steps:
1. Resolve ``recipient`` (email) → AAD user via GraphClient.
2. Render the Adaptive Card for the interaction type.
3. Send the card via ProactiveMessenger (warm or cold path).
4. Store the sent-activity metadata in Redis.

`send_interaction(interaction: HumanInteraction, recipient: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  | The pending human interaction. |
| `recipient` | `str` |  | Recipient email address (decision D4). |

Returns: `bool` — ``True`` on successful delivery, ``False`` on any failure.

### Method `TeamsHumanChannel.is_recipient_identity`

Match a recipient email to the AAD object ID of a submission.

`is_recipient_identity(recipient: str, respondent: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `recipient` | `str` |  | Email address the card was sent to. |
| `respondent` | `str` |  | Bot Framework validated AAD object ID. |

Returns: `bool` — ``True`` when Graph resolves the email to that object ID.

### Method `TeamsHumanChannel.send_notification`

Send a one-way notification to a Teams user (no reply expected).

Uses the same proactive 1:1 bootstrap as :meth:`send_interaction` (D2).

`send_notification(recipient: str, message: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `recipient` | `str` |  | Recipient email address. |
| `message` | `str` |  | Plain-text notification message. |

Returns: `bool` — ``True`` when Teams accepted the message, ``False`` otherwise.

### Method `TeamsHumanChannel.cancel_interaction`

Cancel/withdraw a pending interaction by updating its card to a disabled state.

Idempotent: if no sent-activity record exists (already cancelled or
never sent), returns ``False`` without raising.

`cancel_interaction(interaction_id: str, recipient: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | The HITL interaction UUID. |
| `recipient` | `str` |  | The recipient's email address. |

Returns: `bool` — ``True`` if the card was successfully updated, ``False`` otherwise.

### Method `TeamsHumanChannel.update_interaction`

Replace the card of one delivery with the resolved card for ``state``.

Returns False without sending when there is no sent record for the delivery, the record's
recipient differs from ``recipient``, its activity id is empty, or no conversation reference
is cached for ``recipient`` (never bootstraps a conversation). Deletes the per-delivery
record after a terminal state. Transport errors are logged and give False.

`update_interaction(interaction_id: str, recipient: str, *, delivery_id: Optional[str], state: PromptState, respondent: Optional[str] = None, decided_at: Optional[datetime] = None, comment: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | Interaction the prompt belongs to. |
| `recipient` | `str` |  | Address the prompt was dispatched to. |
| `delivery_id` | `Optional[str]` |  | The delivery attempt that produced the prompt, when known. |
| `state` | `PromptState` |  | What the prompt must now show. |
| `respondent` | `Optional[str]` | `None` | Display name (or id) of who decided, for terminal states. |
| `decided_at` | `Optional[datetime]` | `None` | When the state was reached (UTC). |
| `comment` | `Optional[str]` | `None` | The decider's reason, shown on decision-state cards (FEAT-996 AC19). |

Returns: `bool` — ``True`` when the sent card was found and replaced.

### Method `TeamsHumanChannel.register_response_handler`

Store the manager's response callback.

`register_response_handler(callback: ResponseCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `ResponseCallback` |  | :meth:`HumanInteractionManager.receive_response`. |

### Method `TeamsHumanChannel.register_cancel_handler`

Store the manager's cancel callback.

`register_cancel_handler(callback: CancelCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `CancelCallback` |  | :meth:`HumanInteractionManager.cancel_pending`. |

## Function `setup_teams_hitl`

Wire the shared HITL bot in one call.

Creates the adapter, GraphClient, Redis connection, and
:class:`TeamsHumanChannel`, registers the webhook route on the
aiohttp app, excludes that route from the navigator-auth middleware
(the Bot Framework JWT is validated by the channel itself), and
registers the channel as ``channel_name`` on the
``HumanInteractionManager``.

After this call, ``manager.startup()`` will wire the response and
cancel handlers by calling :meth:`TeamsHumanChannel.register_response_handler`
and :meth:`TeamsHumanChannel.register_cancel_handler`.

Example::

    from parrot.human import get_default_human_manager
    from parrot.human.channels.teams import TeamsHitlConfig, setup_teams_hitl

    config = TeamsHitlConfig()   # reads from environment
    manager = get_default_human_manager()
    channel = await setup_teams_hitl(app, manager, config)
    # manager.startup() wires response/cancel handlers; call it after all
    # channels are registered.

`setup_teams_hitl(app: Any, manager: Any, config: TeamsHitlConfig, channel_name: str = 'teams') -> 'TeamsHumanChannel'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  | The aiohttp ``web.Application`` instance. |
| `manager` | `Any` |  | The :class:`~parrot.human.manager.HumanInteractionManager`. |
| `config` | `TeamsHitlConfig` |  | Boot configuration (all creds from navconfig/env vars). |
| `channel_name` | `str` | `'teams'` | Channel registration key (default ``"teams"``). Use ``"teams:my-agent"`` for per-agent override (OQ-9-impl). |

Returns: `'TeamsHumanChannel'` — The constructed :class:`TeamsHumanChannel` instance.
