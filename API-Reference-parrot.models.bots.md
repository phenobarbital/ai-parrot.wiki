# parrot.models.bots

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/models/bots.py)

Database model for Managing Chatbots and Agents.

Canonical home of ``BotModel`` (moved from ``parrot.handlers.models.bots`` in the
ai-parrot-server distribution so core ``parrot.bots`` never imports the server
satellite at module load). ``parrot.handlers.models.bots`` re-exports these names.

## Class `BotModel`

Unified Bot Model combining chatbot and agent functionality.

This model represents any AI bot that can operate in conversational mode,
agentic mode, or adaptive mode based on the question content.

SQL Table Creation (matches production):

CREATE TABLE IF NOT EXISTS navigator.ai_bots (
    chatbot_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR NOT NULL,
    description TEXT,
    avatar TEXT,
    enabled BOOLEAN NOT NULL DEFAULT TRUE,
    timezone VARCHAR(75) DEFAULT 'UTC',

    -- Bot personality and behavior
    role VARCHAR DEFAULT 'AI Assistant',
    goal TEXT NOT NULL DEFAULT 'Help users accomplish their tasks effectively.',
    backstory TEXT NOT NULL DEFAULT 'I am an AI assistant created to help users with various tasks.',
    rationale TEXT NOT NULL DEFAULT 'I maintain a professional tone and provide accurate, helpful information.',
    capabilities TEXT DEFAULT 'I can engage in conversation, answer questions, and use tools when needed.',

    -- Prompt configuration
    system_prompt_template TEXT,
    human_prompt_template TEXT,
    pre_instructions JSONB DEFAULT '[]'::JSONB,
    prompt_config JSONB NOT NULL DEFAULT '{}'::JSONB,

    -- LLM configuration
    llm VARCHAR DEFAULT 'google',
    allow_custom_llm BOOLEAN NOT NULL DEFAULT FALSE,
    model_config JSONB DEFAULT '{}'::JSONB,

    -- Tool and agent configuration
    tools_enabled BOOLEAN DEFAULT TRUE,
    auto_tool_detection BOOLEAN DEFAULT TRUE,
    tool_threshold DOUBLE PRECISION DEFAULT 0.7,
    tools JSONB DEFAULT '[]'::JSONB,
    toolkit_config JSONB DEFAULT '{}'::JSONB,
    mcp_servers JSONB DEFAULT '[]'::JSONB,
    operation_mode VARCHAR DEFAULT 'adaptive',

    -- Vector store and retrieval configuration
    use_vector BOOLEAN DEFAULT FALSE,
    vector_store_config JSONB DEFAULT '{}'::JSONB,
    reranker_config JSONB DEFAULT '{}'::JSONB,
    parent_searcher_config JSONB DEFAULT '{}'::JSONB,
    context_search_limit INTEGER DEFAULT 10,
    context_score_threshold DOUBLE PRECISION DEFAULT 0.7,

    -- Memory and conversation configuration
    memory_type VARCHAR DEFAULT 'memory',
    memory_config JSONB DEFAULT '{}'::JSONB,
    max_context_turns INTEGER DEFAULT 5,
    use_conversation_history BOOLEAN DEFAULT TRUE,
    -- Follow-up suggestion chips (FEAT-752)
    enable_suggestions BOOLEAN DEFAULT FALSE,
    suggest_followups BOOLEAN DEFAULT FALSE,
    suggestion_timeout_s REAL DEFAULT 4.0,
    max_suggestions INTEGER DEFAULT 6,
    suggestion_model VARCHAR,

    -- Security and permissions
    permissions JSONB DEFAULT '{}'::JSONB,

    -- Knowledge base
    use_kb BOOLEAN DEFAULT FALSE,
    kb JSONB,
    custom_kbs JSONB,

    -- Advanced
    bot_class VARCHAR,

    -- Metadata
    language VARCHAR(10),
    disclaimer TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    created_by INTEGER,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `chatbot_id` | `uuid.UUID` |  |
| `name` | `str` |  |
| `description` | `str` |  |
| `avatar` | `str` |  |
| `enabled` | `bool` |  |
| `timezone` | `str` |  |
| `role` | `str` |  |
| `goal` | `str` |  |
| `backstory` | `str` |  |
| `rationale` | `str` |  |
| `capabilities` | `str` |  |
| `system_prompt_template` | `Optional[str]` |  |
| `human_prompt_template` | `Optional[str]` |  |
| `pre_instructions` | `List[str]` |  |
| `prompt_config` | `dict` |  |
| `allow_custom_llm` | `bool` |  |
| `llm` | `str` |  |
| `model_config` | `dict` |  |
| `tools_enabled` | `bool` |  |
| `auto_tool_detection` | `bool` |  |
| `tool_threshold` | `float` |  |
| `tools` | `List[str]` |  |
| `toolkit_config` | `dict` |  |
| `mcp_servers` | `list` |  |
| `operation_mode` | `str` |  |
| `use_kb` | `bool` |  |
| `kb` | `List[dict]` |  |
| `custom_kbs` | `List[str]` |  |
| `use_vector` | `bool` |  |
| `vector_store_config` | `dict` |  |
| `reranker_config` | `dict` |  |
| `parent_searcher_config` | `dict` |  |
| `context_search_limit` | `int` |  |
| `context_score_threshold` | `float` |  |
| `memory_type` | `str` |  |
| `memory_config` | `dict` |  |
| `max_context_turns` | `int` |  |
| `use_conversation_history` | `bool` |  |
| `enable_suggestions` | `bool` |  |
| `suggest_followups` | `bool` |  |
| `suggestion_timeout_s` | `float` |  |
| `max_suggestions` | `int` |  |
| `suggestion_model` | `Optional[str]` |  |
| `bot_class` | `Optional[str]` |  |
| `permissions` | `dict` |  |
| `language` | `Optional[str]` |  |
| `disclaimer` | `Optional[str]` |  |
| `created_at` | `datetime` |  |
| `created_by` | `Optional[int]` |  |
| `updated_at` | `datetime` |  |

### Method `BotModel.to_bot_config`

Convert model instance to bot configuration dictionary.

`to_bot_config() -> dict`

Returns: `dict`

### Method `BotModel.is_agent_enabled`

Check if this bot has agent capabilities enabled.

`is_agent_enabled() -> bool`

Returns: `bool`

### Method `BotModel.get_available_tool_names`

Get list of available tool names.

`get_available_tool_names() -> List[str]`

Returns: `List[str]`

### Method `BotModel.add_tool`

Add a tool to the available tools list.

`add_tool(tool_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |

### Method `BotModel.remove_tool`

Remove a tool from the available tools list.

`remove_tool(tool_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |

Returns: `bool`

### Method `BotModel.enable_vector_store`

Enable vector store with given configuration.

`enable_vector_store(config: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `dict` |  |  |

### Method `BotModel.disable_vector_store`

Disable vector store.

`disable_vector_store() -> None`

### Class `BotModel.Meta`

Meta Bot Model.

## Class `ChatbotFeedback`

ChatbotFeedback.

Saving information about Chatbot Feedback.

-- BigQuery CREATE TABLE Syntax --
CREATE TABLE IF NOT EXISTS `navigator.chatbots_feedback` (
    chatbot_id STRING,
    session_id STRING,
    turn_id STRING,
    user_id INT64,
    at STRING,
    rating INT64,
    like BOOL,
    dislike BOOL,
    feedback_type STRING,
    feedback STRING,
    created_at INT64,
    expiration_timestamp TIMESTAMP
)
OPTIONS(
  expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 90 DAY)
);

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `chatbot_id` | `str` |  |
| `session_id` | `str` |  |
| `turn_id` | `str` |  |
| `user_id` | `int` |  |
| `rating` | `int` |  |
| `like` | `bool` |  |
| `dislike` | `bool` |  |
| `feedback_type` | `FeedbackType` |  |
| `feedback` | `str` |  |
| `created_at` | `int` |  |
| `expiration_timestamp` | `datetime` |  |

### Class `ChatbotFeedback.Meta`

Meta Chatbot.

## Class `ChatbotUsage`

ChatbotUsage.

Saving information about Chatbot Usage.

-- ScyllaDB CREATE TABLE Syntax --
CREATE TABLE IF NOT EXISTS navigator.chatbots_usage (
    chatbot_id TEXT,
    user_id SMALLINT,
    sid TEXT,
    source_path TEXT,
    platform TEXT,
    origin inet,
    user_agent TEXT,
    question TEXT,
    response TEXT,
    used_at BIGINT,
    at TEXT,
    PRIMARY KEY ((chatbot_id, sid, at), used_at)
) WITH CLUSTERING ORDER BY (used_at DESC)
AND default_time_to_live = 10368000;

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `chatbot_id` | `uuid.UUID` |  |
| `user_id` | `int` |  |
| `sid` | `uuid.UUID` |  |
| `source_path` | `str` |  |
| `platform` | `str` |  |
| `origin` | `str` |  |
| `user_agent` | `str` |  |
| `question` | `str` |  |
| `response` | `str` |  |
| `used_at` | `int` |  |
| `event_timestamp` | `datetime` |  |

### Class `ChatbotUsage.Meta`

Meta Chatbot.

## Class `FeedbackType`

FeedbackType.

### Method `FeedbackType.list_feedback`

Return a list of feedback types based on the given category (Good or Bad).

`list_feedback(feedback_category)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feedback_category` |  |  |  |

## Alias `PARROT_BOTS_TABLE`

Re-exported from [`parrot.conf.PARROT_BOTS_TABLE`](API-Reference-parrot.conf).

## Alias `PARROT_SCHEMA`

Re-exported from [`parrot.conf.PARROT_SCHEMA`](API-Reference-parrot.conf).

## Class `PromptCategory`

Prompt Category.

Categorization of Prompts, as "tech",
"tech-or-explain", "idea", "explain", "action", "command", "other".

## Class `PromptLibrary`

PromptLibrary.

Saving information about Prompt Library.

-- Deployed shape of navigator.prompt_library --
prompt_id       UUID PRIMARY KEY
chatbot_id      UUID NULL            -- the chatbot, or the Studio agent's UUID
agent_id        VARCHAR NULL         -- added by Studio migration 0009 (FEAT-794)
title           VARCHAR
query           VARCHAR
description     TEXT
prompt_category VARCHAR
prompt_tags     VARCHAR[]
sort_order      INTEGER NULL         -- added by Studio migration 0009 (FEAT-794); NULL = unordered
created_at      TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
created_by      INTEGER
updated_at      TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()

The table has only its primary key: FEAT-167's CHECK (exactly one of
chatbot_id / agent_id) and UNIQUE (chatbot_id, agent_id, title) were
never applied. Schema changes go through the Studio migrations
(parrot.handlers.studio.storage.migrations), never through this docstring.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `prompt_id` | `uuid.UUID` |  |
| `chatbot_id` | `Optional[uuid.UUID]` |  |
| `agent_id` | `Optional[str]` |  |
| `sort_order` | `Optional[int]` |  |
| `title` | `str` |  |
| `query` | `str` |  |
| `description` | `str` |  |
| `prompt_category` | `str` |  |
| `prompt_tags` | `list` |  |
| `created_at` | `datetime` |  |
| `created_by` | `int` |  |
| `updated_at` | `datetime` |  |

### Class `PromptLibrary.Meta`

Meta Prompt Library.

## Function `create_bot`

Create a BasicBot instance from a BotModel database record.

`create_bot(bot_model: BotModel, bot_class=None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_model` | `BotModel` |  | BotModel instance from database |
| `bot_class` |  | `None` | Optional bot class to use (defaults to UnifiedBot) |

## Function `created_at`

`created_at(*args, **kwargs) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Returns: `int`
