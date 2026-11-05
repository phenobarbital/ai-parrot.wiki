# parrot.bots.factory.tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/bots/factory/tools/__init__.py)

Deterministic tools the Agent Factory builders invoke.

These are plain async helpers. They are also exposed as ``@tool``-decorated
callables so the orchestrator/specialist LLMs can invoke them directly when
that is more natural than calling them from Python.

## Alias `finalize_agent_registration`

Re-exported from [`parrot.bots.factory.tools.finalize.finalize_agent_registration`](API-Reference-parrot.bots.factory.tools.finalize).

## Alias `list_available_toolkits`

Re-exported from [`parrot.bots.factory.tools.introspection.list_available_toolkits`](API-Reference-parrot.bots.factory.tools.introspection).

## Alias `list_available_tools`

Re-exported from [`parrot.bots.factory.tools.introspection.list_available_tools`](API-Reference-parrot.bots.factory.tools.introspection).

## Alias `list_registered_agents`

Re-exported from [`parrot.bots.factory.tools.introspection.list_registered_agents`](API-Reference-parrot.bots.factory.tools.introspection).

## Alias `load_agent_definition`

Re-exported from [`parrot.bots.factory.tools.introspection.load_agent_definition`](API-Reference-parrot.bots.factory.tools.introspection).

## Alias `provision_vector_store`

Re-exported from [`parrot.bots.factory.tools.vector_store.provision_vector_store`](API-Reference-parrot.bots.factory.tools.vector_store).

## Alias `register_openapi_toolkit`

Re-exported from [`parrot.bots.factory.tools.openapi_register.register_openapi_toolkit`](API-Reference-parrot.bots.factory.tools.openapi_register).

## Alias `write_agent_yaml`

Re-exported from [`parrot.bots.factory.tools.finalize.write_agent_yaml`](API-Reference-parrot.bots.factory.tools.finalize).
