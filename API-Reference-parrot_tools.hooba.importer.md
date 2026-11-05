# parrot_tools.hooba.importer

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/hooba/importer.py)

BBVA statement → purchase-invoice drafts (FEAT-602 M10). Transport-agnostic.

## Alias `BankExpenseRow`

Re-exported from [`parrot_tools.hooba.models.BankExpenseRow`](ref:parrot_tools.hooba.models).

## Class `BbvaImporter`

Plan and apply BBVA rows as Hooba purchase-invoice drafts.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `engine` | `RuleEngine` |  |  |
| `find_contact` | `ContactFinder` |  |  |
| `create_draft` | `DraftCreator` |  |  |
| `account_id` | `Optional[str]` | `None` |  |

### Method `BbvaImporter.plan`

Build drafts for rows not yet completed; returns (planned, manifest, skipped).

`plan(statement: BbvaStatement, *, period: str) -> tuple[list[PlannedDraft], ImportManifest, list[dict]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `statement` | `BbvaStatement` |  |  |
| `period` | `str` |  |  |

Returns: `tuple[list[PlannedDraft], ImportManifest, list[dict]]`

### Method `BbvaImporter.apply`

Create drafts sequentially; persist progress after each receipt (never before).

`apply(planned: list[PlannedDraft], manifest: ImportManifest) -> list[DraftReceipt]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `planned` | `list[PlannedDraft]` |  |  |
| `manifest` | `ImportManifest` |  |  |

Returns: `list[DraftReceipt]`

## Alias `BbvaStatement`

Re-exported from [`parrot_tools.hooba.models.BbvaStatement`](ref:parrot_tools.hooba.models).

## Attribute `CONTACT_THRESHOLD`

## Attribute `ContactFinder`

## Alias `ContactMatch`

Re-exported from [`parrot_tools.hooba.models.ContactMatch`](ref:parrot_tools.hooba.models).

## Alias `DeductibilityVerdict`

Re-exported from [`parrot_tools.hooba.models.DeductibilityVerdict`](ref:parrot_tools.hooba.models).

## Attribute `DraftCreator`

## Alias `DraftReceipt`

Re-exported from [`parrot_tools.hooba.models.DraftReceipt`](ref:parrot_tools.hooba.models).

## Alias `ImportManifest`

Re-exported from [`parrot_tools.hooba.bank.ImportManifest`](ref:parrot_tools.hooba.bank).

## Class `PlannedDraft`

One bank row, its verdict, and the draft it will become.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `row` | `BankExpenseRow` |  |  |
| `verdict` | `DeductibilityVerdict` |  |  |
| `draft` | `PurchaseInvoiceDraft` |  |  |
| `contact` | `Optional[ContactMatch]` | `None` |  |

## Alias `PurchaseInvoiceDraft`

Re-exported from [`parrot_tools.hooba.models.PurchaseInvoiceDraft`](ref:parrot_tools.hooba.models).

## Alias `PurchaseInvoiceLineDraft`

Re-exported from [`parrot_tools.hooba.models.PurchaseInvoiceLineDraft`](ref:parrot_tools.hooba.models).

## Alias `RuleEngine`

Re-exported from [`parrot_tools.hooba.rules.RuleEngine`](ref:parrot_tools.hooba.rules).

## Alias `load_manifest`

Re-exported from [`parrot_tools.hooba.bank.load_manifest`](ref:parrot_tools.hooba.bank).

## Attribute `logger`

## Alias `write_manifest`

Re-exported from [`parrot_tools.hooba.bank.write_manifest`](ref:parrot_tools.hooba.bank).
