# parrot.knowledge.wiki.decisions.publish

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/publish.py)

All-or-nothing publication of an approved decision batch (FEAT-784 Module 8).

Write order (AC12): (1) batch marker ``pending``; (2) every record of the
batch through the per-record CAS; (3) one CAS flipping the marker to
``published``; (4) only then retire the predecessors the batch supersedes.
A crash before (3) leaves the marker ``pending``, so the eligibility predicate
hides every record of the batch; a retry converges.

## Alias `ADR_REVISION_CONFLICT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_REVISION_CONFLICT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `APPROVAL_UNVERIFIED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.APPROVAL_UNVERIFIED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ApprovalAdapter`

Re-exported from [`parrot.knowledge.wiki.decisions.approvals.ApprovalAdapter`](API-Reference-parrot.knowledge.wiki.decisions.approvals).

## Alias `ApprovalEntry`

Re-exported from [`parrot.knowledge.wiki.decisions.approvals.ApprovalEntry`](API-Reference-parrot.knowledge.wiki.decisions.approvals).

## Alias `ApprovalManifest`

Re-exported from [`parrot.knowledge.wiki.decisions.approvals.ApprovalManifest`](API-Reference-parrot.knowledge.wiki.decisions.approvals).

## Alias `BATCH_MARKER_CATEGORY`

Re-exported from [`parrot.knowledge.wiki.decisions.inventory.BATCH_MARKER_CATEGORY`](API-Reference-parrot.knowledge.wiki.decisions.inventory).

## Alias `BATCH_PARTIAL`

Re-exported from [`parrot.knowledge.wiki.decisions.models.BATCH_PARTIAL`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Class `BatchPublisher`

Publish one approved batch; retries converge to the same result.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | Wiki plane receiving records and the batch marker. |
| `root` | `Path` |  | Repository root; approved spec paths are confined to it. |
| `config` | `DecisionConfig` |  | Decision configuration (inventory bound). |
| `service` | `ConsequenceService` |  | Consequence evaluator used for the ``replay`` check. |
| `approvals` | `ApprovalManifest` |  | Parsed approval manifest. |
| `adapter` | `ApprovalAdapter` |  | Trust check for approval entries. |

### Method `BatchPublisher.publish`

Refuse on stale approval, non-pass replay, or partial batch.

`publish(batch_id: str) -> PublishResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `batch_id` | `str` |  | The approved batch to publish. |

Returns: `PublishResult` — ``published`` after a full write, ``already-published`` with zero writes when the marker is already flipped, ``refused`` otherwise.

## Alias `ConsequenceService`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences.ConsequenceService`](API-Reference-parrot.knowledge.wiki.decisions.consequences).

## Alias `DECISIONS_HEADING`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.DECISIONS_HEADING`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Alias `DecisionConfig`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionConfig`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionDiagnostic`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDiagnostic`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRepository`

Re-exported from [`parrot.knowledge.wiki.decisions.repository.DecisionRepository`](API-Reference-parrot.knowledge.wiki.decisions.repository).

## Class `PublishResult`

Outcome of one ``BatchPublisher.publish`` call.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `batch_id` | `str` |  |
| `written` | `int` |  |
| `retired` | `int` |  |
| `skipped` | `int` |  |
| `status` | `Literal['published', 'already-published', 'refused']` |  |
| `diagnostics` | `list[DecisionDiagnostic]` |  |

## Alias `SEED_HEADING`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.SEED_HEADING`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `batch_marker_id`

Re-exported from [`parrot.knowledge.wiki.decisions.inventory.batch_marker_id`](API-Reference-parrot.knowledge.wiki.decisions.inventory).

## Alias `canonical_block_bytes`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.canonical_block_bytes`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Alias `canonical_json`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.canonical_json`](API-Reference-parrot.knowledge.wiki.decisions.codec).

## Alias `entries_to_records`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.entries_to_records`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Alias `parse_spec_decisions`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.parse_spec_decisions`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).
