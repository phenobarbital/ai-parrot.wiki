# parrot.knowledge.wiki.glossary.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/service.py)

GlossaryService — the only writer of a glossary plane (FEAT-917).

## Alias `ATTR_SENSE`

Re-exported from [`parrot.knowledge.wiki.glossary.models.ATTR_SENSE`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `ATTR_SOURCE_FILE`

Re-exported from [`parrot.knowledge.wiki.glossary.models.ATTR_SOURCE_FILE`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `AliasBank`

Re-exported from [`parrot.knowledge.wiki.glossary.models.AliasBank`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `BankEntry`

Re-exported from [`parrot.knowledge.wiki.glossary.models.BankEntry`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `DB_NAME`

Re-exported from [`parrot.knowledge.wiki.glossary.locations.DB_NAME`](API-Reference-parrot.knowledge.wiki.glossary.locations).

## Attribute `GAP_PURGE_INTERVAL`

## Attribute `GAP_PURGE_META_KEY`

## Alias `GAP_RETENTION_DAYS`

Re-exported from [`parrot.knowledge.wiki.glossary.gaps.GAP_RETENTION_DAYS`](API-Reference-parrot.knowledge.wiki.glossary.gaps).

## Alias `GapCandidate`

Re-exported from [`parrot.knowledge.wiki.glossary.models.GapCandidate`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `GlossaryLayer`

Re-exported from [`parrot.knowledge.wiki.glossary.models.GlossaryLayer`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Class `GlossaryService`

Add, read, list, deprecate and remove terms of one plane.

Every mutation holds the plane lock from its checks through the bank rewrite. Wrap a series of
mutations in :meth:`batch` to hold the lock once and compile the bank once at the end.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `GlossaryStore` |  | The plane's SQLite store. |
| `plane_dir` | `Path` |  | Directory holding ``glossary.db`` and ``bank.json``. |
| `layer` | `GlossaryLayer` | `'repo'` | Layer name recorded in the compiled bank. |
| `source_dir` | `Path \| None` | `None` | Tracked term-file directory of the repository plane. |
| `write_refusal` | `str \| None` | `None` | When set, term writes raise :class:`GlossaryWriteRefused` with this message. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `store` | `GlossaryStore` | Return the backing glossary store. |

### Method `GlossaryService.from_root`

Open the repository glossary plane at the effective shared project root.

From a linked worktree the plane is the main checkout's, so term writes are refused there:
the term files of the main checkout and of the worktree would otherwise disagree.

`from_root(root: Path | None = None) -> 'GlossaryService'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` | `None` |  |

Returns: `'GlossaryService'`

### Method `GlossaryService.from_dir`

Open a plane at an explicit directory, creating it only when writable.

`from_dir(plane_dir: Path, *, layer: GlossaryLayer = 'repo', read_only: bool = True) -> 'GlossaryService'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  |  |
| `layer` | `GlossaryLayer` | `'repo'` |  |
| `read_only` | `bool` | `True` |  |

Returns: `'GlossaryService'`

### Method `GlossaryService.version`

Return the current version stamp, or an empty string for a new plane.

`version() -> str`

Returns: `str`

### Method `GlossaryService.batch`

Group several changes: hold the plane lock throughout and rebuild the bank once at the end.

The bank is rebuilt on exit when anything changed, also when the block raised, so it always
matches the terms that were written.

`batch() -> AsyncIterator[None]`

Returns: `AsyncIterator[None]`

### Method `GlossaryService.add_term`

Upsert a term page, attrs and edges, then rebuild the compiled bank.

The collision checks read the plane in the same write transaction as the upsert, and the
plane lock also covers the bank rewrite, so concurrent writers cannot publish a bank that
misses a term.

`add_term(term: GlossaryTerm, *, asserted_by: str | None = None, source_file: str | None = None, allow_rename: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term` | `GlossaryTerm` |  |  |
| `asserted_by` | `str \| None` | `None` |  |
| `source_file` | `str \| None` | `None` |  |
| `allow_rename` | `bool` | `False` |  |

Returns: `str`

### Method `GlossaryService.merge_with_existing`

Apply only the ``supplied`` fields of ``term`` onto the stored term with the same id.

`merge_with_existing(term: GlossaryTerm, supplied: set[str]) -> GlossaryTerm`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term` | `GlossaryTerm` |  | The term as built from the caller's arguments. |
| `supplied` | `set[str]` |  | Names of the fields the caller actually provided. |

Returns: `GlossaryTerm` — ``term`` when its id is new, else the stored term with the supplied fields replaced.

### Method `GlossaryService.get_term`

Resolve a term id, canonical name, or alias through the compiled bank.

`get_term(ref: str) -> GlossaryTerm | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` |  |  |

Returns: `GlossaryTerm | None`

### Method `GlossaryService.list_terms`

List glossary terms, optionally filtered by status (one read of the plane).

`list_terms(*, status: TermStatus | None = None) -> list[GlossaryTerm]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `TermStatus \| None` | `None` |  |

Returns: `list[GlossaryTerm]`

### Method `GlossaryService.list_term_sources`

Return source-file attributes keyed by term id.

`list_term_sources() -> dict[str, str]`

Returns: `dict[str, str]`

### Method `GlossaryService.remove_term`

Remove a term page and all of its edges, rebuilding the bank if removed.

`remove_term(term_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term_id` | `str` |  |  |

Returns: `bool`

### Method `GlossaryService.deprecate_term`

Mark a term deprecated while preserving its source-file attribute.

`deprecate_term(term_id: str, *, replaced_by: str | None = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term_id` | `str` |  |  |
| `replaced_by` | `str \| None` | `None` |  |

Returns: `bool`

### Method `GlossaryService.compile_bank`

Build a deterministic alias bank from active and deprecated terms.

`compile_bank() -> AliasBank`

Returns: `AliasBank`

### Method `GlossaryService.rebuild_bank`

Recompile and atomically rewrite bank.json under the plane lock, returning its path.

`rebuild_bank() -> Path`

Returns: `Path`

### Method `GlossaryService.record_gaps`

Upsert counters for ``tokens`` and return rows written.

At most once per :data:`GAP_PURGE_INTERVAL` the same transaction also purges open gaps not
seen for :data:`GAP_RETENTION_DAYS`. A busy writer lock is swallowed because glossary gap
recording is best-effort.

`record_gaps(tokens: Sequence[str], *, now: datetime | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tokens` | `Sequence[str]` |  | Candidate tokens to count. |
| `now` | `datetime \| None` | `None` | Recording time (default: the current time). |

Returns: `int`

### Method `GlossaryService.list_gaps`

Return gap rows ordered by count and recency, or [] before table creation.

`list_gaps(*, status: str = 'open', limit: int = 50) -> list[GapCandidate]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `str` | `'open'` |  |
| `limit` | `int` | `50` |  |

Returns: `list[GapCandidate]`

### Method `GlossaryService.dismiss_gap`

Mark a gap token as dismissed, returning whether it existed.

`dismiss_gap(token: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |

Returns: `bool`

### Method `GlossaryService.promote_gap`

Add ``token`` as a term alias, write the term, then remove its gap row.

`promote_gap(token: str, term: GlossaryTerm) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |
| `term` | `GlossaryTerm` |  |  |

Returns: `str`

### Method `GlossaryService.purge_gaps`

Delete open gaps older than the configured retention window.

`purge_gaps(*, now: datetime | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `now` | `datetime \| None` | `None` |  |

Returns: `int`

## Alias `GlossaryStore`

Re-exported from [`parrot.knowledge.wiki.glossary.store.GlossaryStore`](API-Reference-parrot.knowledge.wiki.glossary.store).

## Alias `GlossaryTerm`

Re-exported from [`parrot.knowledge.wiki.glossary.models.GlossaryTerm`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Class `GlossaryWriteRefused`

A repository-plane write was attempted from a linked git worktree.

## Attribute `LOCK_NAME`

## Attribute `LOCK_TIMEOUT_S`

## Alias `REL_DEFINES`

Re-exported from [`parrot.knowledge.wiki.glossary.models.REL_DEFINES`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `REL_RELATED`

Re-exported from [`parrot.knowledge.wiki.glossary.models.REL_RELATED`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `TermStatus`

Re-exported from [`parrot.knowledge.wiki.glossary.models.TermStatus`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Attribute `VERSION_META_KEY`

## Attribute `WORKTREE_WRITE_REFUSAL`

## Alias `WikiStoreBusy`

Re-exported from [`parrot.knowledge.wiki.store.WikiStoreBusy`](API-Reference-parrot.knowledge.wiki.store).

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Function `in_linked_worktree`

Whether the nearest git checkout at or above ``start`` is a linked worktree.

`in_linked_worktree(start: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `start` | `Path` |  | A directory inside the checkout (resolved by the caller). |

Returns: `bool` — ``True`` for a linked worktree, ``False`` for a main checkout or outside any repository.

## Alias `is_linked_worktree`

Re-exported from [`parrot.knowledge.wiki.project.is_linked_worktree`](API-Reference-parrot.knowledge.wiki.project).

## Alias `load_bank`

Re-exported from [`parrot.knowledge.wiki.glossary.bank.load_bank`](API-Reference-parrot.knowledge.wiki.glossary.bank).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Alias `normalize_text`

Re-exported from [`parrot.knowledge.wiki.glossary.matcher.normalize_text`](API-Reference-parrot.knowledge.wiki.glossary.matcher).

## Alias `page_to_term`

Re-exported from [`parrot.knowledge.wiki.glossary.models.page_to_term`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `sqlite_policy_from_config`

Re-exported from [`parrot.knowledge.wiki.project.sqlite_policy_from_config`](API-Reference-parrot.knowledge.wiki.project).

## Alias `term_id_for`

Re-exported from [`parrot.knowledge.wiki.glossary.models.term_id_for`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `term_to_page`

Re-exported from [`parrot.knowledge.wiki.glossary.models.term_to_page`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `write_bank`

Re-exported from [`parrot.knowledge.wiki.glossary.bank.write_bank`](API-Reference-parrot.knowledge.wiki.glossary.bank).
