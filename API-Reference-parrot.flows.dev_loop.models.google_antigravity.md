# parrot.flows.dev_loop.models.google_antigravity

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/google_antigravity.py)

Dispatch profile for the antigravity-preview-09-2026 managed-agent seat (FEAT-966 M6).

## Class `GoogleAntigravityDispatchProfile`

Profile for the antigravity-preview-09-2026 managed-agent seat.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `llm` | `str` |  |
| `bridge_mode` | `Literal['remote_sync', 'local_tools']` |  |
| `thinking_level` | `Optional[str]` |  |
| `max_remote_files` | `int` |  |
| `max_remote_bytes` | `int` |  |

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.llm).
