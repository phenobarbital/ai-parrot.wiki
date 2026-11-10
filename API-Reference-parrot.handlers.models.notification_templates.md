# parrot.handlers.models.notification_templates

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/models/notification_templates.py)

Database model for stored Jinja2 notification templates.

Templates are persisted in ``navigator.notification_templates`` so a
non-developer can author, version, and edit a Jinja2 template body without
touching files under ``TEMPLATE_DIR``. Templates are **global** (no
``user_id``) — see spec ``commcenter-notify.spec.md`` §8, resolved in
brainstorm.

## Class `NotificationTemplate`

A stored Jinja2 template used by the CommCenter bulk sender.

``template_string`` is rendered once per batch (partial render — see
``CommCenterService.partial_render``) and again per-recipient by
``NotifyWorker``. ``provider`` is only a *default*: it can be
overridden per request or per recipient row.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `template_id` | `uuid.UUID` |  |
| `name` | `str` |  |
| `template_string` | `str` |  |
| `subject` | `Optional[str]` |  |
| `provider` | `Optional[str]` |  |
| `description` | `Optional[str]` |  |
| `tags` | `list` |  |
| `is_active` | `bool` |  |
| `created_at` | `datetime` |  |
| `created_by` | `Optional[int]` |  |
| `updated_at` | `datetime` |  |
| `updated_by` | `Optional[int]` |  |

### Class `NotificationTemplate.Meta`

Meta NotificationTemplate.

## Alias `PARROT_SCHEMA`

Re-exported from [`parrot.conf.PARROT_SCHEMA`](API-Reference-parrot.conf).
