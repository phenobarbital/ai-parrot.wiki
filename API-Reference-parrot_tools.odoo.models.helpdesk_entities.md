# parrot_tools.odoo.models.helpdesk_entities

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/odoo/models/helpdesk_entities.py)

Pydantic entities for the Softhealer helpdesk models (``sh.helpdesk.*`` / ``helpdesk.*``).

All Odoo-backed classes subclass :class:`_OdooEntity` (``extra="allow"``) so tenant-specific
fields round-trip. ``HelpdeskTicket.extra_fields`` and ``.lifecycle`` are derived by
``parrot_tools.odoo.helpdesk_normalize``; Odoo never sends them.

## Class `HelpdeskCategory`

``helpdesk.category``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `sequence` | `Optional[int]` |  |
| `team_id` | `Optional[Many2one]` |  |
| `company_id` | `Optional[Many2one]` |  |
| `is_helpdesk_manager` | `Optional[bool]` |  |

## Class `HelpdeskLifecycle`

Lifecycle derived from ticket stages, booleans, and company stage roles.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `stage_id` | `Optional[int]` | `None` |  |
| `stage_name` | `Optional[str]` | `None` |  |
| `is_closed` | `bool` | `False` |  |
| `is_cancelled` | `bool` | `False` |  |
| `is_done` | `bool` | `False` |  |
| `can_reopen` | `bool` | `False` |  |
| `next_stage_id` | `Optional[int]` | `None` |  |
| `next_stage_name` | `Optional[str]` | `None` |  |
| `role` | `Optional[Literal['new', 'reopen', 'done', 'cancel', 'close']]` | `None` |  |

## Class `HelpdeskMessage`

One ``mail.message`` row on a ticket shaped by the toolkit.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `int` |  |  |
| `date` | `Optional[str]` | `None` |  |
| `author_id` | `Optional[Many2one]` | `None` |  |
| `message_type` | `Optional[str]` | `None` |  |
| `subtype` | `Optional[str]` | `None` |  |
| `body` | `str` | `''` |  |
| `is_internal` | `bool` | `False` |  |

## Class `HelpdeskPriority`

``helpdesk.priority``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `sequence` | `Optional[int]` |  |
| `color` | `Optional[str]` |  |

## Class `HelpdeskSla`

``sh.helpdesk.sla`` policy.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `sh_team_id` | `Optional[Many2one]` |  |
| `sh_days` | `Optional[int]` |  |
| `sh_hours` | `Optional[int]` |  |
| `sh_minutes` | `Optional[int]` |  |
| `sh_sla_target_type` | `Optional[str]` |  |
| `sh_stage_id` | `Optional[Many2one]` |  |
| `sh_ticket_type_id` | `Optional[Many2one]` |  |
| `company_id` | `Optional[Many2one]` |  |
| `sla_ticket_count` | `Optional[int]` |  |

## Class `HelpdeskSlaStatus`

``sh.helpdesk.sla.status`` record for one ticket policy.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `sh_ticket_id` | `Optional[Many2one]` |  |
| `sh_sla_id` | `Optional[Many2one]` |  |
| `sh_sla_stage_id` | `Optional[Many2one]` |  |
| `sh_deadline` | `Optional[str]` |  |
| `sh_done_sla_date` | `Optional[str]` |  |
| `sh_exceeded_hours` | `Optional[float]` |  |
| `sh_status` | `Optional[str]` |  |
| `sh_create_date` | `Optional[str]` |  |

## Class `HelpdeskStage`

``helpdesk.stages``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `sequence` | `Optional[int]` |  |
| `is_done_button_visible` | `Optional[bool]` |  |
| `is_cancel_button_visible` | `Optional[bool]` |  |
| `sh_next_stage` | `Optional[Many2one]` |  |
| `sh_group_ids` | `Optional[list[int]]` |  |
| `mail_template_ids` | `Optional[list[int]]` |  |
| `company_id` | `Optional[Many2one]` |  |

## Class `HelpdeskStageInfo`

``sh.helpdesk.ticket.stage.info`` history row.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `stage_task_id` | `Optional[Many2one]` |  |
| `stage_name` | `Optional[str]` |  |
| `date_in` | `Optional[str]` |  |
| `date_out` | `Optional[str]` |  |
| `date_in_by` | `Optional[Many2one]` |  |
| `date_out_by` | `Optional[Many2one]` |  |
| `day_diff` | `Optional[int]` |  |
| `time_diff` | `Optional[float]` |  |
| `total_time_diff` | `Optional[float]` |  |

