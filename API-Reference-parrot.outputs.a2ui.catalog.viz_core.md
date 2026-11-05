# parrot.outputs.a2ui.catalog.viz_core

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/viz_core/__init__.py)

The ``viz-core`` A2UI catalog — identity, instructions, and registrations
(FEAT-529 Modules 0 and 2).

``viz-core`` is the third A2UI catalog (alongside the official Basic Catalog
and the Parrot catalog): a library-agnostic, "describe what, never how"
visualization vocabulary. This module carries the catalog's IDENTITY — its
id and its header-level LLM instructions (spec §2 Overview) — and, at the
bottom (AFTER those constants exist — ``graph.py`` imports
``VIZ_CORE_CATALOG_ID`` back from this package, so the order matters),
imports each registered component module for its ``@register_component``
side effect. ``Graph`` (Module 2) is the first and, so far, only one.

:data:`VIZ_CORE_INSTRUCTIONS` is copied VERBATIM from the design artifact's
own ``instructions`` field (vendored at ``catalog/viz_core/spec/catalog.json``,
a copy of ``sdd/proposals/assets/a2ui-viz-core/viz-core.catalog.json`` — not
loaded at runtime by this module; it exists so the ``a2ui-viz-core-charts``
sibling spec has a drift guard to test against later).

## Attribute `VIZ_CORE_CATALOG_ID`

Type: `Final[str]`

## Attribute `VIZ_CORE_INSTRUCTIONS`

Type: `Final[str]`
