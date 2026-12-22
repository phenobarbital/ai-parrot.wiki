# parrot.handlers.studio.conversation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/studio/conversation.py)

Conversation-memory backend of Studio-built bots and the Studio assistant.

By default a bot keeps its history in-process (``InMemoryConversation``), which is lost whenever a turn is served by
another gunicorn worker / pod or the idle instance is swept. A host running more than one worker sets
``STUDIO_CONVERSATION_BACKEND=redis`` so any worker can serve any turn: the history lives in Redis under
``(chatbot_id, user_id, session_id)`` and expires after ``STUDIO_CONVERSATION_TTL_SECONDS`` of inactivity.

## Attribute `BACKEND_SETTING`

## Attribute `DEFAULT_TTL_SECONDS`

## Attribute `KEY_PREFIX`

## Attribute `REDIS_URL_SETTING`

## Attribute `TTL_SETTING`

## Function `delete_studio_conversation`

Drop one conversation from the shared backend (a no-op for the in-process default).

The in-process history dies with the evicted instance; a redis history outlives it, so ending a test session
must delete it explicitly — whichever worker (or no live instance at all) handles the request.

`delete_studio_conversation(user_id: str, session_id: str, chatbot_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `str` |  |  |

Returns: `bool` — ``True`` when a stored conversation was deleted.

## Attribute `logger`

## Function `studio_conversation_kwargs`

Bot constructor kwargs selecting the Studio conversation backend (``{}`` keeps the in-process default).

Settings (environment / navconfig):

- ``STUDIO_CONVERSATION_BACKEND``: ``memory`` (default) or ``redis``.
- ``STUDIO_CONVERSATION_REDIS_URL``: Redis URL; default the core history URL (``REDIS_HISTORY_URL``).
- ``STUDIO_CONVERSATION_TTL_SECONDS``: idle expiry of a conversation (default 86400; ``0`` = never).

`studio_conversation_kwargs() -> dict[str, Any]`

Returns: `dict[str, Any]` — ``{"memory_type": "redis", "memory_config": {...}}`` when the redis backend is selected, else ``{}``. An unknown backend value is logged and treated as ``memory``.
