# parrot.knowledge.wiki.context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/context.py)

Token-efficient context packing for wiki retrieval results.

The wiki optimises for what the LLM actually pays for: tokens.  Instead
of dumping full page bodies (or raw model dumps) into context, search
results are packed as **compact stubs** — one line per page with its
identity, title, lead sentence, score, and token cost — under an
explicit token budget.  The model then *progressively discloses* only
what it needs via ``wiki_read`` (full body, optionally truncated) and
``wiki_expand`` (edge neighbours).

All token accounting uses the per-page ``token_count`` stored in the
WikiStore at ingest time plus :func:`estimate_tokens` for the stub
lines themselves — nothing is re-tokenised at query time.

## Attribute `DEFAULT_BUDGET_TOKENS`

## Attribute `NS_SEPARATOR`

## Class `PackedContext`

A budgeted, LLM-ready packing of wiki search results.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` | `''` | Compact context block — one stub line per result. |
| `stubs` | `list[dict[str, Any]]` |  | Structured stubs (id, title, lead, score, token cost of the FULL page — what ``wiki_read`` would spend). |
| `tokens_used` | `int` | `0` | Estimated tokens of ``text``. |
| `results_packed` | `int` | `0` | Number of results that fit the budget. |
| `total_available` | `int` | `0` | Number of results before budgeting. |
| `truncated` | `bool` | `False` | ``True`` when the budget cut results off. |

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Function `first_sentence`

Return the lead sentence of ``text``, hard-capped at ``max_chars``.

`first_sentence(text: str, max_chars: int = _MAX_LEAD_CHARS) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Source text (summary or body). |
| `max_chars` | `int` | `_MAX_LEAD_CHARS` | Maximum characters returned. |

Returns: `str` — The first sentence (or the truncated text when no sentence boundary is found), single-line.

## Function `pack_results`

Pack search results into a token-budgeted context block.

Results are consumed in ranked order; packing stops as soon as the
next stub would exceed ``budget_tokens``.  Duplicate ids are
skipped.

`pack_results(results: Iterable[Any], budget_tokens: int = DEFAULT_BUDGET_TOKENS) -> PackedContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `results` | `Iterable[Any]` |  | ``WikiSearchResult`` models or plain result dicts, in ranked order. |
| `budget_tokens` | `int` | `DEFAULT_BUDGET_TOKENS` | Hard token ceiling for the packed text. |

Returns: `PackedContext` — class:`PackedContext`.

## Function `qualify_id`

Prefix a page id with its namespace (``ns::id``).

Local pages stay unprefixed (FEAT-450, U3), so a ``None`` or empty
namespace returns the id unchanged. An id that is **already
qualified with any namespace** is also returned unchanged — not just
when it matches ``namespace`` exactly (FEAT-532 §8 fix). A locally
owned edge may now store a foreign-qualified destination verbatim
(e.g. ``"roblox::class/Players"``); re-qualifying that already-homed
id against a *different* enclosing namespace (e.g. some wrapping
federation context) previously produced a double/wrong prefix like
``"local::roblox::class/Players"``. An id has one home; once it
carries a namespace, no caller gets to re-home it.

`qualify_id(namespace: str | None, page_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `str \| None` |  | Namespace name, or ``None`` for the local plane. |
| `page_id` | `str` |  | Unqualified (or already qualified) page id. |

Returns: `str` — The qualified id.

## Function `split_namespaced_id`

Split a possibly qualified page id into ``(namespace, local_id)``.

Ids are qualified with the **first** ``::`` only, so a namespace may
itself contain a single colon (``legal:civil::concept:x``) and a
local id keeps any inner colons it has.

`split_namespaced_id(page_id: str) -> tuple[str | None, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  | A page id, qualified (``ns::file:a.py``) or not (``file:a.py``). |

Returns: `tuple[str | None, str]` — ``(namespace, local_id)``; ``namespace`` is ``None`` when the id carries no valid namespace prefix, and ``local_id`` is then the input unchanged.

## Function `stub_line`

Render one search result as a compact single-line stub.

Format::

    - [<id>] <title> — <lead sentence> (score=0.87, ~120tok)

The token figure is the cost of reading the FULL page via
``wiki_read`` — it lets the model budget its next move.

Both middle fields are elided when they carry nothing: a ``title``
that merely restates the id (every ``file:`` page stores its path as
its title) and a ``lead`` that is only a frontmatter delimiter are
dropped rather than rendered twice or rendered empty.  This is a
presentation concern only — :func:`pack_results` keeps the raw
``title``/``lead`` in its structured ``stubs``.

`stub_line(result: dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `dict[str, Any]` |  | Result dict with at least an id field; ``score``, ``snippet``/``summary``, and ``token_count`` are optional. |

Returns: `str` — The rendered stub line.

## Function `truncate_to_tokens`

Deterministically truncate ``text`` to approximately ``max_tokens``.

Uses the same 4-chars-per-token heuristic as the fallback estimator
so truncation never requires a tokenizer; cuts on a whitespace
boundary where possible.

`truncate_to_tokens(text: str, max_tokens: int | None) -> tuple[str, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Text to truncate. |
| `max_tokens` | `int \| None` |  | Token ceiling; ``None`` disables truncation. |

Returns: `tuple[str, bool]` — ``(text, truncated_flag)``.
