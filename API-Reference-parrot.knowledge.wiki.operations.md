# parrot.knowledge.wiki.operations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/operations.py)

Framework-free wiki operations shared by the framework tools and the SDK MCP transport (FEAT-540 M3).

Each ``op_*`` coroutine holds the business logic that used to live inside the matching
``AbstractTool`` ``_execute`` body in :mod:`parrot.knowledge.wiki.tools`. The tools are now thin adapters
that map an :class:`OperationResult` onto a ``ToolResult``. This module must stay free of the framework tool layer.

## Alias `ADR_CATEGORY`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_CATEGORY`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_MANAGED_PAGE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_MANAGED_PAGE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `DEFAULT_BUDGET_TOKENS`

Re-exported from [`parrot.knowledge.wiki.context.DEFAULT_BUDGET_TOKENS`](API-Reference-parrot.knowledge.wiki.context).

## Alias `FindingRouter`

Re-exported from [`parrot.knowledge.lint.routing.FindingRouter`](API-Reference-parrot.knowledge.lint.routing).

## Attribute `HASHES_MAX_IDS`

## Attribute `INGEST_MAX_BYTES`

## Attribute `INGEST_MAX_SLICES`

## Class `IngestBatchInput`

Arguments of `wiki_ingest_batch`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slices` | `list[SourceSlicePayload]` |  |  |
| `deleted_source_ids` | `list[str]` |  |  |
| `batch_id` | `str \| None` | `None` |  |

## Class `IngestBatchReport`

Outcome of one `wiki_ingest_batch` call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slices_applied` | `int` | `0` |  |
| `slices_deleted` | `int` | `0` |  |
| `pages_written` | `int` | `0` |  |
| `edges_written` | `int` | `0` |  |
| `symbols_written` | `int` | `0` |  |
| `symbols_dropped` | `int` | `0` |  |
| `rejected` | `list[str]` |  |  |

## Alias `LintOptions`

Re-exported from [`parrot.knowledge.lint.LintOptions`](API-Reference-parrot.knowledge.lint).

## Alias `LintRunner`

Re-exported from [`parrot.knowledge.lint.LintRunner`](API-Reference-parrot.knowledge.lint).

## Class `OperationResult`

Transport-neutral outcome of one wiki operation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` | `''` | Human-readable text (the query output, or the error message when ``is_error``). |
| `data` | `dict[str, Any] \| None` | `None` | Structured payload for operations that return a mapping. |
| `is_error` | `bool` | `False` | Whether the operation failed (``text`` then carries the message). |

## Class `PageHashesInput`

Arguments of `wiki_page_hashes`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_ids` | `list[str]` |  |  |

## Attribute `SYNC_PULL_MAX`

## Attribute `SYNC_PUSH_MAX_BYTES`

## Attribute `SYNC_PUSH_MAX_PAGES`

## Class `SourceSlicePayload`

One `replace_source_slice` unit crossing the wire (FEAT-569).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |
| `pages` | `list[WikiPageRecord]` |  |  |
| `edges` | `list[tuple[str, str, str]]` |  |  |
| `symbols` | `list[SymbolRecord]` |  |  |

## Alias `SymbolRecord`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRecord`](API-Reference-parrot.knowledge.wiki.symbols).

## Class `SyncPagesInput`

Authored knowledge crossing the wire (push payload / pull result).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `pages` | `list[WikiPageRecord]` |  |  |
| `edges` | `list[tuple[str, str, str, str]]` |  |  |
| `since` | `str \| None` | `None` |  |
| `skip_asserted_by` | `str \| None` | `None` |  |
| `limit` | `int` | `500` |  |
| `cursor` | `str \| None` | `None` |  |

## Class `VaultIngestInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `vault_path` | `str \| None` | `None` | Obsidian vault directory (absolute or project-relative). Omit to use the project's configured/auto-detected vault. |
| `force` | `bool` | `False` | Re-ingest every note, ignoring staleness tracking. |

## Alias `WikiBookkeeper`

Re-exported from [`parrot.knowledge.wiki.bookkeeper.WikiBookkeeper`](API-Reference-parrot.knowledge.wiki.bookkeeper).

## Class `WikiLintInput`

Arguments for wiki_lint.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `rules` | `list[str] \| None` | `None` | Rule ids or packs to run (default: all deterministic). |
| `skip` | `list[str]` |  | Rule ids to skip. |
| `fix` | `bool` | `False` | Apply safe, idempotent fixes (never deletes). |
| `llm` | `bool` | `False` | Run the opt-in LLM contradiction pass. |

