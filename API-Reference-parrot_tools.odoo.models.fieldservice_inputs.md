# parrot_tools.odoo.models.fieldservice_inputs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/odoo/models/fieldservice_inputs.py)

Inputs of the nine FEAT-936 field-service tools.

## Class `CompleteFsoActivitiesInput`

Input for complete_fso_activities (FEAT-1044).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `order_id` | `int` |  |
| `activity_ids` | `list[int]` |  |

## Class `CompleteFsoInput`

Input for complete_fso.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `order_id` | `int` |  |
| `activity_ids` | `list[int]` |  |

## Class `CreateReturnDraftInput`

Validate order, nonempty lines, nonblank reason and base64 photo before any mutation.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `order_id` | `int` |  |
| `lines` | `list[ReturnLine]` |  |
| `reason` | `str` |  |
| `photo` | `str \| None` |  |

## Class `GetFsoDetailInput`

Input for get_fso_detail (v0.6).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `order_id` | `int` |  |

## Class `GetKioskInput`

Input for get_kiosk.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `location_id` | `int` |  |

## Class `GetLoadingSummaryInput`

Input for get_loading_summary; ``date`` is strict ISO YYYY-MM-DD, default today in the location timezone.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `rep_id` | `int` |  |
| `date` | `str \| None` |  |

## Class `GetReturnSummaryInput`

Input for get_return_summary; same date rules as GetLoadingSummaryInput.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `rep_id` | `int` |  |
| `date` | `str \| None` |  |

## Class `GetTodayFsosInput`

Input for get_today_fsos: the representative (``fsm.person`` id) whose business-day route is listed.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `rep_id` | `int` |  |

## Attribute `MAX_ACTIVITIES`

## Class `ReturnLine`

Positive finite return quantity for a product with unambiguous original-move provenance.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `product_id` | `int` |  |  |
| `quantity` | `float` |  |  |

## Class `ValidateLoadingPickInput`

Input for validate_loading_pick; ``pin`` is a numeric string (leading zeroes kept), never echoed.

## Class `ValidateReturnsInput`

Input for validate_returns; same PIN rules as ValidateLoadingPickInput.
