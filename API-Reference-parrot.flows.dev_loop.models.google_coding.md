# parrot.flows.dev_loop.models.google_coding

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/google_coding.py)

Google Antigravity (agy) dispatch profile for the dev-loop flow.

Development seat only. ``agy`` remains a supported CODING agent; its
review profile was removed with ``GoogleCodingCodeReviewDispatcher``
after the reviewer ban (see ``models/base.py``'s ``JudgeBackend``).

## Class `GoogleCodingDispatchProfile`

Declarative profile consumed by ``GoogleCodingDispatcher.dispatch()``.

Targets the Google Antigravity CLI console (``agy``) in headless mode.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `subagent` | `Literal['sdd-worker', 'sdd-secondopinion', 'sdd-research', 'sdd-qa', 'sdd-planner', 'sdd-feedback', 'sdd-coder']` | `'sdd-worker'` |  |
| `model` | `str` | `'auto'` |  |
| `agent` | `Optional[str]` | `None` |  |
| `effort` | `Optional[Literal['low', 'medium', 'high', 'xhigh', 'max']]` | `None` |  |
| `mode` | `Literal['accept-edits', 'auto', 'plan']` | `'accept-edits'` |  |
| `dangerously_skip_permissions` | `bool` | `True` |  |
| `sandbox` | `bool` | `True` |  |
| `timeout_seconds` | `int` | `1800` |  |
