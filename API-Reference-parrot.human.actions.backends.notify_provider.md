# parrot.human.actions.backends.notify_provider

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/human/actions/backends/notify_provider.py)

async-notify-backed escalation notification backend.

This backend replaces the legacy ``aiosmtplib``-only :class:`EmailBackend`
with a provider-agnostic sender built on **async-notify**. The delivery
channel becomes a single ``provider`` attribute on the tier's
``action_metadata`` — switching email → SES → Twilio SMS → Telegram → Teams
is a configuration change, not new code.

Selected by :class:`~parrot.human.actions.notify.NotifyAction` for
``action_metadata["kind"] in {"notify", "email"}``.

``action_metadata`` consumed by this backend::

    {
        "kind": "notify",                # or legacy "email"
        "provider": "email",             # email | ses | telegram | teams | sms/twilio | slack
        "to": ["ops@example.com", "manager@example.com"],
        "cc": ["audit@example.com"],     # optional
        "cc_originator": true,            # append interaction.originator to CC
        "subject_template": "HITL Escalation: {question}",
        "body_template": "...{question}...",   # optional; a sensible default is built
        "provider_options": {"hostname": "smtp...", "port": 587},  # per-call creds
    }

## Alias `ActionBackend`

Re-exported from [`parrot.human.actions.backends.base.ActionBackend`](API-Reference-parrot.human.actions.backends.base).

## Alias `EscalationTier`

Re-exported from [`parrot.human.models.EscalationTier`](API-Reference-parrot.human.models).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Class `NotifyBackend`

Sends an escalation notification through any async-notify provider.

The provider is chosen at call time from ``action_metadata["provider"]``
(falling back to ``default_provider``), so a single backend instance can
deliver email, SES, SMS, Telegram, Teams, etc.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `default_provider` | `str` | `'email'` | Provider used when the tier does not set one (default ``"email"`` — preserves legacy ``kind:"email"`` behaviour). |
| `default_from` | `Optional[str]` | `None` | Default ``From``/sender used by providers that support it. |
| `provider_options` | `Optional[Dict[str, Any]]` | `None` | Connection-level kwargs forwarded to the async-notify provider constructor (e.g. SMTP ``hostname``/``port``/``username``/ ``password`` for email, ``bot_token`` for Telegram). Merged with — and overridden by — the per-tier ``action_metadata["provider_options"]``. |

### Method `NotifyBackend.build_recipients`

Wrap raw address strings into async-notify recipient models.

`build_recipients(provider: str, addresses: List[str]) -> List[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |
| `addresses` | `List[str]` |  |  |

Returns: `List[Any]`

### Method `NotifyBackend.execute`

Deliver the escalation notification via the configured provider.

`execute(interaction: 'HumanInteraction', tier: 'EscalationTier') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `'HumanInteraction'` |  | The human interaction being escalated. |
| `tier` | `'EscalationTier'` |  | The escalation tier providing ``action_metadata``. |

Returns: `Dict[str, Any]` — Dict with ``message`` (surfaced to the LLM), ``provider``, ``to``, ``cc`` and ``status``.

Raises:

- `NotifyBackendError` — On delivery failure or invalid configuration,
so ``_escalate_to_next_tier`` can advance the chain.

## Alias `NotifyBackendError`

Re-exported from [`parrot.human.actions.backends.base.NotifyBackendError`](API-Reference-parrot.human.actions.backends.base).

## Attribute `build_recipients`
