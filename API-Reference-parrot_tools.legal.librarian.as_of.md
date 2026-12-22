# parrot_tools.legal.librarian.as_of

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/legal/librarian/as_of.py)

Regex-first ``as_of`` extraction (FEAT-449 §3 M5, R9).

Explicit dates in a query are resolved deterministically via regex, tried
in order (ISO, numeric ES day-first, long-form ES). A structured LLM
micro-call is used ONLY as a fallback when the regexes are ambiguous
(zero or more than one distinct date found) — at most one call per
``extract_as_of`` invocation.

## Class `AsOfExtraction`

Structured output shape for the LLM fallback micro-call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `as_of` | `date \| None` |  |  |

## Function `extract_as_of`

Extract the ``as_of`` date a query refers to (R9), general-purpose.

Regex-first: exactly one distinct date found across all three regex
forms is returned immediately, no LLM call. Zero or more than one
distinct date triggers exactly ONE structured micro-call to
``llm_ask`` — this is this function's OWN, general-purpose policy.

`extract_as_of(query: str, llm_ask: Callable[..., Awaitable[Any]]) -> date | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The user's query text. |
| `llm_ask` | `Callable[..., Awaitable[Any]]` |  | Injected async callable, ``await llm_ask(prompt, structured_output=AsOfExtraction)`` — kept injected so tests never touch a real LLM client. |

Returns: `date | None` — The resolved date, or ``None`` when neither the regexes nor the LLM fallback could determine one (the caller then defaults to ``date.today()``).

## Function `regex_dates`

Extract every explicit, valid calendar date found in ``query``.

Tries all three regex forms (ISO, numeric ES day-first, long-form
ES), in that order, over the query. Invalid calendar dates (e.g.
``31/02``) are discarded as non-matches, not errors.

`regex_dates(query: str) -> list[date]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The user's query text. |

Returns: `list[date]` — Every valid date found, in the order the regexes matched (duplicates included — callers that need distinctness should dedupe).
