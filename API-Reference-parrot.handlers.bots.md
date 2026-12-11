# parrot.handlers.bots

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/bots.py)

## Alias `BIGQUERY_CREDENTIALS`

Re-exported from [`parrot.conf.BIGQUERY_CREDENTIALS`](API-Reference-parrot.conf).

## Alias `BIGQUERY_PROJECT_ID`

Re-exported from [`parrot.conf.BIGQUERY_PROJECT_ID`](API-Reference-parrot.conf).

## Alias `BotConfig`

Re-exported from [`parrot.registry.registry.BotConfig`](API-Reference-parrot.registry.registry).

## Alias `BotModel`

Re-exported from [`parrot.handlers.models.BotModel`](API-Reference-parrot.handlers.models).

## Alias `ChatbotFeedback`

Re-exported from [`parrot.handlers.models.ChatbotFeedback`](API-Reference-parrot.handlers.models).

## Class `ChatbotFeedbackHandler`

ChatbotFeedbackHandler.
description: ChatbotFeedbackHandler for Parrot Application.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `path` | `str` |  |

### Method `ChatbotFeedbackHandler.get_connection`

`get_connection()`

### Method `ChatbotFeedbackHandler.post`

`post()`

## Class `ChatbotHandler`

Unified agent management handler.

Manages agents from both PostgreSQL (BotModel) and
AgentRegistry (YAML/BotConfig) with BotManager integration.

Endpoints (configured via AbstractModel.configure):
    GET    /api/v1/bots            — list all agents (DB + registry)
    GET    /api/v1/bots/{id}       — single agent by name
    PUT    /api/v1/bots            — create new agent
    POST   /api/v1/bots/{id}       — update existing agent
    DELETE /api/v1/bots/{id}       — delete DB agent only

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `pk` | `str` |  |

### Method `ChatbotHandler.get`

Return agents from database and AgentRegistry.

GET /api/v1/bots          — list all agents
GET /api/v1/bots/{id}     — single agent by name

`get()`

### Method `ChatbotHandler.put`

Create a new agent.

Payload must include 'storage' field: 'database' or 'registry'.
For database: inserts BotModel, configures, registers into BotManager.
For registry: creates BotConfig YAML, registers into AgentRegistry + BotManager.

`put()`

### Method `ChatbotHandler.post`

Update an existing agent.

Looks up by name — DB has priority. Updates in-place and
re-configures the live bot in BotManager.

`post()`

### Method `ChatbotHandler.delete`

Delete a database-backed agent.

Registry/YAML-based agents cannot be deleted via this endpoint.

`delete()`

## Class `ChatbotSharingQuestion`

ChatbotSharingQuestion.
description: ChatbotSharingQuestion for Parrot Application.

### Method `ChatbotSharingQuestion.get_connection`

`get_connection()`

### Method `ChatbotSharingQuestion.get`

`get()`

## Alias `ChatbotUsage`

Re-exported from [`parrot.handlers.models.ChatbotUsage`](API-Reference-parrot.handlers.models).

## Class `ChatbotUsageHandler`

ChatbotUsageHandler.
description: ChatbotUsageHandler for Parrot Application.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `driver` | `str` |  |
| `name` | `str` |  |
| `path` | `str` |  |
| `pk` | `str` |  |

### Method `ChatbotUsageHandler.get_connection`

`get_connection()`

### Method `ChatbotUsageHandler.post`

`post()`

## Alias `ConfigError`

Re-exported from [`parrot.exceptions.ConfigError`](API-Reference-parrot.exceptions).

## Alias `FeedbackType`

Re-exported from [`parrot.handlers.models.FeedbackType`](API-Reference-parrot.handlers.models).

## Class `FeedbackTypeHandler`

FeedbackTypeHandler.
description: FeedbackTypeHandler for Parrot Application.

### Method `FeedbackTypeHandler.get`

`get()`

## Alias `PromptLibrary`

Re-exported from [`parrot.handlers.models.PromptLibrary`](API-Reference-parrot.handlers.models).

## Class `PromptLibraryManagement`

PromptLibraryManagement.
description: PromptLibraryManagement for Parrot Application.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `path` | `str` |  |
| `pk` | `str` |  |

### Method `PromptLibraryManagement.get`

Override GET to filter by chatbot_id OR agent_id query param.

Returns HTTP 400 if both are supplied simultaneously.
Validates chatbot_id as a UUID and agent_id as a registry slug.
Falls through to the inherited ModelView behaviour when neither
is present.

`get()`

## Attribute `STUDIO_ONLY_FIELDS`

Type: `frozenset[str]`

## Class `ToolList`

ToolList — returns all registered tools, PBAC-filtered when PDP configured.

When the PDP evaluator is available (``app['abac']`` is set), tools are
filtered using ``evaluator.filter_resources(..., ResourceType.TOOL, ...,
"tool:list")``. Returns all tools when PDP is absent (fail-open).

PBAC helpers (``_get_pbac_evaluator``, ``_build_eval_context``) are
inherited from ``_PBACHandlerMixin``.

### Method `ToolList.get`

List all tools, filtered by PBAC ``tool:list`` action when PDP configured.

`get()`

## Alias `UserPrompts`

Re-exported from [`parrot.handlers.models.UserPrompts`](API-Reference-parrot.handlers.models).

## Class `UserPromptsManagement`

Per-user prompt library.

Exposes CRUD over ``navigator.users_prompts`` at
``/api/v1/agents/user_prompts``. Every read/write is scoped to the
authenticated ``user_id``; clients cannot supply or spoof it.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `path` | `str` |  |
| `pk` | `str` |  |

### Method `UserPromptsManagement.get`

Override GET to require an authenticated session.

self._session is only populated by service_auth, which wraps the
parent get() — so it must be loaded explicitly before reading the
user here, otherwise get_userid(None) rejects every request with
a 403. Row filtering comes from the query-string params handled
by ModelView's generic machinery (user_id, chatbot_id).

`get()`

## Alias `create_parent_searcher`

Re-exported from [`parrot.stores.parents.factory.create_parent_searcher`](API-Reference-parrot.stores.parents.factory).

## Alias `create_reranker`

Re-exported from [`parrot.rerankers.factory.create_reranker`](API-Reference-parrot.rerankers.factory).

## Alias `deduplicate_name`

Re-exported from [`parrot.utils.naming.deduplicate_name`](API-Reference-parrot.utils.naming).

## Alias `get_toolkit_resolver`

Re-exported from [`parrot.tools.resolver.get_toolkit_resolver`](API-Reference-parrot.tools.resolver).

## Alias `llm_override_allowed`

Re-exported from [`parrot.handlers.client_input.llm_override_allowed`](API-Reference-parrot.handlers.client_input).

## Alias `slugify_name`

Re-exported from [`parrot.utils.naming.slugify_name`](API-Reference-parrot.utils.naming).
