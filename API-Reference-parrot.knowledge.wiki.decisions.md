# parrot.knowledge.wiki.decisions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/__init__.py)

ADR extraction and decision retrieval (FEAT-578).

Deterministic ingestion of Architecture Decision Records into the wiki
retrieval plane, symbol-to-decision lookup, cited "why" dossiers, and
explicitly labeled candidate generation.

Re-exports the service, its Pydantic contracts, the ``AbstractTool``
wrappers and :class:`DecisionToolkit`. ``review.py`` is deliberately NOT
re-exported here — keeping it off the package surface makes "review is a
maintainer CLI action, never an autonomous agent tool" (spec §2, AC11)
visible in the API shape itself.

Resolution is LAZY (PEP 562: module ``__getattr__``), not eager imports at
module scope. ``project.py`` imports ``decisions.models`` directly
(``from parrot.knowledge.wiki.decisions.models import DecisionConfig``),
which — like any ``pkg.submodule`` import — runs this ``__init__.py``
first. ``decisions.service`` imports ``structural.service``, which imports
``wiki.cli``, which imports ``wiki.federation``, which imports
``wiki.project`` — the very module already being imported. Eagerly
importing ``service``/``toolkit``/``tools`` here would make that a real
import cycle; resolving them only when an attribute is actually accessed
keeps ``decisions.models`` importable standalone, as it always was.

## Alias `BatchPublisher`

Re-exported from [`parrot.knowledge.wiki.decisions.publish.BatchPublisher`](ref:parrot.knowledge.wiki.decisions.publish).

## Alias `CandidateEdit`

Re-exported from [`parrot.knowledge.wiki.decisions.models.CandidateEdit`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `ConsequenceReport`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences.ConsequenceReport`](ref:parrot.knowledge.wiki.decisions.consequences).

## Alias `ConsequenceService`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences.ConsequenceService`](ref:parrot.knowledge.wiki.decisions.consequences).

## Alias `DecisionConfig`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionConfig`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DecisionDossier`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDossier`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DecisionHit`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionHit`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRef`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DecisionService`

Re-exported from [`parrot.knowledge.wiki.decisions.service.DecisionService`](ref:parrot.knowledge.wiki.decisions.service).

## Alias `DecisionTarget`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionTarget`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DecisionToolkit`

Re-exported from [`parrot.knowledge.wiki.decisions.toolkit.DecisionToolkit`](ref:parrot.knowledge.wiki.decisions.toolkit).

## Alias `EvidenceRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.EvidenceRef`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `GenerationResult`

Re-exported from [`parrot.knowledge.wiki.decisions.models.GenerationResult`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `ReviewRequest`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ReviewRequest`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `SyncResult`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SyncResult`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `WikiDecisionGenerateTool`

Re-exported from [`parrot.knowledge.wiki.decisions.tools.WikiDecisionGenerateTool`](ref:parrot.knowledge.wiki.decisions.tools).

## Alias `WikiDecisionWhyTool`

Re-exported from [`parrot.knowledge.wiki.decisions.tools.WikiDecisionWhyTool`](ref:parrot.knowledge.wiki.decisions.tools).

## Alias `WikiDecisionsForSymbolTool`

Re-exported from [`parrot.knowledge.wiki.decisions.tools.WikiDecisionsForSymbolTool`](ref:parrot.knowledge.wiki.decisions.tools).

## Alias `create_decision_tools`

Re-exported from [`parrot.knowledge.wiki.decisions.tools.create_decision_tools`](ref:parrot.knowledge.wiki.decisions.tools).
