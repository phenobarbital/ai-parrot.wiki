# parrot.knowledge.retrieval

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/retrieval/__init__.py)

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

Re-exported from [`parrot.knowledge.retrieval.pin.CoherenceReport`](API-Reference-parrot.knowledge.retrieval.pin).

## Alias `CompiledMarkerLexicon`

Re-exported from [`parrot.knowledge.retrieval.lexicon.CompiledMarkerLexicon`](API-Reference-parrot.knowledge.retrieval.lexicon).

## Alias `ContextBundle`

Re-exported from [`parrot.knowledge.retrieval.models.ContextBundle`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `ContextUnit`

Re-exported from [`parrot.knowledge.retrieval.models.ContextUnit`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `DEFAULT_LEXICON`

Re-exported from [`parrot.knowledge.retrieval.lexicon.DEFAULT_LEXICON`](API-Reference-parrot.knowledge.retrieval.lexicon).

## Alias `DerivedSymbolIndex`

Re-exported from [`parrot.knowledge.retrieval.symbols.DerivedSymbolIndex`](API-Reference-parrot.knowledge.retrieval.symbols).

## Alias `DigestScope`

Re-exported from [`parrot.knowledge.retrieval.digest.DigestScope`](API-Reference-parrot.knowledge.retrieval.digest).

## Alias `DirectSymbolPolicy`

Re-exported from [`parrot.knowledge.retrieval.policies.DirectSymbolPolicy`](API-Reference-parrot.knowledge.retrieval.policies).

## Alias `EdgeRef`

Re-exported from [`parrot.knowledge.retrieval.models.EdgeRef`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `EscalationMode`

Re-exported from [`parrot.knowledge.retrieval.escalation.EscalationMode`](API-Reference-parrot.knowledge.retrieval.escalation).

## Alias `EscalationStep`

Re-exported from [`parrot.knowledge.retrieval.classifier.EscalationStep`](API-Reference-parrot.knowledge.retrieval.classifier).

## Alias `Evidence`

Re-exported from [`parrot.knowledge.retrieval.models.Evidence`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `EvidenceOrigin`

Re-exported from [`parrot.knowledge.retrieval.models.EvidenceOrigin`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `GOTCHA_TAGS`

Re-exported from [`parrot.knowledge.retrieval.sections.GOTCHA_TAGS`](API-Reference-parrot.knowledge.retrieval.sections).

## Alias `GeneratorInfo`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.GeneratorInfo`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `GraphStats`

Re-exported from [`parrot.knowledge.retrieval.classifier.GraphStats`](API-Reference-parrot.knowledge.retrieval.classifier).

## Alias `IndexPinMismatchError`

Re-exported from [`parrot.knowledge.retrieval.exceptions.IndexPinMismatchError`](API-Reference-parrot.knowledge.retrieval.exceptions).

## Alias `Interrogative`

Re-exported from [`parrot.knowledge.retrieval.lexicon.Interrogative`](API-Reference-parrot.knowledge.retrieval.lexicon).

## Alias `MarkerLexicon`

Re-exported from [`parrot.knowledge.retrieval.lexicon.MarkerLexicon`](API-Reference-parrot.knowledge.retrieval.lexicon).

## Alias `NodeRef`

Re-exported from [`parrot.knowledge.retrieval.models.NodeRef`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `QueryClass`

Re-exported from [`parrot.knowledge.retrieval.classifier.QueryClass`](API-Reference-parrot.knowledge.retrieval.classifier).

## Alias `QueryClassifier`

Re-exported from [`parrot.knowledge.retrieval.classifier.QueryClassifier`](API-Reference-parrot.knowledge.retrieval.classifier).

## Alias `QueryFeatures`

Re-exported from [`parrot.knowledge.retrieval.features.QueryFeatures`](API-Reference-parrot.knowledge.retrieval.features).

## Alias `RATIONALE_TAGS`

Re-exported from [`parrot.knowledge.retrieval.sections.RATIONALE_TAGS`](API-Reference-parrot.knowledge.retrieval.sections).

## Alias `RESERVED_ORIGINS`

Re-exported from [`parrot.knowledge.retrieval.models.RESERVED_ORIGINS`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `RetrievalBudget`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalBudget`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `RetrievalPolicy`

Re-exported from [`parrot.knowledge.retrieval.policies.RetrievalPolicy`](API-Reference-parrot.knowledge.retrieval.policies).

## Alias `RetrievalPolicyProtocol`

Re-exported from [`parrot.knowledge.retrieval.policies.RetrievalPolicyProtocol`](API-Reference-parrot.knowledge.retrieval.policies).

## Alias `RetrievalRequest`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalRequest`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `RetrievalRoutingDecision`

Re-exported from [`parrot.knowledge.retrieval.classifier.RetrievalRoutingDecision`](API-Reference-parrot.knowledge.retrieval.classifier).

## Alias `SectionKind`

Re-exported from [`parrot.knowledge.retrieval.sections.SectionKind`](API-Reference-parrot.knowledge.retrieval.sections).

## Alias `SectionSelector`

Re-exported from [`parrot.knowledge.retrieval.sections.SectionSelector`](API-Reference-parrot.knowledge.retrieval.sections).

## Alias `Seed`

Re-exported from [`parrot.knowledge.retrieval.policies.Seed`](API-Reference-parrot.knowledge.retrieval.policies).

## Alias `ServingDecision`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.ServingDecision`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `SingleFlight`

Re-exported from [`parrot.knowledge.retrieval.single_flight.SingleFlight`](API-Reference-parrot.knowledge.retrieval.single_flight).

## Alias `SourceDigest`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.SourceDigest`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `StalePinError`

Re-exported from [`parrot.knowledge.retrieval.exceptions.StalePinError`](API-Reference-parrot.knowledge.retrieval.exceptions).

## Alias `Subgraph`

Re-exported from [`parrot.knowledge.retrieval.policies.Subgraph`](API-Reference-parrot.knowledge.retrieval.policies).

## Alias `SufficiencyCheck`

Re-exported from [`parrot.knowledge.retrieval.escalation.SufficiencyCheck`](API-Reference-parrot.knowledge.retrieval.escalation).

## Alias `SufficiencyTrigger`

Re-exported from [`parrot.knowledge.retrieval.escalation.SufficiencyTrigger`](API-Reference-parrot.knowledge.retrieval.escalation).

## Alias `VectorSeedPolicy`

Re-exported from [`parrot.knowledge.retrieval.policies.VectorSeedPolicy`](API-Reference-parrot.knowledge.retrieval.policies).

## Alias `WikiPage`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.WikiPage`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `WikiSection`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.WikiSection`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `WorkspacePin`

Re-exported from [`parrot.knowledge.retrieval.pin.WorkspacePin`](API-Reference-parrot.knowledge.retrieval.pin).

## Alias `check_pin_coherence`

Re-exported from [`parrot.knowledge.retrieval.pin.check_pin_coherence`](API-Reference-parrot.knowledge.retrieval.pin).

## Alias `check_speculation_admission`

Re-exported from [`parrot.knowledge.retrieval.escalation.check_speculation_admission`](API-Reference-parrot.knowledge.retrieval.escalation).

## Alias `compute_coherence_group`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.compute_coherence_group`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `compute_mixed_freshness`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.compute_mixed_freshness`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `compute_page_id`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.compute_page_id`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `derive_digest`

Re-exported from [`parrot.knowledge.retrieval.digest.derive_digest`](API-Reference-parrot.knowledge.retrieval.digest).

## Alias `extract_features`

Re-exported from [`parrot.knowledge.retrieval.features.extract_features`](API-Reference-parrot.knowledge.retrieval.features).

## Alias `invalidate_ancestors`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.invalidate_ancestors`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `invalidate_page`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.invalidate_page`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `invalidate_section`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.invalidate_section`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `read_at_rev`

Re-exported from [`parrot.knowledge.retrieval.pin.read_at_rev`](API-Reference-parrot.knowledge.retrieval.pin).

## Alias `resolve_serving_decision`

Re-exported from [`parrot.knowledge.retrieval.wiki_cache.resolve_serving_decision`](API-Reference-parrot.knowledge.retrieval.wiki_cache).

## Alias `resolve_workspace`

Re-exported from [`parrot.knowledge.retrieval.pin.resolve_workspace`](API-Reference-parrot.knowledge.retrieval.pin).

## Alias `run_escalation_ladder`

Re-exported from [`parrot.knowledge.retrieval.escalation.run_escalation_ladder`](API-Reference-parrot.knowledge.retrieval.escalation).

## Alias `selector_for`

Re-exported from [`parrot.knowledge.retrieval.sections.selector_for`](API-Reference-parrot.knowledge.retrieval.sections).
