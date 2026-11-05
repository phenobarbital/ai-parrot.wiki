# parrot.handlers.llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/handlers/llm.py)

LLMClient Handler - HTTP Interface for LLM Clients
==================================================
Allows direct interaction with LLM clients (parrot.clients) without using an Agent/Bot.
Supports configuration via LLMFactory and dynamic ToolManager creation.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](ref:parrot.models.responses).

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

Re-exported from [`parrot.clients.factory.LLMFactory`](ref:parrot.clients.factory).

## Alias `OutputMode`

Re-exported from [`parrot.outputs.OutputMode`](ref:parrot.outputs).

## Alias `SUPPORTED_CLIENTS`

Re-exported from [`parrot.clients.factory.SUPPORTED_CLIENTS`](ref:parrot.clients.factory).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](ref:parrot.tools.manager).

## Attribute `logger`
