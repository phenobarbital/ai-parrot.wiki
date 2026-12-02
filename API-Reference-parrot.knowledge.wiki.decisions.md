# parrot.knowledge.wiki.decisions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/__init__.py)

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

Re-exported from [`parrot.knowledge.wiki.decisions.publish.BatchPublisher`](API-Reference-parrot.knowledge.wiki.decisions.publish).

## Alias `CandidateEdit`

Re-exported from [`parrot.knowledge.wiki.decisions.models.CandidateEdit`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ConsequenceReport`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences.ConsequenceReport`](API-Reference-parrot.knowledge.wiki.decisions.consequences).

## Alias `ConsequenceService`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences.ConsequenceService`](API-Reference-parrot.knowledge.wiki.decisions.consequences).

## Alias `DecisionConfig`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionConfig`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionDossier`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDossier`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionHit`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionHit`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRef`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionService`

Re-exported from [`parrot.knowledge.wiki.decisions.service.DecisionService`](API-Reference-parrot.knowledge.wiki.decisions.service).

## Alias `DecisionTarget`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionTarget`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionToolkit`

Re-exported from `parrot.knowledge.wiki.decisions.toolkit.DecisionToolkit`.

## Alias `EvidenceRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.EvidenceRef`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `GenerationResult`

Re-exported from [`parrot.knowledge.wiki.decisions.models.GenerationResult`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ReviewRequest`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ReviewRequest`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SyncResult`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SyncResult`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `WikiDecisionGenerateTool`

Re-exported from `parrot.knowledge.wiki.decisions.tools.WikiDecisionGenerateTool`.

## Alias `WikiDecisionWhyTool`

Re-exported from `parrot.knowledge.wiki.decisions.tools.WikiDecisionWhyTool`.

## Alias `WikiDecisionsForSymbolTool`

Re-exported from `parrot.knowledge.wiki.decisions.tools.WikiDecisionsForSymbolTool`.

## Alias `create_decision_tools`

Re-exported from `parrot.knowledge.wiki.decisions.tools.create_decision_tools`.
