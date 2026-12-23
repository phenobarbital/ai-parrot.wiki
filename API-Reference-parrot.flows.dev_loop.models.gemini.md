# parrot.flows.dev_loop.models.gemini

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/models/gemini.py)

Gemini dispatch profile for the dev-loop flow (FEAT-129).

Development seat only. The review profile that used to live here was
removed with ``GeminiCodeReviewDispatcher`` — Gemini is banned from every
reviewer role (see ``models/base.py``'s ``JudgeBackend``).

## Class `GeminiCodeDispatchProfile`

Declarative profile consumed by ``GeminiCodeDispatcher.dispatch()``.

The Gemini integration is designed to run the Google Gemini Agent
supporting tool calling and structured output extraction.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `subagent` | `Literal['sdd-worker', 'sdd-coder']` | `'sdd-worker'` |  |
| `model` | `str` | `'auto'` |  |
| `sandbox` | `bool` | `True` | Whether to run the gemini session in a sandbox. |
| `approval_mode` | `Literal['default', 'auto_edit', 'yolo', 'plan']` | `'auto_edit'` |  |
| `timeout_seconds` | `int` | `1800` |  |
