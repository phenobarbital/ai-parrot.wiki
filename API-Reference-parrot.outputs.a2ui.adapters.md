# parrot.outputs.a2ui.adapters

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/adapters/__init__.py)

Deterministic adapters from legacy Parrot output models to A2UI envelopes.

Each adapter is a **pure function**: same input → byte-identical ``CreateSurface``.
No clocks, no uuids, no network, no LLM tokens — the D1a (tool-producer) lane of
spec FEAT-273 §1/G2 applied to output models that predate the A2UI catalog.

One-way import rule (spec G8): this subpackage imports only the a2ui core plus
pure Pydantic model modules under ``parrot.models``. It MUST NEVER import
``parrot.bots``, ``parrot.clients`` or ``parrot.tools.dataset_manager``.

## Alias `CHART_TYPE_MAP`

Re-exported from [`parrot.outputs.a2ui.adapters.infographic.CHART_TYPE_MAP`](API-Reference-parrot.outputs.a2ui.adapters.infographic).

## Alias `DEFAULT_ROW_LIMIT`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.DEFAULT_ROW_LIMIT`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `LAYER_FEATURES_PATH`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.LAYER_FEATURES_PATH`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `ROWS_PATH`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.ROWS_PATH`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `SCHEMA_VERSION`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.SCHEMA_VERSION`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `chart_to_surface`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.chart_to_surface`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `config_to_component_props`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.config_to_component_props`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `flow_definition_to_graph`

Re-exported from [`parrot.outputs.a2ui.adapters.flow.flow_definition_to_graph`](API-Reference-parrot.outputs.a2ui.adapters.flow).

## Alias `infographic_response_to_envelope`

Re-exported from [`parrot.outputs.a2ui.adapters.infographic.infographic_response_to_envelope`](API-Reference-parrot.outputs.a2ui.adapters.infographic).

## Alias `map_to_surface`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.map_to_surface`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `root_component`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.root_component`](API-Reference-parrot.outputs.a2ui.adapters.structured).

## Alias `table_to_surface`

Re-exported from [`parrot.outputs.a2ui.adapters.structured.table_to_surface`](API-Reference-parrot.outputs.a2ui.adapters.structured).
