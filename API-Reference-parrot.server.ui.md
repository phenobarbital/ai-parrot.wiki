# parrot.server.ui

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/server/ui/__init__.py)

Embedded Admin UI subpackage.

Exposes :func:`setup_admin_ui`, called from ``BotManager.setup()`` to
mount the compiled Svelte 5 + Vite Admin UI (when present) plus its
supporting JSON endpoints, and the status endpoint's Pydantic models /
handler (also the source for the TS codegen pipeline).

## Alias `AdminStatus`

Re-exported from [`parrot.server.ui.status.AdminStatus`](API-Reference-parrot.server.ui.status).

## Alias `AdminStatusHandler`

Re-exported from [`parrot.server.ui.status.AdminStatusHandler`](API-Reference-parrot.server.ui.status).

## Alias `AgentCounts`

Re-exported from [`parrot.server.ui.status.AgentCounts`](API-Reference-parrot.server.ui.status).

## Alias `DependencyHealth`

Re-exported from [`parrot.server.ui.status.DependencyHealth`](API-Reference-parrot.server.ui.status).

## Alias `setup_admin_ui`

Re-exported from [`parrot.server.ui.serving.setup_admin_ui`](API-Reference-parrot.server.ui.serving).
