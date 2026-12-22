# parrot.human.actions.backends.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/human/actions/backends/base.py)

Abstract base class and exception hierarchy for escalation action backends.

FEAT-194 — TASK-1275

## Class `ActionBackend`

Abstract base class for concrete escalation action backends.

Each backend receives a :class:`~parrot.human.models.HumanInteraction` and
the :class:`~parrot.human.models.EscalationTier` whose
``action_metadata`` configures the specific backend parameters.

Backends MUST:
- Be fully async.
- Return a dict containing at minimum ``{"message": "<string for LLM>"}``.
- Raise a typed subclass of :class:`ActionBackendError` on failure (never
  swallow exceptions silently).
- NOT log credentials or tokens.

### Method `ActionBackend.execute`

Execute the action for the given interaction and tier.

`execute(interaction: 'HumanInteraction', tier: 'EscalationTier') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `'HumanInteraction'` |  | The ongoing human interaction (provides context, question text, interaction_id, severity, etc.). |
| `tier` | `'EscalationTier'` |  | The escalation tier being executed (provides ``action_metadata`` with backend-specific configuration). |

Returns: `Dict[str, Any]` — A dict with at minimum ``{"message": "<string for LLM>"}`` and any additional backend-specific keys (e.g. ``ticket_id``, ``url``).

Raises:

- `ActionBackendError` — (or a typed subclass) on any failure.

## Class `ActionBackendError`

Base exception raised by any ActionBackend on failure.

## Class `EmailBackendError`

Raised when the email backend fails to send a message.

## Alias `EscalationTier`

Re-exported from [`parrot.human.models.EscalationTier`](API-Reference-parrot.human.models).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Class `NotifyBackendError`

Raised when the async-notify backend fails to deliver a notification.

## Class `WebhookBackendError`

Raised when the webhook backend fails to post to the endpoint.

## Class `ZammadBackendError`

Raised when the Zammad backend fails to create a ticket.
