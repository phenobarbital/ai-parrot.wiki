# parrot.core.hooks.messaging

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/core/hooks/messaging.py)

Messaging platform hooks — Telegram, WhatsApp, MS Teams.

These hooks register aiohttp routes that receive incoming messages from
messaging platforms and re-emit them as ``HookEvent`` objects.  They
are designed to work alongside (not replace) the full integration
wrappers in ``parrot/integrations/``.

The wrapper classes handle bidirectional communication (receive + respond).
These hooks only handle the *trigger* side — when a message arrives,
they fire a ``HookEvent`` so the orchestrator can route it to an agent.

## Class `MSTeamsHook`

Receives MS Teams Activity POSTs via Bot Framework webhook.

Parses the incoming Activity JSON, extracts the message text,
applies filters, and emits a HookEvent.  For full bidirectional
Teams integration, use ``MSTeamsAgentWrapper`` instead.

### Method `MSTeamsHook.setup_routes`

`setup_routes(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |

## Class `TelegramHook`

Receives Telegram messages via webhook and fires HookEvents.

Works alongside ``TelegramAgentWrapper``.  When a message matches
the configured filters, a ``HookEvent`` is emitted so the
orchestrator can route it to an agent or crew.

### Method `TelegramHook.setup_routes`

`setup_routes(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |

## Class `WhatsAppHook`

Receives WhatsApp webhook POSTs from Meta Cloud API.

Handles both the verification challenge (GET) and incoming
message notifications (POST).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MessagingHookConfig` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `WhatsAppHook.setup_routes`

`setup_routes(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
