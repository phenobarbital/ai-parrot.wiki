# parrot.human.actions.backends

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/human/actions/backends/__init__.py)

Concrete action backends for the HITL escalation system.

FEAT-194 — TASK-1275

Each backend implements :class:`~parrot.human.actions.backends.base.ActionBackend`
and is dispatched by :class:`~parrot.human.actions.notify.NotifyAction` or
:class:`~parrot.human.actions.ticket.TicketAction` based on
``tier.action_metadata["kind"]``.

## Alias `ActionBackend`

Re-exported from [`parrot.human.actions.backends.base.ActionBackend`](API-Reference-parrot.human.actions.backends.base).

## Alias `ActionBackendError`

Re-exported from [`parrot.human.actions.backends.base.ActionBackendError`](API-Reference-parrot.human.actions.backends.base).

## Alias `EmailBackend`

Re-exported from [`parrot.human.actions.backends.email.EmailBackend`](API-Reference-parrot.human.actions.backends.email).

## Alias `EmailBackendError`

Re-exported from [`parrot.human.actions.backends.base.EmailBackendError`](API-Reference-parrot.human.actions.backends.base).

## Alias `NotifyBackend`

Re-exported from [`parrot.human.actions.backends.notify_provider.NotifyBackend`](API-Reference-parrot.human.actions.backends.notify_provider).

## Alias `NotifyBackendError`

Re-exported from [`parrot.human.actions.backends.base.NotifyBackendError`](API-Reference-parrot.human.actions.backends.base).

## Alias `WebhookBackend`

Re-exported from [`parrot.human.actions.backends.webhook.WebhookBackend`](API-Reference-parrot.human.actions.backends.webhook).

## Alias `WebhookBackendError`

Re-exported from [`parrot.human.actions.backends.base.WebhookBackendError`](API-Reference-parrot.human.actions.backends.base).

## Alias `ZammadBackend`

Re-exported from [`parrot.human.actions.backends.zammad.ZammadBackend`](API-Reference-parrot.human.actions.backends.zammad).

## Alias `ZammadBackendError`

Re-exported from [`parrot.human.actions.backends.base.ZammadBackendError`](API-Reference-parrot.human.actions.backends.base).
