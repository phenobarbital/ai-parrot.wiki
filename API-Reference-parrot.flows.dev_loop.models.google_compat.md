# parrot.flows.dev_loop.models.google_compat

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/models/google_compat.py)

Dispatch profile for the `google-compat` seat (FEAT-549, spec §3 M3). Template: models/nova.py:93.

## Class `GoogleCompatCodeDispatchProfile`

Gemini via Google's OpenAI-compatible endpoint.

``enable_thinking`` MUST stay False: ``extra_body.chat_template_kwargs``
is silently ignored by Google's layer — use ``reasoning_effort`` instead.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model` | `str` |  |
| `llm` | `str` |  |
| `reasoning_effort` | `Literal['none', 'low', 'medium', 'high']` |  |

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.llm).
