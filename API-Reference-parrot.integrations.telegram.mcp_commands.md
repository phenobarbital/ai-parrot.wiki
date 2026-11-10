# parrot.integrations.telegram.mcp_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/telegram/mcp_commands.py)

Telegram commands for per-user HTTP MCP server management.

Lets an end user attach their own HTTP-based MCP server (for example
Fireflies.ai) to the agent *for their session only*. Credentials are
split into a **non-secret public config** (persisted in DocumentDB via
:class:`~parrot.integrations.telegram.mcp_persistence.TelegramMCPPersistenceService`)
and a **secret part** (stored in the Navigator Vault via
:func:`~parrot.handlers.vault_utils.store_vault_credential`).  Secrets are
never written to Redis, logs, or any unencrypted store.

Commands exposed on the wrapper router:

* ``/add_mcp <json>`` — add an HTTP MCP server.
* ``/list_mcp`` — list this user's registered servers (no secrets).
* ``/remove_mcp <name>`` — disconnect and forget a server.

The JSON payload mirrors ``MCPClientConfig`` but only accepts the
fields that make sense for remote HTTP MCP servers driven by a token.
A minimal example::

    /add_mcp {
      "name": "fireflies",
      "url": "https://api.fireflies.ai/mcp",
      "auth_scheme": "bearer",
      "token": "sk-..."
    }

``name`` is used as the DocumentDB compound key and as the MCP client id,
so callers can later remove or re-add the server by that name.

Persistence is opt-in via ``USE_DOCUMENTDB`` (``parrot.conf``, default
``False``). When disabled, ``/add_mcp`` registers the server for the current
session only (neither DocumentDB nor the DocumentDB-backed Vault is touched),
``/list_mcp`` reports that saved servers are unavailable, and login-time
rehydration is skipped.

## Alias `AuthCredential`

Re-exported from [`parrot.mcp.client.AuthCredential`](API-Reference-parrot.mcp.client).

## Alias `AuthScheme`

Re-exported from [`parrot.mcp.client.AuthScheme`](API-Reference-parrot.mcp.client).

## Alias `MCPClientConfig`

Re-exported from [`parrot.mcp.client.MCPClientConfig`](API-Reference-parrot.mcp.client).

## Alias `TelegramMCPPersistenceService`

Re-exported from [`parrot.integrations.telegram.mcp_persistence.TelegramMCPPersistenceService`](API-Reference-parrot.integrations.telegram.mcp_persistence).

## Alias `TelegramMCPPublicParams`

Re-exported from [`parrot.integrations.telegram.mcp_persistence.TelegramMCPPublicParams`](API-Reference-parrot.integrations.telegram.mcp_persistence).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Attribute `ToolManagerResolver`

## Alias `UserTelegramMCPConfig`

Re-exported from [`parrot.integrations.telegram.mcp_persistence.UserTelegramMCPConfig`](API-Reference-parrot.integrations.telegram.mcp_persistence).

## Function `add_mcp_handler`

Handle ``/add_mcp <json>``.

Operation order (with rollback):
1. Persist public config in DocumentDB.
2. Store secrets in the Vault (if any).
3. Register live tools with ToolManager.

On failure at step 2, step 1 is rolled back.
On failure at step 3, steps 1 and 2 are rolled back.

`add_mcp_handler(message: Message, tool_manager_resolver: ToolManagerResolver) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |
| `tool_manager_resolver` | `ToolManagerResolver` |  |  |

## Alias `delete_vault_credential`

Re-exported from [`parrot.handlers.vault_utils.delete_vault_credential`](API-Reference-parrot.handlers.vault_utils).

## Alias `documentdb_enabled`

Re-exported from [`parrot.integrations.telegram.mcp_persistence.documentdb_enabled`](API-Reference-parrot.integrations.telegram.mcp_persistence).

## Function `list_mcp_handler`

Handle ``/list_mcp`` — show the user's saved servers (no secrets).

`list_mcp_handler(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

## Attribute `logger`

## Function `register_mcp_commands`

Wire the three MCP commands on *router*.

`register_mcp_commands(router: Router, tool_manager_resolver: ToolManagerResolver) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `Router` |  | aiogram ``Router`` owned by the Telegram wrapper. |
| `tool_manager_resolver` | `ToolManagerResolver` |  | async callable returning the per-user ``ToolManager`` for a given ``Message`` (or ``None`` when the user's session has not been initialized yet). Provided by the wrapper so the handlers stay decoupled from the singleton/per-user-agent mode detail. |

## Function `rehydrate_user_mcp_servers`

Re-attach every persisted MCP server to ``tool_manager``.

Called by the wrapper from ``_initialize_user_context`` so a process
restart or a fresh session does not make the user re-issue
``/add_mcp``. Loads public config from DocumentDB and secrets from the
Vault, then rebuilds each ``MCPClientConfig``.

Failures are logged per-server and do not abort the rehydration of the
remaining servers.

`rehydrate_user_mcp_servers(tool_manager: Optional['ToolManager'], user_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_manager` | `Optional['ToolManager']` |  | The user's isolated :class:`~parrot.tools.manager.ToolManager`. |
| `user_id` | `str` |  | Telegram user identifier (``tg:<telegram_id>``). |

Returns: `int` — Number of MCP servers successfully registered.

## Function `remove_mcp_handler`

Handle ``/remove_mcp <name>``.

`remove_mcp_handler(message: Message, tool_manager_resolver: ToolManagerResolver) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |
| `tool_manager_resolver` | `ToolManagerResolver` |  |  |

## Alias `retrieve_vault_credential`

Re-exported from [`parrot.handlers.vault_utils.retrieve_vault_credential`](API-Reference-parrot.handlers.vault_utils).

## Alias `store_vault_credential`

Re-exported from [`parrot.handlers.vault_utils.store_vault_credential`](API-Reference-parrot.handlers.vault_utils).
