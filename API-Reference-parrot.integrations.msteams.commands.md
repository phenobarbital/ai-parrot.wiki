# parrot.integrations.msteams.commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/msteams/commands/__init__.py)

MS Teams command routing infrastructure (FEAT-225).

Provides ``MSTeamsCommandRouter``, which detects text commands in
``on_message_activity`` and dispatches them to registered handlers.

Usage::

    from parrot.integrations.msteams.commands import MSTeamsCommandRouter
    from parrot.integrations.msteams.commands.jira_commands import register_jira_commands

    router = MSTeamsCommandRouter()
    register_jira_commands(router, oauth_manager)

    # In on_message_activity:
    handled = await router.try_dispatch(text, turn_context)
    if handled:
        return  # skip agent processing

## Attribute `COMMAND_ARGS_KEY`

## Class `MSTeamsCommandRouter`

Detects and routes text commands in ``on_message_activity``.

A *command* is a message whose first word starts with ``/``.  The router
strips the leading slash, looks up the normalized name in the handler
registry, and calls the matching handler.

Non-command text (no leading ``/``) returns ``False`` without touching
the registered handlers, so the caller can continue to normal agent
processing.

Example::

    router = MSTeamsCommandRouter()
    router.register("connect_jira", my_handler)

    handled = await router.try_dispatch("/connect_jira", turn_context)
    assert handled is True

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `registered_commands` | `list[str]` | Return the list of registered command names (without ``/``). |

### Method `MSTeamsCommandRouter.register`

Register a handler for *command*.

`register(command: str, handler: Callable) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  | The command name, with or without a leading ``/`` (e.g. ``"connect_jira"`` or ``"/connect_jira"``). |
| `handler` | `Callable` |  | An async callable with the signature ``async (turn_context: TurnContext) -> None``. |

### Method `MSTeamsCommandRouter.try_dispatch`

Attempt to dispatch *text* as a slash command.

`try_dispatch(text: str, turn_context: 'TurnContext') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The message text (already stripped of @mentions). |
| `turn_context` | `'TurnContext'` |  | The current Bot Framework turn context. |

Returns: `bool` — ``True`` if the text was recognized as a registered command and handled; ``False`` otherwise (caller should continue to agent).

### Method `MSTeamsCommandRouter.try_dispatch_plain`

Attempt to dispatch *text* as a plain-text (non-slash) trigger.

Used for discoverability keywords like ``"jira"`` or
``"integrations"`` that are registered without a ``/`` prefix
(e.g. the ``"jira_menu"`` handler).  This method does **not** require
the text to start with ``/``, so it acts as a secondary dispatch path
called after :meth:`try_dispatch` returns ``False``.

`try_dispatch_plain(text: str, turn_context: 'TurnContext') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The lowercase, stripped message text. |
| `turn_context` | `'TurnContext'` |  | The current Bot Framework turn context. |

Returns: `bool` — ``True`` if a matching plain-text handler was found and called; ``False`` otherwise.

## Function `command_args`

Return the text after the dispatched command word (``""`` when none).

`command_args(turn_context: 'TurnContext') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `'TurnContext'` |  | The turn the router dispatched. |

Returns: `str` — The argument string stored by :class:`MSTeamsCommandRouter`.

## Attribute `logger`
