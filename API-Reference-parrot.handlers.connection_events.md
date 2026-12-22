# parrot.handlers.connection_events

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/connection_events.py)

SSE stream of the session principal's connection events (FEAT-777 M1).

## Class `ConnectionEventsHandler`

``GET /api/v1/connections/events`` stream for the authenticated principal.

### Method `ConnectionEventsHandler.get`

Stream connection events and keep-alives until the client disconnects.

`get() -> web.StreamResponse`

Returns: `web.StreamResponse`

## Attribute `KEEPALIVE_SECONDS`

## Attribute `SUBSCRIBE_TIMEOUT_SECONDS`

## Attribute `logger`
