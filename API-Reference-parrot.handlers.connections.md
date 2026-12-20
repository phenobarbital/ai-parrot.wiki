# parrot.handlers.connections

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/connections.py)

Principal-level connections API (FEAT-773 M6): /api/v1/connections*.

## Class `ConnectionsHandler`

Serve a principal's OAuth connections using only session identity.

### Method `ConnectionsHandler.get`

List all connections, or return one provider's connection status.

`get() -> web.Response`

Returns: `web.Response` — A JSON response containing serialized integration descriptors.

### Method `ConnectionsHandler.post`

Start an OAuth connection flow for the requested provider.

`post() -> web.Response`

Returns: `web.Response` — A JSON response containing the connection initialization payload.

### Method `ConnectionsHandler.delete`

Disconnect the authenticated principal from the requested provider.

`delete() -> web.Response`

Returns: `web.Response` — A JSON response containing the disconnect result.

## Alias `IntegrationsService`

Re-exported from [`parrot.auth.oauth2.service.IntegrationsService`](API-Reference-parrot.auth.oauth2.service).

## Alias `NotConnected`

Re-exported from [`parrot.auth.oauth2.models.NotConnected`](API-Reference-parrot.auth.oauth2.models).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Attribute `logger`
