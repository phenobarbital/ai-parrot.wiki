# parrot.human.actions.backends.webhook

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/human/actions/backends/webhook.py)

Generic webhook backend using aiohttp.

FEAT-194 — TASK-1275

## Alias `ActionBackend`

Re-exported from [`parrot.human.actions.backends.base.ActionBackend`](API-Reference-parrot.human.actions.backends.base).

## Alias `EscalationTier`

Re-exported from [`parrot.human.models.EscalationTier`](API-Reference-parrot.human.models).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Class `WebhookBackend`

Posts an escalation payload to a configurable webhook endpoint.

The webhook is expected to return a JSON body containing a ``deep_link``
field pointing to the live-chat or external system session.

Payload POSTed to the webhook::

    {
        "interaction_id": "<uuid>",
        "question": "<question text>",
        "severity": "<low|normal|high|critical>",
        "user_id": "<source_agent or None>"
    }

Expected response::

    {"deep_link": "https://livechat.example.com/sessions/abc123"}

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `default_url` | `str` | `''` | Fallback URL when ``action_metadata`` does not provide one. |
| `timeout_seconds` | `float` | `10.0` | HTTP request timeout (default 10s). |

### Method `WebhookBackend.execute`

POST escalation payload to the configured webhook.

`execute(interaction: 'HumanInteraction', tier: 'EscalationTier') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `'HumanInteraction'` |  | The human interaction being escalated. |
| `tier` | `'EscalationTier'` |  | The escalation tier (reads ``action_metadata`` for ``url``). |

Returns: `Dict[str, Any]` — Dict with ``message`` containing the deep_link, and ``deep_link``.

Raises:

- `WebhookBackendError` — On HTTP errors, non-2xx responses, or missing
``deep_link`` in the response body.

## Alias `WebhookBackendError`

Re-exported from [`parrot.human.actions.backends.base.WebhookBackendError`](API-Reference-parrot.human.actions.backends.base).