## Class `HelpdeskSubcategory`

``helpdesk.subcategory``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `parent_category_id` | `Optional[Many2one]` |  |

## Class `HelpdeskTag`

``helpdesk.tags``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `color` | `Optional[int]` |  |

## Class `HelpdeskTeam`

``sh.helpdesk.team``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `team_head` | `Optional[Many2one]` |  |
| `team_members` | `Optional[list[int]]` |  |
| `category_ids` | `Optional[list[int]]` |  |
| `sh_resource_calendar_id` | `Optional[Many2one]` |  |
| `alias_name` | `Optional[str]` |  |

## Class `HelpdeskTicket`

``sh.helpdesk.ticket`` wire fields plus derived lifecycle data.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `description` | `Optional[str]` |  |
| `comment` | `Optional[str]` |  |
| `customer_comment` | `Optional[str]` |  |
| `email` | `Optional[str]` |  |
| `email_cc` | `Optional[str]` |  |
| `email_subject` | `Optional[str]` |  |
| `mobile_no` | `Optional[str]` |  |
| `person_name` | `Optional[str]` |  |
| `partner_id` | `Optional[Many2one]` |  |
| `stage_id` | `Optional[Many2one]` |  |
| `team_id` | `Optional[Many2one]` |  |
| `team_head` | `Optional[Many2one]` |  |
| `user_id` | `Optional[Many2one]` |  |
| `category_id` | `Optional[Many2one]` |  |
| `sub_category_id` | `Optional[Many2one]` |  |
| `ticket_type` | `Optional[Many2one]` |  |
| `subject_id` | `Optional[Many2one]` |  |
| `priority` | `Optional[Many2one]` |  |
| `company_id` | `Optional[Many2one]` |  |
| `sh_user_ids` | `Optional[list[int]]` |  |
| `tag_ids` | `Optional[list[int]]` |  |
| `sh_sla_policy_ids` | `Optional[list[int]]` |  |
| `sh_sla_status_ids` | `Optional[list[int]]` |  |
| `sh_ticket_alarm_ids` | `Optional[list[int]]` |  |
| `attachment_ids` | `Optional[list[int]]` |  |
| `timehseet_ids` | `Optional[list[int]]` |  |
| `priority_new` | `Optional[str]` |  |
| `replied_status` | `Optional[str]` |  |
| `open_boolean` | `Optional[bool]` |  |
| `done_stage_boolean` | `Optional[bool]` |  |
| `closed_stage_boolean` | `Optional[bool]` |  |
| `cancel_stage_boolean` | `Optional[bool]` |  |
| `reopen_stage_boolean` | `Optional[bool]` |  |
| `done_button_boolean` | `Optional[bool]` |  |
| `cancel_button_boolean` | `Optional[bool]` |  |
| `close_date` | `Optional[str \| bool]` |  |
| `close_by` | `Optional[Many2one]` |  |
| `cancel_date` | `Optional[str]` |  |
| `cancel_by` | `Optional[Many2one]` |  |
| `cancel_reason` | `Optional[str \| bool]` |  |
| `replied_date` | `Optional[str]` |  |
| `sh_due_date` | `Optional[str]` |  |
| `sh_sla_deadline` | `Optional[str \| bool]` |  |
| `sh_status` | `Optional[str \| bool]` |  |
| `create_date` | `Optional[str]` |  |
| `write_date` | `Optional[str]` |  |
| `ticket_from_portal` | `Optional[bool]` |  |
| `ticket_from_website` | `Optional[bool]` |  |
| `ticket_running` | `Optional[bool]` |  |
| `dynamic_form_submission_id` | `Optional[Many2one]` |  |
| `extra_fields` | `dict[str, str]` |  |
| `lifecycle` | `Optional[HelpdeskLifecycle]` |  |

## Class `HelpdeskTicketAlarm`

``sh.ticket.alarm`` reminder configuration.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `type` | `Optional[Literal['email', 'popup']]` |  |
| `sh_remind_before` | `Optional[int]` |  |
| `sh_reminder_unit` | `Optional[str]` |  |

## Class `HelpdeskTicketType`

``sh.helpdesk.ticket.type``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `sla_count` | `Optional[int]` |  |

## Alias `Many2one`

Re-exported from [`parrot_tools.odoo.models.entities.Many2one`](API-Reference-parrot_tools.odoo.models.entities).