## Class `WikiNoteInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  | Page to append note to |
| `text` | `str` |  | Note text |

## Class `WikiPageInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  | Page ID from wiki_query results; may carry a namespace prefix (ns::file:a.py) |
| `namespace` | `str \| None` | `None` |  |

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Class `WikiQueryInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | Search question for the knowledge graph |
| `budget_tokens` | `int` | `DEFAULT_BUDGET_TOKENS` | Token budget for results |
| `namespace` | `str \| None` | `None` |  |
| `include_symbols` | `bool` | `False` | Include sym: (function/class/method) stubs in results (FEAT-498). Off by default — use wiki_symbol_lookup for symbol-specific search; set True to see symbols mixed in with files/concepts here. |

## Class `WikiRelatedInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  | Page ID to find related pages for; may carry a namespace prefix (ns::dir:pkg) |
| `namespace` | `str \| None` | `None` |  |

## Class `WikiRememberInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fact` | `str` |  | Knowledge to save |
| `category` | `str` | `'note'` | note\|decision\|lesson\|concept |
| `title` | `str \| None` | `None` | Short title |
| `link_page_id` | `str \| None` | `None` | Page to link to |
| `rel` | `str \| None` | `'references'` | Relation type |
| `derived_from` | `str \| None` | `None` | Originating task, review, or spec id |
| `about` | `list[str] \| None` | `None` | Target symbol or file ids |

## Class `WikiStandupInput`

Explicit brief options; persistence and model calls are opt-in over MCP.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `period` | `Literal['day', 'week', 'month']` | `'day'` | Brief period. |
| `date` | `str \| None` | `None` | Anchor date (YYYY-MM-DD); default today. |
| `team` | `bool` | `False` | Include team items, not only yours. |
| `horizon_days` | `int \| None` | `None` | Meeting horizon in days (1-90). |
| `language` | `Literal['en', 'es'] \| None` | `None` | Brief language. |
| `store` | `bool` | `False` | Persist the brief as a wiki page on the local plane. |
| `write_file` | `bool` | `False` | Also write the brief Markdown file. |
| `use_llm` | `bool` | `False` | Allow a model call to summarise the plate. |

## Class `WikiStatusInput`

## Alias `WikiStoreBusy`

Re-exported from [`parrot.knowledge.wiki.store.WikiStoreBusy`](API-Reference-parrot.knowledge.wiki.store).

## Alias `current_actor`

Re-exported from [`parrot.knowledge.wiki.actor.current_actor`](API-Reference-parrot.knowledge.wiki.actor).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `logger`

## Function `op_ingest_batch`

wiki_ingest_batch — apply source slices pushed by the CLI in remote mode.

