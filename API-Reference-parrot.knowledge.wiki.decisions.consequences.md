# parrot.knowledge.wiki.decisions.consequences

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/consequences.py)

Consequence evaluation for spec-declared decisions (FEAT-784 Module 6).

This module half (TASK-5004) is pure: report models, finding fingerprints,
spec canonicalization and the two digests. The evaluator lives below the
``# --- evaluator (TASK-5005) ---`` marker.

## Alias `ADR_SOURCE_UNAVAILABLE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_SOURCE_UNAVAILABLE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `APPROVAL_MANIFEST_INVALID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.APPROVAL_MANIFEST_INVALID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `AUDIT_NOT_CONFIGURED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.AUDIT_NOT_CONFIGURED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ApprovalAdapter`

Re-exported from [`parrot.knowledge.wiki.decisions.approvals.ApprovalAdapter`](API-Reference-parrot.knowledge.wiki.decisions.approvals).

## Alias `ApprovalManifest`

Re-exported from [`parrot.knowledge.wiki.decisions.approvals.ApprovalManifest`](API-Reference-parrot.knowledge.wiki.decisions.approvals).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `BlastRadiusOutput`

Re-exported from [`parrot.knowledge.wiki.structural.service.BlastRadiusOutput`](API-Reference-parrot.knowledge.wiki.structural.service).

## Alias `ConflictWaiver`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.ConflictWaiver`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Class `ConsequenceReport`

Result of evaluating one spec.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `status` | `Status` |  |
| `exit_code` | `int` |  |
| `input_digest` | `str` |  |
| `evaluation_digest` | `str` |  |
| `snapshot` | `SnapshotManifest \| None` |  |
| `findings` | `list[Finding]` |  |
| `diagnostics` | `list[DecisionDiagnostic]` |  |
| `coverage` | `CoverageSummary` |  |

## Class `ConsequenceService`

Deterministic spec-decision evaluator. Zero LLM calls (AC1).

``structural`` MUST be built with ``read_repair=False`` (spec S6) so an
evaluation never rescans or mutates the plane. A read-repairing service is
reported with a ``SNAPSHOT_UNSTABLE`` diagnostic and an ``incomplete``
status rather than trusted.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | Wiki plane holding ADR and structural pages. |
| `root` | `Path` |  | Repository root (confines targets and evidence). |
| `config` | `DecisionConfig` |  | Decision configuration (its digest enters the manifest). |
| `structural` | `StructuralService` |  | Structural service built with ``read_repair=False``. |
| `taxonomy_path` | `Path` |  | ``sdd/taxonomy/subsystems.yaml``. |
| `approvals_path` | `Path` |  | ``sdd/decisions/approvals.jsonl``. |
| `adapter` | `ApprovalAdapter` |  | Trust check for approval entries. |

### Method `ConsequenceService.evaluate`

Evaluate one spec into a report.

Never raises for spec/content faults: status ``invalid``/``incomplete``
carries diagnostics. Precedence invalid > incomplete > conflict > pass;
``skipped`` only when the repo is unconfigured and no block is declared.

`evaluate(spec_path: Path, *, mode: Literal['preview', 'replay'] = 'preview') -> ConsequenceReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec_path` | `Path` |  | Spec path, relative to ``root`` (or absolute). |
| `mode` | `Literal['preview', 'replay']` | `'preview'` | ``preview`` compares against the live plane; ``replay`` excludes the spec's own already-approved batch (AC12). |

Returns: `ConsequenceReport` — The fingerprinted, digested report.

### Method `ConsequenceService.governing`

Full eligible set collected first; ``budget_tokens`` is consumed by the renderer only (G1, AC14).

`governing(spec_path: Path, *, budget_tokens: int = 3000) -> GoverningDossier`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec_path` | `Path` |  | Spec path, relative to ``root`` (or absolute). |
| `budget_tokens` | `int` | `3000` | Rendering budget; never applied here. |

Returns: `GoverningDossier` — The complete governing dossier. A snapshot failure is reported as ``truncated=True`` with no entries rather than raised.

## Class `CoverageSummary`

What the evaluation could and could not see.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `subsystems` | `list[str]` |  |
| `unmapped_tags` | `list[str]` |  |
| `targets_resolved` | `int` |  |
| `targets_total` | `int` |  |
| `impact_complete` | `bool` |  |
| `inventory_complete` | `bool` |  |
| `omitted_ids` | `list[str]` |  |

## Alias `DECISION_REF_HISTORICAL`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DECISION_REF_HISTORICAL`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionConfig`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionConfig`](API-Reference-parrot.knowledge.wiki.decisions.models).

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

## Attribute `EXIT_CODES`

Type: `dict[str, int]`

## Class `Finding`

One stable, fingerprinted consequence finding.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `FindingKind` |  |
| `rule_version` | `int` |  |
| `fingerprint` | `str` |  |
| `participants` | `list[DecisionRef]` |  |
| `scope` | `list[str]` |  |
| `blocking` | `bool` |  |
| `waived_by` | `str \| None` |  |
| `message` | `str` |  |

## Attribute `FindingKind`

## Attribute `GENERATED_HEADINGS`

Type: `tuple[str, ...]`

## Class `GoverningDossier`

