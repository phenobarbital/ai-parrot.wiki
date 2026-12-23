# parrot.human.actions.notify

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/human/actions/notify.py)

Escalation action that sends a one-way notification.

Dispatches by ``tier.action_metadata["kind"]`` to the appropriate backend.
Supports legacy ``action_metadata["channel"]`` key for backwards compatibility.

FEAT-194 — TASK-1276

## Alias `ActionBackendError`

Re-exported from [`parrot.human.actions.backends.ActionBackendError`](API-Reference-parrot.human.actions.backends).

## Alias `EmailBackend`

Re-exported from [`parrot.human.actions.backends.EmailBackend`](API-Reference-parrot.human.actions.backends).

## Alias `EscalationAction`

Re-exported from [`parrot.human.actions.base.EscalationAction`](API-Reference-parrot.human.actions.base).

## Class `NotifyAction`

Dispatches one-way escalation notifications to a backend.

The backend is selected by ``tier.action_metadata["kind"]`` (or the legacy
``"channel"`` key).  Supported kinds:

- ``"notify"`` → :class:`~parrot.human.actions.backends.NotifyBackend`
  (async-notify; the delivery channel is the ``provider`` attribute —
  email / ses / sms / telegram / teams). **Recommended.**
- ``"email"`` → :class:`~parrot.human.actions.backends.EmailBackend`
  (async-notify email provider; kept for backwards compatibility).
- ``"webhook"`` → :class:`~parrot.human.actions.backends.WebhookBackend`

When a backend fails it raises :class:`ActionBackendError`, which is
re-raised so the manager can advance to the next tier.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `email_cfg` | `Optional[Dict[str, Any]]` | `None` | Keyword arguments forwarded to :class:`EmailBackend.__init__` (SMTP-flavoured options for the legacy ``"email"`` kind). |
| `webhook_cfg` | `Optional[Dict[str, Any]]` | `None` | Keyword arguments forwarded to :class:`WebhookBackend.__init__`. |
| `notify_cfg` | `Optional[Union[Dict[str, Any], NotifyConfig]]` | `None` | A dict or :class:`NotifyConfig` whose keyword arguments are forwarded to :class:`NotifyBackend.__init__` (``default_provider``, ``default_from``, ``provider_options``) for the ``"notify"`` kind. |

### Method `NotifyAction.execute`

Dispatch to the appropriate notification backend.

Reads ``tier.action_metadata["kind"]`` (or legacy ``"channel"``).
On backend failure, re-raises :class:`ActionBackendError` so the
manager's ``_escalate_to_next_tier`` can advance the chain.

`execute(interaction, tier) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` |  |  | The human interaction being escalated. |
| `tier` |  |  | The escalation tier providing ``action_metadata``. |

Returns: `Dict[str, Any]` — Backend result dict on success.

Raises:

- `ActionBackendError` — When the backend fails, so the manager
can advance to the next tier.

## Alias `NotifyBackend`

Re-exported from [`parrot.human.actions.backends.NotifyBackend`](API-Reference-parrot.human.actions.backends).

## Class `NotifyConfig`

Ready-to-use configuration for the async-notify backend.

Defaults are read from the environment through ``navconfig.config`` when the instance is
created (navconfig is imported inside the default factories, never at module import):
``HITL_NOTIFY_PROVIDER`` (``"email"``), ``HITL_SMTP_FROM`` (``"parrot-hitl@parrot.local"``),
and ``provider_options`` = ``hostname`` ``HITL_SMTP_HOST`` (``"localhost"``), ``port``
``HITL_SMTP_PORT`` (``25``), ``username`` ``HITL_SMTP_USERNAME``, ``password``
``HITL_SMTP_PASSWORD``, ``use_tls`` ``HITL_SMTP_STARTTLS`` (``False``), ``use_ssl``
``HITL_SMTP_SSL`` (``False``). ``repr`` hides ``provider_options``. Explicit arguments win.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `default_provider` | `str` |  |  |
| `default_from` | `Optional[str]` |  |  |
| `provider_options` | `Dict[str, Any]` |  |  |

### Method `NotifyConfig.backend_kwargs`

Return the keyword arguments accepted by ``NotifyBackend``.

`backend_kwargs() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Alias `WebhookBackend`

Re-exported from [`parrot.human.actions.backends.WebhookBackend`](API-Reference-parrot.human.actions.backends).
