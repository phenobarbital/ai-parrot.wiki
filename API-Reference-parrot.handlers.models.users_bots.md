# parrot.handlers.models.users_bots

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/models/users_bots.py)

Database model for per-user defined bots (``navigator.users_bots``).

Mirrors :class:`parrot.handlers.models.bots.BotModel` but is keyed by
``(user_id, chatbot_id)`` so each user owns their own private set of bots.

``mcp_config`` and ``tools_config`` are persisted as AES-GCM encrypted
base64 blobs because they may carry credentials.  The model exposes the
plaintext via :meth:`get_mcp_config` / :meth:`get_tools_config` and accepts
plaintext via :meth:`set_mcp_config` / :meth:`set_tools_config`; encryption
happens transparently at write time.

## Alias `PARROT_SCHEMA`

Re-exported from [`parrot.conf.PARROT_SCHEMA`](API-Reference-parrot.conf).

## Class `UserBotModel`

Per-user bot definition.

All fields mirror :class:`BotModel` semantics where applicable, plus
``user_id`` and the explicit ``mcp_config`` / ``tools_config`` /
``vector_config`` / ``documents`` columns asked for by the feature.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `chatbot_id` | `uuid.UUID` |  |
| `user_id` | `int` |  |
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
| `prompt_config` | `dict` |  |
| `system_prompt_template` | `Optional[str]` |  |
| `human_prompt_template` | `Optional[str]` |  |
| `pre_instructions` | `List[str]` |  |
| `llm` | `str` |  |
| `model_config` | `dict` |  |
| `use_vector` | `bool` |  |
| `vector_config` | `dict` |  |
| `documents` | `List[dict]` |  |
| `context_search_limit` | `int` |  |
| `context_score_threshold` | `float` |  |
| `mcp_config` | `Optional[str]` |  |
| `tools_config` | `Optional[str]` |  |
| `tools_enabled` | `bool` |  |
| `auto_tool_detection` | `bool` |  |
| `tool_threshold` | `float` |  |
| `operation_mode` | `str` |  |
| `memory_type` | `str` |  |
| `memory_config` | `dict` |  |
| `max_context_turns` | `int` |  |
| `use_conversation_history` | `bool` |  |
| `permissions` | `dict` |  |
| `language` | `Optional[str]` |  |
| `disclaimer` | `Optional[str]` |  |
| `created_at` | `datetime` |  |
| `updated_at` | `datetime` |  |

### Method `UserBotModel.get_mcp_config`

Return plaintext MCP server configurations.

`get_mcp_config() -> List[dict]`

Returns: `List[dict]`

### Method `UserBotModel.set_mcp_config`

Encrypt and store MCP server configurations.

`set_mcp_config(value: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

### Method `UserBotModel.get_tools_config`

Return plaintext tool configurations.

`get_tools_config() -> List[dict]`

Returns: `List[dict]`

### Method `UserBotModel.set_tools_config`

Encrypt and store tool configurations.

`set_tools_config(value: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

### Method `UserBotModel.to_bot_kwargs`

Render a kwargs dict suitable for ``BasicBot(**kwargs)``.

Decrypts ``mcp_config`` and ``tools_config`` so the bot constructor
receives plaintext.

`to_bot_kwargs() -> dict`

Returns: `dict`

### Class `UserBotModel.Meta`

## Alias `seal`

Re-exported from [`parrot.handlers.models._encrypted_field.seal`](API-Reference-parrot.handlers.models._encrypted_field).

## Alias `unseal`

Re-exported from [`parrot.handlers.models._encrypted_field.unseal`](API-Reference-parrot.handlers.models._encrypted_field).
