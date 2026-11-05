# parrot.knowledge.contracts

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/contracts/__init__.py)

Contracts card & ontology — the core data plane (FEAT-539).

This package owns typed contract models, the async Postgres catalog,
carding, the contract library, evidence archiving and the ontology /
temporal projections. Toolkit, agents, answer flow, jobs and CLI live in
the tools satellite (``parrot_tools.contracts``); core never imports it.

Models and the seeded compliance standards are exported eagerly. The
heavier services are resolved lazily on first attribute access so that
importing the package does not require asyncpg, arango or a PageIndex
backend to be installed.

## Alias `AnswerKind`

Re-exported from [`parrot.knowledge.contracts.models.AnswerKind`](ref:parrot.knowledge.contracts.models).

## Alias `AnswerProvenance`

Re-exported from [`parrot.knowledge.contracts.models.AnswerProvenance`](ref:parrot.knowledge.contracts.models).

## Alias `AnswerRecord`

Re-exported from [`parrot.knowledge.contracts.models.AnswerRecord`](ref:parrot.knowledge.contracts.models).

## Alias `AuthorizationOutcome`

Re-exported from [`parrot.knowledge.contracts.models.AuthorizationOutcome`](ref:parrot.knowledge.contracts.models).

## Alias `CardOrigin`

Re-exported from [`parrot.knowledge.contracts.models.CardOrigin`](ref:parrot.knowledge.contracts.models).

## Alias `Citation`

Re-exported from [`parrot.knowledge.contracts.models.Citation`](ref:parrot.knowledge.contracts.models).

## Alias `ComplianceStandard`

Re-exported from [`parrot.knowledge.contracts.standards.ComplianceStandard`](ref:parrot.knowledge.contracts.standards).

## Alias `ContractAnswer`

Re-exported from [`parrot.knowledge.contracts.models.ContractAnswer`](ref:parrot.knowledge.contracts.models).

## Alias `ContractCard`

Re-exported from [`parrot.knowledge.contracts.models.ContractCard`](ref:parrot.knowledge.contracts.models).

## Alias `ContractHeaderDraft`

Re-exported from [`parrot.knowledge.contracts.models.ContractHeaderDraft`](ref:parrot.knowledge.contracts.models).

## Alias `ContractRelation`

Re-exported from [`parrot.knowledge.contracts.models.ContractRelation`](ref:parrot.knowledge.contracts.models).

## Alias `ContractStatus`

Re-exported from [`parrot.knowledge.contracts.models.ContractStatus`](ref:parrot.knowledge.contracts.models).

## Alias `ContractType`

Re-exported from [`parrot.knowledge.contracts.models.ContractType`](ref:parrot.knowledge.contracts.models).

## Alias `ContractVersion`

Re-exported from [`parrot.knowledge.contracts.models.ContractVersion`](ref:parrot.knowledge.contracts.models).

## Alias `Evidence`

Re-exported from [`parrot.knowledge.contracts.models.Evidence`](ref:parrot.knowledge.contracts.models).

## Alias `Extracted`

Re-exported from [`parrot.knowledge.contracts.models.Extracted`](ref:parrot.knowledge.contracts.models).

## Alias `FieldProvenance`

Re-exported from [`parrot.knowledge.contracts.models.FieldProvenance`](ref:parrot.knowledge.contracts.models).

## Alias `HandoffBrief`

Re-exported from [`parrot.knowledge.contracts.models.HandoffBrief`](ref:parrot.knowledge.contracts.models).

## Alias `IngestItemReport`

Re-exported from [`parrot.knowledge.contracts.models.IngestItemReport`](ref:parrot.knowledge.contracts.models).

## Alias `IngestOutcome`

Re-exported from [`parrot.knowledge.contracts.models.IngestOutcome`](ref:parrot.knowledge.contracts.models).

## Alias `IngestReport`

Re-exported from [`parrot.knowledge.contracts.models.IngestReport`](ref:parrot.knowledge.contracts.models).

## Alias `IngestResult`

Re-exported from [`parrot.knowledge.contracts.models.IngestResult`](ref:parrot.knowledge.contracts.models).

## Alias `Obligation`

Re-exported from [`parrot.knowledge.contracts.models.Obligation`](ref:parrot.knowledge.contracts.models).

## Alias `ObligationClauseDraft`

Re-exported from [`parrot.knowledge.contracts.models.ObligationClauseDraft`](ref:parrot.knowledge.contracts.models).

## Alias `ObligationKind`

