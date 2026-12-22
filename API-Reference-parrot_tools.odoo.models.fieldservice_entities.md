# parrot_tools.odoo.models.fieldservice_entities

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/odoo/models/fieldservice_entities.py)

Normalized OCA field-service entities (FEAT-936).

Wire rows keep unknown fields (``extra="allow"``); the declared fields are normalized keys,
not asserted Odoo field names (spec §2 Data Models, §8 Q1/Q3).

## Class `FsmActivity`

One OCA ``fsm.activity`` of an order (FEAT-1044); ``id`` is the activity id (entity convention).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str \| None` |  |
| `required` | `bool` |  |
| `state` | `Literal['todo', 'done', 'cancel'] \| None` |  |
| `sequence` | `int \| None` |  |
| `completed_by` | `Many2one` |  |
| `completed_on` | `str \| None` |  |

## Class `FsmLocation`

Kiosk identity, address, coordinates and planogram from the verified relations (§8 Q3).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str \| None` |  |
| `partner_id` | `Many2one` |  |
| `address` | `str \| None` |  |
| `latitude` | `float \| None` |  |
| `longitude` | `float \| None` |  |
| `planogram_ref` | `str \| None` |  |

## Class `FsmOrder`

Normalized OCA field-service order; keeps unknown wire fields without guessing mappings.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str \| None` |  |
| `stage_id` | `Many2one` |  |
| `rep_id` | `int \| None` |  |
| `location_id` | `Many2one` |  |
| `scheduled_start` | `str \| None` |  |
| `route_sequence` | `int \| None` |  |

## Alias `Many2one`

Re-exported from [`parrot_tools.odoo.models.entities.Many2one`](API-Reference-parrot_tools.odoo.models.entities).
