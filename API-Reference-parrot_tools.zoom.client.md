# parrot_tools.zoom.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/zoom/client.py)

## Class `ZoomUsInterface`

Interface for interacting with Zoom.us API via Server-to-Server OAuth.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `account_id` | `str` |  |  |
| `client_id` | `str` |  |  |
| `client_secret` | `str` |  |  |
| `logger` | `Optional[logging.Logger]` | `None` |  |

### Method `ZoomUsInterface.connect`

Initialize the session.

`connect()`

### Method `ZoomUsInterface.close`

Close the session.

`close()`

### Method `ZoomUsInterface.request`

Make an authenticated request to the Zoom API.

`request(method: str, endpoint: str, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `str` |  |  |
| `endpoint` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

### Method `ZoomUsInterface.get_account_settings`

Get Account Settings.
https://developers.zoom.us/docs/api/rest/reference/phone/methods/#operation/getAccountSettings

`get_account_settings(option: str = None, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `option` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`
