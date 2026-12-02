# parrot.handlers.studio.me

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/studio/me.py)

``GET {prefix}/me`` — what the caller may do in Agent Studio (FEAT-605 M5).

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](API-Reference-parrot.handlers.studio._base).

## Alias `StudioCapabilities`

Re-exported from [`parrot.handlers.studio.models.StudioCapabilities`](API-Reference-parrot.handlers.studio.models).

## Class `StudioCapabilitiesHandler`

Capabilities from the resolved scope; exempt from ``studio_disabled``.

### Method `StudioCapabilitiesHandler.get`

Return 200 ``StudioCapabilities``; 401 without a session user.

`get()`
