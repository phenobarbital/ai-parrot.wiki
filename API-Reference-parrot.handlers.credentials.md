# parrot.handlers.credentials

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/credentials.py)

CredentialsHandler — CRUD HTTP view for user database credentials.

Implements GET, POST, PUT, and DELETE operations for per-user database
credential management.  Credentials are:

* Validated with :class:`parrot.handlers.models.credentials.CredentialPayload`
* Saved immediately to the user session vault (Redis-backed)
* Persisted to DocumentDB asynchronously via fire-and-forget
* Encrypted at rest using :mod:`parrot.handlers.credentials_utils`

Routes (registered by :func:`setup_credentials_routes`):
    ``GET    /api/v1/users/credentials``          — list all credentials
    ``POST   /api/v1/users/credentials``          — create a credential
    ``GET    /api/v1/users/credentials/{name}``   — get single credential
    ``PUT    /api/v1/users/credentials/{name}``   — update credential
    ``DELETE /api/v1/users/credentials/{name}``   — delete credential

## Alias `CredentialDocument`

Re-exported from [`parrot.handlers.models.credentials.CredentialDocument`](API-Reference-parrot.handlers.models.credentials).

## Alias `CredentialPayload`

Re-exported from [`parrot.handlers.models.credentials.CredentialPayload`](API-Reference-parrot.handlers.models.credentials).

## Alias `CredentialResponse`

Re-exported from [`parrot.handlers.models.credentials.CredentialResponse`](API-Reference-parrot.handlers.models.credentials).

## Class `CredentialsHandler`

CRUD handler for user database credentials.

Provides endpoints to create, read, update, and delete asyncdb-syntax
database credentials.  Each user maintains their own isolated credential
namespace identified by ``name``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `COLLECTION` | `str` |  |
| `SESSION_PREFIX` | `str` |  |

### Method `CredentialsHandler.get`

Retrieve credentials for the authenticated user.

If a ``{name}`` path parameter is present, returns a single
:class:`CredentialResponse`.  Otherwise returns a mapping of all
credential names to their decrypted payloads.

`get() -> web.Response`

Returns: `web.Response` — JSON response with credential(s).

Raises:

- `404 Not Found` — If the named credential does not exist.
- `500 Internal Server Error` — On vault or database errors.

### Method `CredentialsHandler.post`

Create a new credential for the authenticated user.

Validates the request body against :class:`CredentialPayload`,
checks for duplicate names in DocumentDB, saves to the session vault,
and schedules a fire-and-forget write to DocumentDB.

`post() -> web.Response`

Returns: `web.Response` — 201 Created with the :class:`CredentialResponse` payload.

Raises:

- `400 Bad Request` — If the body is invalid JSON or fails validation.
- `409 Conflict` — If a credential with the same name already exists.
- `500 Internal Server Error` — On vault key or database errors.

### Method `CredentialsHandler.put`

Update an existing credential for the authenticated user.

Validates the request body, verifies the credential exists, updates
the session vault, and schedules a fire-and-forget upsert to DocumentDB.

`put() -> web.Response`

Returns: `web.Response` — 200 OK with the updated :class:`CredentialResponse`.

Raises:

- `400 Bad Request` — If the body is invalid or fails validation.
- `404 Not Found` — If the named credential does not exist.
- `500 Internal Server Error` — On vault or database errors.

### Method `CredentialsHandler.delete`

Delete a credential for the authenticated user.

Verifies the credential exists, removes it from the session vault,
and deletes it from DocumentDB.

`delete() -> web.Response`

Returns: `web.Response` — 200 OK with a confirmation message.

Raises:

- `404 Not Found` — If the named credential does not exist.
- `500 Internal Server Error` — On database errors.

## Alias `DocumentDb`

Re-exported from [`parrot.interfaces.documentdb.DocumentDb`](API-Reference-parrot.interfaces.documentdb).

## Alias `credential_context`

Re-exported from [`parrot.handlers.credentials_utils.credential_context`](API-Reference-parrot.handlers.credentials_utils).

## Alias `decrypt_credential`

Re-exported from [`parrot.handlers.credentials_utils.decrypt_credential`](API-Reference-parrot.handlers.credentials_utils).

## Alias `encrypt_credential`

Re-exported from [`parrot.handlers.credentials_utils.encrypt_credential`](API-Reference-parrot.handlers.credentials_utils).

## Alias `get_vault_keyring`

Re-exported from [`parrot.security.vault_utils.get_vault_keyring`](API-Reference-parrot.security.vault_utils).

## Attribute `logger`

## Function `setup_credentials_routes`

Register credential management routes on the aiohttp application.

Registers two routes:
- ``/api/v1/users/credentials`` — collection-level (GET all, POST create)
- ``/api/v1/users/credentials/{name}`` — item-level (GET one, PUT, DELETE)

`setup_credentials_routes(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp :class:`web.Application` instance. |
