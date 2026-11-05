# parrot.outputs.a2ui

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/__init__.py)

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

Re-exported from [`parrot.outputs.a2ui.models.A2UIAgentMessage`](ref:parrot.outputs.a2ui.models).

## Alias `A2UIMessageBase`

Re-exported from [`parrot.outputs.a2ui.models.A2UIMessageBase`](ref:parrot.outputs.a2ui.models).

## Alias `A2UIRendererMessage`

Re-exported from [`parrot.outputs.a2ui.models.A2UIRendererMessage`](ref:parrot.outputs.a2ui.models).

## Alias `A2UI_VERSION`

Re-exported from [`parrot.outputs.a2ui.serialization.A2UI_VERSION`](ref:parrot.outputs.a2ui.serialization).

## Alias `Action`

Re-exported from [`parrot.outputs.a2ui.models.Action`](ref:parrot.outputs.a2ui.models).

## Alias `ActionMessage`

Re-exported from [`parrot.outputs.a2ui.models.ActionMessage`](ref:parrot.outputs.a2ui.models).

## Alias `AgentFunctionResponse`

Re-exported from [`parrot.outputs.a2ui.models.AgentFunctionResponse`](ref:parrot.outputs.a2ui.models).

## Alias `CallAgentFunction`

Re-exported from [`parrot.outputs.a2ui.models.CallAgentFunction`](ref:parrot.outputs.a2ui.models).

## Alias `CallRendererFunction`

Re-exported from [`parrot.outputs.a2ui.models.CallRendererFunction`](ref:parrot.outputs.a2ui.models).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](ref:parrot.outputs.a2ui.models).

## Alias `CreateSurface`

Re-exported from [`parrot.outputs.a2ui.models.CreateSurface`](ref:parrot.outputs.a2ui.models).

## Alias `DeleteSurface`

Re-exported from [`parrot.outputs.a2ui.models.DeleteSurface`](ref:parrot.outputs.a2ui.models).

## Alias `ErrorMessage`

Re-exported from [`parrot.outputs.a2ui.models.ErrorMessage`](ref:parrot.outputs.a2ui.models).

## Alias `LinkedDataSource`

Re-exported from [`parrot.outputs.a2ui.linked.LinkedDataSource`](ref:parrot.outputs.a2ui.linked).

## Alias `LinkedSources`

Re-exported from [`parrot.outputs.a2ui.linked.LinkedSources`](ref:parrot.outputs.a2ui.linked).

## Alias `RendererFunctionResponse`

Re-exported from [`parrot.outputs.a2ui.models.RendererFunctionResponse`](ref:parrot.outputs.a2ui.models).

## Alias `TransformSpec`

Re-exported from [`parrot.outputs.a2ui.linked.TransformSpec`](ref:parrot.outputs.a2ui.linked).

## Alias `UpdateComponents`

Re-exported from [`parrot.outputs.a2ui.models.UpdateComponents`](ref:parrot.outputs.a2ui.models).

## Alias `UpdateDataModel`

Re-exported from [`parrot.outputs.a2ui.models.UpdateDataModel`](ref:parrot.outputs.a2ui.models).

## Alias `deserialize`

Re-exported from [`parrot.outputs.a2ui.serialization.deserialize`](ref:parrot.outputs.a2ui.serialization).

## Alias `has_data_sources`

Re-exported from [`parrot.outputs.a2ui.linked.has_data_sources`](ref:parrot.outputs.a2ui.linked).

## Alias `is_binding_expression`

Re-exported from [`parrot.outputs.a2ui.models.is_binding_expression`](ref:parrot.outputs.a2ui.models).

## Alias `is_legacy_envelope`

Re-exported from [`parrot.outputs.a2ui.compat.is_legacy_envelope`](ref:parrot.outputs.a2ui.compat).

## Alias `is_valid_pointer`

Re-exported from [`parrot.outputs.a2ui.models.is_valid_pointer`](ref:parrot.outputs.a2ui.models).

## Alias `iter_jsonl`

Re-exported from [`parrot.outputs.a2ui.serialization.iter_jsonl`](ref:parrot.outputs.a2ui.serialization).

## Alias `normalize_legacy`

Re-exported from [`parrot.outputs.a2ui.compat.normalize_legacy`](ref:parrot.outputs.a2ui.compat).

## Alias `normalize_legacy_component`

Re-exported from [`parrot.outputs.a2ui.compat.normalize_legacy_component`](ref:parrot.outputs.a2ui.compat).

## Alias `serialize`

Re-exported from [`parrot.outputs.a2ui.serialization.serialize`](ref:parrot.outputs.a2ui.serialization).

## Alias `to_jsonl`

Re-exported from [`parrot.outputs.a2ui.serialization.to_jsonl`](ref:parrot.outputs.a2ui.serialization).
