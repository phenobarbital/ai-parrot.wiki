# parrot.integrations.telegram

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/telegram/__init__.py)

Telegram Integration for AI-Parrot Agents.

Provides Telegram bot functionality using aiogram v3 to expose
agents, crews, and flows via Telegram messaging.

Supports:
- Direct messages (private chats)
- Group messages with @mentions
- Group commands (/ask)
- Channel posts (optional)

Example YAML configuration (env/telegram_bots.yaml):

    agents:
      HRAgent:
        chatbot_id: hr_agent
        welcome_message: "Hello! I'm your HR Assistant."
        enable_group_mentions: true
        enable_group_commands: true
        reply_in_thread: true
        # bot_token: optional - defaults to HRAGENT_TELEGRAM_TOKEN env var

## Submodules

- [`parrot.integrations.telegram.auth`](API-Reference-parrot.integrations.telegram.auth)
- [`parrot.integrations.telegram.browser_login`](API-Reference-parrot.integrations.telegram.browser_login)
- [`parrot.integrations.telegram.browser_verifiers`](API-Reference-parrot.integrations.telegram.browser_verifiers)
- [`parrot.integrations.telegram.callbacks`](API-Reference-parrot.integrations.telegram.callbacks)
- [`parrot.integrations.telegram.combined_callback`](API-Reference-parrot.integrations.telegram.combined_callback)
- [`parrot.integrations.telegram.connection_commands`](API-Reference-parrot.integrations.telegram.connection_commands)
- [`parrot.integrations.telegram.connection_notifier`](API-Reference-parrot.integrations.telegram.connection_notifier)
- [`parrot.integrations.telegram.context`](API-Reference-parrot.integrations.telegram.context)
- [`parrot.integrations.telegram.crew`](API-Reference-parrot.integrations.telegram.crew)
- [`parrot.integrations.telegram.decorators`](API-Reference-parrot.integrations.telegram.decorators)
- [`parrot.integrations.telegram.filters`](API-Reference-parrot.integrations.telegram.filters)
- [`parrot.integrations.telegram.human_tool`](API-Reference-parrot.integrations.telegram.human_tool)
- [`parrot.integrations.telegram.jira_commands`](API-Reference-parrot.integrations.telegram.jira_commands)
- [`parrot.integrations.telegram.knowledge_upload`](API-Reference-parrot.integrations.telegram.knowledge_upload)
- [`parrot.integrations.telegram.manager`](API-Reference-parrot.integrations.telegram.manager)
- [`parrot.integrations.telegram.mcp_commands`](API-Reference-parrot.integrations.telegram.mcp_commands)
- [`parrot.integrations.telegram.mcp_persistence`](API-Reference-parrot.integrations.telegram.mcp_persistence)
- [`parrot.integrations.telegram.mcp_persistence_redis`](API-Reference-parrot.integrations.telegram.mcp_persistence_redis)
- [`parrot.integrations.telegram.models`](API-Reference-parrot.integrations.telegram.models)
- [`parrot.integrations.telegram.oauth2_callback`](API-Reference-parrot.integrations.telegram.oauth2_callback)
- [`parrot.integrations.telegram.office365_commands`](API-Reference-parrot.integrations.telegram.office365_commands)
- [`parrot.integrations.telegram.operator_commands`](API-Reference-parrot.integrations.telegram.operator_commands)
- [`parrot.integrations.telegram.post_auth_connection`](API-Reference-parrot.integrations.telegram.post_auth_connection)
- [`parrot.integrations.telegram.post_auth_jira`](API-Reference-parrot.integrations.telegram.post_auth_jira)
- [`parrot.integrations.telegram.queued_commands`](API-Reference-parrot.integrations.telegram.queued_commands)
- [`parrot.integrations.telegram.suggestion_buttons`](API-Reference-parrot.integrations.telegram.suggestion_buttons)
- [`parrot.integrations.telegram.utils`](API-Reference-parrot.integrations.telegram.utils)
- [`parrot.integrations.telegram.wrapper`](API-Reference-parrot.integrations.telegram.wrapper)
