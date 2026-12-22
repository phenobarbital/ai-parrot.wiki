# parrot.integrations.msagentsdk.wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/msagentsdk/wrapper.py)

Integration wrapper for the Microsoft 365 Agents SDK.

Owns the CloudAdapter lifecycle, registers the per-bot HTTP route on the
aiohttp application, and bridges incoming HTTP requests to
``ParrotM365Agent.on_turn()``.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `CanonicalIdentityMapper`

Re-exported from [`parrot.auth.identity.CanonicalIdentityMapper`](API-Reference-parrot.auth.identity).

## Alias `CredentialBroker`

Re-exported from [`parrot.auth.broker.CredentialBroker`](API-Reference-parrot.auth.broker).

## Alias `MSAgentSDKConfig`

Re-exported from [`parrot.integrations.msagentsdk.models.MSAgentSDKConfig`](API-Reference-parrot.integrations.msagentsdk.models).

## Class `MSAgentSDKWrapper`

ai-parrot integration wrapper for the Microsoft 365 Agents SDK.

Registers a per-bot HTTP route at
``/api/msagentsdk/{safe_id}/messages`` on the aiohttp application (plus an
optional custom ``config.endpoint`` such as ``/api/messages``), creates a
``CloudAdapter`` (with optional Azure AD auth), and delegates all POST
requests to ``CloudAdapter.process()``.

All ``microsoft_agents.*`` imports are lazy (inside ``__init__``) so
the class can be instantiated even if the optional SDK is not installed
— the error surfaces at startup rather than at import time.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `AbstractBot` |  | Any ``AbstractBot`` subclass. |
| `config` | `MSAgentSDKConfig` |  | ``MSAgentSDKConfig`` carrying auth credentials and options. |
| `app` | `web.Application` |  | The running aiohttp ``web.Application``. |
| `broker` | `Optional['CredentialBroker']` | `None` | Optional :class:`~parrot.auth.broker.CredentialBroker` (FEAT-264).  When supplied, per-user credential resolution flows through the broker during tool invocations. |
| `identity_mapper` | `Optional['CanonicalIdentityMapper']` | `None` | Optional :class:`~parrot.auth.identity.CanonicalIdentityMapper` for cross-surface identity normalisation (FEAT-264 / TASK-1671). |
| `agent_class` | `Optional[type]` | `None` | Optional :class:`~.agent.ParrotM365Agent` subclass to use as the bridge instead of the default. Lets callers hook the turn pipeline (e.g. capture sender identity from the Activity before delegating to ``ask()``). Must accept the same constructor arguments as ``ParrotM365Agent``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent` |  | The ai-parrot bot instance. |
| `config` |  | Configuration for this integration. |
| `app` |  | The aiohttp application instance. |
| `logger` |  | Logger scoped to this wrapper. |
| `m365_agent` |  | The bridge agent wrapping ``agent``. |
| `adapter` | `CloudAdapter` | The ``CloudAdapter`` instance. |
| `route` |  | The primary HTTP route path operators configure in the channel (the custom ``endpoint`` when set, else the per-bot default). |
| `routes` |  | All HTTP route paths registered for this bot. |

### Method `MSAgentSDKWrapper.handle_request`

Handle an incoming POST request from Copilot Studio / Teams.

Performs inbound JWT validation bound to this bot's auth config,
populates ``request["claims_identity"]`` (anonymous claims when running
in anonymous mode), then delegates Activity parsing and turn execution
to the ``CloudAdapter``, which routes to ``ParrotM365Agent``.

`handle_request(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | Incoming aiohttp ``web.Request``. |

Returns: `web.Response` — ``web.Response`` produced by the ``CloudAdapter``, or a ``401`` JSON response when authentication fails.

### Method `MSAgentSDKWrapper.stop`

Gracefully stop the MS Agent SDK wrapper.

Called by ``IntegrationBotManager.shutdown()`` to allow any
cleanup the wrapper needs to perform (e.g. closing connections).
Currently a no-op but present for lifecycle symmetry.

`stop() -> None`
