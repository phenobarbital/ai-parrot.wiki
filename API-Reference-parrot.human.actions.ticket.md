# parrot.human.actions.ticket

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/human/actions/ticket.py)

Escalation action that opens a ticket in an external system.

Dispatches by ``tier.action_metadata["kind"]`` (or legacy ``"platform"``).
Supports Zammad in V1.

FEAT-194 — TASK-1276

## Alias `ActionBackendError`

Re-exported from [`parrot.human.actions.backends.ActionBackendError`](API-Reference-parrot.human.actions.backends).

## Alias `EscalationAction`

Re-exported from [`parrot.human.actions.base.EscalationAction`](API-Reference-parrot.human.actions.base).

## Class `TicketAction`

Dispatches ticket-creation escalation actions to Zammad (V1).

The backend is selected by ``tier.action_metadata["kind"]`` (or the legacy
``"platform"`` key).  Supported kinds:

- ``"zammad"`` → :class:`~parrot.human.actions.backends.ZammadBackend`

Legacy ``platform="jira"`` is treated as ``"zammad"`` with a warning
(Jira is not in V1).

When a backend fails, the exception is caught and a dict with
``error=True`` is returned so the manager can advance to the next tier.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zammad_cfg` | `Optional[Dict[str, Any]]` | `None` | Keyword arguments forwarded to :class:`ZammadBackend.__init__`. |

### Method `TicketAction.execute`

Dispatch to the appropriate ticket backend.

Reads ``tier.action_metadata["kind"]`` (or legacy ``"platform"``).
The legacy ``platform="jira"`` case logs a warning and falls back
to Zammad (Jira is deferred to V2).

On backend failure, re-raises :class:`ActionBackendError` so the
manager's ``_escalate_to_next_tier`` can advance the chain.

`execute(interaction, tier) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` |  |  | The human interaction being escalated. |
| `tier` |  |  | The escalation tier providing ``action_metadata``. |

Returns: `Dict[str, Any]` — Backend result dict on success.

Raises:

- `ActionBackendError` — When the backend fails, so the manager
can advance to the next tier.

## Alias `ZammadBackend`

Re-exported from [`parrot.human.actions.backends.ZammadBackend`](API-Reference-parrot.human.actions.backends).
