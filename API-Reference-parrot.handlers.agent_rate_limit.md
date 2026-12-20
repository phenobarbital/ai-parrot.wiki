# parrot.handlers.agent_rate_limit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/agent_rate_limit.py)

Shared, opt-in Redis admission for AgentTalk HTTP and chat WebSocket.

## Class `AgentTalkPrincipal`

Trusted immutable user and optional tenant; reject malformed identity.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `tenant` | `str \| None` |  |  |

### Method `AgentTalkPrincipal.validate_user_id`

Normalize supported scalar identities and reject empty or structured values.

`validate_user_id(value: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `str`

### Method `AgentTalkPrincipal.validate_tenant`

Require a string tenant or the distinct tenantless ``None`` value.

`validate_tenant(value: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `str | None`

## Class `AgentTalkRateLimitConfig`

Immutable validated opt-in quota.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `False` |  |
| `requests` | `int` | `60` |  |
| `window_seconds` | `int` | `60` |  |

### Method `AgentTalkRateLimitConfig.validate_decimal_integer`

Accept only ordinary decimal integer values, never booleans or fractions.

`validate_decimal_integer(value: Any) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `int`

## Class `AgentTalkRateLimitDecision`

Allowed means retry_after=0; denied means retry_after>=1.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed` | `bool` |  |  |
| `retry_after` | `int` |  |  |

### Method `AgentTalkRateLimitDecision.validate_allowed`

Reject coercion of malformed backend flags.

`validate_allowed(value: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `bool`

### Method `AgentTalkRateLimitDecision.validate_retry_after`

Reject booleans, fractions and string backend replies.

`validate_retry_after(value: Any) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `int`

### Method `AgentTalkRateLimitDecision.validate_invariants`

Ensure Redis decisions have the documented allowed/denied shape.

`validate_invariants() -> 'AgentTalkRateLimitDecision'`

Returns: `'AgentTalkRateLimitDecision'`

## Class `AgentTalkRateLimiter`

Borrow an async Redis client; never own or close it.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  |  |
| `config` | `AgentTalkRateLimitConfig` |  |  |

### Method `AgentTalkRateLimiter.acquire`

Perform one bounded atomic admission; propagate errors and cancellation.

`acquire(principal: AgentTalkPrincipal) -> AgentTalkRateLimitDecision`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `AgentTalkPrincipal` |  |  |

Returns: `AgentTalkRateLimitDecision`

## Function `enforce_agent_talk_rate_limit`

No-op when disabled/admitted; raise safe 429/503/401 or preserve scope denials.

`enforce_agent_talk_rate_limit(request: web.Request) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

## Alias `get_scope_resolver`

Re-exported from [`parrot.handlers.scope.get_scope_resolver`](API-Reference-parrot.handlers.scope).

## Alias `has_installed_resolver`

Re-exported from [`parrot.handlers.scope.has_installed_resolver`](API-Reference-parrot.handlers.scope).

## Function `install_agent_talk_rate_limit`

Idempotently validate env and install; enabled without Redis fails setup.

`install_agent_talk_rate_limit(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

## Attribute `logger`

## Function `resolve_agent_talk_principal`

Resolve trusted scope/JWT; reject missing/conflicting identity and scope outages.

`resolve_agent_talk_principal(request: web.Request) -> AgentTalkPrincipal`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `AgentTalkPrincipal`

## Alias `resolve_user_id`

Re-exported from [`parrot.auth.session_identity.resolve_user_id`](API-Reference-parrot.auth.session_identity).
