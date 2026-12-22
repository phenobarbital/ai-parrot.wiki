# parrot_tools.odoo.models.helpdesk_envelopes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/odoo/models/helpdesk_envelopes.py)

Result envelopes returned by :class:`~parrot_tools.odoo.helpdesk.OdooHelpdeskToolkit` tools.

## Alias `FieldSelectionMetadata`

Re-exported from [`parrot_tools.odoo.models.envelopes.FieldSelectionMetadata`](API-Reference-parrot_tools.odoo.models.envelopes).

## Alias `HelpdeskMessage`

Re-exported from [`parrot_tools.odoo.models.helpdesk_entities.HelpdeskMessage`](API-Reference-parrot_tools.odoo.models.helpdesk_entities).

## Class `HelpdeskReferenceItem`

A named helpdesk reference record.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `int` |  |  |
| `name` | `str` |  |  |
| `extra` | `dict[str, Any]` |  |  |

## Class `HelpdeskReferenceResult`

Result of the ``list_helpdesk_*`` reference-data tools.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | Odoo model technical name |
| `items` | `list[HelpdeskReferenceItem]` |  |  |
| `total` | `int` | `0` |  |

## Alias `HelpdeskSla`

Re-exported from [`parrot_tools.odoo.models.helpdesk_entities.HelpdeskSla`](API-Reference-parrot_tools.odoo.models.helpdesk_entities).

## Alias `HelpdeskSlaStatus`

Re-exported from [`parrot_tools.odoo.models.helpdesk_entities.HelpdeskSlaStatus`](API-Reference-parrot_tools.odoo.models.helpdesk_entities).

## Alias `HelpdeskStageInfo`

Re-exported from [`parrot_tools.odoo.models.helpdesk_entities.HelpdeskStageInfo`](API-Reference-parrot_tools.odoo.models.helpdesk_entities).

## Alias `HelpdeskTicket`

Re-exported from [`parrot_tools.odoo.models.helpdesk_entities.HelpdeskTicket`](API-Reference-parrot_tools.odoo.models.helpdesk_entities).

## Alias `HelpdeskTicketAlarm`

Re-exported from [`parrot_tools.odoo.models.helpdesk_entities.HelpdeskTicketAlarm`](API-Reference-parrot_tools.odoo.models.helpdesk_entities).

## Alias `Many2one`

Re-exported from [`parrot_tools.odoo.models.entities.Many2one`](API-Reference-parrot_tools.odoo.models.entities).

## Class `SlaPolicyListResult`

A collection of helpdesk SLA policies.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `policies` | `list[HelpdeskSla]` |  |  |
| `total` | `int` | `0` |  |

## Class `SlaPolicyResult`

A helpdesk SLA policy with its Odoo URL.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `HelpdeskSla` |  |  |
| `url` | `str` |  |  |

## Class `SlaStatusResult`

The SLA status summary for a helpdesk ticket.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  |  |
| `overall_status` | `Optional[str]` | `None` |  |
| `deadline` | `Optional[str]` | `None` |  |
| `statuses` | `list[HelpdeskSlaStatus]` |  |  |

## Class `StatsGroup`

One group returned by ticket statistics.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `Optional[int \| str]` | `None` |  |
| `label` | `str` |  |  |
| `count` | `int` |  |  |

## Class `TicketAlarmListResult`

A collection of ticket alarms.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `alarms` | `list[HelpdeskTicketAlarm]` |  |  |
| `total` | `int` | `0` |  |

## Class `TicketAssignmentResult`

Outcome of assigning a helpdesk ticket.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  |  |
| `assignee` | `Optional[Many2one]` | `None` |  |
| `additional_assignees` | `list[int]` |  |  |
| `method_used` | `str` |  |  |
| `ticket` | `HelpdeskTicket` |  |  |

## Class `TicketCommentResult`

Outcome of posting a ticket comment.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  |  |
| `message_id` | `int` |  |  |
| `internal` | `bool` |  |  |
| `reopened` | `bool` |  |  |
| `stage_after` | `Optional[str]` | `None` |  |

## Class `TicketExtraFieldsResult`

Custom extra-field values and labels for a ticket.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  |  |
| `fields` | `dict[str, str]` |  |  |
| `labels` | `dict[str, str]` |  |  |
| `count` | `int` | `0` |  |

## Class `TicketHistoryResult`

Stage-history lines for a helpdesk ticket.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  |  |
| `lines` | `list[HelpdeskStageInfo]` |  |  |
| `total` | `int` | `0` |  |

## Class `TicketListResult`

A paginated collection of helpdesk tickets.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tickets` | `list[HelpdeskTicket]` |  |  |
| `total` | `int` | `0` |  |
| `limit` | `int` | `50` |  |
| `offset` | `int` | `0` |  |
| `fields` | `list[str]` |  |  |
| `metadata` | `Optional[FieldSelectionMetadata]` | `None` |  |

## Class `TicketMessagesResult`

Messages posted to a helpdesk ticket.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  |  |
| `messages` | `list[HelpdeskMessage]` |  |  |
| `total` | `int` | `0` |  |

## Class `TicketResult`

A helpdesk ticket with its Odoo URL.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket` | `HelpdeskTicket` |  |  |
| `url` | `str` |  |  |
| `model` | `str` | `'sh.helpdesk.ticket'` |  |
| `history` | `list[HelpdeskStageInfo]` |  | Stage history when requested |

## Class `TicketStatsResult`

Aggregated helpdesk ticket statistics.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `group_by` | `str` |  |  |
| `groups` | `list[StatsGroup]` |  |  |
| `total` | `int` | `0` |  |
| `source_method` | `str` |  |  |

## Class `TicketTimerResult`

The current state of a ticket timesheet timer.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  |  |
| `running` | `bool` |  |  |
| `started_at` | `Optional[str]` | `None` |  |
| `duration_hours` | `Optional[float]` | `None` |  |
| `warnings` | `list[str]` |  |  |

## Class `TicketTransitionResult`

Outcome of a transition verified through a post-condition read.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  |  |
| `action` | `str` |  |  |
| `applied` | `bool` |  |  |
| `method_used` | `Literal['action', 'stage_write', 'none']` |  |  |
| `from_stage` | `Optional[str]` | `None` |  |
| `to_stage` | `Optional[str]` | `None` |  |
| `warnings` | `list[str]` |  |  |
| `ticket` | `HelpdeskTicket` |  |  |

## Class `WizardResult`

Outcome of a transient Odoo helpdesk wizard.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `wizard_model` | `str` |  |  |
| `wizard_id` | `int` |  |  |
| `ticket_ids` | `list[int]` |  |  |
| `applied` | `bool` |  |  |
| `result_ticket_id` | `Optional[int]` | `None` |  |
| `message` | `str` |  |  |
