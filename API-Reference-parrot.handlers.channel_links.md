# parrot.handlers.channel_links

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/channel_links.py)

Channel-link preview and explicit confirm (FEAT-777 M2, D2).

## Alias `ChannelLinkPreview`

Re-exported from [`parrot.auth.oauth2.models.ChannelLinkPreview`](API-Reference-parrot.auth.oauth2.models).

## Class `ChannelLinksHandler`

``GET /api/v1/channel-links/{nonce}`` preview; ``POST …/{nonce}/confirm`` claim.

### Method `ChannelLinksHandler.get`

Read-only preview; ``Cache-Control: no-store``; 410 when the claim is absent.

`get() -> web.Response`

Returns: `web.Response`

### Method `ChannelLinksHandler.post`

Explicit confirm; order: session, numeric id, body, consume, and exclusive claim.

`post() -> web.Response`

Returns: `web.Response`

## Alias `IdentityMappingService`

Re-exported from [`parrot.services.identity_mapping.IdentityMappingService`](API-Reference-parrot.services.identity_mapping).

## Attribute `logger`
