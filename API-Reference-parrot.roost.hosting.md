# parrot.roost.hosting

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/roost/hosting.py)

Host a core bot on Roost: endpoint assembly, identity-checked serving, caller-identity wake (FEAT-1009).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AgentRegistry`

Re-exported from [`parrot.registry.AgentRegistry`](API-Reference-parrot.registry).

## Alias `Carrier`

Re-exported from [`parrot.roost.carriers.base.Carrier`](API-Reference-parrot.roost.carriers.base).

## Alias `CarrierKind`

Re-exported from [`parrot.roost.performatives.CarrierKind`](API-Reference-parrot.roost.performatives).

## Alias `Dispatch`

Re-exported from [`parrot.roost.gating.Dispatch`](API-Reference-parrot.roost.gating).

## Alias `FailureCode`

Re-exported from [`parrot.roost.performatives.FailureCode`](API-Reference-parrot.roost.performatives).

## Alias `FailureInfo`

Re-exported from [`parrot.roost.messages.FailureInfo`](API-Reference-parrot.roost.messages).

## Alias `GatingDispatcher`

Re-exported from [`parrot.roost.gating.GatingDispatcher`](API-Reference-parrot.roost.gating).

## Alias `GrantPolicy`

Re-exported from [`parrot.roost.grant.GrantPolicy`](API-Reference-parrot.roost.grant).

## Alias `HandlerRegistry`

Re-exported from [`parrot.roost.gating.HandlerRegistry`](API-Reference-parrot.roost.gating).

## Alias `Performative`

Re-exported from [`parrot.roost.performatives.Performative`](API-Reference-parrot.roost.performatives).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `ProtocolEngine`

Re-exported from [`parrot.roost.protocols.ProtocolEngine`](API-Reference-parrot.roost.protocols).

## Alias `RoostEndpoint`

Re-exported from [`parrot.roost.endpoint.RoostEndpoint`](API-Reference-parrot.roost.endpoint).

## Alias `RoostMessage`

Re-exported from [`parrot.roost.messages.RoostMessage`](API-Reference-parrot.roost.messages).

## Alias `ServeGuard`

Re-exported from [`parrot.roost.endpoint.ServeGuard`](API-Reference-parrot.roost.endpoint).

## Alias `WakeCallback`

Re-exported from [`parrot.roost.endpoint.WakeCallback`](API-Reference-parrot.roost.endpoint).

## Alias `agent_access_allowed`

Re-exported from [`parrot.auth.agent_guard.agent_access_allowed`](API-Reference-parrot.auth.agent_guard).

## Function `build_bot_endpoint`

Endpoint for ``agent`` built from its registry Roost advert, or ``None`` without an advert.

The same ``RoostAgentConfig`` object is shared by the endpoint and the dispatcher, one
``ProtocolEngine`` and one ``GrantPolicy`` are created, and ``permission_context`` stays
``None`` so the endpoint resolves the caller identity per request from
``parrot.auth.context._pctx_var`` (spec §7 "Two grant sources").

`build_bot_endpoint(agent: 'AbstractBot', *, registry: 'AgentRegistry', carriers: Mapping[CarrierKind, Carrier], wake_timeout: float = 60.0) -> Optional[RoostEndpoint]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `'AbstractBot'` |  | The bot to host. |
| `registry` | `'AgentRegistry'` |  | Registry whose metadata carries the bot's Roost advert. |
| `carriers` | `Mapping[CarrierKind, Carrier]` |  | Carriers the endpoint subscribes on, keyed by kind. |
| `wake_timeout` | `float` | `60.0` | Default turn timeout for the wake callback. |

Returns: `Optional[RoostEndpoint]` — A wired ``RoostEndpoint``, or ``None`` when the registry has no Roost advert for the bot.

## Attribute `current_roost_hops`

Chain depth of the Roost turn being served; 0 outside one. Read by PeerToolkit.

Type: `ContextVar[int]`

## Attribute `logger`

## Function `make_bot_wake`

WakeCallback that answers an addressed QUERY by running ``agent.ask`` as the caller. Never raises.

The inbound chain depth (``msg.hops``) is published on :data:`current_roost_hops` for the
duration of the turn and reset afterwards, so the agent's own peer consultations continue
the chain instead of restarting it at depth 0. The caller's identity
(``squawk_bridge.resolve_authority``) is passed to ``agent.ask`` as ``permission_context=``,
so every tool the woken turn runs is authorized as the caller (AC 7). When the resolved
authority is a real :class:`PermissionContext`, its ``session.user_id`` is also passed as
``user_id=``, so the turn is attributed to the resolved caller — never to the endpoint's
boot identity or to the sender agent's name.

`make_bot_wake(agent: 'AbstractBot', *, timeout: float = 60.0) -> WakeCallback`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `'AbstractBot'` |  | The bot to wake. |
| `timeout` | `float` | `60.0` | Default turn timeout in seconds; an envelope ``budget_ms`` overrides it. |

Returns: `WakeCallback` — A ``WakeCallback`` answering with an ``inform`` reply, a typed ``failure`` reply (``TIMEOUT`` / ``INTERNAL``), or ``None`` when the message is not an addressed query.

## Function `make_serve_guard`

Refuse a wake when the message carries no identity or ``agent_name``'s policy denies it.

A declared policy source that never loaded (``registry.agent_policy_ready`` is
``False``) refuses before the PDP guard runs, even when the evaluator would allow.
The refusal detail is the fixed string ``"not available"`` for every denial — it never
names the agent or the reason, so a caller cannot probe for the agent's existence
(spec §2 "Sin fuga de existencia").

`make_serve_guard(agent_name: str, registry: 'AgentRegistry') -> ServeGuard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of the agent whose policy gates the wake. |
| `registry` | `'AgentRegistry'` |  | Registry holding the shared policy evaluator and per-agent policies. |

Returns: `ServeGuard` — A ``ServeGuard`` returning ``None`` to allow the wake or ``"not available"`` to refuse it.

## Alias `squawk_bridge`

Re-exported from [`parrot.roost.squawk_bridge`](API-Reference-parrot.roost).
