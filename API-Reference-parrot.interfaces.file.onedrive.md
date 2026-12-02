# parrot.interfaces.file.onedrive

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/file/onedrive.py)

OneDrive FileManager (FEAT-603).

## Alias `GraphDriveFileManager`

Re-exported from [`parrot.interfaces.file.graph.GraphDriveFileManager`](API-Reference-parrot.interfaces.file.graph).

## Alias `GraphFileManagerError`

Re-exported from [`parrot.interfaces.file.graph.GraphFileManagerError`](API-Reference-parrot.interfaces.file.graph).

## Alias `OneDriveClient`

Re-exported from [`parrot.interfaces.onedrive.OneDriveClient`](API-Reference-parrot.interfaces.onedrive).

## Class `OneDriveFileManager`

FileManagerInterface over a user's OneDrive.

``user="me"`` requires delegated / cached / on_behalf_of auth; under app-only (direct) auth ``user`` must be a UPN or
object id and the app needs the ``Files.ReadWrite.All`` application permission. Credentials default to
O365_CLIENT_ID / O365_CLIENT_SECRET / O365_TENANT_ID.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user` | `str` | `'me'` | UPN, Entra object id, or ``"me"``. |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`GraphDriveFileManager` (prefix, credentials, auth_mode, ...). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `manager_name` | `str` |  |
| `client_class` | `type` |  |
