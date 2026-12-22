# parrot.handlers.llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/llm.py)

LLMClient Handler - HTTP Interface for LLM Clients
==================================================
Allows direct interaction with LLM clients (parrot.clients) without using an Agent/Bot.
Supports configuration via LLMFactory and dynamic ToolManager creation.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Class `LLMClient`

LLMClient Handler - Interface for direct LLM interaction.

### Method `LLMClient.post_init`

`post_init(*args, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `LLMClient.get`

GET handler for clients and models.

`get()`

### Method `LLMClient.post`

POST handler for client interaction.

`post()`

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `SUPPORTED_CLIENTS`

Re-exported from [`parrot.clients.factory.SUPPORTED_CLIENTS`](API-Reference-parrot.clients.factory).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Attribute `logger`

## Alias `with_request_caller`

Re-exported from [`parrot.handlers.caller_context.with_request_caller`](API-Reference-parrot.handlers.caller_context).
