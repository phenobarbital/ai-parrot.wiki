# parrot_tools.research

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/research/__init__.py)

Research tools for AI-Parrot agents (FEAT-426).

Direct, structured access to authoritative open-data and academic-research
sources — ``OpenDataToolkit``, ``AcademicResearchToolkit``, and the
cross-category ``ResearchRouter`` dispatch tool.

These imports are side-effect free: every optional third-party library
(``wbgapi``, ``sdmx1``, ``habanero``, ``biopython``, ``arxiv``) is guarded
by ``try/except ImportError`` inside its owning module, so importing this
package works even without the ``research`` extra installed — the guarded
methods simply report a clear, actionable error instead of raising.

## Alias `AcademicResearchToolkit`

Re-exported from [`parrot_tools.research.academic.AcademicResearchToolkit`](ref:parrot_tools.research.academic).

## Alias `BaseResearchToolkit`

Re-exported from [`parrot_tools.research.base.BaseResearchToolkit`](ref:parrot_tools.research.base).

## Alias `Citation`

Re-exported from [`parrot_tools.research.models.Citation`](ref:parrot_tools.research.models).

## Alias `DatasetResult`

Re-exported from [`parrot_tools.research.models.DatasetResult`](ref:parrot_tools.research.models).

## Alias `IndicatorValue`

Re-exported from [`parrot_tools.research.models.IndicatorValue`](ref:parrot_tools.research.models).

## Alias `OpenDataToolkit`

Re-exported from [`parrot_tools.research.open_data.OpenDataToolkit`](ref:parrot_tools.research.open_data).

## Alias `PaperResult`

Re-exported from [`parrot_tools.research.models.PaperResult`](ref:parrot_tools.research.models).

## Alias `ResearchResult`

Re-exported from [`parrot_tools.research.models.ResearchResult`](ref:parrot_tools.research.models).

## Alias `ResearchRouter`

Re-exported from [`parrot_tools.research.router.ResearchRouter`](ref:parrot_tools.research.router).

## Alias `ResearchRouterArgs`

Re-exported from [`parrot_tools.research.router.ResearchRouterArgs`](ref:parrot_tools.research.router).
