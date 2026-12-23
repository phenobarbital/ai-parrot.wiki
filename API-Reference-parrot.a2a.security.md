# parrot.a2a.security

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/a2a/security.py)

A2A Security - Authentication and authorization for agent-to-agent communication.

This module provides comprehensive security for A2A networks including:
- Multiple authentication schemes (JWT, mTLS, API Key, HMAC)
- Pluggable credential providers (in-memory, Redis, database, Vault)
- Security middleware for A2AServer
- Secure client wrapper for A2AClient
- Request signing and verification

## Alias `A2AClient`

Re-exported from [`parrot.a2a.client.A2AClient`](API-Reference-parrot.a2a.client).

## Class `A2ASecurityMiddleware`

Security middleware for A2AServer.

Handles authentication and authorization for incoming A2A requests.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jwt_authenticator` | `Optional[JWTAuthenticator]` | `None` | JWT authenticator for bearer tokens |
| `mtls_authenticator` | `Optional[MTLSAuthenticator]` | `None` | mTLS authenticator |
| `credential_provider` | `Optional[CredentialProvider]` | `None` | Credential provider for API keys |
| `default_policy` | `Optional[SecurityPolicy]` | `None` | Default security policy |
| `skip_paths` | `Optional[List[str]]` | `None` | Paths to skip authentication (e.g., health checks) |
| `rate_limiter` | `Optional[Any]` | `None` | Optional rate limiter implementation |

### Method `A2ASecurityMiddleware.set_skill_policy`

Set security policy for a specific skill.

`set_skill_policy(skill_id: str, policy: SecurityPolicy) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  |  |
| `policy` | `SecurityPolicy` |  |  |

### Method `A2ASecurityMiddleware.get_policy`

Get policy for a skill or the default.

`get_policy(skill_id: Optional[str] = None) -> SecurityPolicy`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `Optional[str]` | `None` |  |

Returns: `SecurityPolicy`

### Method `A2ASecurityMiddleware.authenticate`

Authenticate an incoming request.

Tries authentication methods in order:
1. mTLS (if client certificate present)
2. Bearer token (Authorization header)
3. API key (X-API-Key header)
4. HMAC signature
5. Basic auth