The complete governing set; the token budget applies to rendering only.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `entries` | `list[GoverningEntry]` |  |
| `omitted_ids` | `list[str]` |  |
| `searched_subsystems` | `list[str]` |  |
| `empty_plane` | `bool` |  |
| `truncated` | `bool` |  |
| `snapshot` | `SnapshotManifest \| None` |  |

## Class `GoverningEntry`

One eligible decision as shown in ``## Governing Decisions``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `decision_id` | `str` |  |
| `revision` | `int` |  |
| `title` | `str` |  |
| `statement` | `str` |  |
| `normative` | `str \| None` |  |
| `about` | `list[str]` |  |
| `targets` | `list[str]` |  |
| `rationale` | `str` |  |
| `consequences` | `str` |  |
| `supersedes` | `list[DecisionRef]` |  |
| `freshness` | `Literal['current', 'stale', 'missing', 'unverified']` |  |
| `source_path` | `str \| None` |  |

## Alias `InventorySnapshot`

Re-exported from [`parrot.knowledge.wiki.decisions.inventory.InventorySnapshot`](API-Reference-parrot.knowledge.wiki.decisions.inventory).

## Alias `RULES_VERSION`

Re-exported from [`parrot.knowledge.wiki.decisions.inventory.RULES_VERSION`](API-Reference-parrot.knowledge.wiki.decisions.inventory).

## Alias `ResolvedTarget`

Re-exported from [`parrot.knowledge.wiki.decisions.scope.ResolvedTarget`](API-Reference-parrot.knowledge.wiki.decisions.scope).

## Alias `SCOPE_INCOMPLETE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SCOPE_INCOMPLETE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SNAPSHOT_UNSTABLE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SNAPSHOT_UNSTABLE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_BLOCK_MISSING`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_BLOCK_MISSING`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_DANGLING_REF`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_DANGLING_REF`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_INVALID_ID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_INVALID_ID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SUPERSESSION_INVALID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SUPERSESSION_INVALID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SnapshotManifest`

Re-exported from [`parrot.knowledge.wiki.decisions.inventory.SnapshotManifest`](API-Reference-parrot.knowledge.wiki.decisions.inventory).

## Alias `SpecDecisionEntry`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.SpecDecisionEntry`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Alias `SpecDecisionsBlock`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.SpecDecisionsBlock`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Attribute `Status`

## Alias `StructuralService`

Re-exported from [`parrot.knowledge.wiki.structural.service.StructuralService`](API-Reference-parrot.knowledge.wiki.structural.service).

## Alias `TARGET_FOREIGN`

Re-exported from [`parrot.knowledge.wiki.decisions.models.TARGET_FOREIGN`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `TARGET_UNRESOLVED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.TARGET_UNRESOLVED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `TAXONOMY_INVALID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.TAXONOMY_INVALID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `TargetResolver`

Re-exported from [`parrot.knowledge.wiki.decisions.scope.TargetResolver`](API-Reference-parrot.knowledge.wiki.decisions.scope).

## Alias `Taxonomy`

Re-exported from [`parrot.knowledge.wiki.decisions.taxonomy.Taxonomy`](API-Reference-parrot.knowledge.wiki.decisions.taxonomy).

## Alias `WAIVER_INVALID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.WAIVER_INVALID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Function `audit_configured`

Decision audit is configured when the taxonomy OR the approvals manifest exists (spec §2 portability).

`audit_configured(taxonomy_path: Path, approvals_path: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `taxonomy_path` | `Path` |  |  |
| `approvals_path` | `Path` |  |  |

Returns: `bool`

## Alias `canonical_block_bytes`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.canonical_block_bytes`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Function `canonicalize_spec`

Strip generated sections and status, normalizing Markdown to UTF-8 bytes.

`canonicalize_spec(text: str) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `bytes`

## Function `evaluation_digest`

Return the digest of inputs and canonical findings, independent of input order.

`evaluation_digest(input_digest_value: str, findings: list[Finding]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `input_digest_value` | `str` |  |  |
| `findings` | `list[Finding]` |  |  |

Returns: `str`

## Function `finding_fingerprint`

Return the stable fingerprint for one finding's identity fields.

`finding_fingerprint(kind: str, rule_version: int, participants: list[DecisionRef], scope: list[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `rule_version` | `int` |  |  |
| `participants` | `list[DecisionRef]` |  |  |
| `scope` | `list[str]` |  |  |

Returns: `str`

## Function `input_digest`

Return the digest of every input the evaluation reads.

`input_digest(canonical_spec: bytes, block: bytes, waivers: bytes, config_digest: str, manifest: SnapshotManifest | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `canonical_spec` | `bytes` |  |  |
| `block` | `bytes` |  |  |
| `waivers` | `bytes` |  |  |
| `config_digest` | `str` |  |  |
| `manifest` | `SnapshotManifest \| None` |  |  |

Returns: `str`

## Alias `parse_spec_decisions`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.parse_spec_decisions`](API-Reference-parrot.knowledge.wiki.decisions.spec_entries).

## Alias `spec_decision_id`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.spec_decision_id`](API-Reference-parrot.knowledge.wiki.decisions.codec).

## Function `status_precedence`

Return the highest status: invalid, incomplete, conflict, then pass.

`status_precedence(statuses: list[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `statuses` | `list[str]` |  |  |

Returns: `str`

## Alias `verify_freshness`

Re-exported from [`parrot.knowledge.wiki.decisions.evidence.verify_freshness`](API-Reference-parrot.knowledge.wiki.decisions.evidence).
