# parrot.services.identity_principal

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/services/identity_principal.py)

Resolve channel identities to Navigator principals (FEAT-773 M8).

## Class `IdentityPrincipalResolver`

Resolve web ids directly and other channels through ``auth.user_identities``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `db_pool` | `Any` |  | Pool used by navigator-auth's ``IdentityStore``. |

### Method `IdentityPrincipalResolver.resolve`

Return the bound principal, or ``None`` when resolution fails.

`resolve(channel: str, channel_user_id: str) -> Optional[Principal]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `channel_user_id` | `str` |  |  |

Returns: `Optional[Principal]`

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).
