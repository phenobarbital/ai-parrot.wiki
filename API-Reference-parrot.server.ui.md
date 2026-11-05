# parrot.server.ui

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/server/ui/__init__.py)

Embedded Admin UI subpackage.

Exposes :func:`setup_admin_ui`, called from ``BotManager.setup()`` to
mount the compiled Svelte 5 + Vite Admin UI (when present) plus its
supporting JSON endpoints, and the status endpoint's Pydantic models /
handler (also the source for the TS codegen pipeline).

## Alias `AdminStatus`

Re-exported from [`parrot.server.ui.status.AdminStatus`](ref:parrot.server.ui.status).

## Alias `AdminStatusHandler`

Re-exported from [`parrot.server.ui.status.AdminStatusHandler`](ref:parrot.server.ui.status).

## Alias `AgentCounts`

Re-exported from [`parrot.server.ui.status.AgentCounts`](ref:parrot.server.ui.status).

## Alias `DependencyHealth`

Re-exported from [`parrot.server.ui.status.DependencyHealth`](ref:parrot.server.ui.status).

## Alias `setup_admin_ui`

Re-exported from [`parrot.server.ui.serving.setup_admin_ui`](ref:parrot.server.ui.serving).
