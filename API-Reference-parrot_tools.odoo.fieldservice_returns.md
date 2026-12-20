# parrot_tools.odoo.fieldservice_returns

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/odoo/fieldservice_returns.py)

Reverse Transfer (``stock.return.picking``) helpers for ``create_return_draft`` (FEAT-936 v0.6).

Private module: no tools, no exports. Verified call path in spec §8 Q2 and §6 "RPC shape constraints".

## Attribute `Execute`

## Alias `ReturnLine`

Re-exported from [`parrot_tools.odoo.models.fieldservice_inputs.ReturnLine`](API-Reference-parrot_tools.odoo.models.fieldservice_inputs).

## Function `create_return`

Create the wizard with ``header`` + ``lines``, call ``create_returns``, return the action's ``res_id``.

Raises ``OdooError`` when the response is not a ``stock.picking`` action with an integer ``res_id``.

`create_return(execute: Execute, picking_id: int, header: dict[str, Any], lines: list[dict[str, Any]]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execute` | `Execute` |  |  |
| `picking_id` | `int` |  |  |
| `header` | `dict[str, Any]` |  |  |
| `lines` | `list[dict[str, Any]]` |  |  |

Returns: `int`

## Function `open_return_wizard`

Run ``stock.return.picking.onchange`` for ``picking_id`` with named arguments (§6 RPC shape) and the
active_model/active_id/active_ids context.

Returns ``{"header": {...}, "lines": [...]}`` with relational values normalized to ids. A plain ``create``
with only the context yields an empty wizard in the verified deployment; never rely on it.

`open_return_wizard(execute: Execute, picking_id: int) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execute` | `Execute` |  |  |
| `picking_id` | `int` |  |  |

Returns: `dict[str, Any]`

## Function `plan_return_lines`

Map each requested product to exactly one wizard line; set its quantity, zero every other line.

Returns the adjusted lines and warning codes (``product_not_delivered``, ``ambiguous_product``,
``exceeds_returnable``, ``tracked_product_unsupported``, ``unit_unverified``, ``uom_mismatch``, each suffixed ``:<product_id>``);
any warning means the caller writes nothing. ``uom_mismatch``: in Odoo 16 the wizard line is in the product's
base unit while the delivery move may be in another one (e.g. boxes), so the caller's quantity — read in the
move's unit — would be compared and written in a different unit; refused rather than converted.

`plan_return_lines(wizard_lines: list[dict[str, Any]], requested: list[ReturnLine]) -> tuple[list[dict[str, Any]], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wizard_lines` | `list[dict[str, Any]]` |  |  |
| `requested` | `list[ReturnLine]` |  |  |

Returns: `tuple[list[dict[str, Any]], list[str]]`
