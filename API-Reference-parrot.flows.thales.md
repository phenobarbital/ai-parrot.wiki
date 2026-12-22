# parrot.flows.thales

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/thales/__init__.py)

"Thales" — research flow with structured citations, decks & final report.

Named after Thales of Miletus (the codename's English spelling; the
Spanish "Tales" survives only in the working slug
``agentcrew-tales-research``, kept for ledger/file continuity).

A domain flow package (``parrot.flows.thales``), following the
``parrot.flows.dev_loop`` application-flow pattern: a planner LLM splits a
user thesis into research angles, parallel research nodes (web search,
deep research, arxiv) gather sourced findings, and deterministic
downstream nodes render research decks into slides, an executive summary,
a final print-CSS document (+ optional PDF), and a summary infographic.

See ``sdd/specs/agentcrew-tales-research.spec.md`` for the full spec.

This ``__init__`` re-exports Module 1's Pydantic contracts (see
``parrot.flows.thales.models``) and the public ``ThalesRunner`` API
(Module 5, ``runner.py``) for convenient top-level import.

## Alias `ArtifactRef`

Re-exported from [`parrot.flows.thales.models.ArtifactRef`](API-Reference-parrot.flows.thales.models).

## Alias `Bibliography`

Re-exported from [`parrot.flows.thales.models.Bibliography`](API-Reference-parrot.flows.thales.models).

## Alias `Finding`

Re-exported from [`parrot.flows.thales.models.Finding`](API-Reference-parrot.flows.thales.models).

## Alias `ResearchAngle`

Re-exported from [`parrot.flows.thales.models.ResearchAngle`](API-Reference-parrot.flows.thales.models).

## Alias `ResearchDeck`

Re-exported from [`parrot.flows.thales.models.ResearchDeck`](API-Reference-parrot.flows.thales.models).

## Alias `SlideSpec`

Re-exported from [`parrot.flows.thales.models.SlideSpec`](API-Reference-parrot.flows.thales.models).

## Alias `SourceClaim`

Re-exported from [`parrot.flows.thales.models.SourceClaim`](API-Reference-parrot.flows.thales.models).

## Alias `ThalesConfig`

Re-exported from [`parrot.flows.thales.models.ThalesConfig`](API-Reference-parrot.flows.thales.models).

## Alias `ThalesResult`

Re-exported from [`parrot.flows.thales.models.ThalesResult`](API-Reference-parrot.flows.thales.models).

## Alias `ThalesRunner`

Re-exported from [`parrot.flows.thales.runner.ThalesRunner`](API-Reference-parrot.flows.thales.runner).
