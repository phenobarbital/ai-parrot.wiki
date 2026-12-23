# parrot.core.hooks.sharepoint

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/core/hooks/sharepoint.py)

SharePoint webhook hook — Microsoft Graph API subscription management.

## Class `SharePointHook`

Subscribes to SharePoint changes via Microsoft Graph API.

Handles subscription creation, validation, renewal, and change
notifications.  Requires ``azure-identity`` and ``msgraph-sdk``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `SharePointHookConfig` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `SharePointHook.start`

`start() -> None`

### Method `SharePointHook.stop`

`stop() -> None`

### Method `SharePointHook.setup_routes`

`setup_routes(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
