# parrot.core

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/core/__init__.py)

Shared infrastructure for AI-Parrot.

This package contains cross-cutting infrastructure reused by multiple
subsystems (``parrot.autonomous``, ``parrot.integrations``, etc.):

- ``parrot.core.hooks``  — Hook system (BaseHook, HookManager, HookEvent)
- ``parrot.core.events`` — EventBus (Redis-backed pub/sub)

## Submodules

- [`parrot.core.events`](API-Reference-parrot.core.events)
- [`parrot.core.exceptions`](API-Reference-parrot.core.exceptions)
- [`parrot.core.hooks`](API-Reference-parrot.core.hooks)
- [`parrot.core.tools`](API-Reference-parrot.core.tools)
- [`parrot.core.ws_auth`](API-Reference-parrot.core.ws_auth)
