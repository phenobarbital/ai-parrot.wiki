# parrot.security.groundedness.scorer

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/security/groundedness/scorer.py)

Deterministic groundedness scorer.

Classifies each answer atom against the turn's :class:`EvidenceIndex`
(FEAT-398, spec §3 Module 2): exact normalized match -> ``supported``;
numeric match within a precision-aware tolerance (half a unit of the
answer's last stated significant digit) -> ``supported``; same-magnitude
numeric outside that tolerance but within ``contradicted_band`` ->
``contradicted``; otherwise -> ``unsupported``.

Pure, synchronous, deterministic — no LLM, no network call.

## Alias `Atom`

Re-exported from [`parrot.security.groundedness.models.Atom`](API-Reference-parrot.security.groundedness.models).

## Alias `AtomKind`

Re-exported from [`parrot.security.groundedness.models.AtomKind`](API-Reference-parrot.security.groundedness.models).

## Alias `AtomVerdict`

Re-exported from [`parrot.security.groundedness.policy.AtomVerdict`](API-Reference-parrot.security.groundedness.policy).

## Alias `EvidenceIndex`

Re-exported from [`parrot.security.groundedness.evidence.EvidenceIndex`](API-Reference-parrot.security.groundedness.evidence).

## Alias `GroundednessPolicy`

Re-exported from [`parrot.security.groundedness.policy.GroundednessPolicy`](API-Reference-parrot.security.groundedness.policy).

## Alias `GroundednessReport`

Re-exported from [`parrot.security.groundedness.policy.GroundednessReport`](API-Reference-parrot.security.groundedness.policy).

## Class `GroundednessScorer`

Scores an answer's hard-data atoms against a turn's evidence.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `GroundednessPolicy \| None` | `None` | The scoring policy. Defaults to ``GroundednessPolicy()``. |

### Method `GroundednessScorer.score`

Score *answer_text* against *evidence*.

`score(answer_text: str, evidence: EvidenceIndex) -> GroundednessReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `answer_text` | `str` |  | The agent's final answer text for this turn. |
| `evidence` | `EvidenceIndex` |  | The turn's :class:`EvidenceIndex`, built from ``ToolCall.result`` payloads. |

Returns: `GroundednessReport` — The assembled :class:`GroundednessReport`.

## Alias `count_significant_digits`

Re-exported from [`parrot.security.groundedness.normalize.count_significant_digits`](API-Reference-parrot.security.groundedness.normalize).

## Alias `extract_atoms`

Re-exported from [`parrot.security.groundedness.extractors.extract_atoms`](API-Reference-parrot.security.groundedness.extractors).
