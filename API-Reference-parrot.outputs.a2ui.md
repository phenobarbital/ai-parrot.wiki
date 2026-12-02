# parrot.outputs.a2ui

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/outputs/a2ui/__init__.py)

``parrot.outputs.a2ui`` — A2UI v1.0 rendering core (FEAT-470 / FEAT-273).

Core-side contract for the A2UI output pipeline: the v1.0 wire message models
(envelope-by-key, top-level component props), the serialization layer that
owns the protocol ``version``, the read-only legacy-dialect compatibility
layer, the component catalog with mandatory lowering, and the
capability-declaring renderer registry.

One-way import rule (spec G8): this package MUST NEVER import from
``parrot.bots``, ``parrot.clients``, agents, or DatasetManager. Concrete
renderers live in the ``ai-parrot-visualizations`` satellite.

## Alias `A2UIAgentMessage`

Re-exported from [`parrot.outputs.a2ui.models.A2UIAgentMessage`](API-Reference-parrot.outputs.a2ui.models).

## Alias `A2UIMessageBase`

Re-exported from [`parrot.outputs.a2ui.models.A2UIMessageBase`](API-Reference-parrot.outputs.a2ui.models).

## Alias `A2UIRendererMessage`

Re-exported from [`parrot.outputs.a2ui.models.A2UIRendererMessage`](API-Reference-parrot.outputs.a2ui.models).

## Alias `A2UI_VERSION`

Re-exported from [`parrot.outputs.a2ui.serialization.A2UI_VERSION`](API-Reference-parrot.outputs.a2ui.serialization).

## Alias `Action`

Re-exported from [`parrot.outputs.a2ui.models.Action`](API-Reference-parrot.outputs.a2ui.models).

## Alias `ActionMessage`

Re-exported from [`parrot.outputs.a2ui.models.ActionMessage`](API-Reference-parrot.outputs.a2ui.models).

## Alias `AgentFunctionResponse`

Re-exported from [`parrot.outputs.a2ui.models.AgentFunctionResponse`](API-Reference-parrot.outputs.a2ui.models).

## Alias `CallAgentFunction`

Re-exported from [`parrot.outputs.a2ui.models.CallAgentFunction`](API-Reference-parrot.outputs.a2ui.models).

## Alias `CallRendererFunction`

Re-exported from [`parrot.outputs.a2ui.models.CallRendererFunction`](API-Reference-parrot.outputs.a2ui.models).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Alias `CreateSurface`

Re-exported from [`parrot.outputs.a2ui.models.CreateSurface`](API-Reference-parrot.outputs.a2ui.models).

## Alias `DeleteSurface`

Re-exported from [`parrot.outputs.a2ui.models.DeleteSurface`](API-Reference-parrot.outputs.a2ui.models).

## Alias `ErrorMessage`

Re-exported from [`parrot.outputs.a2ui.models.ErrorMessage`](API-Reference-parrot.outputs.a2ui.models).

## Alias `LinkedDataSource`

Re-exported from [`parrot.outputs.a2ui.linked.LinkedDataSource`](API-Reference-parrot.outputs.a2ui.linked).

## Alias `LinkedSources`

Re-exported from [`parrot.outputs.a2ui.linked.LinkedSources`](API-Reference-parrot.outputs.a2ui.linked).

## Alias `RendererFunctionResponse`

Re-exported from [`parrot.outputs.a2ui.models.RendererFunctionResponse`](API-Reference-parrot.outputs.a2ui.models).

## Alias `TransformSpec`

Re-exported from [`parrot.outputs.a2ui.linked.TransformSpec`](API-Reference-parrot.outputs.a2ui.linked).

## Alias `UpdateComponents`

Re-exported from [`parrot.outputs.a2ui.models.UpdateComponents`](API-Reference-parrot.outputs.a2ui.models).

## Alias `UpdateDataModel`

Re-exported from [`parrot.outputs.a2ui.models.UpdateDataModel`](API-Reference-parrot.outputs.a2ui.models).

## Alias `deserialize`

Re-exported from [`parrot.outputs.a2ui.serialization.deserialize`](API-Reference-parrot.outputs.a2ui.serialization).

## Alias `has_data_sources`

Re-exported from [`parrot.outputs.a2ui.linked.has_data_sources`](API-Reference-parrot.outputs.a2ui.linked).

## Alias `is_binding_expression`

Re-exported from [`parrot.outputs.a2ui.models.is_binding_expression`](API-Reference-parrot.outputs.a2ui.models).

## Alias `is_legacy_envelope`

Re-exported from [`parrot.outputs.a2ui.compat.is_legacy_envelope`](API-Reference-parrot.outputs.a2ui.compat).

## Alias `is_valid_pointer`

Re-exported from [`parrot.outputs.a2ui.models.is_valid_pointer`](API-Reference-parrot.outputs.a2ui.models).

## Alias `iter_jsonl`

Re-exported from [`parrot.outputs.a2ui.serialization.iter_jsonl`](API-Reference-parrot.outputs.a2ui.serialization).

## Alias `normalize_legacy`

Re-exported from [`parrot.outputs.a2ui.compat.normalize_legacy`](API-Reference-parrot.outputs.a2ui.compat).

## Alias `normalize_legacy_component`

Re-exported from [`parrot.outputs.a2ui.compat.normalize_legacy_component`](API-Reference-parrot.outputs.a2ui.compat).

## Alias `serialize`

Re-exported from [`parrot.outputs.a2ui.serialization.serialize`](API-Reference-parrot.outputs.a2ui.serialization).

## Alias `to_jsonl`

Re-exported from [`parrot.outputs.a2ui.serialization.to_jsonl`](API-Reference-parrot.outputs.a2ui.serialization).
