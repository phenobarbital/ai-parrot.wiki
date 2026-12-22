# parrot_tools.multistoresearch.origins.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/multistoresearch/origins/base.py)

``SearchOrigin`` adapter contract (FEAT-379).

Every multi-search backend (vector store, PageIndex, GraphIndex,
ParrotWiki) is wrapped by a ``SearchOrigin`` adapter exposing a uniform
async surface that :class:`~parrot_tools.multistoresearch.toolkit.
MultiStoreSearchToolkit` orchestrates. Adapters normalize their backend's
native result type into :class:`~parrot.models.OriginHit`.

Adapters RAISE on backend failure — per-origin isolation (timeout +
error containment) is the toolkit's responsibility, not the adapter's.

## Class `SearchOrigin`

Abstract adapter contract for one multi-search origin.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` | Adapter name, e.g. ``"pgvector"``, ``"wiki"``. Used to tag every :class:`~parrot.models.OriginHit` produced by this adapter and to identify the origin in toolkit responses. |
| `kind` | `SearchOriginKind` | The :class:`~parrot.models.SearchOriginKind` this adapter wraps. |
| `description` | `str` | LLM-readable explanation of this origin — surfaced in ``OriginSection.description`` and ``list_search_origins``. |
| `supports_fts` | `bool` | Whether :meth:`fts_search` is meaningful for this adapter instance. |
| `timeout` | `Optional[float]` | Per-adapter timeout override in seconds. ``None`` means "use the toolkit default" (30.0s). |

### Method `SearchOrigin.search`

Run a native-ranking search against this origin.

`search(query: str, k: int) -> List[OriginHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The search query text. |
| `k` | `int` |  | Maximum number of hits to return. |

Returns: `List[OriginHit]` — Normalized hits in the origin's own native rank order.

### Method `SearchOrigin.search_section`

Wrap search hits in a successful section; leave exceptions to the toolkit.

`search_section(query: str, k: int) -> OriginSection`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The search query text. |
| `k` | `int` |  | Maximum number of hits to return. |

Returns: `OriginSection` — A successful section containing the normalized search hits.

### Method `SearchOrigin.fts_search`

Run a full-text search against this origin, if supported.

Only meaningful when :attr:`supports_fts` is ``True``. The
default implementation raises ``NotImplementedError`` — adapters
that support FTS must override this method.

`fts_search(query: str, k: int) -> List[OriginHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The search query text. |
| `k` | `int` |  | Maximum number of hits to return. |

Returns: `List[OriginHit]` — Normalized hits in the origin's own native FTS rank order.

Raises:

- `NotImplementedError` — When this origin does not support FTS.
