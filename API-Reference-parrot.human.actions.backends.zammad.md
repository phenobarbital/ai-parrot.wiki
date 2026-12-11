# parrot.human.actions.backends.zammad

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/human/actions/backends/zammad.py)

Zammad ticket backend using aiohttp.

FEAT-194 — TASK-1275

## Alias `ActionBackend`

Re-exported from [`parrot.human.actions.backends.base.ActionBackend`](API-Reference-parrot.human.actions.backends.base).

## Alias `EscalationTier`

Re-exported from [`parrot.human.models.EscalationTier`](API-Reference-parrot.human.models).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Class `ZammadBackend`

Creates a support ticket in a Zammad instance.

Example ``action_metadata`` consumed by this backend::

    {
        "kind": "zammad",
        "queue": "Support",
        "title_template": "HITL Escalation: {interaction.question[:60]}",
    }

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str` | `''` | The base URL of the Zammad instance, e.g. ``"https://support.example.com"``. |
| `api_token` | `str` | `''` | Zammad API token for ``Authorization: Token token=...`` auth. |
| `default_group` | `str` | `'Support'` | Fallback group/queue name when ``action_metadata`` does not specify one. |
| `timeout_seconds` | `float` | `10.0` | HTTP request timeout (default 10s). |

### Method `ZammadBackend.execute`

Create a Zammad ticket for the given interaction.

`execute(interaction: 'HumanInteraction', tier: 'EscalationTier') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `'HumanInteraction'` |  | The human interaction being escalated. |
| `tier` | `'EscalationTier'` |  | The escalation tier (reads ``action_metadata`` for ``queue``, ``title_template``). |

Returns: `Dict[str, Any]` — Dict with ``message``, ``ticket_id``, and ``url``.

Raises:

- `ZammadBackendError` — On HTTP errors or non-2xx responses.

## Alias `ZammadBackendError`

Re-exported from [`parrot.human.actions.backends.base.ZammadBackendError`](API-Reference-parrot.human.actions.backends.base).
