# parrot.knowledge.retrieval

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/retrieval/__init__.py)

GraphIndex Retrieval Layer (L2) — FEAT-435.

Turns a natural-language question into a bounded, attributable
``ContextBundle`` over the existing structural code graph (L0), with an
optional LLM-synthesized wiki cache (L1) in between.

This package consumes ``parrot.knowledge.graphindex`` (L0) **read-only**
(spec §1.2) and does not modify or refactor the shipped
``GraphExpandedRetriever`` / ``GraphIndexOrigin`` (FEAT-217 / FEAT-379).

See ``sdd/specs/graphindex-retriever.spec.md`` (FEAT-435) for the full
design and invariants.

The public surface here grows task by task; re-export new symbols as they
land so downstream code can do ``from parrot.knowledge.retrieval import X``.

## Alias `CoherenceReport`

Re-exported from [`parrot.knowledge.retrieval.pin.CoherenceReport`](ref:parrot.knowledge.retrieval.pin).

## Alias `CompiledMarkerLexicon`

Re-exported from [`parrot.knowledge.retrieval.lexicon.CompiledMarkerLexicon`](ref:parrot.knowledge.retrieval.lexicon).

## Alias `ContextBundle`

Re-exported from [`parrot.knowledge.retrieval.models.ContextBundle`](ref:parrot.knowledge.retrieval.models).

## Alias `ContextUnit`

Re-exported from [`parrot.knowledge.retrieval.models.ContextUnit`](ref:parrot.knowledge.retrieval.models).

## Alias `DEFAULT_LEXICON`

Re-exported from [`parrot.knowledge.retrieval.lexicon.DEFAULT_LEXICON`](ref:parrot.knowledge.retrieval.lexicon).

## Alias `DerivedSymbolIndex`

Re-exported from [`parrot.knowledge.retrieval.symbols.DerivedSymbolIndex`](ref:parrot.knowledge.retrieval.symbols).

## Alias `DigestScope`

Re-exported from [`parrot.knowledge.retrieval.digest.DigestScope`](ref:parrot.knowledge.retrieval.digest).

## Alias `DirectSymbolPolicy`

Re-exported from [`parrot.knowledge.retrieval.policies.DirectSymbolPolicy`](ref:parrot.knowledge.retrieval.policies).

## Alias `EdgeRef`

Re-exported from [`parrot.knowledge.retrieval.models.EdgeRef`](ref:parrot.knowledge.retrieval.models).

## Alias `EscalationMode`

Re-exported from [`parrot.knowledge.retrieval.escalation.EscalationMode`](ref:parrot.knowledge.retrieval.escalation).

## Alias `EscalationStep`

Re-exported from [`parrot.knowledge.retrieval.classifier.EscalationStep`](ref:parrot.knowledge.retrieval.classifier).

## Alias `Evidence`

Re-exported from [`parrot.knowledge.retrieval.models.Evidence`](ref:parrot.knowledge.retrieval.models).

## Alias `EvidenceOrigin`

Re-exported from [`parrot.knowledge.retrieval.models.EvidenceOrigin`](ref:parrot.knowledge.retrieval.models).

## Alias `GOTCHA_TAGS`

Re-exported from [`parrot.knowledge.retrieval.sections.GOTCHA_TAGS`](ref:parrot.knowledge.retrieval.sections).

## Alias `GeneratorInfo`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.GeneratorInfo`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `GraphStats`

Re-exported from [`parrot.knowledge.retrieval.classifier.GraphStats`](ref:parrot.knowledge.retrieval.classifier).

## Alias `IndexPinMismatchError`

Re-exported from [`parrot.knowledge.retrieval.exceptions.IndexPinMismatchError`](ref:parrot.knowledge.retrieval.exceptions).

## Alias `Interrogative`

Re-exported from [`parrot.knowledge.retrieval.lexicon.Interrogative`](ref:parrot.knowledge.retrieval.lexicon).

## Alias `MarkerLexicon`

Re-exported from [`parrot.knowledge.retrieval.lexicon.MarkerLexicon`](ref:parrot.knowledge.retrieval.lexicon).

## Alias `NodeRef`

Re-exported from [`parrot.knowledge.retrieval.models.NodeRef`](ref:parrot.knowledge.retrieval.models).

## Alias `QueryClass`

Re-exported from [`parrot.knowledge.retrieval.classifier.QueryClass`](ref:parrot.knowledge.retrieval.classifier).

## Alias `QueryClassifier`

Re-exported from [`parrot.knowledge.retrieval.classifier.QueryClassifier`](ref:parrot.knowledge.retrieval.classifier).

## Alias `QueryFeatures`

Re-exported from [`parrot.knowledge.retrieval.features.QueryFeatures`](ref:parrot.knowledge.retrieval.features).

## Alias `RATIONALE_TAGS`

