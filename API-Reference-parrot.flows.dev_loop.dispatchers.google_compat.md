# parrot.flows.dev_loop.dispatchers.google_compat

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/google_compat.py)

GoogleCompatCodeDispatcher — LLMCodeDispatcher over Gemini's OpenAI-compatible endpoint (FEAT-549).

Two overrides beyond the client factory: ``_completion_args`` (reasoning_effort, no extra_body) and
``_tool_call_to_openai_dict`` (carry ``extra_content`` — Gemini 3 returns HTTP 400
"Function call is missing a thought_signature" otherwise; verified live 2026-09-10).

## Class `GoogleCompatCodeDispatcher`

Gemini seat for the sdd_coder kernel and the dev-loop pool.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  |  |
| `redis_url` | `str` |  |  |
| `stream_ttl_seconds` | `int` |  |  |

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.llm).

## Alias `LLMCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.llm.LLMCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.llm).

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).