`op_ingest_batch(store: BaseWikiStore, params: IngestBatchInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store receiving the slices. |
| `params` | `IngestBatchInput` |  | The slices, deletions and batch id. |
| `**context` | `Any` | `{}` | ``root`` (``Path``) and ``config`` (:class:`WikiProjectConfig`). |

Returns: `OperationResult` — ``data`` carries the :class:`IngestBatchReport`; an error result when a limit is exceeded or the writer lock is busy (nothing is written in that case).

## Function `op_lint`

wiki_lint — run the lint runner and return a compact summary.

`op_lint(store: BaseWikiStore, params: WikiLintInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store. |
| `params` | `WikiLintInput` |  | Validated lint arguments. |
| `**context` | `Any` | `{}` | ``storage_dir`` (``Path \| None``) locating the wiki storage and report dir. |

Returns: `OperationResult` — ``data`` carries ``counts``, ``fixed``, ``top`` and ``report_dir``.

## Function `op_note`

wiki_note — append a dated note to an existing page.

`op_note(store: BaseWikiStore, params: WikiNoteInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store. |
| `params` | `WikiNoteInput` |  | Validated note arguments. |
| `**context` | `Any` | `{}` | ``storage_dir`` (``Path \| None``) enabling the audit-trail log. |

Returns: `OperationResult` — ``data`` is ``{"page_id", "status": "noted"}``; an error result for a managed, missing or foreign page.

## Function `op_page`

wiki_page — read one full page by id.

`op_page(store: BaseWikiStore, params: WikiPageInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store (possibly federated). |
| `params` | `WikiPageInput` |  | Validated page arguments. |
| `**context` | `Any` | `{}` | Unused. |

Returns: `OperationResult` — ``data`` is the page mapping; an error result when the namespace or page is unknown.

## Function `op_page_hashes`

wiki_page_hashes — stored content hashes for up to :data:`HASHES_MAX_IDS` page ids.

`op_page_hashes(store: BaseWikiStore, params: PageHashesInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  |  |
| `params` | `PageHashesInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_query`

wiki_query — ranked page stubs for ``params.question``.

`op_query(store: BaseWikiStore, params: WikiQueryInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store (possibly federated). |
| `params` | `WikiQueryInput` |  | Validated query arguments. |
| `**context` | `Any` | `{}` | Uniform operation context; ``glossary_dir`` enables a definitions preamble. |

Returns: `OperationResult` — class:`OperationResult` whose ``text`` is the packed result text, or the unknown-namespace message with ``is_error`` unset (the tool returned it as plain text).

## Function `op_related`

wiki_related — neighbours of a page along typed edges.

`op_related(store: BaseWikiStore, params: WikiRelatedInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store (possibly federated). |
| `params` | `WikiRelatedInput` |  | Validated related arguments. |
| `**context` | `Any` | `{}` | Unused. |

Returns: `OperationResult` — ``data`` is ``{"neighbors": [...]}``; an error result for an unknown namespace.

## Function `op_remember`

wiki_remember — save durable knowledge as a ``mem-`` page plus provenance edges.

`op_remember(store: BaseWikiStore, params: WikiRememberInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store. |
| `params` | `WikiRememberInput` |  | Validated remember arguments. |
| `**context` | `Any` | `{}` | ``storage_dir`` (``Path \| None``) enabling the audit-trail log. |

Returns: `OperationResult` — ``data`` carries ``page_id``, ``title``, ``category`` and ``linked``; an error result when the link target is foreign or the id collides with a managed ADR page.

## Function `op_standup`

wiki_standup — render a brief; writes only when explicitly requested.

`op_standup(store: BaseWikiStore, params: dict[str, Any], **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store (read through only for read-only runs). |
| `params` | `dict[str, Any]` |  | Raw tool arguments; validated into :class:`WikiStandupInput` here so invalid input becomes a structured error. |
| `**context` | `Any` | `{}` | ``root`` (``Path``) and ``config`` (:class:`WikiProjectConfig`). |

Returns: `OperationResult` — ``data`` carries ``markdown``, ``brief_id``, ``written_page``, ``written_file`` and ``diagnostics``; an error result for invalid input or a store/pipeline failure.

## Function `op_status`

wiki_status — knowledge graph health statistics.

`op_status(store: BaseWikiStore, params: WikiStatusInput | None = None, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store. |
| `params` | `WikiStatusInput \| None` | `None` | Unused (the tool takes no arguments). |
| `**context` | `Any` | `{}` | Unused. |

Returns: `OperationResult` — ``data`` is the store ``stats()`` mapping.

## Function `op_sync_pull`

wiki_sync_pull — a deterministic page of server-authored memory records.

Selection runs on body-less stubs; bodies are fetched only for the returned page (FEAT-692).

`op_sync_pull(store: BaseWikiStore, params: SyncPagesInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  |  |
| `params` | `SyncPagesInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_sync_push`

wiki_sync_push — merge a client memory slice into the server plane (last-writer-wins).

At most 200 pages and 1 MiB per call; the client chunks larger pushes.

`op_sync_push(store: BaseWikiStore, params: SyncPagesInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The server wiki store. |
| `params` | `SyncPagesInput` |  | The pushed pages and edges. |
| `**context` | `Any` | `{}` | ``wiki_name`` (``str``), optional ``root`` (``Path``), ``config`` (:class:`WikiProjectConfig`) and ``caller_identity`` (``str``, a server-authenticated identity that overrides each record's client-supplied ``asserted_by``). |

Returns: `OperationResult`

## Function `op_vault_ingest`

vault_ingest — (re)build the wiki retrieval plane from an Obsidian vault.

`op_vault_ingest(store: BaseWikiStore, params: VaultIngestInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The wiki store receiving the notes. |
| `params` | `VaultIngestInput` |  | Optional vault path override and ``force`` flag. |
| `**context` | `Any` | `{}` | ``root`` (``Path``) and ``config`` (:class:`WikiProjectConfig`). |

Returns: `OperationResult`

## Alias `pack_results`

Re-exported from [`parrot.knowledge.wiki.context.pack_results`](API-Reference-parrot.knowledge.wiki.context).
