# parrot_tools.odoo.fieldservice

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/odoo/fieldservice.py)

OCA Field Service toolkit (FEAT-936): route reads and gated workflow writes over OdooToolkit.

## Alias `AbstractOdooTransport`

Re-exported from [`parrot_tools.odoo.transport.AbstractOdooTransport`](API-Reference-parrot_tools.odoo.transport).

## Alias `CompleteFsoActivitiesInput`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.CompleteFsoActivitiesInput`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Alias `CompleteFsoInput`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.CompleteFsoInput`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Alias `CreateReturnDraftInput`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.CreateReturnDraftInput`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Alias `FsmActivitiesResult`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.FsmActivitiesResult`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Alias `FsmActivity`

Re-exported from [`parrot_tools.odoo.models.fieldservice_entities.FsmActivity`](API-Reference-parrot_tools.odoo.models.fieldservice_entities).

## Alias `FsmActivityOutcome`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.FsmActivityOutcome`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Alias `FsmLocation`

Re-exported from [`parrot_tools.odoo.models.fieldservice_entities.FsmLocation`](API-Reference-parrot_tools.odoo.models.fieldservice_entities).

## Alias `FsmMoveLine`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.FsmMoveLine`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Alias `FsmOrder`

Re-exported from [`parrot_tools.odoo.models.fieldservice_entities.FsmOrder`](API-Reference-parrot_tools.odoo.models.fieldservice_entities).

## Alias `FsmOrderDetail`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.FsmOrderDetail`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Alias `FsmPickingDetail`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.FsmPickingDetail`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Alias `FsmReturnDraftResult`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.FsmReturnDraftResult`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Alias `FsmStageResult`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.FsmStageResult`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Alias `GetFsoDetailInput`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.GetFsoDetailInput`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Alias `GetKioskInput`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.GetKioskInput`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Alias `GetLoadingSummaryInput`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.GetLoadingSummaryInput`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Alias `GetReturnSummaryInput`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.GetReturnSummaryInput`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Alias `GetTodayFsosInput`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.GetTodayFsosInput`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Alias `LoadingSummaryLine`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.LoadingSummaryLine`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Alias `ModelInfo`

Re-exported from [`parrot_tools.odoo.models.envelopes.ModelInfo`](API-Reference-parrot_tools.odoo.models.envelopes).

## Alias `ModelOperations`

Re-exported from [`parrot_tools.odoo.models.envelopes.ModelOperations`](API-Reference-parrot_tools.odoo.models.envelopes).

## Alias `ModelsResult`

Re-exported from [`parrot_tools.odoo.models.envelopes.ModelsResult`](API-Reference-parrot_tools.odoo.models.envelopes).

## Class `OdooFieldServiceToolkit`

OCA route workflow tools with all generic Odoo tools inherited under the 'odoo' prefix.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str \| None` | `None` |  |
| `database` | `str \| None` | `None` |  |
| `username` | `str \| None` | `None` |  |
| `password` | `str \| None` | `None` |  |
| `timeout` | `int \| None` | `None` |  |
| `verify_ssl` | `bool \| None` | `None` |  |
| `protocol` | `Protocol` | `'auto'` |  |
| `transport` | `AbstractOdooTransport \| None` | `None` |  |
| `human_manager` | `HumanInteractionManager \| None` | `None` |  |
| `approval_channel` | `str` | `'telegram'` |  |
| `approval_targets` | `dict[int, list[str]] \| None` | `None` |  |
| `company_id` | `int \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `OdooFieldServiceToolkit.list_models`

List FSM and base models with ACL summaries; preserve base catalog and transport behavior.

`list_models() -> ModelsResult`

Returns: `ModelsResult`

### Method `OdooFieldServiceToolkit.get_today_fsos`

Return the representative's orders for today, in each kiosk's own timezone.

``rep_id`` is an ``fsm.person`` id. Odoo stores no route order for this deployment, so
orders come back by location name then id — this is not a driving sequence.

`get_today_fsos(rep_id: int) -> list[FsmOrder]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rep_id` | `int` |  |  |

Returns: `list[FsmOrder]`

