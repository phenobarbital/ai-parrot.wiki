# parrot.knowledge.wiki.decisions.inventory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/inventory.py)

Consistent decision inventory snapshot and eligibility predicate (FEAT-784 M5).

## Alias `APPROVAL_UNVERIFIED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.APPROVAL_UNVERIFIED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ApprovalAdapter`

Re-exported from [`parrot.knowledge.wiki.decisions.approvals.ApprovalAdapter`](API-Reference-parrot.knowledge.wiki.decisions.approvals).

## Alias `ApprovalManifest`

Re-exported from [`parrot.knowledge.wiki.decisions.approvals.ApprovalManifest`](API-Reference-parrot.knowledge.wiki.decisions.approvals).

## Attribute `BATCH_MARKER_CATEGORY`

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `DecisionDiagnostic`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDiagnostic`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRef`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRepository`

Re-exported from [`parrot.knowledge.wiki.decisions.repository.DecisionRepository`](API-Reference-parrot.knowledge.wiki.decisions.repository).

## Class `InventorySnapshot`

One consistent read of decision inventory, taxonomy, and approvals.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `eligible` | `list[DecisionRecord]` |  |  |
| `manifest` | `SnapshotManifest` |  |  |
| `diagnostics` | `list[DecisionDiagnostic]` |  |  |
| `heads` | `dict[str, DecisionRef]` |  |  |

### Method `InventorySnapshot.take`

Take a two-phase snapshot, failing when its pages change mid-read.

`take(repo: DecisionRepository, taxonomy: Taxonomy, approvals: ApprovalManifest, adapter: ApprovalAdapter, structural_revision: str, *, store: BaseWikiStore, root: Path, config_digest: str) -> 'InventorySnapshot'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo` | `DecisionRepository` |  |  |
| `taxonomy` | `Taxonomy` |  |  |
| `approvals` | `ApprovalManifest` |  |  |
| `adapter` | `ApprovalAdapter` |  |  |
| `structural_revision` | `str` |  |  |
| `store` | `BaseWikiStore` |  |  |
| `root` | `Path` |  |  |
| `config_digest` | `str` |  |  |

Returns: `'InventorySnapshot'`

### Method `InventorySnapshot.effective_head`

Return the effective record for a decision, if it participated in the snapshot.

`effective_head(decision_id: str) -> DecisionRef | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `decision_id` | `str` |  |  |

Returns: `DecisionRef | None`

### Method `InventorySnapshot.governing`

Return all eligible decisions applicable by domain, target, or explicit reference.

`governing(about: set[str], scope_ids: set[str]) -> list[DecisionRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `about` | `set[str]` |  |  |
| `scope_ids` | `set[str]` |  |  |

Returns: `list[DecisionRecord]`

## Attribute `RULES_VERSION`

## Alias `SNAPSHOT_UNSTABLE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SNAPSHOT_UNSTABLE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SUPERSESSION_INVALID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SUPERSESSION_INVALID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Class `SnapshotManifest`

Every input on which an inventory evaluation depended.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `inventory` | `dict[str, str]` |  |
| `taxonomy_digest` | `str` |  |
| `approvals_digest` | `str` |  |
| `structural_revision` | `str` |  |
| `rules_version` | `int` |  |
| `config_digest` | `str` |  |

## Alias `Taxonomy`

Re-exported from [`parrot.knowledge.wiki.decisions.taxonomy.Taxonomy`](API-Reference-parrot.knowledge.wiki.decisions.taxonomy).

## Function `batch_marker_id`

Return the page id for a batch's visibility marker.

`batch_marker_id(batch_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `batch_id` | `str` |  |  |

Returns: `str`

## Alias `canonical_json`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.canonical_json`](API-Reference-parrot.knowledge.wiki.decisions.codec).

## Function `is_eligible`

Return whether a record is an authoritative active decision.

`is_eligible(record: DecisionRecord, *, approved_batches: frozenset[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |
| `approved_batches` | `frozenset[str]` |  |  |

Returns: `bool`

## Attribute `logger`

## Function `record_hash`

Return the codec's content hash for a decision record.

`record_hash(record: DecisionRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |

Returns: `str`
