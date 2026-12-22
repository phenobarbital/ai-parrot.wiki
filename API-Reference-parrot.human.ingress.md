# parrot.human.ingress

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/human/ingress.py)

Scoped original-message identity for HITL-aware agents.

## Class `HitlMessageContext`

Immutable trusted original-message context suitable for resume.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `correlation_id` | `str` |  |  |
| `source_message_id` | `str` |  |  |
| `received_at` | `datetime` |  |  |
| `source_agent` | `str` |  |  |
| `user_id` | `str \| None` | `None` |  |
| `session_id` | `str \| None` | `None` |  |
| `channel` | `str \| None` | `None` |  |

## Function `current_hitl_message`

Return this operation's context without performing I/O.

`current_hitl_message() -> HitlMessageContext | None`

Returns: `HitlMessageContext | None`

## Function `hitl_message_scope`

Append fresh ingress before yielding, or reuse a trusted context.

`hitl_message_scope(journal: HitlEventJournal, *, question: str, source_agent: str, user_id: str | None, session_id: str | None, channel: str | None = None, received_at: datetime | None = None, resume_context: HitlMessageContext | None = None) -> AsyncIterator[HitlMessageContext]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `journal` | `HitlEventJournal` |  | Durable journal bound to the current agent. |
| `question` | `str` |  | Complete original message text. Callers must exclude credentials and binary attachment bodies. |
| `source_agent` | `str` |  | Trusted identifier of the receiving agent. |
| `user_id` | `str \| None` |  | Authenticated user identity, or ``None`` when unavailable. |
| `session_id` | `str \| None` |  | Trusted application session identifier, when available. |
| `channel` | `str \| None` | `None` | Trusted ingress channel name, when available. |
| `received_at` | `datetime \| None` | `None` | Server receipt time. Defaults to the current UTC time. |
| `resume_context` | `HitlMessageContext \| None` | `None` | Server-loaded context restored for a resumed operation. |

Returns: `AsyncIterator[HitlMessageContext]`

Raises:

- `ValueError` — If a fresh or restored receipt timestamp is not UTC-aware.
- `HitlAuditUnavailable` — If the journal cannot durably append fresh ingress.
