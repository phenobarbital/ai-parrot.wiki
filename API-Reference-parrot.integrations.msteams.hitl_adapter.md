# parrot.integrations.msteams.hitl_adapter

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/msteams/hitl_adapter.py)

HITL-dedicated Bot Framework adapter for TeamsHumanChannel.

Vendored / adapted from the azure_teambots private fork's AdapterHandler
pattern (azure_teambots/adapters.py), reusing the same
ConfigurationBotFrameworkAuthentication + BotFrameworkAdapterSettings
construction as the existing Adapter(CloudAdapter) in adapter.py:18.

This module is intentionally isolated — it does not import aiogram and
must never be imported from any Telegram-side module at module level.

## Class `HitlBotConfig`

Minimal bot configuration shim for the HITL adapter.

Mirrors the ``BotConfig`` shape expected by
``ConfigurationBotFrameworkAuthentication``.  The HITL adapter uses
dedicated credentials (``MSTEAMS_HITL_APP_ID`` /
``MSTEAMS_HITL_APP_PASSWORD``) separate from any conversational-bot
credentials so the two identities remain independent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app_id` | `str` |  | Microsoft App ID for the HITL bot. |
| `app_password` | `str` |  | Microsoft App Password for the HITL bot. |
| `app_type` | `str` | `'MultiTenant'` | App type string (defaults to ``"MultiTenant"``). |
| `tenant_id` | `Optional[str]` | `None` | AAD tenant ID (used for single-tenant apps). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `APP_ID` | `str` |  |
| `APP_PASSWORD` | `str` |  |
| `APP_TYPE` | `str` |  |
| `APP_TENANTID` | `Optional[str]` |  |

## Class `HitlCloudAdapter`

CloudAdapter configured for the shared HITL bot identity.

Follows the same ``ConfigurationBotFrameworkAuthentication`` +
``BotFrameworkAdapterSettings`` pattern as the existing
``Adapter(CloudAdapter)`` in ``msteams/adapter.py:18``.

The adapter is *process-level shared*: a single instance is created
during ``setup_teams_hitl()`` and reused across all proactive sends /
inbound webhook calls.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app_id` | `str` |  | Microsoft App ID for the HITL bot. |
| `app_password` | `str` |  | Microsoft App Password for the HITL bot. |
| `app_type` | `str` | `'MultiTenant'` | App type (defaults to ``"MultiTenant"``). |
| `tenant_id` | `Optional[str]` | `None` | AAD tenant ID for single-tenant apps. |
| `logger` | `Optional[logging.Logger]` | `None` | Logger instance. Defaults to module logger. |

### Method `HitlCloudAdapter.on_error`

Handle unhandled adapter errors.

`on_error(context: TurnContext, error: Exception) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `TurnContext` |  | The current turn context. |
| `error` | `Exception` |  | The exception that was raised. |
