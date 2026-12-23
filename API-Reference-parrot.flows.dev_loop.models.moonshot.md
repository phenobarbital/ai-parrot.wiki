# parrot.flows.dev_loop.models.moonshot

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/models/moonshot.py)

Moonshot (Kimi) dispatch profile for the dev-loop flow.

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.llm).

## Class `MoonshotCodeDispatchProfile`

Declarative profile consumed by ``MoonshotCodeDispatcher.dispatch()``.

Subclasses ``LLMCodeDispatchProfile`` so it flows through the inherited
dispatch loop unchanged; Moonshot-native fields (``enable_thinking``,
``reasoning_effort``) are consumed by
``MoonshotCodeDispatcher._completion_args`` / ``_chat_completion``
instead of the Nvidia-style ``extra_body.chat_template_kwargs`` block
used by the base class.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model` | `str` |  |
| `llm` | `str` |  |
| `enable_thinking` | `bool` |  |
| `reasoning_effort` | `str` |  |
| `max_tokens` | `int` |  |
