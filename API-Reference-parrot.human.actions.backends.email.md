# parrot.human.actions.backends.email

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/human/actions/backends/email.py)

Email action backend — async-notify backed (back-compat shim).

Historically this backend talked to ``aiosmtplib`` directly. It now delegates
to :class:`~parrot.human.actions.backends.notify_provider.NotifyBackend`, which
sends through **async-notify**, so the delivery channel is a configuration
attribute (``provider``) rather than hard-wired SMTP.

The constructor keeps its original SMTP-flavoured signature so existing
callers (e.g. ``NotifyAction(email_cfg=...)``) keep working: the SMTP kwargs
are translated into async-notify email provider options.

## Class `EmailBackend`

Send an escalation email via async-notify's email provider.

Backwards-compatible wrapper over :class:`NotifyBackend` with
``default_provider="email"``. The SMTP-style arguments are mapped onto the
async-notify email provider's connection options.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` | `'localhost'` | SMTP server hostname (mapped to async-notify ``hostname``). |
| `port` | `int` | `25` | SMTP server port. |
| `username` | `Optional[str]` | `None` | SMTP auth username (optional). |
| `password` | `Optional[str]` | `None` | SMTP auth password (optional). |
| `default_from` | `str` | `'parrot-hitl@parrot.local'` | Default ``From`` address. |
| `use_tls` | `bool` | `False` | STARTTLS after connect (port 587 style). |
| `use_ssl` | `bool` | `False` | Implicit TLS on connect (port 465 style). Currently ignored by async-notify's email provider (which uses STARTTLS). Included for future compatibility. |

## Alias `NotifyBackend`

Re-exported from [`parrot.human.actions.backends.notify_provider.NotifyBackend`](API-Reference-parrot.human.actions.backends.notify_provider).
