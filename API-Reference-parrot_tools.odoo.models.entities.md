# parrot_tools.odoo.models.entities

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/odoo/models/entities.py)

Pydantic entity models for the most-used Odoo objects.

All models set ``extra='allow'`` so unknown Odoo fields round-trip cleanly:
this lets the toolkit support custom modules and minor schema drift without
requiring a model bump.

Many2one fields in Odoo serialise as ``[id, display_name]`` or ``False`` when
empty; we model them as ``Optional[Many2one]`` (a tuple/list of length 2).
One2many and Many2many serialise as lists of integer ids.

## Class `AccountMove`

Subset of ``account.move`` fields (invoices, bills, journal entries).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `move_type` | `Optional[str]` |  |
| `state` | `Optional[str]` |  |
| `payment_state` | `Optional[str]` |  |
| `partner_id` | `Optional[Many2one]` |  |
| `invoice_date` | `Optional[str]` |  |
| `invoice_date_due` | `Optional[str]` |  |
| `journal_id` | `Optional[Many2one]` |  |
| `currency_id` | `Optional[Many2one]` |  |
| `company_id` | `Optional[Many2one]` |  |
| `invoice_user_id` | `Optional[Many2one]` |  |
| `invoice_origin` | `Optional[str]` |  |
| `ref` | `Optional[str]` |  |
| `amount_untaxed` | `Optional[float]` |  |
| `amount_tax` | `Optional[float]` |  |
| `amount_total` | `Optional[float]` |  |
| `amount_residual` | `Optional[float]` |  |
| `invoice_line_ids` | `Optional[list[int]]` |  |

## Class `AccountMoveLine`

Subset of ``account.move.line`` fields.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `move_id` | `Optional[Many2one]` |  |
| `product_id` | `Optional[Many2one]` |  |
| `quantity` | `Optional[float]` |  |
| `price_unit` | `Optional[float]` |  |
| `price_subtotal` | `Optional[float]` |  |
| `price_total` | `Optional[float]` |  |
| `discount` | `Optional[float]` |  |
| `tax_ids` | `Optional[list[int]]` |  |
| `account_id` | `Optional[Many2one]` |  |
| `debit` | `Optional[float]` |  |
| `credit` | `Optional[float]` |  |
| `balance` | `Optional[float]` |  |

## Class `CrmLead`

Subset of ``crm.lead`` fields.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `type` | `Optional[str]` |  |
| `stage_id` | `Optional[Many2one]` |  |
| `partner_id` | `Optional[Many2one]` |  |
| `contact_name` | `Optional[str]` |  |
| `email_from` | `Optional[str]` |  |
| `phone` | `Optional[str]` |  |
| `mobile` | `Optional[str]` |  |
| `expected_revenue` | `Optional[float]` |  |
| `probability` | `Optional[float]` |  |
| `user_id` | `Optional[Many2one]` |  |
| `team_id` | `Optional[Many2one]` |  |
| `company_id` | `Optional[Many2one]` |  |
| `description` | `Optional[str]` |  |
| `tag_ids` | `Optional[list[int]]` |  |
| `date_deadline` | `Optional[str]` |  |

## Class `HrEmployee`

Subset of ``hr.employee`` fields most agents need.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `job_id` | `Optional[Many2one]` |  |
| `job_title` | `Optional[str]` |  |
| `department_id` | `Optional[Many2one]` |  |
| `parent_id` | `Optional[Many2one]` |  |
| `work_email` | `Optional[str]` |  |
| `work_phone` | `Optional[str]` |  |
| `mobile_phone` | `Optional[str]` |  |
| `company_id` | `Optional[Many2one]` |  |
| `active` | `Optional[bool]` |  |

## Class `HrLeave`

Subset of ``hr.leave`` (leave allocation/request) fields.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `employee_id` | `Optional[Many2one]` |  |
| `holiday_status_id` | `Optional[Many2one]` |  |
| `date_from` | `Optional[str]` |  |
| `date_to` | `Optional[str]` |  |
| `number_of_days` | `Optional[float]` |  |
| `state` | `Optional[str]` |  |
| `name` | `Optional[str]` |  |

## Attribute `Many2one`

## Class `ProductProduct`

Subset of ``product.product`` fields (variants).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `default_code` | `Optional[str]` |  |
| `barcode` | `Optional[str]` |  |
| `list_price` | `Optional[float]` |  |
| `standard_price` | `Optional[float]` |  |
| `qty_available` | `Optional[float]` |  |
| `virtual_available` | `Optional[float]` |  |
| `product_tmpl_id` | `Optional[Many2one]` |  |
| `categ_id` | `Optional[Many2one]` |  |
| `uom_id` | `Optional[Many2one]` |  |
| `active` | `Optional[bool]` |  |

