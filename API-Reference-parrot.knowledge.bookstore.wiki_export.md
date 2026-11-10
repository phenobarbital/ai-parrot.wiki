# parrot.knowledge.bookstore.wiki_export

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/bookstore/wiki_export.py)

``bookstore export-wiki`` — project the book graph into a wikitoolkit plane.

CLI-only (spec §4 Non-Goals: no write tool over MCP). Every
``parrot.knowledge.wiki`` / ``graphindex.export_html`` import is lazy,
inside the functions here — the MCP read path (``toolkit.py``,
``library.py``'s non-export methods, ``mcp_server.py``) never imports
this module, so ``parrot.knowledge.wiki`` never enters ``sys.modules``
on that path (same discipline as ``library.py``'s
``parrot_loaders``/``ai-parrot-loaders`` imports).

Idempotency note: ``BaseWikiStore`` has no delete-edges API, so a
re-export cannot surgically drop stale ``book:*`` edges for relations
that no longer hold. The simplest correct strategy — and the one used
here — is to delete the plane's ``wiki.db`` and rebuild it from scratch
on every export.

## Alias `BookCard`

Re-exported from [`parrot.knowledge.bookstore.models.BookCard`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookRelation`

Re-exported from [`parrot.knowledge.bookstore.models.BookRelation`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookstoreError`

Re-exported from [`parrot.knowledge.bookstore.library.BookstoreError`](API-Reference-parrot.knowledge.bookstore.library).

## Alias `CommunitiesResult`

Re-exported from [`parrot.knowledge.graphindex.communities.CommunitiesResult`](API-Reference-parrot.knowledge.graphindex.communities).

## Attribute `DEFAULT_WIKI_NAME`

## Alias `GraphAssembler`

Re-exported from [`parrot.knowledge.graphindex.assemble.GraphAssembler`](API-Reference-parrot.knowledge.graphindex.assemble).

## Alias `InterCommunityGraph`

Re-exported from [`parrot.knowledge.graphindex.inter_community.InterCommunityGraph`](API-Reference-parrot.knowledge.graphindex.inter_community).

## Alias `LibraryLocation`

Re-exported from [`parrot.knowledge.bookstore.config.LibraryLocation`](API-Reference-parrot.knowledge.bookstore.config).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Function `card_to_page`

Render one :class:`BookCard` as a ``category="book"`` wiki page.

The body is the rendered ficha (authors, year, language, genre,
traditions, period, topics, community label, summary) followed by
the ToC digest — everything an agent querying the exported plane
needs without a round trip back into the catalog.

`card_to_page(card: BookCard) -> 'WikiPageRecord'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `BookCard` |  | The card to export. |

Returns: `'WikiPageRecord'` — class:`~parrot.knowledge.wiki.store.WikiPageRecord` with ``concept_id=f"book:{book_id}"``, ``origin="ingest"``, and ``content_hash=card.source_sha256`` (so a re-export with the same source content is a stable, cache-friendly re-write).

## Function `default_wiki_dir`

Default export directory for one library location: ``<library>/wiki``.

`default_wiki_dir(location: LibraryLocation) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `location` | `LibraryLocation` |  |  |

Returns: `Path`

## Function `export_plane`

Write the book graph into a dedicated wikitoolkit plane.

`export_plane(cards: list[BookCard], relations: list[BookRelation], communities_result: 'CommunitiesResult', inter: 'InterCommunityGraph', assembler: 'GraphAssembler', out_dir: Path, *, wiki_name: str = DEFAULT_WIKI_NAME) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cards` | `list[BookCard]` |  | Every visible card to export as a page. |
| `relations` | `list[BookRelation]` |  | Every edge to export (all origins, including ``same_community`` — the exported graph is a record of the whole book graph, not just the clustering input). |
| `communities_result` | `'CommunitiesResult'` |  | Partition to render into ``graph.html``. |
| `inter` | `'InterCommunityGraph'` |  | Inter-community meta-graph, for the same HTML. |
| `assembler` | `'GraphAssembler'` |  | The assembled graphindex graph backing ``communities_result``/``inter`` (its ``.graph`` is what ``export_graph`` renders). |
| `out_dir` | `Path` |  | Directory to write ``wiki.db``/``graph.html``/ ``graph.json`` into. Created if missing. |
| `wiki_name` | `str` | `DEFAULT_WIKI_NAME` | Name recorded in the wiki's own ``meta`` table. |

Returns: `dict[str, Any]` — ``{"pages": int, "edges": int, "html": str, "json": str}``.

Raises:

- `BookstoreError` — The wiki/graphindex packages are not importable.

## Function `register_namespace`

Register ``name`` as a wikitoolkit namespace pointing at ``store_dir``.

Mirrors ``wikitoolkit ns add``'s semantics (never imports
``wiki/cli.py`` — uses only the load/save primitives): a project
entry stores its path relative to ``git_root`` (portable across
checkouts, resolved against the registry's own directory when read
back); a global entry stores an absolute path. Registering the
*same* store again (idempotent re-export) is a no-op success; a
*different* store under the same name is refused, and a name
collision with the *other* registry is also refused — the caller
always sees a clear error rather than a silently shadowed entry.

`register_namespace(store_dir: Path, *, scope: str, git_root: Optional[Path], name: str = DEFAULT_WIKI_NAME, description: str = 'Bookstore book graph') -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store_dir` | `Path` |  | The exported plane's directory (holds ``wiki.db``). |
| `scope` | `str` |  | ``"project"`` or ``"global"`` — which registry to prefer. Downgraded to global when ``git_root`` is ``None`` (no git root / no ``.parrot/wiki.json`` found — spec §7 gotcha). |
| `git_root` | `Optional[Path]` |  | Repository root for project-scope registration, or ``None`` (falls back to the global registry regardless of ``scope``). |
| `name` | `str` | `DEFAULT_WIKI_NAME` | Namespace name. |
| `description` | `str` | `'Bookstore book graph'` | Shown by ``wikitoolkit ns list``. |

Returns: `Path` — The registry file path written.

Raises:

- `BookstoreError` — ``name`` already points at a *different* store
in either registry.

## Function `relation_to_edge`

One :class:`BookRelation` as a ``(src, dst, rel, provenance)`` wiki edge.

`relation_to_edge(rel: BookRelation) -> tuple[str, str, str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel` | `BookRelation` |  | The edge to export. |

Returns: `tuple[str, str, str, str]` — ``(f"book:{src}", f"book:{dst}", rel.rel, provenance)`` where ``provenance`` is ``"inferred"`` for LLM-origin edges and ``"extracted"`` for everything else (deterministic/community).
