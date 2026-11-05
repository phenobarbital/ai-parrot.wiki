# parrot.clients.openai.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-client-openai/src/parrot/clients/openai/models.py)

OpenAI model catalog and deprecation registry.

This module defines:
- ``OpenAIModel`` — current upstream catalog (deprecated IDs removed).
- ``DeprecationInfo`` — structured metadata for each deprecated model.
- ``DEPRECATIONS`` — registry of deprecated model IDs.
- Helper functions: ``is_deprecated``, ``get_shutoff_date``, ``resolve_alias``.

## Attribute `DEPRECATIONS`

Type: `dict[str, DeprecationInfo]`

## Class `DeprecationInfo`

Structured deprecation metadata for a single OpenAI model ID.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `shutoff` | `date` |  | API shutoff date (UTC). |
| `ft_shutoff` | `Optional[date]` | `None` | Fine-tuning shutoff date when distinct from API shutoff. |
| `alias` | `Optional[str]` | `None` | Public alias under which this dated model is sold (e.g. 'gpt-4-turbo' for 'gpt-4-turbo-2024-04-09'). |

## Class `OpenAIModel`

Current OpenAI model catalog (deprecated IDs removed — see DEPRECATIONS).

## Function `get_shutoff_date`

Return the API shutoff date for ``model``, or None if not deprecated.

Resolves direct keys and alias strings, but ignores aliases that are
themselves current ``OpenAIModel`` values.

`get_shutoff_date(model: Union[str, OpenAIModel]) -> Optional[date]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Union[str, OpenAIModel]` |  |  |

Returns: `Optional[date]`

## Function `is_deprecated`

Return True if ``model`` is in DEPRECATIONS or matches an alias entry.

An alias-match only counts as deprecated when the alias itself is NOT a
current ``OpenAIModel`` value.

Examples::

    is_deprecated("gpt-4-turbo-2024-04-09")  # True — direct key
    is_deprecated("gpt-4-turbo")              # True — alias of dead family
    is_deprecated("gpt-4.1-nano")             # True — deprecated alias
    is_deprecated("gpt-5-mini")               # False
    is_deprecated(OpenAIModel.GPT5_MINI)      # False

`is_deprecated(model: Union[str, OpenAIModel]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Union[str, OpenAIModel]` |  |  |

Returns: `bool`

## Function `resolve_alias`

Map a deprecated model ID to the recommended migration target.

Per spec §8 Q3 — currently using interpretation (b): deprecated IDs
are mapped to the new client-wide default ``gpt-5-mini``.
Pass-through for non-deprecated IDs.

TODO(spec §8 Q3): revisit if interpretation (a) (canonical-alias) is preferred.

`resolve_alias(model: Union[str, OpenAIModel]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Union[str, OpenAIModel]` |  |  |

Returns: `str`
