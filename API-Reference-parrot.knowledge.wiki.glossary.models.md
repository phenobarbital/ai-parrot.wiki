# parrot.knowledge.wiki.glossary.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/models.py)

Glossary data models, the term-id rule and the term <-> page mapping (FEAT-917).

## Class `AliasBank`

Compiled aliases for one glossary plane.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `int` | `1` |  |
| `version` | `str` |  |  |
| `entries` | `list[BankEntry]` |  |  |

## Class `BankEntry`

One sense as stored in bank.json and seen by the matcher.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `term_id` | `str` |  |  |
| `name` | `str` |  |  |
| `definition` | `str` |  |  |
| `aliases` | `list[str]` |  |  |
| `case_sensitive` | `bool` | `False` |  |
| `status` | `TermStatus` | `'active'` |  |
| `replaced_by` | `str \| None` | `None` |  |
| `related` | `list[str]` |  |  |
| `layer` | `GlossaryLayer` | `'repo'` |  |

## Class `GapCandidate`

A token candidate awaiting glossary curation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |
| `count` | `int` |  |  |
| `first_seen` | `str` |  |  |
| `last_seen` | `str` |  |  |
| `status` | `Literal['open', 'dismissed']` | `'open'` |  |

## Class `GlossaryBudget`

Limits for glossary context expansion.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_terms` | `int` | `12` |  |
| `max_tokens` | `int` | `600` |  |
| `max_expansion` | `int` | `3` |  |

## Attribute `GlossaryLayer`

## Class `GlossaryTerm`

One sense of one term.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `sense` | `str \| None` | `None` |  |
| `definition` | `str` |  |  |
| `body` | `str` | `''` |  |
| `aliases` | `list[str]` |  |  |
| `language` | `str \| None` | `None` |  |
| `status` | `TermStatus` | `'active'` |  |
| `case_sensitive` | `bool` | `False` |  |
| `replaced_by` | `str \| None` | `None` |  |
| `related` | `list[str]` |  |  |
| `defines` | `list[str]` |  |  |

## Attribute `MatchLane`

## Attribute `REL_DEFINES`

## Attribute `REL_RELATED`

## Attribute `TERM_CATEGORY`

## Attribute `TERM_ID_PREFIX`

## Class `TermMatch`

A glossary match and its candidate senses.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `surface` | `str` |  |  |
| `alias` | `str` |  |  |
| `lane` | `MatchLane` |  |  |
| `confidence` | `float` |  |  |
| `senses` | `list[BankEntry]` |  |  |

## Attribute `TermStatus`

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Alias `normalize_text`

Re-exported from [`parrot.knowledge.wiki.glossary.matcher.normalize_text`](API-Reference-parrot.knowledge.wiki.glossary.matcher).

## Function `page_to_term`

Map a term page and its string attributes back to a glossary term.

`page_to_term(page: Mapping[str, Any], attrs: Mapping[str, str]) -> GlossaryTerm`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `Mapping[str, Any]` |  |  |
| `attrs` | `Mapping[str, str]` |  |  |

Returns: `GlossaryTerm`

Raises:

- `ValueError` — When ``page`` is not a term page.

## Function `term_id_for`

Build the stable identifier for a glossary term.

`term_id_for(name: str, sense: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Human-readable canonical term name. |
| `sense` | `str \| None` | `None` | Optional kebab-case sense key. |

Returns: `str` — ``term:<slug>`` or ``term:<slug>.<sense>``.

Raises:

- `ValueError` — When the normalized name is empty or the sense is not kebab-case.

## Function `term_to_page`

Map a glossary term to its authored wiki page representation.

`term_to_page(term: GlossaryTerm, *, asserted_by: str | None = None, extra_attrs: Mapping[str, str] | None = None) -> WikiPageRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term` | `GlossaryTerm` |  |  |
| `asserted_by` | `str \| None` | `None` |  |
| `extra_attrs` | `Mapping[str, str] \| None` | `None` |  |

Returns: `WikiPageRecord`

## Function `validation_message`

Return a one-line ``field: reason`` summary of a model validation failure.

``str(exc)`` starts with a ``1 validation error for GlossaryTerm`` header, which is all a caller that
keeps only the first line (a tool result) would show.

`validation_message(exc: ValidationError) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` | `ValidationError` |  | The validation error raised by a glossary model. |

Returns: `str` — Every error as ``field: reason``, joined by ``"; "``.
