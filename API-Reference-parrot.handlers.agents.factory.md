# parrot.handlers.agents.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/agents/factory.py)

HTTP handler for the AgentFactoryOrchestrator.

Endpoint shape:

    POST /api/v1/agents/factory
        body: {description, clone_from?, hints?, category?, auto_approve?}
        returns: FactoryResult-as-JSON

The handler picks up the ``HumanInteractionManager`` from
``request.app["human_manager"]``. If absent, a stub manager that
auto-approves every gate is used — handy for scripted / CI runs.

For real interactive flows, the host application must register the manager
beforehand (typically wiring a ``WebHumanChannel`` or telegram channel).

IMPORTANT: auto_approve=true is restricted to authenticated users with
factory:admin role to prevent registry tampering via unvalidated API calls.

THIN ALIAS (FEAT-467 TASK-2521): this endpoint's request/response
contract is preserved byte-for-byte — it remains the code-generation
entry point via ``AgentFactoryOrchestrator``. The AgentStudio meta-agent
(``parrot.bots.studio.AgentStudioAgent``) absorbs the SAME underlying
YAML-agent flow for its own ``create_yaml_agent`` tool by calling
``parrot.bots.factory.tools.finalize.finalize_agent_registration``
directly — the identical function this orchestrator's finalize step
calls — so both surfaces write agents through one code path. This
handler is untouched beyond this note; no behavior changed.

## Class `AgentFactoryHandler`

POST /api/v1/agents/factory — create a new agent via the factory.

### Method `AgentFactoryHandler.post`

`post() -> web.Response`

Returns: `web.Response`

## Alias `AgentFactoryOrchestrator`

Re-exported from [`parrot.bots.factory.AgentFactoryOrchestrator`](API-Reference-parrot.bots.factory).

## Alias `FactoryRequest`

Re-exported from [`parrot.bots.factory.FactoryRequest`](API-Reference-parrot.bots.factory).

## Alias `FactoryResult`

Re-exported from [`parrot.bots.factory.FactoryResult`](API-Reference-parrot.bots.factory).

## Alias `HumanChannel`

Re-exported from [`parrot.human.channels.HumanChannel`](API-Reference-parrot.human.channels).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanInteractionManager`

Re-exported from [`parrot.human.manager.HumanInteractionManager`](API-Reference-parrot.human.manager).

## Alias `HumanResponse`

Re-exported from [`parrot.human.models.HumanResponse`](API-Reference-parrot.human.models).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Function `build_auto_approve_manager`

Construct a manager whose only channel auto-approves every gate.

`build_auto_approve_manager() -> HumanInteractionManager`

Returns: `HumanInteractionManager`

## Attribute `logger`
