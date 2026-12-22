# parrot.handlers.models.users_prompts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/models/users_prompts.py)

Database model for per-user prompts (``navigator.users_prompts``).

Mirrors :class:`parrot.handlers.models.bots.PromptLibrary` but is keyed
by ``(user_id, prompt_id)`` so each user owns their own private prompt
collection. ``chatbot_id`` is typed as a plain string so it can hold
either a DB-backed chatbot UUID (stringified) or a registry agent slug
(e.g. ``"web_search_agent"``).

## Alias `PARROT_SCHEMA`

Re-exported from [`parrot.conf.PARROT_SCHEMA`](API-Reference-parrot.conf).

## Alias `PromptCategory`

Re-exported from [`parrot.handlers.models.bots.PromptCategory`](API-Reference-parrot.handlers.models.bots).

## Class `UserPrompts`

Per-user prompt definition.

All fields mirror :class:`PromptLibrary` semantics where applicable,
plus ``user_id`` and the future-promotion flag ``is_public``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `prompt_id` | `uuid.UUID` |  |
| `user_id` | `int` |  |
| `chatbot_id` | `str` |  |
| `title` | `str` |  |
| `query` | `str` |  |
| `description` | `Optional[str]` |  |
| `prompt_category` | `str` |  |
| `prompt_tags` | `list` |  |
| `is_public` | `bool` |  |
| `created_at` | `datetime` |  |
| `created_by` | `Optional[int]` |  |
| `updated_at` | `datetime` |  |

### Class `UserPrompts.Meta`

Meta UserPrompts.
