# parrot.memory.dream.brain

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/memory/dream/brain.py)

BrainStore — lean wiki writer/reader for the dream cycle (FEAT-390).

Wraps the SQLite wiki retrieval plane (:func:`create_wiki_store`) directly,
WITHOUT constructing the full :class:`LLMWikiToolkit` (which requires
PageIndex/GraphIndex/OKF toolkit dependencies). ``BrainStore.remember()``
reproduces ``LLMWikiToolkit.remember()`` semantics byte-for-byte so the
brain ``wiki.db`` remains fully interoperable with ``LLMWikiToolkit`` and
the ``wikitoolkit`` CLI.

## Class `BrainStore`

Lean wiki writer/reader over ``create_wiki_store`` (no PI/GI/OKF deps).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage_dir` | `Path` |  | Directory in which the SQLite wiki store lives. |
| `wiki_name` | `str` |  | Wiki name recorded by the backend. |
| `asserted_by` | `str` | `'agent'` | Attribution stamped onto authored/memory pages. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `storage_dir` |  | Directory holding the wiki's ``wiki.db`` file. |
| `wiki_name` |  | Name recorded by the underlying store backend. |
| `asserted_by` |  | Identity stamped onto pages written via ``remember()`` (e.g. ``"agent:<id>"``). |

### Method `BrainStore.remember`

Save distilled knowledge into the wiki as durable memory.

Replicates ``LLMWikiToolkit.remember()`` (``toolkit.py:660-725``)
exactly: the page id is a deterministic hash of the title/category,
so remembering the same thing twice updates the existing page
instead of duplicating it.

`remember(text: str, title: str | None = None, category: str = 'note', related_pages: list[str] | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The knowledge to remember (markdown allowed). |
| `title` | `str \| None` | `None` | Optional short title; derived from the text's first line (truncated to 80 chars) when omitted. |
| `category` | `str` | `'note'` | One of ``note \| decision \| lesson \| concept`` (open string). |
| `related_pages` | `list[str] \| None` | `None` | Optional page ids to link the memory to via ``references``/``asserted`` edges. |

Returns: `dict[str, Any]` — Dict with keys: ``page_id``, ``title``, ``category``, ``status`` (``"created"`` or ``"updated"``).

### Method `BrainStore.search`

Search the brain wiki and pack results under a token budget.

Degrades gracefully: any exception or empty result set returns
``""`` — never raises.

`search(query: str, top_k: int = 5, max_tokens: int = 600) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Free-form natural-language query. |
| `top_k` | `int` | `5` | Maximum number of results to consider. |
| `max_tokens` | `int` | `600` | Token budget for the packed text. |

Returns: `str` — Packed, budgeted text block, or ``""`` on no results / error.

### Method `BrainStore.copy_page_to`

Copy a page into another BrainStore, preserving attribution.

`copy_page_to(page_id: str, other: BrainStore) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  | The page's ``concept_id`` in this store. |
| `other` | `BrainStore` |  | Destination BrainStore (e.g. the org wiki). |

Returns: `str` — The page id in the destination store (same as ``page_id`` when found; the original ``page_id`` is returned unchanged even if the source page could not be located, with a WARNING logged).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `create_wiki_store`

Re-exported from [`parrot.knowledge.wiki.create_wiki_store`](API-Reference-parrot.knowledge.wiki).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Alias `pack_results`

Re-exported from [`parrot.knowledge.wiki.pack_results`](API-Reference-parrot.knowledge.wiki).
