# parrot.bots.prompts.language

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/bots/prompts/language.py)

Bounded language resolution for the bot-level output-language directive (FEAT-638).

An operator-supplied language value ends up interpolated into the system prompt,
so it is normalized against an allowlist here and NEVER passed through raw.
Adding a language means adding an entry to SUPPORTED_LANGUAGES plus its rows in
GROUNDING_SENTINELS (domain_layers.py) and JIRA_MESSAGES (jira_messages.py) —
see wiki/prompts/output-language.md.

## Attribute `FALLBACK_LANGUAGE`

Language used for Python-authored text when none is configured.

Type: `Final[str]`

## Attribute `SUPPORTED_LANGUAGES`

ISO 639-1 code -> English display name used in the prompt directive.

Type: `Final[dict[str, str]]`

## Attribute `logger`

## Function `normalize_language`

Normalize a raw language value to a supported ISO 639-1 base subtag.

Strips whitespace, lowercases, and keeps the base subtag before the first
``-`` or ``_`` separator, so ``"es-MX"`` and ``"ES_mx"`` both yield ``"es"``.

`normalize_language(raw: Optional[str]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `Optional[str]` |  | The operator-supplied value (constructor kwarg, DB column, UI field). |

Returns: `Optional[str]` — A key of :data:`SUPPORTED_LANGUAGES`, or ``None`` when ``raw`` is ``None``, not a string, empty, malformed, or unsupported. Never returns caller-controlled text.

## Function `resolve_language_name`

Map a normalized code to its English display name for the prompt.

`resolve_language_name(code: Optional[str]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `Optional[str]` |  | A value previously returned by :func:`normalize_language`. |

Returns: `Optional[str]` — e.g. ``"Spanish"`` for ``"es"``; ``None`` when ``code`` is ``None`` or unknown.
