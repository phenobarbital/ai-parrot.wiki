# parrot.bots.jira_messages

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/jira_messages.py)

Localized operational messages for JiraSpecialist (FEAT-638).

These are Python-authored messages (Telegram callback toasts, nudges, manager
escalations) that no prompt directive can reach, so they follow the bot's
`language` through this catalog instead.

Each entry is a ``string.Template`` with *protected* placeholders: values such as
issue keys and Jira status names are substituted verbatim and must never be
translated. Adding a language means adding a row here, in SUPPORTED_LANGUAGES and
in GROUNDING_SENTINELS (see wiki/prompts/output-language.md).

## Alias `FALLBACK_LANGUAGE`

Re-exported from [`parrot.bots.prompts.language.FALLBACK_LANGUAGE`](API-Reference-parrot.bots.prompts.language).

## Attribute `JIRA_MESSAGES`

Language code -> message key -> template. Every language defines every key.

Type: `Final[dict[str, dict[str, MessageTemplate]]]`

## Class `MessageTemplate`

A localized operational message whose placeholders must not be translated.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `template` | `str` |  |  |
| `protected` | `frozenset[str]` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `template` | `str` |  | ``string.Template`` source. |
| `protected` | `frozenset[str]` |  | Placeholder names substituted verbatim in every language. |

## Alias `normalize_language`

Re-exported from [`parrot.bots.prompts.language.normalize_language`](API-Reference-parrot.bots.prompts.language).

## Function `render_message`

Render an operational message in the configured language.

`render_message(key: str, language: Optional[str], **params: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | Message key, e.g. ``"transition_ok"``. |
| `language` | `Optional[str]` |  | The bot's raw ``language`` value; normalized here. ``None`` or an unsupported value falls back to :data:`FALLBACK_LANGUAGE`. |
| `**params` | `Any` | `{}` | Values for the message's protected placeholders, substituted verbatim. |

Returns: `str` — The rendered message.

Raises:

- `KeyError` — When ``key`` is unknown in the fallback language, or a placeholder
value is missing from ``params``.
