# parrot.flows.dev_loop.models.zai

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/zai.py)

Z.ai (GLM) dispatch profile for the dev-loop flow.

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.llm).

## Class `ZaiCodeDispatchProfile`

Declarative profile consumed by ``ZaiCodeDispatcher.dispatch()``.

Subclasses ``LLMCodeDispatchProfile`` so it flows through the inherited
dispatch loop unchanged; Z.ai-native fields (``enable_thinking``,
``reasoning_effort``) are consumed by
``ZaiCodeDispatcher._completion_args`` instead of the Nvidia-style
``extra_body.chat_template_kwargs`` block used by the base class.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model` | `str` |  |
| `llm` | `str` |  |
| `enable_thinking` | `bool` |  |
| `reasoning_effort` | `Literal['max', 'xhigh', 'high', 'medium', 'low', 'minimal', 'none']` |  |
| `max_tokens` | `int` |  |
