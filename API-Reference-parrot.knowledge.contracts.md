# parrot.knowledge.contracts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/contracts/__init__.py)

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

Re-exported from [`parrot.knowledge.contracts.models.AnswerKind`](API-Reference-parrot.knowledge.contracts.models).

## Alias `AnswerProvenance`

Re-exported from [`parrot.knowledge.contracts.models.AnswerProvenance`](API-Reference-parrot.knowledge.contracts.models).

## Alias `AnswerRecord`

Re-exported from [`parrot.knowledge.contracts.models.AnswerRecord`](API-Reference-parrot.knowledge.contracts.models).

## Alias `AuthorizationOutcome`

Re-exported from [`parrot.knowledge.contracts.models.AuthorizationOutcome`](API-Reference-parrot.knowledge.contracts.models).

## Alias `CardOrigin`

Re-exported from [`parrot.knowledge.contracts.models.CardOrigin`](API-Reference-parrot.knowledge.contracts.models).

## Alias `Citation`

Re-exported from [`parrot.knowledge.contracts.models.Citation`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ComplianceStandard`

Re-exported from [`parrot.knowledge.contracts.standards.ComplianceStandard`](API-Reference-parrot.knowledge.contracts.standards).

## Alias `ContractAnswer`

Re-exported from [`parrot.knowledge.contracts.models.ContractAnswer`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ContractCard`

Re-exported from [`parrot.knowledge.contracts.models.ContractCard`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ContractHeaderDraft`

Re-exported from [`parrot.knowledge.contracts.models.ContractHeaderDraft`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ContractRelation`

Re-exported from [`parrot.knowledge.contracts.models.ContractRelation`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ContractStatus`

Re-exported from [`parrot.knowledge.contracts.models.ContractStatus`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ContractType`

Re-exported from [`parrot.knowledge.contracts.models.ContractType`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ContractVersion`

Re-exported from [`parrot.knowledge.contracts.models.ContractVersion`](API-Reference-parrot.knowledge.contracts.models).

## Alias `Evidence`

Re-exported from [`parrot.knowledge.contracts.models.Evidence`](API-Reference-parrot.knowledge.contracts.models).

## Alias `Extracted`

Re-exported from [`parrot.knowledge.contracts.models.Extracted`](API-Reference-parrot.knowledge.contracts.models).

## Alias `FieldProvenance`

Re-exported from [`parrot.knowledge.contracts.models.FieldProvenance`](API-Reference-parrot.knowledge.contracts.models).

## Alias `HandoffBrief`

Re-exported from [`parrot.knowledge.contracts.models.HandoffBrief`](API-Reference-parrot.knowledge.contracts.models).

## Alias `IngestItemReport`

Re-exported from [`parrot.knowledge.contracts.models.IngestItemReport`](API-Reference-parrot.knowledge.contracts.models).

## Alias `IngestOutcome`

Re-exported from [`parrot.knowledge.contracts.models.IngestOutcome`](API-Reference-parrot.knowledge.contracts.models).

## Alias `IngestReport`

Re-exported from [`parrot.knowledge.contracts.models.IngestReport`](API-Reference-parrot.knowledge.contracts.models).

## Alias `IngestResult`

Re-exported from [`parrot.knowledge.contracts.models.IngestResult`](API-Reference-parrot.knowledge.contracts.models).

## Alias `Obligation`

Re-exported from [`parrot.knowledge.contracts.models.Obligation`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ObligationClauseDraft`

Re-exported from [`parrot.knowledge.contracts.models.ObligationClauseDraft`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ObligationKind`

Re-exported from [`parrot.knowledge.contracts.models.ObligationKind`](API-Reference-parrot.knowledge.contracts.models).

## Alias `ObligationsDraft`

Re-exported from [`parrot.knowledge.contracts.models.ObligationsDraft`](API-Reference-parrot.knowledge.contracts.models).

## Alias `Obligor`

Re-exported from [`parrot.knowledge.contracts.models.Obligor`](API-Reference-parrot.knowledge.contracts.models).

## Alias `Party`

Re-exported from [`parrot.knowledge.contracts.models.Party`](API-Reference-parrot.knowledge.contracts.models).

## Alias `PartyAlias`

Re-exported from [`parrot.knowledge.contracts.models.PartyAlias`](API-Reference-parrot.knowledge.contracts.models).

## Alias `PartyDraft`

Re-exported from [`parrot.knowledge.contracts.models.PartyDraft`](API-Reference-parrot.knowledge.contracts.models).

## Alias `PartyRole`

Re-exported from [`parrot.knowledge.contracts.models.PartyRole`](API-Reference-parrot.knowledge.contracts.models).

## Alias `PublicationRecord`

Re-exported from [`parrot.knowledge.contracts.models.PublicationRecord`](API-Reference-parrot.knowledge.contracts.models).

## Alias `PublicationState`

Re-exported from [`parrot.knowledge.contracts.models.PublicationState`](API-Reference-parrot.knowledge.contracts.models).

## Alias `PublicationTarget`

Re-exported from [`parrot.knowledge.contracts.models.PublicationTarget`](API-Reference-parrot.knowledge.contracts.models).

## Alias `RelationJudgement`

Re-exported from [`parrot.knowledge.contracts.models.RelationJudgement`](API-Reference-parrot.knowledge.contracts.models).

## Alias `RelationKind`

Re-exported from [`parrot.knowledge.contracts.models.RelationKind`](API-Reference-parrot.knowledge.contracts.models).

## Alias `STANDARDS`

Re-exported from [`parrot.knowledge.contracts.standards.STANDARDS`](API-Reference-parrot.knowledge.contracts.standards).

## Alias `STANDARD_IDS`

Re-exported from [`parrot.knowledge.contracts.standards.STANDARD_IDS`](API-Reference-parrot.knowledge.contracts.standards).

## Alias `Signatory`

Re-exported from [`parrot.knowledge.contracts.models.Signatory`](API-Reference-parrot.knowledge.contracts.models).

## Alias `SignatoryDraft`

Re-exported from [`parrot.knowledge.contracts.models.SignatoryDraft`](API-Reference-parrot.knowledge.contracts.models).

## Alias `SourceDeltaToken`

Re-exported from [`parrot.knowledge.contracts.models.SourceDeltaToken`](API-Reference-parrot.knowledge.contracts.models).

## Alias `SourceFormat`

Re-exported from [`parrot.knowledge.contracts.models.SourceFormat`](API-Reference-parrot.knowledge.contracts.models).

## Alias `SourceItem`

Re-exported from [`parrot.knowledge.contracts.models.SourceItem`](API-Reference-parrot.knowledge.contracts.models).

## Alias `TermSpec`

Re-exported from [`parrot.knowledge.contracts.models.TermSpec`](API-Reference-parrot.knowledge.contracts.models).

## Alias `TocEntry`

Re-exported from [`parrot.knowledge.contracts.models.TocEntry`](API-Reference-parrot.knowledge.contracts.models).

## Alias `VerificationState`

Re-exported from [`parrot.knowledge.contracts.models.VerificationState`](API-Reference-parrot.knowledge.contracts.models).

## Alias `VersionKind`

Re-exported from [`parrot.knowledge.contracts.models.VersionKind`](API-Reference-parrot.knowledge.contracts.models).

## Alias `card_snapshot_payload`

Re-exported from [`parrot.knowledge.contracts.models.card_snapshot_payload`](API-Reference-parrot.knowledge.contracts.models).

## Alias `derive_provenance`

Re-exported from [`parrot.knowledge.contracts.models.derive_provenance`](API-Reference-parrot.knowledge.contracts.models).

## Alias `find_standards`

Re-exported from [`parrot.knowledge.contracts.standards.find_standards`](API-Reference-parrot.knowledge.contracts.standards).

## Alias `get_standard`

Re-exported from [`parrot.knowledge.contracts.standards.get_standard`](API-Reference-parrot.knowledge.contracts.standards).

## Alias `normalize_standard_text`

Re-exported from [`parrot.knowledge.contracts.standards.normalize_standard_text`](API-Reference-parrot.knowledge.contracts.standards).

## Alias `resolve_standard`

Re-exported from [`parrot.knowledge.contracts.standards.resolve_standard`](API-Reference-parrot.knowledge.contracts.standards).