### Method `OdooFieldServiceToolkit.get_kiosk`

Read one kiosk (``fsm.location``); raise when it is missing or inaccessible.

`get_kiosk(location_id: int) -> FsmLocation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `location_id` | `int` |  |  |

Returns: `FsmLocation`

### Method `OdooFieldServiceToolkit.get_fso_detail`

Read one order within the company scope, its kiosk and its non-cancelled pickings with move lines.

Raises ``OdooError`` when the order is missing or outside the configured company. ``returns_pending``
uses the same predicate as ``complete_fso``. Read-only, no approval gate.

`get_fso_detail(order_id: int) -> FsmOrderDetail`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |

Returns: `FsmOrderDetail`

### Method `OdooFieldServiceToolkit.get_loading_summary`

Consolidate the day's outbound (delivery) moves by product and unit of measure.

`get_loading_summary(rep_id: int, date: str | None = None) -> list[LoadingSummaryLine]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rep_id` | `int` |  |  |
| `date` | `str \| None` | `None` |  |

Returns: `list[LoadingSummaryLine]`

### Method `OdooFieldServiceToolkit.get_return_summary`

Summarize the day's pending return moves (incoming pickings not done/cancelled) by product and UoM.

`get_return_summary(rep_id: int, date: str | None = None) -> list[ReturnSummaryLine]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rep_id` | `int` |  |  |
| `date` | `str \| None` | `None` |  |

Returns: `list[ReturnSummaryLine]`

### Method `OdooFieldServiceToolkit.complete_fso`

Complete a field service order, and mark the listed activities done, after ONE approval.

Refused before approval while a required activity would remain todo (activities_pending). Blocked while
returns are pending. Activities are completed first (read back, never replayed); only when all are done is
action_complete called. Never cancels an activity and never writes stage_id directly.

`complete_fso(order_id: int, activity_ids: list[int] | None = None) -> FsmStageResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |
| `activity_ids` | `list[int] \| None` | `None` |  |

Returns: `FsmStageResult`

### Method `OdooFieldServiceToolkit.complete_fso_activities`

Mark activities of a field service order as done after the representative's approval.

One approval covers the whole batch and names every activity and the user recorded as having completed
them. Refused before approval when the order is missing, outside the company, closed or without a
representative, or when an id is unknown, not todo or unnamed. Activities are read back after each write
and never replayed. This tool never completes the order and never cancels an activity.

`complete_fso_activities(order_id: int, activity_ids: list[int]) -> FsmActivitiesResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |
| `activity_ids` | `list[int]` |  |  |

Returns: `FsmActivitiesResult`

### Method `OdooFieldServiceToolkit.create_return_draft`

Create an unvalidated return (Reverse Transfer) after the representative's approval (§8 Q2).

The result is an incoming picking in a non-final state (observed ``assigned``), never ``draft``.
Refusals happen before approval; nothing is replayed after an ambiguous failure.

`create_return_draft(order_id: int, lines: list[ReturnLine], reason: str, photo: str | None = None) -> FsmReturnDraftResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |
| `lines` | `list[ReturnLine]` |  |  |
| `reason` | `str` |  |  |
| `photo` | `str \| None` | `None` |  |

Returns: `FsmReturnDraftResult`

## Alias `OdooToolkit`

Re-exported from [`parrot_tools.odoo.toolkit.OdooToolkit`](API-Reference-parrot_tools.odoo.toolkit).

## Alias `Protocol`

Re-exported from [`parrot_tools.odoo.transport.Protocol`](API-Reference-parrot_tools.odoo.transport).

## Alias `ReturnLine`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.ReturnLine`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Alias `ReturnSummaryLine`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.ReturnSummaryLine`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Alias `StockPicking`

Re-exported from [`parrot_tools.odoo.models.entities.StockPicking`](API-Reference-parrot_tools.odoo.models.entities).

## Alias `activities`

Re-exported from [`parrot_tools.odoo.fieldservice_activities`](API-Reference-parrot_tools.odoo).

## Alias `returns`

Re-exported from [`parrot_tools.odoo.fieldservice_returns`](API-Reference-parrot_tools.odoo).
