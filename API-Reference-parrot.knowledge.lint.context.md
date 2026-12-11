# parrot.knowledge.lint.context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/lint/context.py)

Per-run lazy cache over the wiki store (FEAT-625).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Class `LintContext`

Lazily loads and caches pages/edges/memories for one lint run.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  |  |
| `root` | `Path \| None` | `None` |  |
| `config` | `Any \| None` | `None` |  |
| `options` | `LintOptions \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extras` | `dict[str, Any]` |  |

### Method `LintContext.pages`

All pages with bodies (``store.dump_pages``), cached.

`pages() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `LintContext.edges`

All edges (``store.dump_edges``: src, dst, rel), cached.

`edges() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `LintContext.page_ids`

Set of every ``concept_id`` in the plane.

`page_ids() -> set[str]`

Returns: `set[str]`

### Method `LintContext.memories`

Memory page stubs (``origin='memory'``), cached.

`memories() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `LintContext.invalidate`

Drop every cache (called by the runner after fixes).

`invalidate() -> None`

## Alias `LintOptions`

Re-exported from [`parrot.knowledge.lint.models.LintOptions`](API-Reference-parrot.knowledge.lint.models).
