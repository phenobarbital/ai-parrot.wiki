# parrot.bots.flows.plan

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/flows/plan/__init__.py)

Deterministic execution plans for ai-parrot agents.

A thinking model authors an :class:`~.models.ExecutionPlan` once; the plan is
validated statically against the live ``ToolManager``, compiled to a
``FlowDefinition`` and executed by ``AgentsFlow`` with no LLM in the loop.
Tool payloads land in ``WorkingMemory``; only :class:`~.models.ArtifactRef`
facets travel back through the flow context.

Intended location in the repo::

    packages/ai-parrot/src/parrot/bots/flows/plan/

## Alias `AnyPlanNode`

Re-exported from [`parrot.bots.flows.plan.models.AnyPlanNode`](API-Reference-parrot.bots.flows.plan.models).

## Alias `ArtifactRef`

Re-exported from [`parrot.bots.flows.plan.models.ArtifactRef`](API-Reference-parrot.bots.flows.plan.models).

## Alias `DELEGATE_NODE_TYPE`

Re-exported from [`parrot.bots.flows.plan.compile.DELEGATE_NODE_TYPE`](API-Reference-parrot.bots.flows.plan.compile).

## Alias `DelegatePlanNode`

Re-exported from [`parrot.bots.flows.plan.models.DelegatePlanNode`](API-Reference-parrot.bots.flows.plan.models).

## Alias `END_NODE_ID`

Re-exported from [`parrot.bots.flows.plan.compile.END_NODE_ID`](API-Reference-parrot.bots.flows.plan.compile).

## Alias `ExecutionManifest`

Re-exported from [`parrot.bots.flows.plan.models.ExecutionManifest`](API-Reference-parrot.bots.flows.plan.models).

## Alias `ExecutionPlan`

Re-exported from [`parrot.bots.flows.plan.models.ExecutionPlan`](API-Reference-parrot.bots.flows.plan.models).

## Alias `FacetSpec`

Re-exported from [`parrot.bots.flows.plan.models.FacetSpec`](API-Reference-parrot.bots.flows.plan.models).

## Alias `ForEach`

Re-exported from [`parrot.bots.flows.plan.models.ForEach`](API-Reference-parrot.bots.flows.plan.models).

## Alias `GuardCompilationError`

Re-exported from [`parrot.bots.flows.plan.guards.GuardCompilationError`](API-Reference-parrot.bots.flows.plan.guards).

## Alias `PLAN_NODE_TYPE`

Re-exported from [`parrot.bots.flows.plan.compile.PLAN_NODE_TYPE`](API-Reference-parrot.bots.flows.plan.compile).

## Alias `PathError`

Re-exported from [`parrot.bots.flows.plan.paths.PathError`](API-Reference-parrot.bots.flows.plan.paths).

## Alias `PlanGuard`

Re-exported from [`parrot.bots.flows.plan.guards.PlanGuard`](API-Reference-parrot.bots.flows.plan.guards).

## Alias `PlanMetadata`

Re-exported from [`parrot.bots.flows.plan.models.PlanMetadata`](API-Reference-parrot.bots.flows.plan.models).

## Alias `PlanNode`

Re-exported from [`parrot.bots.flows.plan.models.PlanNode`](API-Reference-parrot.bots.flows.plan.models).

## Alias `PlanToolNode`

Re-exported from [`parrot.bots.flows.plan.node.PlanToolNode`](API-Reference-parrot.bots.flows.plan.node).

## Alias `PlanValidationError`

Re-exported from [`parrot.bots.flows.plan.validator.PlanValidationError`](API-Reference-parrot.bots.flows.plan.validator).

## Alias `RetryPolicy`

Re-exported from [`parrot.bots.flows.plan.models.RetryPolicy`](API-Reference-parrot.bots.flows.plan.models).

## Alias `START_NODE_ID`

Re-exported from [`parrot.bots.flows.plan.compile.START_NODE_ID`](API-Reference-parrot.bots.flows.plan.compile).

## Alias `ToolExecutionError`

Re-exported from [`parrot.bots.flows.plan.node.ToolExecutionError`](API-Reference-parrot.bots.flows.plan.node).

## Alias `ValidationIssue`

Re-exported from [`parrot.bots.flows.plan.validator.ValidationIssue`](API-Reference-parrot.bots.flows.plan.validator).

## Alias `ValidationReport`

Re-exported from [`parrot.bots.flows.plan.validator.ValidationReport`](API-Reference-parrot.bots.flows.plan.validator).

## Alias `build_manifest`

Re-exported from [`parrot.bots.flows.plan.node.build_manifest`](API-Reference-parrot.bots.flows.plan.node).

## Alias `compile_guard`

Re-exported from [`parrot.bots.flows.plan.guards.compile_guard`](API-Reference-parrot.bots.flows.plan.guards).

## Alias `compile_path`

Re-exported from [`parrot.bots.flows.plan.paths.compile_path`](API-Reference-parrot.bots.flows.plan.paths).

## Alias `ensure_delegate_node_registered`

Re-exported from [`parrot.bots.flows.plan.compile.ensure_delegate_node_registered`](API-Reference-parrot.bots.flows.plan.compile).

## Alias `ensure_tool_node_registered`

Re-exported from [`parrot.bots.flows.plan.compile.ensure_tool_node_registered`](API-Reference-parrot.bots.flows.plan.compile).

## Alias `estimate_bytes`

Re-exported from [`parrot.bots.flows.plan.facets.estimate_bytes`](API-Reference-parrot.bots.flows.plan.facets).

## Alias `extract_facets`

Re-exported from [`parrot.bots.flows.plan.facets.extract_facets`](API-Reference-parrot.bots.flows.plan.facets).

## Alias `make_tool_node_factory`

Re-exported from [`parrot.bots.flows.plan.node.make_tool_node_factory`](API-Reference-parrot.bots.flows.plan.node).

## Alias `merge_facets`

Re-exported from [`parrot.bots.flows.plan.facets.merge_facets`](API-Reference-parrot.bots.flows.plan.facets).

## Alias `render_key`

Re-exported from [`parrot.bots.flows.plan.paths.render_key`](API-Reference-parrot.bots.flows.plan.paths).

## Alias `select`

Re-exported from [`parrot.bots.flows.plan.paths.select`](API-Reference-parrot.bots.flows.plan.paths).

## Alias `to_flow_definition`

Re-exported from [`parrot.bots.flows.plan.compile.to_flow_definition`](API-Reference-parrot.bots.flows.plan.compile).

## Alias `validate_plan`

Re-exported from [`parrot.bots.flows.plan.validator.validate_plan`](API-Reference-parrot.bots.flows.plan.validator).
