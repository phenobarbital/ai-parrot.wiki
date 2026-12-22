# parrot.outputs.formats.structured_base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-visualizations/src/parrot/outputs/formats/structured_base.py)

FEAT-223 Module 1: Shared structured-output base mixin.

Extracts the deterministic row-extraction + envelope-routing contract common to
all ``structured_*`` renderers (table, chart, map) into a single reusable mixin.

Inherit alongside ``BaseChart`` to adopt the contract without changing
``@register_renderer`` wiring::

    class StructuredTableRenderer(StructuredOutputBase, BaseChart):
        ...

FEAT-473 (Module 4, G1/G4): :meth:`_route_envelope` is the single hook point
where every STRUCTURED_* response ADDITIONALLY dual-emits a spec-conformant
A2UI v1.0 ``CreateSurface`` (via the core
:mod:`parrot.outputs.a2ui.adapters.structured` adapter) alongside its
existing ``response.output``/``response.data`` contract. This never changes
``out``/``explanation`` on failure — the a2ui dual-emit is wrapped in its own
try/except and any error is logged at ``warning``, leaving
``response.a2ui_envelope`` unset (``None``).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `StructuredChartConfig`

Re-exported from [`parrot.models.outputs.StructuredChartConfig`](API-Reference-parrot.models.outputs).

## Alias `StructuredMapConfig`

Re-exported from [`parrot.models.outputs.StructuredMapConfig`](API-Reference-parrot.models.outputs).

## Class `StructuredOutputBase`

Mixin providing the shared contract for all structured-output renderers.

Concrete renderers (table, chart, map) inherit this alongside ``BaseChart``.
The mixin never touches ``@register_renderer`` wiring or the ``BaseChart``
abstract method — it only adds extraction and envelope helpers.

## Alias `StructuredTableConfig`

Re-exported from [`parrot.models.outputs.StructuredTableConfig`](API-Reference-parrot.models.outputs).

## Alias `TableRenderer`

Re-exported from [`parrot.outputs.formats.table.TableRenderer`](API-Reference-parrot.outputs.formats.table).

## Alias `chart_to_surface`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.chart_to_surface`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `map_to_surface`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.map_to_surface`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `serialize`

Re-exported from [`parrot.outputs.a2ui.serialization.serialize`](API-Reference-parrot.outputs.a2ui.serialization).

## Alias `table_to_surface`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.table_to_surface`](API-Reference-parrot.outputs.a2ui.adapters.structured).
