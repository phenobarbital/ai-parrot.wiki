# parrot.handlers.studio.testing._models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/testing/_models.py)

Request models and constants of the Studio testing surface.

## Attribute `CLIENT_SESSIONS_PER_AGENT`

## Attribute `CLIENT_SESSION_PATTERN`

## Attribute `SESSION_PREFIX`

## Class `TestAskRequest`

``POST .../test/ask`` payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The question to send to the test agent instance. |
| `use_byok` | `bool` | `True` | When ``True`` (default) and a BYOK key is stored for the agent's LLM provider, the test client is built with that key (TASK-2516 ``resolve_user_api_key``). When no key is stored, this is a no-op — the agent's normally-configured client is used. An auth failure from a genuinely stored key is NEVER retried against the server's default key (spec §7). |
| `key_source` | `Literal['server', 'byok'] \| None` | `None` | ``"server"`` or ``"byok"`` (PA-2). Required (``409 key_source_required``) when BOTH a server key and a stored personal key exist for the provider; a source that does not exist is ``422 key_source_unavailable``. An explicit source wins over ``use_byok``. |
| `session_id` | `str \| None` | `None` | Optional conversation the client names (``CLIENT_SESSION_PATTERN``). Each one keeps its own history, so a client can hold several conversations with one agent and come back to any of them while the conversation backend keeps it. Without it, the caller's one test session (``studio_test:``) is used. Database mode only; the legacy path ignores it. |

## Class `ToolAssignRequest`

``POST /agents/{name}/tools`` payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `list[str]` |  |  |
| `toolkits` | `list[ToolkitAssignEntry]` |  |  |

## Class `ToolExecuteRequest`

``POST /tools/{slug}/execute`` payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `args` | `dict[str, Any]` |  |  |

## Class `ToolkitAssignEntry`

One toolkit assignment entry.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  |  |
| `params` | `dict[str, Any]` |  |  |

## Function `client_session_id`

The test session id of a conversation the client names, scoped to the caller: ``c.<user_id>.<conversation>``.

The history is already keyed ``(chatbot, user, session)``, but the runtime caches one bot instance per
``(agent, session)``: the caller's id in the sid keeps two users who send the same id on separate instances.
The separator is ``.``, which a conversation id cannot hold (``CLIENT_SESSION_PATTERN``), so the LAST ``.``
always ends the owner part and no other (user, conversation) pair gives the same sid, whatever ``user_id`` holds.

`client_session_id(user_id: Any, conversation: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |
| `conversation` | `str` |  |  |

Returns: `str`

## Function `client_session_owner`

``c.<user_id>`` of a sid built by ``client_session_id``; ``None`` for any other sid.

`client_session_owner(sid: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sid` | `str` |  |  |

Returns: `str | None`
