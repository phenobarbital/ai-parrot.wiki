# parrot.knowledge.wiki.decisions.approvals

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/approvals.py)

Approval manifest and git-commit trust adapter (FEAT-784 Module 3).

## Alias `APPROVAL_LOCAL_BASE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.APPROVAL_LOCAL_BASE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `APPROVAL_MANIFEST_INVALID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.APPROVAL_MANIFEST_INVALID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `APPROVAL_UNVERIFIED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.APPROVAL_UNVERIFIED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Class `ApprovalAdapter`

Pluggable trust check for an approval entry.

### Method `ApprovalAdapter.verify`

Verify whether an approval entry is authoritative.

`verify(entry: ApprovalEntry, *, spec_text: str) -> tuple[bool, list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `ApprovalEntry` |  |  |
| `spec_text` | `str` |  |  |

Returns: `tuple[bool, list[DecisionDiagnostic]]`

## Class `ApprovalEntry`

One append-only approval event.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['spec', 'seed', 'retirement', 'waiver']` |  |
| `batch_id` | `str` |  |
| `spec_path` | `str` |  |
| `document_id` | `str` |  |
| `entries` | `list[DecisionRef]` |  |
| `block_sha256` | `str` |  |
| `commit` | `str` |  |
| `actor` | `str` |  |
| `recorded_at` | `str` |  |

## Class `ApprovalManifest`

Parsed ``sdd/decisions/approvals.jsonl`` (append-only).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `list[ApprovalEntry]` |  |  |
| `raw` | `bytes` |  |  |

### Method `ApprovalManifest.load`

Load JSONL, allowing distinct seed documents in one coherent approval batch.

`load(path: Path) -> 'ApprovalManifest'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

Returns: `'ApprovalManifest'`

### Method `ApprovalManifest.for_document`

Return entries for one document, in file order.

`for_document(document_id: str) -> list[ApprovalEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `document_id` | `str` |  |  |

Returns: `list[ApprovalEntry]`

### Method `ApprovalManifest.digest`

Return the sha256 digest of raw manifest bytes.

`digest() -> str`

Returns: `str`

## Alias `DECISIONS_HEADING`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.DECISIONS_HEADING`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Alias `DecisionDiagnostic`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDiagnostic`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRef`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Class `GitCommitApprovalAdapter`

Trust an approval only through the git commit that recorded it.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `base_branch` | `str` |  |  |

### Method `GitCommitApprovalAdapter.verify`

Verify commit, ancestry, actor, and required block hashes for an approval.

`verify(entry: ApprovalEntry, *, spec_text: str) -> tuple[bool, list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `ApprovalEntry` |  |  |
| `spec_text` | `str` |  |  |

Returns: `tuple[bool, list[DecisionDiagnostic]]`

## Alias `SEED_HEADING`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.SEED_HEADING`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Alias `canonical_block_bytes`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.canonical_block_bytes`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Alias `parse_spec_decisions`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.parse_spec_decisions`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).
