# parrot.integrations.msagentsdk.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msagentsdk/agent.py)

Bridge between ai-parrot AbstractBot and the Microsoft 365 Agents SDK protocol.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `BFTokenServiceResolver`

Re-exported from [`parrot.integrations.msagentsdk.auth.BFTokenServiceResolver`](API-Reference-parrot.integrations.msagentsdk.auth).

## Alias `CanonicalIdentityMapper`

Re-exported from [`parrot.auth.identity.CanonicalIdentityMapper`](API-Reference-parrot.auth.identity).

## Alias `CredentialBroker`

Re-exported from [`parrot.auth.broker.CredentialBroker`](API-Reference-parrot.auth.broker).

## Alias `DEFAULT_ADAPTIVE_CARD_VERSION`

Re-exported from [`parrot.outputs.cards.spec.DEFAULT_ADAPTIVE_CARD_VERSION`](API-Reference-parrot.outputs.cards.spec).

## Alias `MsaConversationRefStore`

Re-exported from [`parrot.integrations.msagentsdk.resume.MsaConversationRefStore`](API-Reference-parrot.integrations.msagentsdk.resume).

## Class `ParrotM365Agent`

Bridges ai-parrot AbstractBot to the Microsoft 365 Agent protocol.

Implements the ``Agent`` protocol from ``microsoft_agents.hosting.core``
(a single ``on_turn(context: TurnContext)`` coroutine). This class is
intentionally thin: it extracts the message text, sender identity, and
conversation ID from the inbound Activity envelope, delegates to
``parrot_agent.ask()``, and sends the reply back via
``context.send_activity()``.

All ``microsoft_agents.*`` imports are lazy (inside methods) so the
package can be imported without the SDK installed.

Identity extraction prefers the Entra ``aad_object_id`` (stable across
sessions and surfaces) over the channel-level ``from_property.id``, so
the Bot Framework Token Service can key per-user tokens correctly.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `parrot_agent` | `AbstractBot` |  | Any ``AbstractBot`` subclass that implements ``ask(question, session_id, user_id) -> AIMessage``. |
| `welcome_message` | `Optional[str]` | `None` | Message sent to new conversation members. Defaults to a generic greeting if not provided. |
| `resolver` | `Optional['BFTokenServiceResolver']` | `None` | Optional :class:`BFTokenServiceResolver` for per-user token acquisition from the Bot Framework Token Service. When ``None``, user-token acquisition is disabled. |
| `audit_ledger` | `Optional[Any]` | `None` | Optional :class:`AuditLedger` for recording per-invocation credential usage. When ``None``, audit logging is disabled. |
| `broker` | `Optional['CredentialBroker']` | `None` | Optional :class:`~parrot.auth.broker.CredentialBroker` (FEAT-264).  When supplied, tool credential resolution flows through the broker during ``ask()``.  Takes precedence over the legacy ``resolver`` path. |
| `identity_mapper` | `Optional['CanonicalIdentityMapper']` | `None` | Optional :class:`~parrot.auth.identity.CanonicalIdentityMapper` for cross-surface identity normalisation (FEAT-264 / TASK-1671). |
| `suspended_store` | `Optional['SuspendedExecutionStore']` | `None` | Optional :class:`~parrot.human.suspended_store.SuspendedExecutionStore` for persisting the original question while the user completes credential consent (FEAT-264 / TASK-1674).  When ``None``, suspend/resume is disabled (card is emitted but no proactive reply is sent after consent). |
| `conv_ref_store` | `Optional['MsaConversationRefStore']` | `None` | Optional :class:`~.resume.MsaConversationRefStore` for persisting the Bot Framework conversation reference so proactive replies can be routed back to the correct conversation (FEAT-264 / TASK-1674).  When ``None``, proactive resume is disabled. |
| `adapter` | `Optional[Any]` | `None` | Optional ``CloudAdapter`` instance used for proactive resume (FEAT-264 / TASK-1674).  Must be supplied alongside ``agent_app_id`` and the stores for resume to function. |
| `agent_app_id` | `Optional[str]` | `None` | Microsoft App ID (``client_id``) required by ``adapter.continue_conversation()`` for proactive delivery. |
| `enable_semantic_cards` | `bool` | `True` | If True (default), a ``SemanticUIResult`` on the agent's response (FEAT-303) is rendered as an Adaptive Card; if False, the plain-text path is always used. |
| `max_table_rows` | `int` | `50` | Maximum table rows rendered in a Semantic UI table card before truncating with a "showing N of M" note. |
| `max_card_bytes` | `int` | `25000` | Maximum serialized Semantic UI card size in bytes; exceeding it triggers the plain-text fallback. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `parrot_agent` |  | The ai-parrot bot instance to delegate to. |
| `welcome_message` |  | Text sent when a new member joins a conversation. |
| `logger` |  | Logger instance scoped to this bridge. |

