# parrot.autonomous.transport.filesystem.hook

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/autonomous/transport/filesystem/hook.py)

FilesystemHook — integration with AI-Parrot's autonomous hooks system.

## Class `FilesystemHook`

Hook connecting agents to FilesystemTransport.

Listens to the agent's inbox for incoming messages and dispatches
them as ``HookEvent`` instances via ``on_event()``. Follows the
``WhatsAppRedisHook`` pattern exactly.

Supports ``command_prefix`` and ``allowed_agents`` filtering.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `FilesystemHookConfig` |  | FilesystemHookConfig with transport and filtering settings. |
| `**kwargs` | `Any` | `{}` | Additional keyword arguments passed to BaseHook. |

### Method `FilesystemHook.start`

Start the transport and begin listening for messages.

`start() -> None`

### Method `FilesystemHook.stop`

Stop listening and shut down the transport.

`stop() -> None`

## Alias `FilesystemTransport`

Re-exported from [`parrot.autonomous.transport.filesystem.transport.FilesystemTransport`](API-Reference-parrot.autonomous.transport.filesystem.transport).

## Alias `FilesystemTransportConfig`

Re-exported from [`parrot.autonomous.transport.filesystem.config.FilesystemTransportConfig`](API-Reference-parrot.autonomous.transport.filesystem.config).
