# parrot.handlers.prompt

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/prompt.py)

HTTP handler for runtime system-prompt fine-tuning — ``/api/v1/agents/prompt``.

Lets an authenticated user load the *current* prompt definition of a live
agent, edit every layer of its ``PromptBuilder`` (semantic fields **and** raw
layer templates), request LLM-assisted suggestions driven by a meta-prompting
framework document, test the edits against an ephemeral clone, and finally
save them onto the live in-memory instance.

The changes are **in-memory only** — they live on the ``BotManager``'s bot
instance for the process lifetime and are lost on restart. This is a
fine-tuning / playground surface, not a persistence layer.

Workflow (mirrors the phases requested in FEAT prompt-tuner):
    1. The user picks an agent (``{agent_name}`` in the URL).
    2. ``GET`` resolves the live instance from the ``BotManager``.
    3. ``GET`` returns every part that constitutes the agent's prompt
       (semantic fields + layer templates + the fully-rendered prompt).
    4. ``PATCH`` records edits in a per-user **session draft** (the in-memory
       working copy) without touching the live bot.
    5. ``POST .../suggest`` asks a lightweight LLM (Claude Haiku by default)
       — primed with the meta-prompting doc — to propose concrete edits.
    6. ``POST .../test`` builds an ephemeral clone with the draft applied and
       runs a query against it.
    7. ``POST .../save`` applies the draft to the live instance.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `BEHAVIOR_LAYER`

Re-exported from [`parrot.bots.prompts.layers.BEHAVIOR_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `BotManager`

Re-exported from [`parrot.manager.BotManager`](API-Reference-parrot.manager).

## Attribute `DEFAULT_TUNER_LLM`

## Attribute `DRAFT_PREFIX`

## Alias `IDENTITY_LAYER`

Re-exported from [`parrot.bots.prompts.layers.IDENTITY_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `KNOWLEDGE_LAYER`

Re-exported from [`parrot.bots.prompts.layers.KNOWLEDGE_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `KNOWLEDGE_SCOPE_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.KNOWLEDGE_SCOPE_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `OUTPUT_LAYER`

Re-exported from [`parrot.bots.prompts.layers.OUTPUT_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `PRE_INSTRUCTIONS_LAYER`

Re-exported from [`parrot.bots.prompts.layers.PRE_INSTRUCTIONS_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.prompts.builder.PromptBuilder`](API-Reference-parrot.bots.prompts.builder).

## Alias `PromptLayer`

Re-exported from [`parrot.bots.prompts.layers.PromptLayer`](API-Reference-parrot.bots.prompts.layers).

## Class `PromptTunerHandler`

Runtime system-prompt fine-tuning console.

Delegates instance lookup/cloning to ``BotManager`` (``app['bot_manager']``)
and keeps per-user edits in the session so concurrent editors never collide.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `manager` | `Optional['BotManager']` | Return the BotManager attached to the app, if any. |

### Method `PromptTunerHandler.get`

Return the agent's current prompt parts, rendered prompt, and draft.

`get() -> web.Response`

Returns: `web.Response`

### Method `PromptTunerHandler.patch`

Merge ``{fields:{...}, layers:{...}}`` into the session draft.

`patch() -> web.Response`

Returns: `web.Response`

### Method `PromptTunerHandler.post`

Dispatch on the trailing path segment: suggest | test | save.

`post() -> web.Response`

Returns: `web.Response`

### Method `PromptTunerHandler.delete`

Discard the session draft and any ephemeral test clone.

`delete() -> web.Response`

Returns: `web.Response`

## Alias `SECURITY_LAYER`

Re-exported from [`parrot.bots.prompts.layers.SECURITY_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Attribute `SEMANTIC_FIELDS`

## Alias `TOOLS_LAYER`

Re-exported from [`parrot.bots.prompts.layers.TOOLS_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `USER_SESSION_LAYER`

Re-exported from [`parrot.bots.prompts.layers.USER_SESSION_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `dynamic_values`

Re-exported from [`parrot.bots.dynamic_values.dynamic_values`](API-Reference-parrot.bots.dynamic_values).

## Alias `with_request_caller`

Re-exported from [`parrot.handlers.caller_context.with_request_caller`](API-Reference-parrot.handlers.caller_context).
