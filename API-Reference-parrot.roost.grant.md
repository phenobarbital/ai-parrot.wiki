# parrot.roost.grant

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/roost/grant.py)

Caller-side inter-agent grant (FEAT-747 M4). Configuration, never model-visible.

## Alias `CapabilityMatch`

Re-exported from [`parrot.roost.directory.CapabilityMatch`](API-Reference-parrot.roost.directory).

## Class `GrantDenied`

A lookup, mount or send targeted a capability outside the caller's grant.

## Class `GrantPolicy`

Deterministic scope check over ``RoostAgentConfig.grant``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `default_deny` | `bool` | `True` |  |

### Method `GrantPolicy.allows`

True iff a scope of ``config.grant`` fnmatch-es *cap_id*; False when config/grant is missing.

`allows(config: Optional[RoostAgentConfig], cap_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[RoostAgentConfig]` |  | The caller's Roost configuration (may be None). |
| `cap_id` | `str` |  | Capability id being looked up, mounted or called. |

Returns: `bool` — Whether the caller's grant covers *cap_id* (fail-closed).

### Method `GrantPolicy.attenuate`

Scopes the awardee may use for an awarded task (intersection, AC-14).

`attenuate(requester: Optional[InterAgentGrant], awardee: Optional[InterAgentGrant]) -> InterAgentGrant`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requester` | `Optional[InterAgentGrant]` |  | The grant of the agent awarding the task. |
| `awardee` | `Optional[InterAgentGrant]` |  | The awardee's own grant. |

Returns: `InterAgentGrant` — A grant containing only awardee scopes covered by a requester scope.

### Method `GrantPolicy.filter_matches`

Keep only matches the caller may call; order preserved.

`filter_matches(config: Optional[RoostAgentConfig], matches: Iterable[CapabilityMatch]) -> list[CapabilityMatch]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[RoostAgentConfig]` |  |  |
| `matches` | `Iterable[CapabilityMatch]` |  |  |

Returns: `list[CapabilityMatch]`

## Alias `InterAgentGrant`

Re-exported from [`parrot.roost.directory.InterAgentGrant`](API-Reference-parrot.roost.directory).

## Alias `RoostAgentConfig`

Re-exported from [`parrot.roost.directory.RoostAgentConfig`](API-Reference-parrot.roost.directory).

## Attribute `logger`