`authenticate(request: web.Request) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | aiohttp request |

Returns: `Optional[CallerIdentity]` — CallerIdentity if authenticated, None otherwise

### Method `A2ASecurityMiddleware.authorize`

Authorize an authenticated identity against a policy.

`authorize(identity: CallerIdentity, policy: SecurityPolicy, skill_id: Optional[str] = None) -> Tuple[bool, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identity` | `CallerIdentity` |  | Authenticated caller identity |
| `policy` | `SecurityPolicy` |  | Security policy to check |
| `skill_id` | `Optional[str]` | `None` | Optional skill being invoked |

Returns: `Tuple[bool, Optional[str]]` — Tuple of (authorized: bool, error_message: Optional[str])

### Method `A2ASecurityMiddleware.middleware`

aiohttp middleware for security.

Intercepts requests, performs authentication/authorization,
and either allows the request or returns an error response.

`middleware(request: web.Request, handler: Callable) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |
| `handler` | `Callable` |  |  |

Returns: `web.Response`

## Class `AuthScheme`

Supported authentication schemes for A2A communication.

## Class `CallerIdentity`

Represents the authenticated identity of a calling agent.

This is the result of successful authentication and contains
all information needed for authorization decisions.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Unique name/identifier of the agent |
| `agent_url` | `Optional[str]` |  | Optional URL of the calling agent |
| `permissions` | `List[str]` |  | List of permission strings |
| `metadata` | `Dict[str, Any]` |  | Additional identity metadata |
| `auth_scheme` | `Optional[AuthScheme]` |  | Authentication scheme used |
| `certificate_fingerprint` | `Optional[str]` |  | For mTLS, the SHA-256 cert fingerprint |
| `issued_at` | `Optional[datetime]` |  | When the identity was established |
| `expires_at` | `Optional[datetime]` |  | When the identity expires |
| `scopes` | `List[str]` |  | OAuth2-style scopes |
| `roles` | `List[str]` |  | Role-based access control roles |

### Method `CallerIdentity.model_post_init`

Set issued_at to now if not provided.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `CallerIdentity.has_permission`

Check if caller has a specific permission.

Supports wildcard (*) for full access.

`has_permission(permission: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `permission` | `str` |  | Permission string to check |

Returns: `bool` — True if permission is granted

### Method `CallerIdentity.can_invoke_skill`

Check if caller can invoke a specific skill.

`can_invoke_skill(skill_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  |  |

Returns: `bool`

### Method `CallerIdentity.has_role`

Check if caller has a specific role.

`has_role(role: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `str` |  |  |

Returns: `bool`

### Method `CallerIdentity.has_scope`

Check if caller has a specific OAuth2 scope.

`has_scope(scope: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `str` |  |  |

Returns: `bool`

### Method `CallerIdentity.is_expired`

Check if identity has expired.

`is_expired() -> bool`

Returns: `bool`

### Method `CallerIdentity.to_dict`

Convert to dictionary for serialization (backward-compat wrapper).

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `CallerIdentity.from_dict`

Create from dictionary (backward-compat wrapper for model_validate).

`from_dict(data: Dict[str, Any]) -> 'CallerIdentity'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `'CallerIdentity'`

## Class `CredentialProvider`

Abstract base for credential storage and retrieval.

Implementations can use different backends:
- InMemoryCredentialProvider: For development/testing
- RedisCredentialProvider: For distributed production systems
- DatabaseCredentialProvider: For SQL-based storage
- VaultCredentialProvider: For HashiCorp Vault integration

The provider is responsible for:
- Storing and retrieving API keys
- Validating bearer tokens
- Managing agent certificates for mTLS
- Storing agent metadata and permissions

### Method `CredentialProvider.get_api_key`

Get API key details by key ID or the key itself.

`get_api_key(key_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key_id` | `str` |  | The API key or key identifier |

Returns: `Optional[Dict[str, Any]]` — Dict with key details including 'identity' (CallerIdentity), or None if not found

### Method `CredentialProvider.get_agent_by_token`

Validate a bearer token and return the caller identity.

This may involve JWT validation, token lookup, or external
validation service calls.

`get_agent_by_token(token: str) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | The bearer token |

Returns: `Optional[CallerIdentity]` — CallerIdentity if valid, None otherwise

### Method `CredentialProvider.get_agent_by_certificate`

Get agent identity by certificate fingerprint.

Used for mTLS authentication where the client presents
a certificate.

`get_agent_by_certificate(fingerprint: str) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fingerprint` | `str` |  | SHA-256 fingerprint of the certificate |

Returns: `Optional[CallerIdentity]` — CallerIdentity if certificate is registered, None otherwise

### Method `CredentialProvider.register_agent`

Register a new agent with credentials.

`register_agent(agent_name: str, *, permissions: Optional[List[str]] = None, roles: Optional[List[str]] = None, scopes: Optional[List[str]] = None, api_key: Optional[str] = None, certificate_fingerprint: Optional[str] = None, metadata: Optional[Dict[str, Any]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Unique agent name |
| `permissions` | `Optional[List[str]]` | `None` | List of permissions |
| `roles` | `Optional[List[str]]` | `None` | List of roles |
| `scopes` | `Optional[List[str]]` | `None` | List of OAuth2 scopes |
| `api_key` | `Optional[str]` | `None` | API key (generated if not provided) |
| `certificate_fingerprint` | `Optional[str]` | `None` | mTLS certificate fingerprint |
| `metadata` | `Optional[Dict[str, Any]]` | `None` | Additional metadata |

Returns: `Dict[str, Any]` — Registration details including generated credentials

### Method `CredentialProvider.revoke_agent`

Revoke all credentials for an agent.

`revoke_agent(agent_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Agent to revoke |

Returns: `bool` — True if revoked, False if not found

### Method `CredentialProvider.validate_basic_auth`

Validate basic authentication credentials.

Default implementation returns None. Override if needed.

`validate_basic_auth(username: str, password: str) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `username` | `str` |  | Username |
| `password` | `str` |  | Password |

Returns: `Optional[CallerIdentity]` — CallerIdentity if valid, None otherwise

### Method `CredentialProvider.validate_hmac`

Validate HMAC signature.

Default implementation returns None. Override if needed.

IMPORTANT: Implementations MUST enforce a freshness window (e.g.,
``HMAC_TIMESTAMP_WINDOW`` seconds) on the ``timestamp`` parameter
before checking the signature, to prevent replay attacks.

`validate_hmac(signature: str, payload: bytes, timestamp: str) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `signature` | `str` |  | The HMAC signature |
| `payload` | `bytes` |  | The signed payload |
| `timestamp` | `str` |  | Request timestamp (Unix epoch as string) |

Returns: `Optional[CallerIdentity]` — CallerIdentity if valid, None otherwise

## Attribute `HMAC_TIMESTAMP_WINDOW`

Type: `int`

## Class `InMemoryCredentialProvider`

In-memory credential provider for development and testing.

NOT suitable for production - credentials are lost on restart.

### Method `InMemoryCredentialProvider.get_api_key`

Get API key details.

`get_api_key(key_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key_id` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `InMemoryCredentialProvider.get_agent_by_token`

Get identity by bearer token.

`get_agent_by_token(token: str) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |

Returns: `Optional[CallerIdentity]`

### Method `InMemoryCredentialProvider.get_agent_by_certificate`

Get identity by certificate fingerprint.

`get_agent_by_certificate(fingerprint: str) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fingerprint` | `str` |  |  |

Returns: `Optional[CallerIdentity]`

### Method `InMemoryCredentialProvider.register_agent`

Register a new agent.

`register_agent(agent_name: str, *, permissions: Optional[List[str]] = None, roles: Optional[List[str]] = None, scopes: Optional[List[str]] = None, api_key: Optional[str] = None, certificate_fingerprint: Optional[str] = None, metadata: Optional[Dict[str, Any]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `permissions` | `Optional[List[str]]` | `None` |  |
| `roles` | `Optional[List[str]]` | `None` |  |
| `scopes` | `Optional[List[str]]` | `None` |  |
| `api_key` | `Optional[str]` | `None` |  |
| `certificate_fingerprint` | `Optional[str]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `InMemoryCredentialProvider.revoke_agent`

Revoke all credentials for an agent.

`revoke_agent(agent_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

Returns: `bool`

### Method `InMemoryCredentialProvider.store_token`

Store a token for later validation.

`store_token(token: str, identity: CallerIdentity) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |
| `identity` | `CallerIdentity` |  |  |

### Method `InMemoryCredentialProvider.validate_hmac`

Validate HMAC signature with replay-attack protection.

Rejects requests whose timestamp is outside ``HMAC_TIMESTAMP_WINDOW``
seconds of the current time before performing signature verification.

`validate_hmac(signature: str, payload: bytes, timestamp: str, agent_name: Optional[str] = None) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `signature` | `str` |  | Hex-encoded HMAC-SHA256 signature. |
| `payload` | `bytes` |  | The raw request body that was signed. |
| `timestamp` | `str` |  | Unix epoch timestamp string included in the request. |
| `agent_name` | `Optional[str]` | `None` | Optional agent name hint to skip scanning all secrets. |

Returns: `Optional[CallerIdentity]` — CallerIdentity if the signature is valid and fresh, None otherwise.

### Method `InMemoryCredentialProvider.get_hmac_secret`

Get HMAC secret for an agent (for client-side signing).

`get_hmac_secret(agent_name: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

Returns: `Optional[str]`

## Class `JWTAuthenticator`

JWT-based authentication for A2A communication.

Supports both symmetric (HS256) and asymmetric (RS256) algorithms.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `secret_key` | `Optional[str]` | `None` | Shared secret for HS256 |
| `private_key` | `Optional[str]` | `None` | PEM-encoded private key for RS256 |
| `public_key` | `Optional[str]` | `None` | PEM-encoded public key for RS256 |
| `algorithm` | `str` | `'HS256'` | JWT algorithm (HS256, RS256) |
| `issuer` | `str` | `'a2a'` | Token issuer claim |
| `audience` | `Optional[str]` | `None` | Token audience claim |
| `default_expiry` | `int` | `3600` | Default token expiry in seconds |
| `clock_skew` | `int` | `60` | Allowed clock skew in seconds |

### Method `JWTAuthenticator.create_token`

Create a JWT token for an agent.

`create_token(agent_name: str, *, agent_url: Optional[str] = None, permissions: Optional[List[str]] = None, roles: Optional[List[str]] = None, scopes: Optional[List[str]] = None, metadata: Optional[Dict[str, Any]] = None, expires_in: Optional[int] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Agent identifier |
| `agent_url` | `Optional[str]` | `None` | Optional agent URL |
| `permissions` | `Optional[List[str]]` | `None` | List of permissions |
| `roles` | `Optional[List[str]]` | `None` | List of roles |
| `scopes` | `Optional[List[str]]` | `None` | OAuth2-style scopes |
| `metadata` | `Optional[Dict[str, Any]]` | `None` | Additional claims |
| `expires_in` | `Optional[int]` | `None` | Token lifetime in seconds |

Returns: `str` — Signed JWT token

### Method `JWTAuthenticator.validate_token`

Validate a JWT token and return the caller identity.

`validate_token(token: str) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | JWT token to validate |

Returns: `Optional[CallerIdentity]` — CallerIdentity if valid, None if invalid

### Method `JWTAuthenticator.decode_without_verification`

Decode JWT without verifying signature.

Useful for debugging or extracting claims before validation.
WARNING: Do not trust the contents for authorization!

`decode_without_verification(token: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | JWT token |

Returns: `Optional[Dict[str, Any]]` — Decoded payload or None if invalid format

## Class `MTLSAuthenticator`

Mutual TLS (mTLS) authentication for A2A communication.

Validates client certificates and extracts identity information.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ca_cert_path` | `Optional[str]` | `None` | Path to CA certificate file |
| `ca_cert_data` | `Optional[str]` | `None` | PEM-encoded CA certificate data |
| `credential_provider` | `Optional[CredentialProvider]` | `None` | Provider for certificate-to-identity lookup |
| `require_client_cert` | `bool` | `True` | Whether to require client certificates |
| `verify_hostname` | `bool` | `True` | Whether to verify client certificate hostname |

### Method `MTLSAuthenticator.create_server_ssl_context`

Create SSL context for server with mTLS support.

`create_server_ssl_context(cert_path: str, key_path: str, *, key_password: Optional[str] = None) -> ssl.SSLContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cert_path` | `str` |  | Path to server certificate |
| `key_path` | `str` |  | Path to server private key |
| `key_password` | `Optional[str]` | `None` | Password for encrypted key |

Returns: `ssl.SSLContext` — Configured SSL context

### Method `MTLSAuthenticator.create_client_ssl_context`

Create SSL context for client with mTLS support.

`create_client_ssl_context(cert_path: str, key_path: str, *, key_password: Optional[str] = None) -> ssl.SSLContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cert_path` | `str` |  | Path to client certificate |
| `key_path` | `str` |  | Path to client private key |
| `key_password` | `Optional[str]` | `None` | Password for encrypted key |

Returns: `ssl.SSLContext` — Configured SSL context

### Method `MTLSAuthenticator.get_certificate_fingerprint`

Calculate SHA-256 fingerprint of a certificate.

`get_certificate_fingerprint(cert_der: bytes) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cert_der` | `bytes` |  | DER-encoded certificate bytes |

Returns: `str` — Hex-encoded SHA-256 fingerprint

### Method `MTLSAuthenticator.validate_certificate`

Validate client certificate from an aiohttp request.

`validate_certificate(request: web.Request) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | aiohttp web request |

Returns: `Optional[CallerIdentity]` — CallerIdentity if valid, None otherwise

## Class `RedisCredentialProvider`

Redis-based credential provider for distributed systems.

Provides persistent, distributed credential storage with
automatic expiration support.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_client` | `Any` |  | Async Redis client instance |
| `key_prefix` | `str` | `'a2a:auth:'` | Prefix for Redis keys |
| `token_ttl` | `int` | `3600` | Default token TTL in seconds |

### Method `RedisCredentialProvider.get_api_key`

Get API key details from Redis.

`get_api_key(key_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key_id` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `RedisCredentialProvider.get_agent_by_token`

Get identity by bearer token from Redis.

`get_agent_by_token(token: str) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |

Returns: `Optional[CallerIdentity]`

### Method `RedisCredentialProvider.get_agent_by_certificate`

Get identity by certificate fingerprint from Redis.

`get_agent_by_certificate(fingerprint: str) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fingerprint` | `str` |  |  |

Returns: `Optional[CallerIdentity]`

### Method `RedisCredentialProvider.register_agent`

Register agent in Redis.

`register_agent(agent_name: str, *, permissions: Optional[List[str]] = None, roles: Optional[List[str]] = None, scopes: Optional[List[str]] = None, api_key: Optional[str] = None, certificate_fingerprint: Optional[str] = None, metadata: Optional[Dict[str, Any]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `permissions` | `Optional[List[str]]` | `None` |  |
| `roles` | `Optional[List[str]]` | `None` |  |
| `scopes` | `Optional[List[str]]` | `None` |  |
| `api_key` | `Optional[str]` | `None` |  |
| `certificate_fingerprint` | `Optional[str]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `RedisCredentialProvider.revoke_agent`

Revoke agent from Redis.

`revoke_agent(agent_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

Returns: `bool`

### Method `RedisCredentialProvider.store_token`

Store token in Redis with TTL.

`store_token(token: str, identity: CallerIdentity, ttl: Optional[int] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |
| `identity` | `CallerIdentity` |  |  |
| `ttl` | `Optional[int]` | `None` |  |

### Method `RedisCredentialProvider.validate_hmac`

Validate HMAC signature with replay-attack protection (Redis backend).

Retrieves the agent's HMAC secret from Redis, enforces a freshness
window on the timestamp, then verifies the signature.

`validate_hmac(signature: str, payload: bytes, timestamp: str, agent_name: Optional[str] = None) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `signature` | `str` |  | Hex-encoded HMAC-SHA256 signature. |
| `payload` | `bytes` |  | The raw request body that was signed. |
| `timestamp` | `str` |  | Unix epoch timestamp string included in the request. |
| `agent_name` | `Optional[str]` | `None` | Optional agent name hint; required for Redis lookup. |

Returns: `Optional[CallerIdentity]` — CallerIdentity if the signature is valid and fresh, None otherwise.

## Class `SecureA2AClient`

Wrapper for A2AClient with automatic authentication.

Handles credential management and automatic token refresh.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str` |  | Remote agent URL |
| `auth_scheme` | `AuthScheme` | `AuthScheme.API_KEY` | Authentication scheme to use |
| `api_key` | `Optional[str]` | `None` | API key for API_KEY scheme |
| `api_key_header` | `str` | `'X-API-Key'` | Header name for API key |
| `token` | `Optional[str]` | `None` | Pre-generated token for BEARER scheme |
| `jwt_authenticator` | `Optional[JWTAuthenticator]` | `None` | JWT auth for auto token generation/refresh |
| `agent_name` | `Optional[str]` | `None` | Agent name for JWT claims |
| `permissions` | `Optional[List[str]]` | `None` | Permissions for JWT claims |
| `roles` | `Optional[List[str]]` | `None` | Roles for JWT claims |
| `scopes` | `Optional[List[str]]` | `None` | Scopes for JWT claims |
| `token_refresh_threshold` | `int` | `300` | Seconds before expiry to refresh |
| `cert_path` | `Optional[str]` | `None` | Client certificate for mTLS |
| `key_path` | `Optional[str]` | `None` | Client key for mTLS |
| `ca_cert_path` | `Optional[str]` | `None` | CA certificate for mTLS |
| `key_password` | `Optional[str]` | `None` | Password for encrypted key |
| `hmac_secret` | `Optional[str]` | `None` | Secret for HMAC signing |
| `timeout` | `float` | `60.0` | Request timeout |
| `headers` | `Optional[Dict[str, str]]` | `None` | Additional headers |

### Method `SecureA2AClient.connect`

Create and return a configured A2AClient.

`connect() -> 'A2AClient'`

Returns: `'A2AClient'` — Connected A2AClient with authentication configured

### Method `SecureA2AClient.disconnect`

Disconnect the client.

`disconnect() -> None`

### Method `SecureA2AClient.send_message`

Send message through secure client.

`send_message(content: str, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `SecureA2AClient.stream_message`

Stream message through secure client.

`stream_message(content: str, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `SecureA2AClient.invoke_skill`

Invoke skill through secure client.

`invoke_skill(skill_id: str, params=None, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  |  |
| `params` |  | `None` |  |
| `**kwargs` |  | `{}` |  |

## Class `SecurityPolicy`

Security policy for an agent, endpoint, or skill.

Defines authentication requirements and access control rules.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `require_auth` | `bool` |  | Whether authentication is required |
| `allowed_schemes` | `List[AuthScheme]` |  | Which authentication schemes are accepted |
| `allowed_agents` | `Optional[List[str]]` |  | Specific agents allowed (None = any authenticated) |
| `denied_agents` | `Optional[List[str]]` |  | Specific agents denied (blacklist) |
| `required_permissions` | `List[str]` |  | Permissions required to access |
| `required_roles` | `List[str]` |  | Roles required to access |
| `required_scopes` | `List[str]` |  | OAuth2 scopes required |
| `rate_limit` | `Optional[int]` |  | Requests per minute limit |
| `rate_limit_burst` | `int` |  | Burst allowance for rate limiting |
| `ip_whitelist` | `Optional[List[str]]` |  | Allowed IP addresses/ranges |
| `ip_blacklist` | `Optional[List[str]]` |  | Denied IP addresses/ranges |
| `require_https` | `bool` |  | Require HTTPS connections |
| `require_mtls` | `bool` |  | Require mutual TLS |

### Method `SecurityPolicy.allows_scheme`

Check if authentication scheme is allowed.

`allows_scheme(scheme: AuthScheme) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scheme` | `AuthScheme` |  |  |

Returns: `bool`

### Method `SecurityPolicy.is_agent_allowed`

Check if a specific agent is allowed.

`is_agent_allowed(agent_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

Returns: `bool`

### Method `SecurityPolicy.check_permissions`

Check if identity has all required permissions.

`check_permissions(identity: CallerIdentity) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identity` | `CallerIdentity` |  |  |

Returns: `bool`

### Method `SecurityPolicy.check_roles`

Check if identity has all required roles.

`check_roles(identity: CallerIdentity) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identity` | `CallerIdentity` |  |  |

Returns: `bool`

### Method `SecurityPolicy.check_scopes`

Check if identity has all required scopes.

`check_scopes(identity: CallerIdentity) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identity` | `CallerIdentity` |  |  |

Returns: `bool`

## Function `generate_api_key`

Generate a secure API key.

`generate_api_key(prefix: str = 'a2a') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` | `'a2a'` |  |

Returns: `str`

## Function `generate_hmac_secret`

Generate a secure HMAC secret.

`generate_hmac_secret() -> str`

Returns: `str`

## Function `get_request_identity`

Get the authenticated identity from a request.

`get_request_identity(request: web.Request) -> Optional[CallerIdentity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `Optional[CallerIdentity]`

## Function `hash_password`

Hash a password for storage.

`hash_password(password: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `password` | `str` |  |  |

Returns: `str`

## Function `require_permission`

Decorator to require a specific permission.

`require_permission(permission: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `permission` | `str` |  |  |

## Function `require_role`

Decorator to require a specific role.

`require_role(role: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `str` |  |  |

## Function `verify_password`

Verify a password against a hash.

`verify_password(password: str, hashed: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `password` | `str` |  |  |
| `hashed` | `str` |  |  |

Returns: `bool`
