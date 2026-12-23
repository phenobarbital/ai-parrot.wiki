# parrot.interfaces.file.sharepoint

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/interfaces/file/sharepoint.py)

SharePoint document-library FileManager (FEAT-603).

## Alias `GraphDriveFileManager`

Re-exported from [`parrot.interfaces.file.graph.GraphDriveFileManager`](API-Reference-parrot.interfaces.file.graph).

## Alias `GraphFileManagerError`

Re-exported from [`parrot.interfaces.file.graph.GraphFileManagerError`](API-Reference-parrot.interfaces.file.graph).

## Class `SharePointFileManager`

FileManagerInterface over one SharePoint document library.

``site`` is the site path under ``/sites/`` — ``"TeamSite"`` or, for a sub-site, ``"parent/sub"`` given
explicitly (``_resolve_site`` builds ``…sharepoint.com:/sites/{site}``). The client's sub-site auto-detection only
acts on its hidden ``_srcfiles`` list, which this manager never populates (S2). ``library`` defaults to
``"Documents"`` and accepts the ``"Shared Documents"`` alias. Credentials default to SHAREPOINT_APP_ID /
SHAREPOINT_APP_SECRET / SHAREPOINT_TENANT_ID / SHAREPOINT_TENANT_NAME.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `site` | `str` |  |  |
| `library` | `str` | `'Documents'` |  |
| `tenant` | `Optional[str]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `manager_name` | `str` |  |
| `client_class` | `type` |  |

## Alias `SharepointClient`

Re-exported from [`parrot.interfaces.sharepoint.SharepointClient`](API-Reference-parrot.interfaces.sharepoint).