### Method `ParrotM365Agent.on_turn`

Handle an incoming Activity from the Microsoft 365 Agents SDK.

Routes activities by type:
- ``message`` → ``_handle_message()``
- ``conversationUpdate`` → ``_handle_conversation_update()``
- ``invoke`` → ``_handle_signin_verify()``, ``_handle_signin_exchange()``,
  or ``_handle_adaptive_card_action()`` (FEAT-303) depending on the
  invoke name.
- Other types → logged at DEBUG and ignored.

`on_turn(context) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` |  |  | ``TurnContext`` from the MS Agent SDK (not type-annotated here to keep the import lazy). |

### Method `ParrotM365Agent.resume_by_nonce`

Attempt proactive resume for a static-key capture callback.

Called by the OOB capture route (TASK-1677) after the user has
submitted their API key.  Looks up the conversation reference and
suspended execution by nonce, then calls
:func:`.resume.proactive_resume`.

`resume_by_nonce(nonce: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nonce` | `str` |  | The nonce embedded in the capture URL (``?nonce=<nonce>``). |

Returns: `bool` — ``True`` if a suspended interaction was found and resume was attempted, ``False`` if no record was found (already completed or expired).

## Alias `SemanticUIResult`

Re-exported from [`parrot.integrations.msagentsdk.semantic.SemanticUIResult`](API-Reference-parrot.integrations.msagentsdk.semantic).

## Alias `SuspendedExecutionStore`

Re-exported from [`parrot.human.suspended_store.SuspendedExecutionStore`](API-Reference-parrot.human.suspended_store).

## Alias `UserContext`

Re-exported from [`parrot.auth.context.UserContext`](API-Reference-parrot.auth.context).

## Alias `cards`

Re-exported from [`parrot.integrations.msagentsdk.cards`](API-Reference-parrot.integrations.msagentsdk).

## Function `render_reply_text`

Produce human-readable reply text from an ``AIMessage``.

``parrot_agent.ask()`` returns an :class:`~parrot.models.responses.AIMessage`
whose ``content``/``output`` is a *structured Pydantic model* whenever the
bot is configured with a ``structured_output`` schema. ``str()`` of such a
model yields its field-by-field repr — e.g.
``explanation='...' data=None code=None metadata=None`` — which leaks into
the channel as garbled pseudo-JSON instead of a clean message. This helper
resolves the model's natural-language text instead, in priority order:

1. ``AIMessage.output`` when it is already a plain string — the formatted,
   channel-facing content the renderer produced (``base.py`` sets
   ``output`` to the rendered text; ``content`` aliases ``output``). This
   is preferred over ``response`` because ``response`` may hold an
   environment-*wrapped* variant (e.g. Rich/ANSI terminal rendering) that
   would leak escape codes into the chat channel.
2. ``AIMessage.response`` — the plain-text response the model produced
   before any structured reformatting (``AIMessageFactory`` sets this from
   the raw ``text_response``); used when ``output`` is not a plain string.
3. A text-ish field pulled from the structured payload
   (``structured_output`` first, then ``output``) — covers arbitrary
   downstream schemas that carry their prose in a named field
   (``explanation``, ``answer``, ``text`` …).
4. ``AIMessage.to_text`` — handles dict / DataFrame outputs.
5. ``str(response.content)`` as an absolute last resort (preserves the
   legacy behaviour for any non-string, non-model content).

`render_reply_text(response: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | The object returned by ``parrot_agent.ask()`` (normally an ``AIMessage``); may be any object or ``None``. |

Returns: `str` — A display string safe to send verbatim to the channel. Returns an empty string only when *response* itself is falsy.