## Class `ProductTemplate`

Subset of ``product.template`` fields.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `default_code` | `Optional[str]` |  |
| `barcode` | `Optional[str]` |  |
| `type` | `Optional[str]` |  |
| `list_price` | `Optional[float]` |  |
| `standard_price` | `Optional[float]` |  |
| `categ_id` | `Optional[Many2one]` |  |
| `uom_id` | `Optional[Many2one]` |  |
| `uom_po_id` | `Optional[Many2one]` |  |
| `sale_ok` | `Optional[bool]` |  |
| `purchase_ok` | `Optional[bool]` |  |
| `active` | `Optional[bool]` |  |
| `description_sale` | `Optional[str]` |  |

## Class `ResPartner`

Subset of ``res.partner`` fields most agents need.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `is_company` | `Optional[bool]` |  |
| `company_type` | `Optional[str]` |  |
| `email` | `Optional[str]` |  |
| `phone` | `Optional[str]` |  |
| `mobile` | `Optional[str]` |  |
| `website` | `Optional[str]` |  |
| `street` | `Optional[str]` |  |
| `street2` | `Optional[str]` |  |
| `city` | `Optional[str]` |  |
| `zip` | `Optional[str]` |  |
| `state_id` | `Optional[Many2one]` |  |
| `country_id` | `Optional[Many2one]` |  |
| `parent_id` | `Optional[Many2one]` |  |
| `vat` | `Optional[str]` |  |
| `ref` | `Optional[str]` |  |
| `customer_rank` | `Optional[int]` |  |
| `supplier_rank` | `Optional[int]` |  |
| `category_id` | `Optional[list[int]]` |  |
| `user_id` | `Optional[Many2one]` |  |
| `lang` | `Optional[str]` |  |
| `active` | `Optional[bool]` |  |

## Class `ResUsers`

Subset of ``res.users`` fields.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `login` | `Optional[str]` |  |
| `name` | `Optional[str]` |  |
| `email` | `Optional[str]` |  |
| `partner_id` | `Optional[Many2one]` |  |
| `active` | `Optional[bool]` |  |
| `company_id` | `Optional[Many2one]` |  |
| `company_ids` | `Optional[list[int]]` |  |
| `groups_id` | `Optional[list[int]]` |  |

## Class `SaleOrder`

Subset of ``sale.order`` fields.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `state` | `Optional[str]` |  |
| `partner_id` | `Optional[Many2one]` |  |
| `partner_invoice_id` | `Optional[Many2one]` |  |
| `partner_shipping_id` | `Optional[Many2one]` |  |
| `date_order` | `Optional[str]` |  |
| `validity_date` | `Optional[str]` |  |
| `user_id` | `Optional[Many2one]` |  |
| `team_id` | `Optional[Many2one]` |  |
| `company_id` | `Optional[Many2one]` |  |
| `currency_id` | `Optional[Many2one]` |  |
| `pricelist_id` | `Optional[Many2one]` |  |
| `payment_term_id` | `Optional[Many2one]` |  |
| `amount_untaxed` | `Optional[float]` |  |
| `amount_tax` | `Optional[float]` |  |
| `amount_total` | `Optional[float]` |  |
| `order_line` | `Optional[list[int]]` |  |
| `invoice_status` | `Optional[str]` |  |
| `client_order_ref` | `Optional[str]` |  |

## Class `SaleOrderLine`

Subset of ``sale.order.line`` fields.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `product_id` | `Optional[Many2one]` |  |
| `product_uom_qty` | `Optional[float]` |  |
| `price_unit` | `Optional[float]` |  |
| `price_subtotal` | `Optional[float]` |  |
| `price_tax` | `Optional[float]` |  |
| `price_total` | `Optional[float]` |  |
| `discount` | `Optional[float]` |  |
| `tax_id` | `Optional[list[int]]` |  |
| `order_id` | `Optional[Many2one]` |  |

## Class `StockPicking`

Subset of ``stock.picking`` fields (delivery / receipt orders).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` |  |
| `state` | `Optional[str]` |  |
| `partner_id` | `Optional[Many2one]` |  |
| `picking_type_id` | `Optional[Many2one]` |  |
| `location_id` | `Optional[Many2one]` |  |
| `location_dest_id` | `Optional[Many2one]` |  |
| `scheduled_date` | `Optional[str]` |  |
| `date_done` | `Optional[str]` |  |
| `origin` | `Optional[str]` |  |
| `move_ids` | `Optional[list[int]]` |  |
