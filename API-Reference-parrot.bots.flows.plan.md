# parrot.bots.flows.plan

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/bots/flows/plan/__init__.py)

Deterministic execution plans for ai-parrot agents.

A thinking model authors an :class:`~.models.ExecutionPlan` once; the plan is
validated statically against the live ``ToolManager``, compiled to a
``FlowDefinition`` and executed by ``AgentsFlow`` with no LLM in the loop.
Tool payloads land in ``WorkingMemory``; only :class:`~.models.ArtifactRef`
facets travel back through the flow context.

Intended location in the repo::

    packages/ai-parrot/src/parrot/bots/flows/plan/

## Alias `AnyPlanNode`

Re-exported from [`parrot.bots.flows.plan.models.AnyPlanNode`](ref:parrot.bots.flows.plan.models).

## Alias `ArtifactRef`

Re-exported from [`parrot.bots.flows.plan.models.ArtifactRef`](ref:parrot.bots.flows.plan.models).

## Alias `DELEGATE_NODE_TYPE`

Re-exported from [`parrot.bots.flows.plan.compile.DELEGATE_NODE_TYPE`](ref:parrot.bots.flows.plan.compile).

## Alias `DelegatePlanNode`

Re-exported from [`parrot.bots.flows.plan.models.DelegatePlanNode`](ref:parrot.bots.flows.plan.models).

## Alias `END_NODE_ID`

Re-exported from [`parrot.bots.flows.plan.compile.END_NODE_ID`](ref:parrot.bots.flows.plan.compile).

## Alias `ExecutionManifest`

Re-exported from [`parrot.bots.flows.plan.models.ExecutionManifest`](ref:parrot.bots.flows.plan.models).

## Alias `ExecutionPlan`

Re-exported from [`parrot.bots.flows.plan.models.ExecutionPlan`](ref:parrot.bots.flows.plan.models).

## Alias `FacetSpec`

Re-exported from [`parrot.bots.flows.plan.models.FacetSpec`](ref:parrot.bots.flows.plan.models).

## Alias `ForEach`

Re-exported from [`parrot.bots.flows.plan.models.ForEach`](ref:parrot.bots.flows.plan.models).

## Alias `GuardCompilationError`

Re-exported from [`parrot.bots.flows.plan.guards.GuardCompilationError`](ref:parrot.bots.flows.plan.guards).

## Alias `PLAN_NODE_TYPE`

Re-exported from [`parrot.bots.flows.plan.compile.PLAN_NODE_TYPE`](ref:parrot.bots.flows.plan.compile).

## Alias `PathError`

Re-exported from [`parrot.bots.flows.plan.paths.PathError`](ref:parrot.bots.flows.plan.paths).

## Alias `PlanGuard`

Re-exported from [`parrot.bots.flows.plan.guards.PlanGuard`](ref:parrot.bots.flows.plan.guards).

## Alias `PlanMetadata`

Re-exported from [`parrot.bots.flows.plan.models.PlanMetadata`](ref:parrot.bots.flows.plan.models).

## Alias `PlanNode`

Re-exported from [`parrot.bots.flows.plan.models.PlanNode`](ref:parrot.bots.flows.plan.models).

## Alias `PlanToolNode`

Re-exported from [`parrot.bots.flows.plan.node.PlanToolNode`](ref:parrot.bots.flows.plan.node).

## Alias `PlanValidationError`

Re-exported from [`parrot.bots.flows.plan.validator.PlanValidationError`](ref:parrot.bots.flows.plan.validator).

## Alias `RetryPolicy`

Re-exported from [`parrot.bots.flows.plan.models.RetryPolicy`](ref:parrot.bots.flows.plan.models).

## Alias `START_NODE_ID`

Re-exported from [`parrot.bots.flows.plan.compile.START_NODE_ID`](ref:parrot.bots.flows.plan.compile).

## Alias `ToolExecutionError`

Re-exported from [`parrot.bots.flows.plan.node.ToolExecutionError`](ref:parrot.bots.flows.plan.node).

## Alias `ValidationIssue`

Re-exported from [`parrot.bots.flows.plan.validator.ValidationIssue`](ref:parrot.bots.flows.plan.validator).

## Alias `ValidationReport`

Re-exported from [`parrot.bots.flows.plan.validator.ValidationReport`](ref:parrot.bots.flows.plan.validator).

## Alias `build_manifest`

Re-exported from [`parrot.bots.flows.plan.node.build_manifest`](ref:parrot.bots.flows.plan.node).

## Alias `compile_guard`

Re-exported from [`parrot.bots.flows.plan.guards.compile_guard`](ref:parrot.bots.flows.plan.guards).

## Alias `compile_path`

Re-exported from [`parrot.bots.flows.plan.paths.compile_path`](ref:parrot.bots.flows.plan.paths).

## Alias `ensure_delegate_node_registered`

Re-exported from [`parrot.bots.flows.plan.compile.ensure_delegate_node_registered`](ref:parrot.bots.flows.plan.compile).

## Alias `ensure_tool_node_registered`

Re-exported from [`parrot.bots.flows.plan.compile.ensure_tool_node_registered`](ref:parrot.bots.flows.plan.compile).

## Alias `estimate_bytes`

Re-exported from [`parrot.bots.flows.plan.facets.estimate_bytes`](ref:parrot.bots.flows.plan.facets).

## Alias `extract_facets`

Re-exported from [`parrot.bots.flows.plan.facets.extract_facets`](ref:parrot.bots.flows.plan.facets).

## Alias `make_tool_node_factory`

Re-exported from [`parrot.bots.flows.plan.node.make_tool_node_factory`](ref:parrot.bots.flows.plan.node).

## Alias `merge_facets`

Re-exported from [`parrot.bots.flows.plan.facets.merge_facets`](ref:parrot.bots.flows.plan.facets).

## Alias `render_key`

Re-exported from [`parrot.bots.flows.plan.paths.render_key`](ref:parrot.bots.flows.plan.paths).

## Alias `select`

Re-exported from [`parrot.bots.flows.plan.paths.select`](ref:parrot.bots.flows.plan.paths).

## Alias `to_flow_definition`

Re-exported from [`parrot.bots.flows.plan.compile.to_flow_definition`](ref:parrot.bots.flows.plan.compile).

## Alias `validate_plan`

Re-exported from [`parrot.bots.flows.plan.validator.validate_plan`](ref:parrot.bots.flows.plan.validator).
