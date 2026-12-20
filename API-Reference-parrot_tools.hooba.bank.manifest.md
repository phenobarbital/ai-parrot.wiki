# parrot_tools.hooba.bank.manifest

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/hooba/bank/manifest.py)

Per-statement import manifest for resume and reconciliation (FEAT-602 M8).

## Class `ImportManifest`

Progress of one statement import; ``completed`` maps row_id → purchase_invoice_id.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `statement_digest` | `str` |  |  |
| `period` | `str` |  |  |
| `started_at` | `dt.datetime` |  |  |
| `row_count` | `int` |  |  |
| `completed` | `Dict[str, int]` |  |  |
| `skipped` | `Dict[str, str]` |  |  |

## Alias `checkpoint_dir_for`

Re-exported from [`parrot_tools.business_automation.ingest.checkpoint_dir_for`](API-Reference-parrot_tools.business_automation.ingest).

## Function `load_manifest`

Load a prior manifest or return None. Sync — call via asyncio.to_thread.

`load_manifest(digest: str, account_id: Optional[str] = None) -> Optional[ImportManifest]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `digest` | `str` |  |  |
| `account_id` | `Optional[str]` | `None` |  |

Returns: `Optional[ImportManifest]`

## Function `manifest_path_for`

``$PARROT_STATE_DIR/business_automation/checkpoints/hooba_bbva_import/<digest>.manifest.json``,
or ``.../<account_id>--<digest>.manifest.json`` when ``account_id`` is given.

Two different Hooba accounts sharing one ``$PARROT_STATE_DIR`` that happen to import
byte-identical statement content would otherwise collide on the same manifest file and
corrupt each other's resume/reconcile state. ``account_id`` defaults to ``None`` (the
legacy, unscoped path) so existing direct callers of the manifest helpers are unaffected;
``HoobaToolkit``/``BbvaImporter`` always pass the resolved account id.

`manifest_path_for(digest: str, account_id: Optional[str] = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `digest` | `str` |  |  |
| `account_id` | `Optional[str]` | `None` |  |

Returns: `Path`

## Function `reconcile`

``{rows_in, drafts_out, skipped, delta, reconciled}`` — reconciled iff delta == 0.

``rows_in`` is always ``manifest.row_count`` — the whole statement's stable, persisted
total — and the function deliberately takes no per-run row count at all. On a resumed
or fully-complete re-run, this run's newly-planned count only reflects the remainder
it actually had left to do (often 0), while ``manifest.completed``/``manifest.skipped``
are cumulative across every run; sourcing ``rows_in`` from a per-call remainder would
make a correct, fully-reconciled resume falsely report ``reconciled=False``. Mirrors
the equivalent, explicitly-documented convention in
``business_automation/ingest.py:reconcile()`` (``bundle.row_count`` there, never
``registrations_out`` alone).

`reconcile(manifest: ImportManifest) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manifest` | `ImportManifest` |  |  |

Returns: `Dict[str, Any]`

## Function `write_manifest`

Atomic write, file mode 0o600. Sync — call via asyncio.to_thread.

`write_manifest(manifest: ImportManifest, account_id: Optional[str] = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manifest` | `ImportManifest` |  |  |
| `account_id` | `Optional[str]` | `None` |  |

Returns: `Path`
