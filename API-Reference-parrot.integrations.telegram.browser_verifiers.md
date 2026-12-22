# parrot.integrations.telegram.browser_verifiers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/telegram/browser_verifiers.py)

Concrete browser-identity verifiers for Navigator session JWTs (FEAT-854).

## Alias `BrowserVerificationError`

Re-exported from [`parrot.integrations.telegram.browser_login.BrowserVerificationError`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `BrowserVerifierUnavailableError`

Re-exported from [`parrot.integrations.telegram.browser_login.BrowserVerifierUnavailableError`](API-Reference-parrot.integrations.telegram.browser_login).

## Class `NavigatorJWTVerifier`

Verify Navigator-issued session JWTs with navigator-auth's own IdentityProvider.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issuer` | `Optional[str]` | `None` |  |
| `tenant_id` | `Optional[str]` | `None` |  |
| `idp` | `Optional[Any]` | `None` |  |

### Method `NavigatorJWTVerifier.verify`

Return the identity proven by a valid Navigator session JWT.

`verify(token: str, *, auth_method: str, bot_id: str, tenant_id: Optional[str]) -> VerifiedBrowserIdentity`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |
| `auth_method` | `str` |  |  |
| `bot_id` | `str` |  |  |
| `tenant_id` | `Optional[str]` |  |  |

Returns: `VerifiedBrowserIdentity`

## Alias `PAGE_AUTH_METHODS`

Re-exported from [`parrot.integrations.telegram.browser_login.PAGE_AUTH_METHODS`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `VerifiedBrowserIdentity`

Re-exported from [`parrot.integrations.telegram.browser_login.VerifiedBrowserIdentity`](API-Reference-parrot.integrations.telegram.browser_login).

## Function `ensure_navigator_browser_verifiers`

Wire defaults for page methods and return methods still lacking a verifier.

`ensure_navigator_browser_verifiers(app: MutableMapping[str, Any], *, bot_id: str, methods: Iterable[str], tenant_id: Optional[str]) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `MutableMapping[str, Any]` |  |  |
| `bot_id` | `str` |  |  |
| `methods` | `Iterable[str]` |  |  |
| `tenant_id` | `Optional[str]` |  |  |

Returns: `List[str]`

## Alias `get_browser_identity_verifier`

Re-exported from [`parrot.integrations.telegram.browser_login.get_browser_identity_verifier`](API-Reference-parrot.integrations.telegram.browser_login).

## Attribute `logger`

## Function `navigator_key_material_configured`

Return whether the bot shares the Navigator issuer's signing material.

`navigator_key_material_configured() -> bool`

Returns: `bool`

## Alias `register_browser_identity_verifier`

Re-exported from [`parrot.integrations.telegram.browser_login.register_browser_identity_verifier`](API-Reference-parrot.integrations.telegram.browser_login).
