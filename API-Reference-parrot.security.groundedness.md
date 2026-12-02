# parrot.security.groundedness

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/security/groundedness/__init__.py)

Deterministic groundedness scoring (FEAT-398, detection-only).

Extracts verifiable hard-data atoms (money, percent, number, date,
identifier) from an agent's final answer and scores them against the
turn's own tool-call evidence — a deterministic, stdlib-only alternative
to an LLM-judge hallucination check. Detection only: this package never
mutates, masks, or blocks a response.

See ``sdd/specs/deterministic-groundedness-scoring.spec.md`` for the full
design. This package exposes Module 1 (atom extraction and normalization),
Module 2 (evidence index, scorer, policy/report models), and Module 3
(``GroundednessGuardrail`` — the FLAG-only OUTPUT-pipeline plugin that
wires the scorer into the unified guardrails infrastructure, FEAT-396).

## Alias `Atom`

Re-exported from [`parrot.security.groundedness.models.Atom`](API-Reference-parrot.security.groundedness.models).

## Alias `AtomKind`

Re-exported from [`parrot.security.groundedness.models.AtomKind`](API-Reference-parrot.security.groundedness.models).

## Alias `AtomVerdict`

Re-exported from [`parrot.security.groundedness.policy.AtomVerdict`](API-Reference-parrot.security.groundedness.policy).

## Alias `EvidenceIndex`

Re-exported from [`parrot.security.groundedness.evidence.EvidenceIndex`](API-Reference-parrot.security.groundedness.evidence).

## Alias `GroundednessGuardrail`

Re-exported from [`parrot.security.groundedness.guardrail.GroundednessGuardrail`](API-Reference-parrot.security.groundedness.guardrail).

## Alias `GroundednessPolicy`

Re-exported from [`parrot.security.groundedness.policy.GroundednessPolicy`](API-Reference-parrot.security.groundedness.policy).

## Alias `GroundednessReport`

Re-exported from [`parrot.security.groundedness.policy.GroundednessReport`](API-Reference-parrot.security.groundedness.policy).

## Alias `GroundednessScorer`

Re-exported from [`parrot.security.groundedness.scorer.GroundednessScorer`](API-Reference-parrot.security.groundedness.scorer).

## Alias `extract_atoms`

Re-exported from [`parrot.security.groundedness.extractors.extract_atoms`](API-Reference-parrot.security.groundedness.extractors).
