# parrot.handlers.models.credentials

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/models/credentials.py)

Credential Pydantic data models.

This module defines the data models used for:
- Validating incoming credential payloads (POST/PUT requests)
- Representing DocumentDB storage documents
- Serializing API responses

## Class `CredentialDocument`

DocumentDB storage model for a user credential.

The ``credential`` field stores an encrypted JSON string produced by
:func:`parrot.handlers.credentials_utils.encrypt_credential`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Identifier of the owning user. |
| `name` | `str` |  | Credential name (unique per user). |
| `credential` | `str` |  | Encrypted JSON string of ``driver`` + ``params``. |
| `created_at` | `datetime` |  | Timestamp when the credential was first created. |
| `updated_at` | `datetime` |  | Timestamp of the most recent update. |

## Class `CredentialPayload`

Input model for creating/updating a user database credential.

Validates the structure of a credential payload submitted via POST or PUT.
Credential names are unique per user (not globally).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Unique credential name within the user's scope (1-128 chars). |
| `driver` | `str` |  | asyncdb driver identifier (e.g., 'pg', 'mysql', 'bigquery'). |
| `params` | `dict[str, Any]` |  | Connection parameters dict (host, port, user, password, database, etc.). |

## Class `CredentialResponse`

Response model for a single credential returned by the API.

Sensitive parameters are returned as-is (decrypted) only to the
authenticated owner of the credential.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Credential name. |
| `driver` | `str` |  | asyncdb driver identifier. |
| `params` | `dict[str, Any]` |  | Decrypted connection parameters. |
