# parrot.bots.flows.authoring

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/flows/authoring/__init__.py)

Author an ``AgentCrew`` or ``AgentsFlow`` from a natural-language request.

A model writes the workflow one node at a time; deterministic code joins the
pieces, validates them against the live registries, and compiles the result
into a real ``CrewDefinition`` or ``FlowDefinition``.

The pipeline::

    request ──► skeleton      (1 call: ids, kinds, one-line purposes)
             ──► node × N     (1 bounded call each, authored concurrently)
             ──► transitions  (1 call)
             ──► assemble     (deterministic)
             ──► validate     (Pydantic → JSON Schema → live registries)
             ──► repair       (1 bounded round, fed the validation report)
             ──► compile      (deterministic → Crew/Flow definition)

Why node-by-node: a per-node call sees only the skeleton digest, its own
stub, and the catalog slice its kind needs — never the other nodes' full
definitions. Workflow size therefore does not drive prompt size.

Why an intermediate ``WorkflowBlueprint`` rather than emitting a definition
directly: the two targets disagree about how agents are referenced, how edges
are named and whether conditions exist at all. The blueprint is engine-neutral
and ``assembler`` absorbs the difference — the same split as
``ExecutionPlan`` → ``to_flow_definition`` in ``parrot.bots.flows.plan``.

Typical use::

    from parrot.bots.flows.authoring import (
        FlowAuthoringOrchestrator, FlowAuthoringRequest,
    )

    orchestrator = FlowAuthoringOrchestrator(planner_llm="openai:gpt-4o")
    result = await orchestrator.build(
        FlowAuthoringRequest(description="a crew that researches a topic, "
                                         "writes a blog post and publishes it")
    )
    result.crew_definition   # ready for AgentCrew.from_definition
    result.capability_gaps   # anything the platform could not satisfy

## Alias `AgentEntry`

Re-exported from [`parrot.bots.flows.authoring.catalog.AgentEntry`](API-Reference-parrot.bots.flows.authoring.catalog).

## Alias `AssemblyError`

Re-exported from [`parrot.bots.flows.authoring.assembler.AssemblyError`](API-Reference-parrot.bots.flows.authoring.assembler).

## Alias `AuthoringProgress`

Re-exported from [`parrot.bots.flows.authoring.contracts.AuthoringProgress`](API-Reference-parrot.bots.flows.authoring.contracts).

## Alias `AuthoringStage`

Re-exported from [`parrot.bots.flows.authoring.contracts.AuthoringStage`](API-Reference-parrot.bots.flows.authoring.contracts).

## Alias `AuthoringStatus`

Re-exported from [`parrot.bots.flows.authoring.contracts.AuthoringStatus`](API-Reference-parrot.bots.flows.authoring.contracts).

## Alias `BlueprintNode`

Re-exported from [`parrot.bots.flows.authoring.blueprint.BlueprintNode`](API-Reference-parrot.bots.flows.authoring.blueprint).

## Alias `BlueprintSkeleton`

Re-exported from [`parrot.bots.flows.authoring.blueprint.BlueprintSkeleton`](API-Reference-parrot.bots.flows.authoring.blueprint).

## Alias `BlueprintTransition`

Re-exported from [`parrot.bots.flows.authoring.blueprint.BlueprintTransition`](API-Reference-parrot.bots.flows.authoring.blueprint).

## Alias `CapabilityGap`

Re-exported from [`parrot.bots.flows.authoring.contracts.CapabilityGap`](API-Reference-parrot.bots.flows.authoring.contracts).

## Alias `ComponentCatalog`

Re-exported from [`parrot.bots.flows.authoring.catalog.ComponentCatalog`](API-Reference-parrot.bots.flows.authoring.catalog).

## Alias `FlowAuthor`

Re-exported from [`parrot.bots.flows.authoring.author.FlowAuthor`](API-Reference-parrot.bots.flows.authoring.author).

## Alias `FlowAuthoringError`

