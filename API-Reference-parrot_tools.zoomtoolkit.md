# parrot_tools.zoomtoolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/zoomtoolkit.py)

## Class `GetAccountSettingsInput`

Input schema for get_account_settings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `option` | `Optional[str]` |  | Optional parameter to filter settings (e.g., 'meeting_security', 'recording'). |

## Alias `ZoomUsInterface`

Re-exported from [`parrot_tools.zoom.client.ZoomUsInterface`](API-Reference-parrot_tools.zoom.client).

## Class `ZoomUsToolkit`

Toolkit for interacting with Zoom.us API.
Wraps ZoomUsInterface to provide tools for AI agents.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `account_id` | `Optional[str]` | `None` |  |
| `client_id` | `Optional[str]` | `None` |  |
| `client_secret` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `ZoomUsToolkit.start`

Start the toolkit resources.

`start()`

### Method `ZoomUsToolkit.stop`

Stop the toolkit resources.

`stop()`

### Method `ZoomUsToolkit.cleanup`

Cleanup resources.

`cleanup()`

### Method `ZoomUsToolkit.get_account_settings`

Get Zoom Phone Account Settings.

Retrieves account-level settings for Zoom Phone.

`get_account_settings(option: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `option` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`
