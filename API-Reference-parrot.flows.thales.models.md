# parrot.flows.thales.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/thales/models/__init__.py)

Pydantic v2 contracts for the "Thales" research flow (FEAT-425).

This package is the foundation for ``parrot.flows.thales`` and the
interface the separate ``research-tools-for-agents`` spec implements
against (``SourceClaim`` / ``Finding``). Dependency-light: pydantic +
stdlib only (plus internal cross-imports between the modules of this
package) — no other ``parrot.*`` imports.

See ``sdd/specs/agentcrew-tales-research.spec.md`` §2 "Data Models" for
the authoritative contracts.

## Alias `ArtifactRef`

Re-exported from [`parrot.flows.thales.models.result.ArtifactRef`](API-Reference-parrot.flows.thales.models.result).

## Alias `Bibliography`

Re-exported from [`parrot.flows.thales.models.slides.Bibliography`](API-Reference-parrot.flows.thales.models.slides).

## Alias `Finding`

Re-exported from [`parrot.flows.thales.models.deck.Finding`](API-Reference-parrot.flows.thales.models.deck).

## Alias `ResearchAngle`

Re-exported from [`parrot.flows.thales.models.deck.ResearchAngle`](API-Reference-parrot.flows.thales.models.deck).

## Alias `ResearchDeck`

Re-exported from [`parrot.flows.thales.models.deck.ResearchDeck`](API-Reference-parrot.flows.thales.models.deck).

## Alias `SlideSpec`

Re-exported from [`parrot.flows.thales.models.slides.SlideSpec`](API-Reference-parrot.flows.thales.models.slides).

## Alias `SourceClaim`

Re-exported from [`parrot.flows.thales.models.deck.SourceClaim`](API-Reference-parrot.flows.thales.models.deck).

## Alias `ThalesConfig`

Re-exported from [`parrot.flows.thales.models.config.ThalesConfig`](API-Reference-parrot.flows.thales.models.config).

## Alias `ThalesResult`

Re-exported from [`parrot.flows.thales.models.result.ThalesResult`](API-Reference-parrot.flows.thales.models.result).
