# parrot.flows.dev_flow

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_flow/__init__.py)

Dev-flow — SDD-oriented AgentsFlow for feature development (FEAT-412).

A sibling of the operations-oriented :mod:`parrot.flows.dev_loop`, modelling
the *actual* SDD development cycle end-to-end::

    NL request (enhancement | new_feature) ──► ideation (+ HITL Open Questions)
            or an existing SDD document ─────► planner ──► development pool
            ──► synthesis ──► qa ──► draft PR

Only the intake nodes (``dev_flow.dev_intake``, ``dev_flow.ideation``) and
the topology are new: node types, models, session state, streaming,
dispatchers and the runner machinery are all imported from ``dev_loop``
(spec §2 Overview). The flow terminates at a **draft PR against ``dev``** —
never a merge.

See ``sdd/specs/sdd-dev-flow.spec.md`` for the full specification.

Import hygiene mirrors ``dev_loop.__init__``: the light Pydantic contracts
are re-exported eagerly, while the heavier topology/runner symbols are
resolved lazily through :func:`__getattr__` so importing the models never
drags in aiohttp/redis/dispatcher machinery.

## Alias `DevFlowBrief`

Re-exported from [`parrot.flows.dev_flow.models.DevFlowBrief`](ref:parrot.flows.dev_flow.models).

## Alias `DevFlowModelPlan`

Re-exported from [`parrot.flows.dev_flow.models.DevFlowModelPlan`](ref:parrot.flows.dev_flow.models).

## Alias `DevRequestBrief`

Re-exported from [`parrot.flows.dev_flow.models.DevRequestBrief`](ref:parrot.flows.dev_flow.models).

## Alias `DevRequestKind`

Re-exported from [`parrot.flows.dev_flow.models.DevRequestKind`](ref:parrot.flows.dev_flow.models).

## Alias `IdeationOutput`

Re-exported from [`parrot.flows.dev_flow.models.IdeationOutput`](ref:parrot.flows.dev_flow.models).

## Alias `ResearchPartnerPlan`

Re-exported from [`parrot.flows.dev_flow.models.ResearchPartnerPlan`](ref:parrot.flows.dev_flow.models).

## Alias `ReviewPairPlan`

Re-exported from [`parrot.flows.dev_flow.models.ReviewPairPlan`](ref:parrot.flows.dev_flow.models).

## Alias `parse_dev_brief`

Re-exported from [`parrot.flows.dev_flow.models.parse_dev_brief`](ref:parrot.flows.dev_flow.models).

## Alias `resolve_model_plan`

Re-exported from [`parrot.flows.dev_flow.models.resolve_model_plan`](ref:parrot.flows.dev_flow.models).
