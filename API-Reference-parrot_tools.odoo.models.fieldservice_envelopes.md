# parrot_tools.odoo.models.fieldservice_envelopes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/odoo/models/fieldservice_envelopes.py)

Result envelopes of the FEAT-936 field-service tools.

## Alias `BinaryFieldResult`

Re-exported from [`parrot_tools.odoo.models.envelopes.BinaryFieldResult`](API-Reference-parrot_tools.odoo.models.envelopes).

## Class `FsmActivitiesResult`

Result of complete_fso_activities (§2.11 tables).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |
| `status` | `Literal['done', 'partial', 'denied', 'conflict', 'blocked', 'error']` |  |  |
| `activities` | `list[FsmActivityOutcome]` |  |  |
| `activities_applied` | `bool \| None` | `False` |  |
| `warnings` | `list[str]` |  |  |
| `detail` | `str \| None` | `None` |  |

## Alias `FsmActivity`

Re-exported from [`parrot_tools.odoo.models.fieldservice_entities.FsmActivity`](API-Reference-parrot_tools.odoo.models.fieldservice_entities).

## Class `FsmActivityOutcome`

What happened to one requested activity (FEAT-1044 §2.9).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `activity_id` | `int` |  |  |
| `name` | `str \| None` | `None` |  |
| `outcome` | `Literal['done', 'error', 'unknown', 'not_attempted']` |  |  |
| `completed_by` | `Many2one` | `None` |  |
| `warnings` | `list[str]` |  |  |
| `detail` | `str \| None` | `None` |  |

## Alias `FsmLocation`

Re-exported from [`parrot_tools.odoo.models.fieldservice_entities.FsmLocation`](API-Reference-parrot_tools.odoo.models.fieldservice_entities).

## Class `FsmMoveLine`

One stock move of an order's picking (v0.6); quantities are in the move's own unit of measure.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `move_id` | `int` |  |  |
| `product_id` | `int` |  |  |
| `product_name` | `str` |  |  |
| `uom_id` | `int` |  |  |
| `demand_qty` | `float` |  |  |
| `done_qty` | `float` |  |  |
| `state` | `str` |  |  |
| `returned_move_id` | `int \| None` | `None` |  |

## Alias `FsmOrder`

Re-exported from [`parrot_tools.odoo.models.fieldservice_entities.FsmOrder`](API-Reference-parrot_tools.odoo.models.fieldservice_entities).

## Class `FsmOrderDetail`

Read-only view of one order (v0.6): order, kiosk, deliveries, returns and the returns_pending flag.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `order` | `FsmOrder` |  |  |
| `location` | `FsmLocation \| None` | `None` |  |
| `deliveries` | `list[FsmPickingDetail]` |  |  |
| `returns` | `list[FsmPickingDetail]` |  |  |
| `returns_pending` | `bool` | `False` |  |
| `activities` | `list[FsmActivity]` |  |  |
| `activities_pending` | `list[str]` |  |  |
| `warnings` | `list[str]` |  |  |

## Class `FsmPickingDetail`

One non-cancelled delivery or return picking of the order with its move lines (v0.6).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `picking_id` | `int` |  |  |
| `name` | `str \| None` | `None` |  |
| `state` | `str` |  |  |
| `picking_type_code` | `Literal['outgoing', 'incoming']` |  |  |
| `location_id` | `Many2one` | `None` |  |
| `location_dest_id` | `Many2one` | `None` |  |
| `date_done` | `str \| None` | `None` |  |
| `lines` | `list[FsmMoveLine]` |  |  |

## Class `FsmPickingOutcome`

Read-back outcome of one picking; wizard identifiers only, never a raw action/context dump.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `picking_id` | `int` |  |  |
| `status` | `Literal['validated', 'already_done', 'wizard_required', 'unchanged', 'error', 'not_attempted']` |  |  |
| `state` | `str \| None` | `None` |  |
| `wizard_model` | `str \| None` | `None` |  |
| `wizard_id` | `int \| None` | `None` |  |
| `message` | `str \| None` | `None` |  |

## Class `FsmReturnDraftResult`

Outcome of create_return_draft; ``partial`` keeps the created picking when a later step fails.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `Literal['created', 'denied', 'conflict', 'partial', 'error']` |  |  |
| `picking` | `StockPicking \| None` | `None` |  |
| `attachment` | `BinaryFieldResult \| None` | `None` |  |
| `warnings` | `list[str]` |  |  |

## Class `FsmStageResult`

Before/after stage of complete_fso; ``applied`` is True only when this call changed state.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |
| `status` | `Literal['completed', 'already_complete', 'denied', 'conflict', 'blocked', 'error', 'partial']` |  |  |
| `applied` | `bool` |  |  |
| `from_stage` | `Many2one` | `None` |  |
| `stage_id` | `Many2one` | `None` |  |
| `stage_name` | `str \| None` | `None` |  |
| `method_used` | `str \| None` | `None` |  |
| `warnings` | `list[str]` |  |  |
| `detail` | `str \| None` | `None` |  |
| `activities` | `list[FsmActivityOutcome]` |  |  |
| `activities_applied` | `bool \| None` | `False` |  |

## Class `FsmValidationResult`

Selected batch plus per-picking outcomes; ``ok`` only when every picking reached the terminal state.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ok` | `bool` |  |  |
| `status` | `Literal['validated', 'no_work', 'denied', 'partial', 'blocked', 'error']` |  |  |
| `picking_ids` | `list[int]` |  |  |
| `outcomes` | `list[FsmPickingOutcome]` |  |  |
| `warnings` | `list[str]` |  |  |

## Class `LoadingSummaryLine`

Loaded quantity of one product in one unit of measure.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `product_id` | `int` |  |  |
| `product_name` | `str` |  |  |
| `uom_id` | `int` |  |  |
| `total_qty` | `float` |  |  |

## Alias `Many2one`

Re-exported from [`parrot_tools.odoo.models.entities.Many2one`](API-Reference-parrot_tools.odoo.models.entities).

## Class `ReturnSummaryLine`

Remaining draft-return quantity of one product in one unit of measure.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `product_id` | `int` |  |  |
| `product_name` | `str` |  |  |
| `uom_id` | `int` |  |  |
| `qty_to_return` | `float` |  |  |

## Alias `StockPicking`

Re-exported from [`parrot_tools.odoo.models.entities.StockPicking`](API-Reference-parrot_tools.odoo.models.entities).