Re-exported from [`parrot.bots.flows.authoring.author.FlowAuthoringError`](API-Reference-parrot.bots.flows.authoring.author).

## Alias `FlowAuthoringOrchestrator`

Re-exported from [`parrot.bots.flows.authoring.orchestrator.FlowAuthoringOrchestrator`](API-Reference-parrot.bots.flows.authoring.orchestrator).

## Alias `FlowAuthoringRequest`

Re-exported from [`parrot.bots.flows.authoring.contracts.FlowAuthoringRequest`](API-Reference-parrot.bots.flows.authoring.contracts).

## Alias `FlowAuthoringResult`

Re-exported from [`parrot.bots.flows.authoring.contracts.FlowAuthoringResult`](API-Reference-parrot.bots.flows.authoring.contracts).

## Alias `NodeStub`

Re-exported from [`parrot.bots.flows.authoring.blueprint.NodeStub`](API-Reference-parrot.bots.flows.authoring.blueprint).

## Alias `NodeTypeEntry`

Re-exported from [`parrot.bots.flows.authoring.catalog.NodeTypeEntry`](API-Reference-parrot.bots.flows.authoring.catalog).

## Alias `ToolEntry`

Re-exported from [`parrot.bots.flows.authoring.catalog.ToolEntry`](API-Reference-parrot.bots.flows.authoring.catalog).

## Alias `ValidationIssue`

Re-exported from [`parrot.bots.flows.authoring.validator.ValidationIssue`](API-Reference-parrot.bots.flows.authoring.validator).

## Alias `ValidationReport`

Re-exported from [`parrot.bots.flows.authoring.validator.ValidationReport`](API-Reference-parrot.bots.flows.authoring.validator).

## Alias `WorkflowBlueprint`

Re-exported from [`parrot.bots.flows.authoring.blueprint.WorkflowBlueprint`](API-Reference-parrot.bots.flows.authoring.blueprint).

## Alias `assemble`

Re-exported from [`parrot.bots.flows.authoring.assembler.assemble`](API-Reference-parrot.bots.flows.authoring.assembler).

## Alias `blueprint_json_schema`

Re-exported from [`parrot.bots.flows.authoring.schemas.blueprint_json_schema`](API-Reference-parrot.bots.flows.authoring.schemas).

## Alias `build_catalog`

Re-exported from [`parrot.bots.flows.authoring.catalog.build_catalog`](API-Reference-parrot.bots.flows.authoring.catalog).

## Alias `node_config_json_schema`

Re-exported from [`parrot.bots.flows.authoring.schemas.node_config_json_schema`](API-Reference-parrot.bots.flows.authoring.schemas).

## Alias `node_json_schema`

Re-exported from [`parrot.bots.flows.authoring.schemas.node_json_schema`](API-Reference-parrot.bots.flows.authoring.schemas).

## Alias `skeleton_json_schema`

Re-exported from [`parrot.bots.flows.authoring.schemas.skeleton_json_schema`](API-Reference-parrot.bots.flows.authoring.schemas).

## Alias `to_crew_definition`

Re-exported from [`parrot.bots.flows.authoring.assembler.to_crew_definition`](API-Reference-parrot.bots.flows.authoring.assembler).

## Alias `to_flow_definition`

Re-exported from [`parrot.bots.flows.authoring.assembler.to_flow_definition`](API-Reference-parrot.bots.flows.authoring.assembler).

## Alias `transitions_json_schema`

Re-exported from [`parrot.bots.flows.authoring.schemas.transitions_json_schema`](API-Reference-parrot.bots.flows.authoring.schemas).

## Alias `validate_against_schema`

Re-exported from [`parrot.bots.flows.authoring.schemas.validate_against_schema`](API-Reference-parrot.bots.flows.authoring.schemas).

## Alias `validate_blueprint`

Re-exported from [`parrot.bots.flows.authoring.validator.validate_blueprint`](API-Reference-parrot.bots.flows.authoring.validator).