Re-exported from [`parrot.knowledge.contracts.models.ObligationKind`](ref:parrot.knowledge.contracts.models).

## Alias `ObligationsDraft`

Re-exported from [`parrot.knowledge.contracts.models.ObligationsDraft`](ref:parrot.knowledge.contracts.models).

## Alias `Obligor`

Re-exported from [`parrot.knowledge.contracts.models.Obligor`](ref:parrot.knowledge.contracts.models).

## Alias `Party`

Re-exported from [`parrot.knowledge.contracts.models.Party`](ref:parrot.knowledge.contracts.models).

## Alias `PartyAlias`

Re-exported from [`parrot.knowledge.contracts.models.PartyAlias`](ref:parrot.knowledge.contracts.models).

## Alias `PartyDraft`

Re-exported from [`parrot.knowledge.contracts.models.PartyDraft`](ref:parrot.knowledge.contracts.models).

## Alias `PartyRole`

Re-exported from [`parrot.knowledge.contracts.models.PartyRole`](ref:parrot.knowledge.contracts.models).

## Alias `PublicationRecord`

Re-exported from [`parrot.knowledge.contracts.models.PublicationRecord`](ref:parrot.knowledge.contracts.models).

## Alias `PublicationState`

Re-exported from [`parrot.knowledge.contracts.models.PublicationState`](ref:parrot.knowledge.contracts.models).

## Alias `PublicationTarget`

Re-exported from [`parrot.knowledge.contracts.models.PublicationTarget`](ref:parrot.knowledge.contracts.models).

## Alias `RelationJudgement`

Re-exported from [`parrot.knowledge.contracts.models.RelationJudgement`](ref:parrot.knowledge.contracts.models).

## Alias `RelationKind`

Re-exported from [`parrot.knowledge.contracts.models.RelationKind`](ref:parrot.knowledge.contracts.models).

## Alias `STANDARDS`

Re-exported from [`parrot.knowledge.contracts.standards.STANDARDS`](ref:parrot.knowledge.contracts.standards).

## Alias `STANDARD_IDS`

Re-exported from [`parrot.knowledge.contracts.standards.STANDARD_IDS`](ref:parrot.knowledge.contracts.standards).

## Alias `Signatory`

Re-exported from [`parrot.knowledge.contracts.models.Signatory`](ref:parrot.knowledge.contracts.models).

## Alias `SignatoryDraft`

Re-exported from [`parrot.knowledge.contracts.models.SignatoryDraft`](ref:parrot.knowledge.contracts.models).

## Alias `SourceDeltaToken`

Re-exported from [`parrot.knowledge.contracts.models.SourceDeltaToken`](ref:parrot.knowledge.contracts.models).

## Alias `SourceFormat`

Re-exported from [`parrot.knowledge.contracts.models.SourceFormat`](ref:parrot.knowledge.contracts.models).

## Alias `SourceItem`

Re-exported from [`parrot.knowledge.contracts.models.SourceItem`](ref:parrot.knowledge.contracts.models).

## Alias `TermSpec`

Re-exported from [`parrot.knowledge.contracts.models.TermSpec`](ref:parrot.knowledge.contracts.models).

## Alias `TocEntry`

Re-exported from [`parrot.knowledge.contracts.models.TocEntry`](ref:parrot.knowledge.contracts.models).

## Alias `VerificationState`

Re-exported from [`parrot.knowledge.contracts.models.VerificationState`](ref:parrot.knowledge.contracts.models).

## Alias `VersionKind`

Re-exported from [`parrot.knowledge.contracts.models.VersionKind`](ref:parrot.knowledge.contracts.models).

## Alias `card_snapshot_payload`

Re-exported from [`parrot.knowledge.contracts.models.card_snapshot_payload`](ref:parrot.knowledge.contracts.models).

## Alias `derive_provenance`

Re-exported from [`parrot.knowledge.contracts.models.derive_provenance`](ref:parrot.knowledge.contracts.models).

## Alias `find_standards`

Re-exported from [`parrot.knowledge.contracts.standards.find_standards`](ref:parrot.knowledge.contracts.standards).

## Alias `get_standard`

Re-exported from [`parrot.knowledge.contracts.standards.get_standard`](ref:parrot.knowledge.contracts.standards).

## Alias `normalize_standard_text`

Re-exported from [`parrot.knowledge.contracts.standards.normalize_standard_text`](ref:parrot.knowledge.contracts.standards).

## Alias `resolve_standard`

Re-exported from [`parrot.knowledge.contracts.standards.resolve_standard`](ref:parrot.knowledge.contracts.standards).