Re-exported from [`parrot.knowledge.retrieval.sections.RATIONALE_TAGS`](ref:parrot.knowledge.retrieval.sections).

## Alias `RESERVED_ORIGINS`

Re-exported from [`parrot.knowledge.retrieval.models.RESERVED_ORIGINS`](ref:parrot.knowledge.retrieval.models).

## Alias `RetrievalBudget`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalBudget`](ref:parrot.knowledge.retrieval.models).

## Alias `RetrievalPolicy`

Re-exported from [`parrot.knowledge.retrieval.policies.RetrievalPolicy`](ref:parrot.knowledge.retrieval.policies).

## Alias `RetrievalPolicyProtocol`

Re-exported from [`parrot.knowledge.retrieval.policies.RetrievalPolicyProtocol`](ref:parrot.knowledge.retrieval.policies).

## Alias `RetrievalRequest`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalRequest`](ref:parrot.knowledge.retrieval.models).

## Alias `RetrievalRoutingDecision`

Re-exported from [`parrot.knowledge.retrieval.classifier.RetrievalRoutingDecision`](ref:parrot.knowledge.retrieval.classifier).

## Alias `SectionKind`

Re-exported from [`parrot.knowledge.retrieval.sections.SectionKind`](ref:parrot.knowledge.retrieval.sections).

## Alias `SectionSelector`

Re-exported from [`parrot.knowledge.retrieval.sections.SectionSelector`](ref:parrot.knowledge.retrieval.sections).

## Alias `Seed`

Re-exported from [`parrot.knowledge.retrieval.policies.Seed`](ref:parrot.knowledge.retrieval.policies).

## Alias `ServingDecision`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.ServingDecision`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `SingleFlight`

Re-exported from [`parrot.knowledge.retrieval.single_flight.SingleFlight`](ref:parrot.knowledge.retrieval.single_flight).

## Alias `SourceDigest`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.SourceDigest`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `StalePinError`

Re-exported from [`parrot.knowledge.retrieval.exceptions.StalePinError`](ref:parrot.knowledge.retrieval.exceptions).

## Alias `Subgraph`

Re-exported from [`parrot.knowledge.retrieval.policies.Subgraph`](ref:parrot.knowledge.retrieval.policies).

## Alias `SufficiencyCheck`

Re-exported from [`parrot.knowledge.retrieval.escalation.SufficiencyCheck`](ref:parrot.knowledge.retrieval.escalation).

## Alias `SufficiencyTrigger`

Re-exported from [`parrot.knowledge.retrieval.escalation.SufficiencyTrigger`](ref:parrot.knowledge.retrieval.escalation).

## Alias `VectorSeedPolicy`

Re-exported from [`parrot.knowledge.retrieval.policies.VectorSeedPolicy`](ref:parrot.knowledge.retrieval.policies).

## Alias `WikiPage`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.WikiPage`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `WikiSection`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.WikiSection`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `WorkspacePin`

Re-exported from [`parrot.knowledge.retrieval.pin.WorkspacePin`](ref:parrot.knowledge.retrieval.pin).

## Alias `check_pin_coherence`

Re-exported from [`parrot.knowledge.retrieval.pin.check_pin_coherence`](ref:parrot.knowledge.retrieval.pin).

## Alias `check_speculation_admission`

Re-exported from [`parrot.knowledge.retrieval.escalation.check_speculation_admission`](ref:parrot.knowledge.retrieval.escalation).

## Alias `compute_coherence_group`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.compute_coherence_group`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `compute_mixed_freshness`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.compute_mixed_freshness`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `compute_page_id`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.compute_page_id`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `derive_digest`

Re-exported from [`parrot.knowledge.retrieval.digest.derive_digest`](ref:parrot.knowledge.retrieval.digest).

## Alias `extract_features`

Re-exported from [`parrot.knowledge.retrieval.features.extract_features`](ref:parrot.knowledge.retrieval.features).

## Alias `invalidate_ancestors`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.invalidate_ancestors`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `invalidate_page`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.invalidate_page`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `invalidate_section`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.invalidate_section`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `read_at_rev`

Re-exported from [`parrot.knowledge.retrieval.pin.read_at_rev`](ref:parrot.knowledge.retrieval.pin).

## Alias `resolve_serving_decision`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.resolve_serving_decision`](ref:parrot.knowledge.retrieval.wiki_cache).

## Alias `resolve_workspace`

Re-exported from [`parrot.knowledge.retrieval.pin.resolve_workspace`](ref:parrot.knowledge.retrieval.pin).

## Alias `run_escalation_ladder`

Re-exported from [`parrot.knowledge.retrieval.escalation.run_escalation_ladder`](ref:parrot.knowledge.retrieval.escalation).

## Alias `selector_for`

Re-exported from [`parrot.knowledge.retrieval.sections.selector_for`](ref:parrot.knowledge.retrieval.sections).
